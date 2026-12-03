---
layout: post
title: "ORM 내부 동작 원리 완전 정복: N+1 쿼리 문제·지연 로딩·변경 감지의 메커니즘"
date: 2026-12-03
categories: [cs, computer-science]
tags: [orm, jpa, hibernate, n+1, lazy-loading, dirty-checking, database, java]
---

Object-Relational Mapping(ORM)은 객체 지향 코드와 관계형 데이터베이스 사이의 간극을 메워주는 강력한 도구다. 그러나 ORM을 "투명한 계층"으로 착각하는 순간 N+1 쿼리 폭발, 예상치 못한 UPDATE 발생, 세션 범위 밖 접근 오류 같은 함정에 빠진다. 이 글에서는 Hibernate/JPA를 중심으로 ORM이 내부에서 어떻게 동작하는지, 특히 지연 로딩·변경 감지·N+1 문제의 근본 원인과 해결책을 깊이 파헤친다.

## ORM의 핵심 구성 요소

현대 ORM은 세 가지 핵심 메커니즘을 중심으로 돌아간다.

1. **Identity Map(1차 캐시)**: 같은 세션 내에서 동일 기본 키를 가진 엔티티는 단 하나의 인스턴스만 존재한다. `em.find(User.class, 1L)`을 두 번 호출해도 SQL은 한 번만 나간다.
2. **Proxy(프록시)**: 연관 엔티티를 즉시 로드하지 않고 "빈 껍데기" 객체를 반환한다. 실제 필드에 접근하는 순간 SQL이 실행된다.
3. **Dirty Checking(변경 감지)**: 세션이 열린 시점의 엔티티 상태(스냅샷)를 보관하고, `flush()` 시점에 현재 상태와 비교해 변경된 필드만 UPDATE한다.

## 지연 로딩(Lazy Loading)의 내부 구조

### 프록시 객체의 탄생

Hibernate는 `@ManyToOne(fetch = FetchType.LAZY)` 같은 지연 로딩 연관 관계를 위해 **바이트코드 조작**(Javassist 또는 ByteBuddy)으로 엔티티의 하위 클래스를 동적으로 생성한다.

```java
// 실제 반환되는 객체 타입 (런타임에 Hibernate가 생성)
// class UserProxy extends User {
//     private boolean initialized = false;
//     private Long id;
//     
//     @Override
//     public String getEmail() {
//         if (!initialized) {
//             loadFromDatabase(); // 여기서 SQL 실행
//             initialized = true;
//         }
//         return super.getEmail();
//     }
// }

@Entity
public class Order {
    @Id
    private Long id;

    // 기본값 LAZY — 프록시로 반환됨
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;
}
```

`order.getUser()` 까지는 SQL이 나가지 않는다. 하지만 `order.getUser().getEmail()`처럼 프록시의 실제 필드에 접근하면 그 순간 `SELECT * FROM users WHERE id = ?`가 실행된다. 이 초기화(initialization)는 **세션이 열려 있을 때만** 가능하다. 세션이 닫힌 후 접근하면 `LazyInitializationException`이 발생하는 이유다.

### 컬렉션 프록시

`@OneToMany` 컬렉션은 Hibernate의 내부 컬렉션 구현체(`PersistentBag`, `PersistentList`, `PersistentSet`)로 감싸진다. 이 객체들도 처음 반복(`iterator()`, `size()` 등) 호출 시에야 SELECT를 실행한다.

## N+1 쿼리 문제: 원인과 진단

N+1 문제는 1번의 쿼리로 N개의 엔티티를 가져온 뒤, 각 엔티티의 연관 객체를 로드하기 위해 추가로 N번의 쿼리가 발생하는 현상이다.

```java
// N+1 문제 발생 예시 (JPA)
List<Order> orders = em.createQuery("SELECT o FROM Order o", Order.class)
                        .getResultList(); // 쿼리 1번: SELECT * FROM orders

for (Order order : orders) {
    // orders가 100개라면 아래 줄에서 100번의 추가 쿼리 발생
    System.out.println(order.getUser().getEmail()); // N번: SELECT * FROM users WHERE id = ?
}
// 총 101번의 SQL 실행
```

### EAGER 로딩은 해결책이 아니다

`FetchType.EAGER`로 바꾸면 N+1이 사라질 것 같지만, 오히려 상황을 악화시킬 수 있다. EAGER는 항상 연관 엔티티를 로드하므로 불필요한 데이터까지 가져오고, JPQL 쿼리에서는 여전히 N+1 문제가 발생할 수 있다(Hibernate가 별도 SELECT를 사용하는 경우).

## N+1 해결 전략

### 1. JOIN FETCH (즉시 조인 로딩)

```java
// JPQL JOIN FETCH로 단일 쿼리에 연관 데이터 로드
List<Order> orders = em.createQuery(
    "SELECT DISTINCT o FROM Order o JOIN FETCH o.user", Order.class
).getResultList();
// SELECT o.*, u.* FROM orders o INNER JOIN users u ON o.user_id = u.id — 단 1번
```

단점: 컬렉션 2개를 동시에 JOIN FETCH하면 카테시안 곱이 발생해 결과 행이 폭발적으로 늘어난다.

### 2. @EntityGraph (엔티티 그래프)

```java
// 어노테이션으로 선언적으로 패치 계획 지정
@NamedEntityGraph(
    name = "Order.withUser",
    attributeNodes = @NamedAttributeNode("user")
)
@Entity
public class Order { ... }

// 사용 시
EntityGraph<?> graph = em.getEntityGraph("Order.withUser");
Map<String, Object> hints = Map.of("javax.persistence.fetchgraph", graph);
Order order = em.find(Order.class, orderId, hints);
```

### 3. Batch Fetching (배치 패치)

Hibernate 고유 기능으로, `IN` 절을 사용해 N개의 쿼리를 묶어 처리한다.

```java
@Entity
public class Order {
    @ManyToOne(fetch = FetchType.LAZY)
    @BatchSize(size = 30) // 한 번에 30개씩 IN절로 로드
    private User user;
}
// SELECT * FROM users WHERE id IN (?, ?, ?, ... — 최대 30개)
// 100개의 Order라면 4번의 쿼리로 처리 (100/30 올림)
```

## 변경 감지(Dirty Checking)의 내부 원리

Hibernate는 엔티티를 로드할 때 그 상태의 **딥 카피(스냅샷)**를 1차 캐시에 함께 저장한다. `flush()` 호출 시(또는 트랜잭션 커밋 직전) 현재 엔티티 상태와 스냅샷을 필드 단위로 비교해 변경된 것만 UPDATE를 생성한다.

```java
@Transactional
public void updateUserEmail(Long userId, String newEmail) {
    User user = em.find(User.class, userId);
    // 이 시점에 스냅샷: {id=1, email="old@example.com", name="Alice"}
    
    user.setEmail(newEmail); // 엔티티 상태 변경, 아직 SQL 없음
    
    // 메서드 종료 → @Transactional이 커밋 직전에 flush() 호출
    // 스냅샷과 비교: email 필드가 변경됨 → UPDATE users SET email = ? WHERE id = ?
    // 명시적 save() 호출 불필요
}
```

### 바이트코드 향상(Bytecode Enhancement)

Hibernate 5+는 선택적으로 빌드 타임 바이트코드 조작을 통해 엔티티에 `FieldInterceptor`를 심는다. 이 방식은 실제 필드 접근 시점에 변경을 감지하므로 스냅샷 비교보다 효율적이다. 특히 큰 엔티티에서 `@DynamicUpdate`와 함께 쓰면 변경된 컬럼만 UPDATE 절에 포함시킬 수 있다.

```java
@Entity
@DynamicUpdate // 변경된 컬럼만 UPDATE 절에 포함
public class Product {
    @Id private Long id;
    private String name;
    private BigDecimal price;
    private String description; // 길이가 긴 텍스트
}
// description이 바뀌지 않았다면:
// UPDATE products SET name = ?, price = ? WHERE id = ?  (description 제외)
```

## 주의사항과 실전 팁

### 1. Open Session in View 패턴의 위험

스프링의 `spring.jpa.open-in-view=true`(기본값)는 HTTP 요청 전체에 걸쳐 세션을 열어 뷰 렌더링 중에도 지연 로딩을 허용한다. 편리하지만 N+1 문제를 숨기고, DB 커넥션 점유 시간이 늘어난다. 프로덕션에서는 `false`로 설정하고 서비스 레이어에서 필요한 데이터를 명시적으로 로드하는 것을 권장한다.

### 2. DTO Projection으로 성능 극대화

엔티티를 가져오지 않고 필요한 컬럼만 DTO로 직접 프로젝션하면 Hibernate의 1차 캐시와 변경 감지 오버헤드를 완전히 건너뛸 수 있다.

```java
// JPQL DTO 프로젝션
List<OrderSummary> summaries = em.createQuery(
    "SELECT new com.example.OrderSummary(o.id, u.email, o.amount) " +
    "FROM Order o JOIN o.user u WHERE o.status = :status",
    OrderSummary.class
).setParameter("status", OrderStatus.COMPLETED)
 .getResultList();
// 엔티티 추적 없음, 메모리 효율적, 변경 감지 없음
```

### 3. 쿼리 모니터링

개발 환경에서 반드시 SQL 로그를 활성화하고, `p6spy` 나 Hibernate Statistics를 통해 실제 쿼리 수를 측정해야 한다.

```properties
# application.properties
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
logging.level.org.hibernate.stat=DEBUG
spring.jpa.properties.hibernate.generate_statistics=true
```

ORM은 데이터베이스와의 계약이다. 내부 동작 원리를 이해할 때 비로소 그 계약의 조항을 올바르게 쓸 수 있다.

## 참고 자료
- [Vlad Mihalcea — N+1 Query Problem with JPA and Hibernate](https://vladmihalcea.com/n-plus-1-query-problem)
- [Baeldung CS — ORM N+1 Select Problem](https://www.baeldung.com/cs/orm-n-plus-one-select-problem)
- [FreeCodeCamp — Hibernate Deep Dive: Lazy Loading and N+1](https://www.freecodecamp.org/news/hibernate-deep-dive-relations-lazy-loading-n-1-problem-common-mistakes-aff1fa390446/)
- [Baeldung — Spring Hibernate N+1 Problem](https://www.baeldung.com/spring-hibernate-n1-problem)
