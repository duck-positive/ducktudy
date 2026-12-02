---
layout: post
title: "Kotlin Arrow 라이브러리 심화: Either Monad와 Raise DSL로 타입 안전한 함수형 오류 처리 완전 정복"
date: 2026-12-02
categories: [android, flutter]
tags: [kotlin, arrow, either, raise-dsl, functional-programming, error-handling, android]
---

## 개요

Kotlin에서 오류 처리는 보통 `try-catch` 블록이나 표준 라이브러리의 `Result` 타입을 사용합니다. 그러나 복잡한 비즈니스 로직에서 여러 단계에 걸친 오류 처리는 코드를 복잡하게 만들고, 타입 시스템이 오류 케이스를 강제하지 않아 런타임에 예상치 못한 예외가 발생할 수 있습니다.

**Arrow**는 Kotlin을 위한 함수형 프로그래밍 라이브러리로, `Either`, `Option`, `Raise` DSL 등을 제공하여 타입 안전하고 합성 가능한 오류 처리를 가능하게 합니다. 특히 Arrow 2.x에서 도입된 `Raise` DSL은 Kotlin의 컨텍스트 수신자(Context Receivers) 기능을 활용하여 suspend 함수와 완벽하게 통합되어 코루틴 기반 Android 앱에서 강력한 오류 처리 패턴을 제공합니다.

이 글에서는 `Either<L, R>`의 개념과 `Raise` DSL의 사용법을 실제 Android 앱 도메인 시나리오와 함께 심층적으로 살펴봅니다.

---

## 왜 Arrow와 Either가 필요한가?

### 기존 try-catch의 문제점

```kotlin
// 기존 방식: 오류 케이스가 타입에 드러나지 않음
fun fetchUser(id: String): User {
    return userRepository.findById(id)
        ?: throw UserNotFoundException(id)  // 런타임에 예외 발생
}

suspend fun processOrder(userId: String, productId: String): Order {
    val user = fetchUser(userId)       // 예외 발생 가능 — 컴파일러가 모름
    val product = fetchProduct(productId)  // 예외 발생 가능 — 컴파일러가 모름
    return createOrder(user, product)
}
```

위 코드의 문제점은 세 가지입니다.

첫째, **타입 시스템이 오류를 강제하지 않습니다**. 호출자가 예외 처리를 잊어도 컴파일 오류가 발생하지 않아 런타임에야 문제가 드러납니다.

둘째, **오류 타입이 문서화되지 않습니다**. 어떤 예외가 던져질지 함수 시그니처만으로는 알 수 없어 Javadoc/KDoc을 별도로 확인해야 합니다.

셋째, **합성이 어렵습니다**. 여러 연산을 체이닝할 때 try-catch 중첩이 복잡해져 코드 가독성이 크게 떨어집니다.

### Kotlin Result 타입의 한계

Kotlin 표준 라이브러리의 `Result<T>`는 성공/실패를 타입으로 표현하지만, 실패 케이스는 항상 `Throwable`이기 때문에 **구체적인 도메인 오류 타입을 표현할 수 없습니다**. 예를 들어 "사용자를 찾을 수 없음"과 "이메일 형식 오류"를 타입 수준에서 구분하기 어렵습니다.

### Arrow Either의 해법

```
Either<DomainError, SuccessValue>
```

`Either`는 오류 타입도 제네릭 파라미터로 표현하므로, 컴파일러가 오류 케이스를 인식하고 처리 여부를 강제할 수 있습니다.

---

## Either와 Raise DSL의 핵심 개념

### Either<L, R>: 두 가지 가능성을 타입으로 표현

`Either<L, R>`은 `Left(value: L)` 또는 `Right(value: R)` 중 하나를 가집니다.

- **`Either.Left`**: 관례적으로 오류를 표현
- **`Either.Right`**: 관례적으로 성공 값을 표현

이 관례 덕분에 `mapRight`, `flatMap`, `fold` 등의 연산이 성공 경로에서 자연스럽게 동작합니다.

### Raise DSL: 명령형 스타일로 Either 합성

Arrow 2.x의 `Raise<E>` 인터페이스는 `either { }` 빌더 블록 안에서 활성화됩니다. 이 블록 안에서는:

- **`bind()`**: Either가 `Left`이면 블록을 즉시 중단하고 `Left`를 반환
- **`raise(error)`**: 명시적으로 오류를 발생시켜 블록을 중단
- **`ensure(condition) { error }`**: 조건이 `false`이면 오류를 `raise`
- **`ensureNotNull(value) { error }`**: 값이 `null`이면 오류를 `raise`

---

## 실제 구현 예제 1: 도메인 오류 모델링과 Either 기반 서비스 레이어

```kotlin
// build.gradle.kts (app 모듈)
dependencies {
    implementation("io.arrow-kt:arrow-core:2.0.1")
}
```

```kotlin
import arrow.core.Either
import arrow.core.left
import arrow.core.right
import arrow.core.raise.either
import arrow.core.raise.ensure
import arrow.core.raise.ensureNotNull

// ──────────────────────────────────────────
// 1. 도메인 오류 타입 — sealed class로 모든 케이스를 열거
// ──────────────────────────────────────────
sealed class UserError {
    data class NotFound(val id: String) : UserError()
    data class InvalidEmail(val email: String) : UserError()
    data class DatabaseError(val cause: Throwable) : UserError()
    object NetworkTimeout : UserError()
}

sealed class OrderError {
    data class UserDomainError(val error: UserError) : OrderError()
    data class ProductNotFound(val productId: String) : OrderError()
    data class InsufficientStock(val available: Int, val requested: Int) : OrderError()
    object PaymentFailed : OrderError()
}

// ──────────────────────────────────────────
// 2. 데이터 모델
// ──────────────────────────────────────────
data class User(val id: String, val email: String, val name: String)
data class Product(val id: String, val name: String, val stock: Int, val price: Double)
data class Order(val id: String, val user: User, val product: Product, val quantity: Int)

// ──────────────────────────────────────────
// 3. Repository 레이어: Either를 반환
// ──────────────────────────────────────────
class UserRepository {
    private val users = mapOf(
        "user-1" to User("user-1", "alice@example.com", "Alice"),
        "user-2" to User("user-2", "bob@example.com", "Bob")
    )

    suspend fun findById(id: String): Either<UserError, User> =
        users[id]?.right() ?: UserError.NotFound(id).left()

    suspend fun findByEmail(email: String): Either<UserError, User> {
        if (!email.contains("@")) return UserError.InvalidEmail(email).left()
        return users.values.firstOrNull { it.email == email }?.right()
            ?: UserError.NotFound(email).left()
    }
}

class ProductRepository {
    private val products = mapOf(
        "prod-1" to Product("prod-1", "Kotlin Book", 5, 29.99),
        "prod-2" to Product("prod-2", "Flutter Guide", 0, 24.99)  // 재고 없음
    )

    suspend fun findById(id: String): Either<OrderError, Product> =
        products[id]?.right() ?: OrderError.ProductNotFound(id).left()
}

// ──────────────────────────────────────────
// 4. Service 레이어: either { } DSL로 합성
// ──────────────────────────────────────────
class OrderService(
    private val userRepo: UserRepository,
    private val productRepo: ProductRepository
) {
    suspend fun createOrder(
        userId: String,
        productId: String,
        quantity: Int
    ): Either<OrderError, Order> = either {
        // bind()는 Left이면 블록을 즉시 종료하고 Left를 반환
        val user = userRepo.findById(userId)
            .mapLeft { OrderError.UserDomainError(it) }  // 오류 타입 변환
            .bind()

        val product = productRepo.findById(productId).bind()

        // ensure: 조건 false이면 Left를 raise
        ensure(product.stock >= quantity) {
            OrderError.InsufficientStock(product.stock, quantity)
        }

        // ensureNotNull: null이면 Left를 raise
        val orderId = ensureNotNull(generateOrderId()) { OrderError.PaymentFailed }

        Order(orderId, user, product, quantity)
    }

    private fun generateOrderId(): String? = "order-${System.currentTimeMillis()}"
}

// ──────────────────────────────────────────
// 5. 호출부: when 또는 fold로 분기 처리
// ──────────────────────────────────────────
suspend fun main() {
    val service = OrderService(UserRepository(), ProductRepository())

    // 성공 케이스
    service.createOrder("user-1", "prod-1", 2).fold(
        ifLeft  = { println("실패: $it") },
        ifRight = { println("주문 성공: ${it.id}") }
    )

    // 재고 부족 케이스
    when (val result = service.createOrder("user-1", "prod-2", 1)) {
        is Either.Left -> when (val err = result.value) {
            is OrderError.InsufficientStock ->
                println("재고 부족: ${err.available}개 남음 / ${err.requested}개 요청")
            else -> println("기타 오류: $err")
        }
        is Either.Right -> println("주문: ${result.value.id}")
    }
}
```

**핵심 포인트**: `bind()`가 호출되는 시점에 Either가 `Left`라면 `either { }` 블록 전체가 즉시 그 `Left` 값으로 반환되어 이후 코드가 실행되지 않습니다. `try-catch`와 달리 이 흐름은 타입 시스템이 완전히 추적합니다.

---

## 실제 구현 예제 2: Android ViewModel에서 Raise DSL + StateFlow 통합

```kotlin
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import arrow.core.Either
import arrow.core.raise.either
import arrow.core.raise.catch
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch

// ──────────────────────────────────────────
// UI 상태
// ──────────────────────────────────────────
sealed interface UiState {
    object Loading : UiState
    data class Success(val order: Order) : UiState
    data class Error(val message: String) : UiState
}

// ──────────────────────────────────────────
// 도메인 오류 → 사용자 메시지 변환
// ──────────────────────────────────────────
fun OrderError.toUserMessage(): String = when (this) {
    is OrderError.UserDomainError -> when (val e = error) {
        is UserError.NotFound       -> "사용자(${e.id})를 찾을 수 없습니다."
        is UserError.InvalidEmail   -> "유효하지 않은 이메일: ${e.email}"
        is UserError.DatabaseError  -> "데이터베이스 오류가 발생했습니다."
        UserError.NetworkTimeout    -> "네트워크 타임아웃입니다. 다시 시도해주세요."
    }
    is OrderError.ProductNotFound  -> "상품(${productId})을 찾을 수 없습니다."
    is OrderError.InsufficientStock -> "재고 부족: 현재 ${available}개 / 요청 ${requested}개"
    OrderError.PaymentFailed       -> "결제에 실패했습니다. 잠시 후 다시 시도하세요."
}

// ──────────────────────────────────────────
// ViewModel
// ──────────────────────────────────────────
class OrderViewModel(
    private val orderService: OrderService
) : ViewModel() {

    private val _uiState = MutableStateFlow<UiState>(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    fun placeOrder(userId: String, productId: String, quantity: Int) {
        viewModelScope.launch {
            _uiState.value = UiState.Loading

            // either 블록 안에서 예외까지 타입 안전하게 포획
            val result: Either<OrderError, Order> = either {
                catch({
                    orderService.createOrder(userId, productId, quantity).bind()
                }) { throwable ->
                    // 예기치 않은 예외를 도메인 오류로 변환
                    raise(OrderError.UserDomainError(UserError.DatabaseError(throwable)))
                }
            }

            _uiState.value = result.fold(
                ifLeft  = { UiState.Error(it.toUserMessage()) },
                ifRight = { UiState.Success(it) }
            )
        }
    }

    // 여러 주문을 처리하고 성공/실패를 분리
    fun processBatchOrders(requests: List<Pair<String, String>>) {
        viewModelScope.launch {
            val results = requests.map { (userId, productId) ->
                either { orderService.createOrder(userId, productId, 1).bind() }
            }

            val successes = results.filterIsInstance<Either.Right<Order>>().map { it.value }
            val failures  = results.filterIsInstance<Either.Left<OrderError>>().map { it.value }

            println("성공: ${successes.size}건, 실패: ${failures.size}건")
            failures.forEach { println("실패 사유: ${it.toUserMessage()}") }
        }
    }
}
```

`catch { } { }` 구문은 Arrow 2.x에서 제공하는 `Raise` 확장으로, 예외를 타입 안전한 도메인 오류로 변환할 수 있습니다. 이를 통해 Repository 하위에서 던진 예외가 ViewModel까지 전파되지 않고 `OrderError`로 변환됩니다.

---

## 주의사항과 팁

### 1. Left/Right 관례를 반드시 준수하라

Arrow의 모든 연산자(`map`, `flatMap`, `bind`)는 `Right`를 성공으로 취급합니다. `Left`에 성공 값을, `Right`에 오류를 넣으면 `map`이 오류를 변환하는 혼란이 발생합니다.

```kotlin
// 올바른 관례
fun findUser(id: String): Either<UserError, User> =
    userMap[id]?.right() ?: UserError.NotFound(id).left()

// 잘못된 관례 — 연산자가 반대로 동작함
fun findUser(id: String): Either<User, UserError> = ...  // 절대 하지 말 것
```

### 2. mapLeft로 오류 타입을 계층에 맞게 변환하라

Repository 오류와 Service 오류는 타입이 다를 수 있습니다. `mapLeft`로 상위 오류 타입으로 래핑하여 타입을 통일합니다.

```kotlin
val user = userRepo.findById(id)
    .mapLeft { OrderError.UserDomainError(it) }
    .bind()
```

### 3. zipOrAccumulate로 여러 오류를 한꺼번에 수집하라

폼 유효성 검사처럼 여러 필드의 오류를 모두 수집해야 할 때 `zipOrAccumulate`를 사용합니다. `bind()`는 첫 번째 오류에서 즉시 중단되지만, `zipOrAccumulate`는 모든 필드를 검사하고 오류 목록을 반환합니다.

```kotlin
import arrow.core.raise.zipOrAccumulate

val result = either {
    zipOrAccumulate(
        { validateName(name).bind() },
        { validateEmail(email).bind() },
        { validateAge(age).bind() }
    ) { validName, validEmail, validAge ->
        User(validName, validEmail, validAge)
    }
}
// result: Either<NonEmptyList<ValidationError>, User>
```

### 4. suspend 함수와의 완벽한 통합

Arrow 2.x의 `either { }` 블록은 `suspend` 컨텍스트를 완벽히 지원합니다. 별도의 래퍼 없이 `suspend` 함수를 직접 호출하고 그 결과에 `bind()`를 적용할 수 있습니다.

```kotlin
val result = either {
    val token = refreshToken().bind()          // suspend 함수
    val user  = fetchUser(token).bind()        // suspend 함수
    updateProfile(user).bind()                 // suspend 함수
}
```

### 5. 과도한 추상화를 경계하라

모든 함수를 `Either`로 감쌀 필요는 없습니다. 판단 기준은 다음과 같습니다.

| 상황 | 권장 방식 |
|------|-----------|
| 복구 가능한 도메인 오류 (사용자 없음, 재고 부족) | `Either` |
| 복구 불가능한 프로그래밍 오류 (NullPointer, 배열 범위 초과) | 예외 |
| 취소(Cancellation) | `CancellationException` (Arrow가 자동 처리) |

Arrow는 `CancellationException`을 `catch` 블록에서 자동으로 다시 던져 코루틴 취소 메커니즘을 보호합니다.

### 6. 의존성 추가 시 버전 확인

Arrow 2.x는 KMP(Kotlin Multiplatform)를 완전히 지원하므로, Android 외 iOS·Desktop 타겟에서도 동일한 오류 처리 코드를 재사용할 수 있습니다.

```kotlin
// build.gradle.kts
dependencies {
    implementation("io.arrow-kt:arrow-core:2.0.1")
    // KMP 프로젝트라면 commonMain에 추가
}
```

---

## 정리

Arrow의 `Either`와 `Raise` DSL은 Kotlin의 타입 시스템을 최대한 활용하여 오류 처리를 컴파일 타임에 강제합니다. `try-catch`와 달리 오류 타입이 함수 시그니처에 드러나고, `either { }` 블록과 `bind()`로 여러 연산을 명령형 스타일로 합성할 수 있습니다. Android ViewModel에서 StateFlow와 결합하면 UI 상태 관리도 타입 안전하게 처리할 수 있어 프로덕션 코드의 견고성이 크게 향상됩니다.

## 참고 자료
- [Arrow 공식 문서 — Working with typed errors](https://arrow-kt.io/learn/typed-errors/working-with-typed-errors/)
- [Arrow 공식 문서 — Either and Ior](https://arrow-kt.io/learn/typed-errors/wrappers/either-and-ior/)
- [Arrow 공식 문서 — From Either to Raise](https://arrow-kt.io/learn/typed-errors/from-either-to-raise/)
- [Rock the JVM — Functional Error Handling in Kotlin, Part 3: The Raise DSL](https://blog.rockthejvm.com/functional-error-handling-in-kotlin-part-3)
