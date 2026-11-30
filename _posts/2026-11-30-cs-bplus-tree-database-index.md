---
layout: post
title: "B+ 트리 완전 정복: 데이터베이스 인덱스가 수백만 건을 O(log N)에 찾는 비밀"
date: 2026-11-30
categories: [cs, computer-science]
tags: [b-plus-tree, database, index, data-structure, algorithm, mysql, postgresql]
---

MySQL, PostgreSQL, SQLite, SQL Server. 이들이 공통으로 사용하는 인덱스 자료구조가 있습니다. 바로 **B+ 트리(B+ Tree)**입니다. 1973년 Rudolf Bayer가 제안한 이 구조는 50년이 지난 지금도 대부분의 관계형 데이터베이스의 기본 인덱스로 쓰이고 있습니다. 왜 이 자료구조가 그토록 오래 살아남았는지, 어떻게 동작하는지 완전히 파헤쳐 봅니다.

## 왜 단순 이진 탐색 트리로는 부족한가

인덱스의 핵심 목표는 디스크에서 원하는 레코드를 **최소한의 I/O**로 찾는 것입니다. 이진 탐색 트리(BST)는 최선의 경우 O(log N)이지만, 편향된 트리의 경우 O(N)으로 성능이 급격히 저하됩니다. 더 중요한 것은, BST는 한 노드가 하나의 키만 가지므로 디스크 블록(보통 4KB~16KB)을 효율적으로 활용하지 못합니다.

**B-트리(B-Tree)**는 이 문제를 해결합니다. 한 노드에 여러 키를 저장해 디스크 블록 크기에 맞게 묶을 수 있고, 항상 균형(Balanced)이 유지됩니다. **B+ 트리**는 B-트리를 개선한 것으로, 모든 실제 데이터 포인터를 **리프 노드에만** 저장하고, 리프 노드들을 **연결 리스트로 연결**합니다.

## B+ 트리의 구조

B+ 트리는 세 종류의 노드로 구성됩니다:

### 루트 노드 (Root Node)
- 트리의 최상단 노드
- 최소 2개, 최대 2d개의 자식을 가짐 (d: 차수 또는 Order)
- 키 수 = 자식 수 - 1

### 내부 노드 (Internal Node)
- 탐색을 안내하는 **라우팅 키**만 저장
- 실제 데이터는 없고, 자식 노드 포인터만 보유
- 최소 d개, 최대 2d개의 자식을 가짐

### 리프 노드 (Leaf Node)
- 실제 데이터 포인터(또는 데이터 자체)를 저장
- 모든 리프는 동일한 깊이에 존재 → **항상 균형**
- 리프 노드들이 연결 리스트로 연결 → **범위 탐색에 유리**

```
                [30 | 70]                    ← 루트 (내부 노드)
              /     |     \
        [10|20]  [40|60]  [80|90]           ← 내부 노드
       /  |  \   /  |  \  /  |  \
     [1] [15] [25][35][55][65][75][85][95]  ← 리프 노드 (연결됨: →→→)
```

리프 노드들이 화살표(→)로 연결되어 있어, `WHERE id BETWEEN 15 AND 55` 같은 범위 쿼리는 15가 있는 리프부터 55까지 순차 탐색만 하면 됩니다.

## 코드 예제 1: Python으로 구현하는 B+ 트리

```python
from __future__ import annotations
from typing import Optional, List, Any, Tuple


class BPlusNode:
    def __init__(self, is_leaf: bool = False):
        self.is_leaf = is_leaf
        self.keys: List[int] = []
        self.children: List[Any] = []  # 내부 노드: BPlusNode 목록, 리프: 값 목록
        self.next: Optional[BPlusNode] = None  # 리프 연결 리스트


class BPlusTree:
    def __init__(self, order: int = 4):
        self.order = order  # 최대 자식 수 (= 최대 키 수 + 1)
        self.root = BPlusNode(is_leaf=True)

    def _find_leaf(self, key: int) -> Tuple[BPlusNode, List[BPlusNode]]:
        """루트에서 리프까지 경로를 따라 내려가며 리프와 경로를 반환"""
        path = []
        node = self.root
        while not node.is_leaf:
            path.append(node)
            # 적절한 자식 노드 선택
            i = 0
            while i < len(node.keys) and key >= node.keys[i]:
                i += 1
            node = node.children[i]
        return node, path

    def search(self, key: int) -> Optional[Any]:
        """키 탐색: O(log N)"""
        leaf, _ = self._find_leaf(key)
        for i, k in enumerate(leaf.keys):
            if k == key:
                return leaf.children[i]
        return None

    def range_search(self, start: int, end: int) -> List[Any]:
        """범위 탐색: 리프 연결 리스트를 활용한 O(log N + K)"""
        leaf, _ = self._find_leaf(start)
        result = []
        while leaf is not None:
            for i, k in enumerate(leaf.keys):
                if start <= k <= end:
                    result.append((k, leaf.children[i]))
                elif k > end:
                    return result
            leaf = leaf.next
        return result

    def insert(self, key: int, value: Any):
        """삽입: 필요시 노드 분할(Split)"""
        leaf, path = self._find_leaf(key)

        # 리프에 삽입
        i = 0
        while i < len(leaf.keys) and leaf.keys[i] < key:
            i += 1
        leaf.keys.insert(i, key)
        leaf.children.insert(i, value)

        # 오버플로우 처리 (키 수 >= order)
        if len(leaf.keys) >= self.order:
            self._split_leaf(leaf, path)

    def _split_leaf(self, leaf: BPlusNode, path: List[BPlusNode]):
        """리프 노드 분할"""
        mid = len(leaf.keys) // 2
        new_leaf = BPlusNode(is_leaf=True)

        # 오른쪽 절반을 새 리프로 이동
        new_leaf.keys = leaf.keys[mid:]
        new_leaf.children = leaf.children[mid:]
        leaf.keys = leaf.keys[:mid]
        leaf.children = leaf.children[:mid]

        # 연결 리스트 연결
        new_leaf.next = leaf.next
        leaf.next = new_leaf

        # 부모에 분할 키 삽입 (리프의 첫 키를 올림)
        split_key = new_leaf.keys[0]
        self._insert_into_parent(leaf, split_key, new_leaf, path)

    def _split_internal(self, node: BPlusNode, path: List[BPlusNode]):
        """내부 노드 분할"""
        mid = len(node.keys) // 2
        new_node = BPlusNode(is_leaf=False)

        # 중간 키는 부모로 올라감
        split_key = node.keys[mid]
        new_node.keys = node.keys[mid + 1:]
        new_node.children = node.children[mid + 1:]
        node.keys = node.keys[:mid]
        node.children = node.children[:mid + 1]

        self._insert_into_parent(node, split_key, new_node, path)

    def _insert_into_parent(
        self,
        left: BPlusNode,
        key: int,
        right: BPlusNode,
        path: List[BPlusNode],
    ):
        """부모 노드에 키와 새 자식 삽입"""
        if not path:
            # 루트가 분할됨 → 새 루트 생성
            new_root = BPlusNode(is_leaf=False)
            new_root.keys = [key]
            new_root.children = [left, right]
            self.root = new_root
            return

        parent = path.pop()
        i = parent.children.index(left)
        parent.keys.insert(i, key)
        parent.children.insert(i + 1, right)

        if len(parent.keys) >= self.order:
            self._split_internal(parent, path)


# 사용 예시
if __name__ == "__main__":
    tree = BPlusTree(order=4)

    # 데이터 삽입
    data = [(10, "Alice"), (20, "Bob"), (30, "Carol"), (40, "Dave"),
            (50, "Eve"), (15, "Frank"), (25, "Grace"), (35, "Henry")]
    for key, value in data:
        tree.insert(key, value)

    # 단일 키 탐색
    result = tree.search(25)
    print(f"search(25): {result}")  # Grace

    # 범위 탐색
    results = tree.range_search(15, 35)
    print(f"range_search(15, 35): {results}")
    # [(15, 'Frank'), (20, 'Bob'), (25, 'Grace'), (30, 'Carol'), (35, 'Henry')]
```

## 코드 예제 2: MySQL B+ 트리 인덱스 동작 분석

실제 데이터베이스에서 B+ 트리 인덱스가 어떻게 쿼리를 최적화하는지 분석합니다.

```sql
-- 테이블 생성
CREATE TABLE orders (
    id         BIGINT PRIMARY KEY,          -- 클러스터드 B+ 트리 인덱스
    user_id    BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    amount     DECIMAL(10, 2),
    created_at DATETIME NOT NULL
);

-- 보조 인덱스 생성 (Non-Clustered / Secondary Index)
CREATE INDEX idx_user_created ON orders (user_id, created_at);
CREATE INDEX idx_product ON orders (product_id);

-- ============================================================
-- 인덱스가 사용되는 케이스
-- ============================================================

-- 1. 기본키 조회: 클러스터드 인덱스 → 직접 데이터 접근 O(log N)
EXPLAIN SELECT * FROM orders WHERE id = 12345;
-- type: const, key: PRIMARY

-- 2. 범위 탐색: 리프 연결 리스트 활용
EXPLAIN SELECT * FROM orders
WHERE user_id = 100 AND created_at BETWEEN '2026-01-01' AND '2026-12-31';
-- type: range, key: idx_user_created
-- 리프 노드를 순차 탐색하므로 매우 효율적

-- 3. 커버링 인덱스: 인덱스만으로 쿼리 완료 (테이블 접근 없음)
EXPLAIN SELECT user_id, created_at FROM orders WHERE user_id = 100;
-- type: ref, key: idx_user_created, Extra: Using index
-- 보조 인덱스의 리프에 (user_id, created_at, PK)가 모두 있어서
-- 테이블 접근(Back to table) 없이 결과 반환

-- ============================================================
-- 인덱스가 사용되지 않는 케이스 (주의!)
-- ============================================================

-- 4. 선두 컬럼 없이 조회: idx_user_created는 user_id가 첫 번째 키
--    created_at만으로는 B+ 트리를 효율적으로 탐색할 수 없음
EXPLAIN SELECT * FROM orders WHERE created_at = '2026-06-01';
-- type: ALL (Full Table Scan!)

-- 5. 함수/형변환: 인덱스 컬럼에 함수를 적용하면 인덱스 무효화
-- 나쁜 쿼리:
EXPLAIN SELECT * FROM orders WHERE YEAR(created_at) = 2026;
-- type: ALL

-- 좋은 쿼리:
EXPLAIN SELECT * FROM orders
WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01';
-- type: range, key: idx_user_created (user_id 조건이 없으면 풀스캔)
-- idx_product처럼 단독 컬럼 인덱스가 있다면 사용 가능

-- 6. LIKE 앞 와일드카드: B+ 트리는 접두사 탐색만 가능
-- 나쁜 쿼리 (풀스캔):
-- SELECT * FROM orders WHERE product_name LIKE '%phone%';
-- 좋은 쿼리 (인덱스 사용):
-- SELECT * FROM orders WHERE product_name LIKE 'phone%';

-- ============================================================
-- 인덱스 선택도(Selectivity) 확인
-- ============================================================
SELECT
    COUNT(DISTINCT user_id) / COUNT(*) AS user_id_selectivity,
    COUNT(DISTINCT product_id) / COUNT(*) AS product_id_selectivity
FROM orders;
-- 선택도가 1에 가까울수록 인덱스 효과가 크다
-- user_id 선택도가 낮으면 (사용자당 주문이 많으면)
-- Full Table Scan이 오히려 빠를 수 있다 (옵티마이저가 판단)

-- ============================================================
-- InnoDB 클러스터드 인덱스의 특징
-- ============================================================
-- InnoDB는 PRIMARY KEY를 기준으로 데이터를 B+ 트리에 저장
-- 보조 인덱스의 리프에는 실제 행 대신 PRIMARY KEY 값이 저장됨
-- 따라서 보조 인덱스로 조회 → 보조 인덱스 B+ 트리 탐색 → PK 획득
--                              → 클러스터드 인덱스 B+ 트리 재탐색
-- 이를 "클러스터드 인덱스 조회" 또는 "Back to Table"이라 함
-- 커버링 인덱스로 이 단계를 없앨 수 있음
```

## B 트리 vs B+ 트리 비교

| 특성 | B 트리 | B+ 트리 |
|------|--------|---------|
| 데이터 저장 위치 | 모든 노드 | 리프 노드만 |
| 범위 탐색 | 중위 순회 필요 (느림) | 리프 연결 리스트 순회 (빠름) |
| 단일 키 탐색 | 중간 노드에서 발견 가능 (빠를 수 있음) | 항상 리프까지 내려가야 함 |
| 내부 노드 용량 | 데이터 포함으로 작음 | 키만 저장해 더 많은 자식 보유 가능 |
| 디스크 I/O | 상대적으로 많음 | 내부 노드가 작아 더 많이 캐시됨 |
| 주요 사용처 | 파일 시스템 | 관계형 DB 인덱스 |

## 삽입과 삭제 시 노드 분할/병합

**삽입 시 오버플로우**: 리프 노드가 꽉 차면 중간 키를 부모로 올리고 노드를 둘로 분할합니다. 이 과정이 루트까지 연쇄될 수 있으나, 트리 높이가 증가하는 경우는 루트가 분할될 때뿐입니다.

**삭제 시 언더플로우**: 리프 노드의 키 수가 최소치(d개) 아래로 내려가면, 형제 노드에서 키를 빌려오거나(재분배) 형제 노드와 병합합니다.

이러한 삽입/삭제는 항상 O(log N)의 시간 복잡도를 보장합니다.

## 주의사항과 실전 팁

**1. 인덱스 개수 최소화**: 인덱스가 많을수록 쓰기(INSERT/UPDATE/DELETE) 성능이 저하됩니다. B+ 트리를 업데이트해야 하기 때문입니다. 조회 위주 테이블과 쓰기 위주 테이블의 인덱스 전략을 달리하세요.

**2. 복합 인덱스 컬럼 순서**: `(A, B)` 복합 인덱스는 A 단독 조건에도 사용 가능하지만, B 단독 조건에는 사용 불가합니다. 선택도 높은 컬럼을 앞에 배치하되, 쿼리 패턴을 고려해 순서를 결정하세요.

**3. 클러스터드 인덱스 키 선택**: InnoDB에서 클러스터드 인덱스(PK)가 단조 증가하지 않으면(예: UUID), 삽입 시 노드 분할이 빈번해 성능이 저하됩니다. UUID를 쓸 경우 `UUIDv7`(시간 순서 보장) 또는 `ULID`를 고려하세요.

**4. 인덱스 블룸 필터**: MySQL 8.0+의 InnoDB는 보조 인덱스에 블룸 필터를 적용해 존재하지 않는 키 조회를 빠르게 필터링할 수 있습니다.

**5. EXPLAIN 활용**: 쿼리 실행 전 항상 `EXPLAIN`으로 옵티마이저가 어떤 인덱스를 선택했는지, `type` 컬럼이 `ALL`(풀스캔)인지 확인하는 습관을 들이세요.

B+ 트리는 단순히 "데이터를 빠르게 찾는 구조"를 넘어, 디스크 I/O를 최소화하고 범위 탐색을 최적화하기 위해 50년에 걸쳐 정제된 걸작입니다. MySQL의 `SHOW INDEX`, `EXPLAIN`, `INFORMATION_SCHEMA.INNODB_INDEXES` 등의 도구로 실제 B+ 트리의 동작을 직접 관찰해 보세요.

## 참고 자료
- [Wikipedia: B+ Tree](https://en.wikipedia.org/wiki/B%2B_tree)
- [University of Waterloo CS848: B+ Tree Lecture](https://cs.uwaterloo.ca/~xiaohu/courses/CS848-F26/B+tree.pdf)
- [SQL Server에서의 B-Tree 인덱스](https://www.mssqltips.com/sqlservertip/11672/b-tree-in-sql-server/)
- [Towards Data Science: 데이터베이스 B-Tree 인덱스 구축 방법](https://towardsdatascience.com/how-b-tree-indexes-are-built-in-a-database-6f847fb3cfcc/)
