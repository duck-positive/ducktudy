---
layout: post
title: "Leftist Tree와 Skew Heap 완전 정복: 병합 연산에 최적화된 힙 자료구조"
date: 2026-11-29
categories: [cs, computer-science]
tags: [leftist-tree, skew-heap, mergeable-heap, priority-queue, data-structure, algorithm, amortized]
---

# Leftist Tree와 Skew Heap 완전 정복: 병합 연산에 최적화된 힙 자료구조

## 개념 설명

이진 힙(Binary Heap)은 삽입과 삭제를 O(log n)에 처리하지만, **두 힙을 병합(merge)** 하는 연산에서 O(n)이 필요하다는 치명적인 단점이 있습니다. 힙을 병합해야 하는 상황은 생각보다 자주 등장합니다.

- 그래프 알고리즘에서 여러 개의 우선순위 큐를 합치는 경우
- 운영체제의 태스크 스케줄러에서 프로세서 집합을 재분배하는 경우
- 허프만 코딩에서 두 그룹을 합치는 경우

**Leftist Tree**와 **Skew Heap**은 모두 병합을 O(log n) 시간에 수행하면서, 삽입·최솟값 삭제도 O(log n)에 처리하는 **병합 가능한 힙(Mergeable Heap)** 입니다.

### Leftist Tree (Leftist Heap)

1972년 Clark Allan Crane이 제안한 자료구조로, **Null Path Length(NPL)** 또는 **rank**라는 값을 이용합니다.

```
정의: 노드 x의 NPL(x)
  - x가 null이면 NPL = -1
  - 그 외: min(NPL(left(x)), NPL(right(x))) + 1

Leftist 성질: 모든 노드 x에 대해
  NPL(left(x)) >= NPL(right(x))
  → 오른쪽 경로가 항상 왼쪽보다 짧거나 같음
```

이 성질 덕분에 루트에서 가장 오른쪽 null 노드까지의 경로(rightmost path, 오른쪽 척추)의 길이가 최대 `log(n+1)`이 됩니다. 병합 연산이 이 오른쪽 경로를 따라 진행되므로 최악 시간 복잡도 O(log n)을 보장합니다.

### Skew Heap (Self-Adjusting Heap)

1986년 Daniel Sleator와 Robert Endre Tarjan이 발표한 자료구조로, Leftist Tree의 **자기 조정(self-adjusting)** 버전입니다. NPL 같은 보조 정보를 전혀 저장하지 않으며, 병합할 때 **무조건 좌우 자식을 교환**하는 단순한 규칙을 사용합니다.

Leftist Tree와의 비교:

| 항목 | Leftist Tree | Skew Heap |
|-----|-------------|-----------|
| 병합 복잡도 | O(log n) **최악** | O(log n) **상각** |
| 노드당 추가 저장 | rank 정수 1개 | 없음 |
| 구현 복잡도 | 중간 | 매우 간단 |
| 조건 체크 | 필요 (NPL 비교) | 불필요 |

---

## 왜 필요한가

### 그래프 알고리즘: 프림 알고리즘의 힙 병합

**최소 신장 트리(MST)** 를 구하는 프림 알고리즘의 "게으른(lazy)" 버전에서는 각 정점에 대한 미탐색 간선들을 별도의 우선순위 큐로 관리합니다. 정점을 MST에 추가할 때 해당 정점의 간선 큐를 전체 큐에 병합해야 합니다. 이진 힙으로 구현하면 병합이 O(n)이지만, Leftist Tree나 Skew Heap을 사용하면 O(log n)이 됩니다.

### 오프라인 힙 연산: 다익스트라 & 연속 최소

경쟁 프로그래밍에서 여러 개의 우선순위 큐를 동적으로 합치는 문제("Mergeable Heap" 유형)가 자주 출제됩니다. `merge(h1, h2)`, `push(h, v)`, `pop(h)` 연산을 모두 O(log n)에 지원해야 하는 경우 Leftist Tree 또는 Skew Heap이 표준 해법입니다.

### 이벤트 주도 시뮬레이션

여러 시뮬레이션 엔진을 병합하거나 분리할 때, 이벤트 큐(우선순위 큐)를 효율적으로 합치는 용도로 사용됩니다.

---

## 실제 구현 예제

### 예제 1: Leftist Tree 완전 구현 (Python)

```python
class LeftistNode:
    __slots__ = ('val', 'rank', 'left', 'right')

    def __init__(self, val):
        self.val = val
        self.rank = 1       # NPL + 1 (null이 아닌 최단 오른쪽 경로 길이)
        self.left = None
        self.right = None


class LeftistHeap:
    """
    최소 Leftist Heap 구현.
    모든 연산은 _merge에 기반.
    """

    def __init__(self):
        self._root = None
        self._size = 0

    @staticmethod
    def _rank(node) -> int:
        return node.rank if node else 0

    @staticmethod
    def _merge(a: LeftistNode, b: LeftistNode) -> LeftistNode:
        """두 Leftist Tree를 병합하여 새 루트를 반환."""
        if a is None: return b
        if b is None: return a

        # 최소 힙 성질 유지: 더 작은 값이 루트
        if a.val > b.val:
            a, b = b, a

        # a의 오른쪽 서브트리와 b를 재귀적으로 병합
        a.right = LeftistHeap._merge(a.right, b)

        # Leftist 성질 복구: 왼쪽 rank >= 오른쪽 rank
        if LeftistHeap._rank(a.left) < LeftistHeap._rank(a.right):
            a.left, a.right = a.right, a.left

        # rank 갱신
        a.rank = LeftistHeap._rank(a.right) + 1
        return a

    def push(self, val):
        """O(log n) — 단일 노드 힙과 현재 힙을 병합."""
        node = LeftistNode(val)
        self._root = self._merge(self._root, node)
        self._size += 1

    def top(self):
        """O(1) — 최솟값 조회."""
        if self._root is None:
            raise IndexError("힙이 비어 있습니다")
        return self._root.val

    def pop(self):
        """O(log n) — 최솟값 제거 후 두 서브트리 병합."""
        if self._root is None:
            raise IndexError("힙이 비어 있습니다")
        val = self._root.val
        self._root = self._merge(self._root.left, self._root.right)
        self._size -= 1
        return val

    def merge(self, other: 'LeftistHeap'):
        """O(log n) — 두 힙을 병합. other는 사용 불가 상태가 됨."""
        self._root = self._merge(self._root, other._root)
        self._size += other._size
        other._root = None
        other._size = 0

    def __len__(self):
        return self._size

    def __bool__(self):
        return self._size > 0


# 사용 예시
h1 = LeftistHeap()
h2 = LeftistHeap()

for v in [5, 3, 8, 1]:
    h1.push(v)
for v in [7, 2, 4]:
    h2.push(v)

print("h1 최솟값:", h1.top())   # 1
print("h2 최솟값:", h2.top())   # 2

# 병합
h1.merge(h2)
print("병합 후 크기:", len(h1))  # 7

# 오름차순 출력
result = []
while h1:
    result.append(h1.pop())
print("정렬 결과:", result)   # [1, 2, 3, 4, 5, 7, 8]
```

### 예제 2: Skew Heap 구현 및 성능 비교 (Python)

```python
class SkewNode:
    __slots__ = ('val', 'left', 'right')

    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None


class SkewHeap:
    """
    최소 Skew Heap 구현.
    merge 시 무조건 좌우 자식을 교환하므로 rank 정보 불필요.
    """

    def __init__(self):
        self._root = None
        self._size = 0

    @staticmethod
    def _merge(a: SkewNode, b: SkewNode) -> SkewNode:
        """
        핵심: 병합 경로에서 무조건 좌우를 교환.
        → 오른쪽 경로가 계속 왼쪽으로 이동 → 상각 O(log n)
        """
        if a is None: return b
        if b is None: return a

        if a.val > b.val:
            a, b = b, a

        # 오른쪽 서브트리와 b를 재귀적으로 병합
        # 그 후 무조건 좌우 교환 (self-adjusting의 핵심)
        a.right = SkewHeap._merge(a.right, b)
        a.left, a.right = a.right, a.left   # 무조건 교환
        return a

    def push(self, val):
        node = SkewNode(val)
        self._root = self._merge(self._root, node)
        self._size += 1

    def top(self):
        if not self._root:
            raise IndexError("힙이 비어 있습니다")
        return self._root.val

    def pop(self):
        if not self._root:
            raise IndexError("힙이 비어 있습니다")
        val = self._root.val
        self._root = self._merge(self._root.left, self._root.right)
        self._size -= 1
        return val

    def merge(self, other: 'SkewHeap'):
        self._root = self._merge(self._root, other._root)
        self._size += other._size
        other._root = None
        other._size = 0

    def __len__(self):
        return self._size

    def __bool__(self):
        return self._size > 0


# 성능 비교 시뮬레이션
import time, random

def benchmark(HeapClass, n=50_000):
    heaps = [HeapClass() for _ in range(10)]
    vals = [random.randint(1, 10**6) for _ in range(n)]

    start = time.perf_counter()
    for i, v in enumerate(vals):
        heaps[i % 10].push(v)
    # 힙 병합
    for i in range(1, 10):
        heaps[0].merge(heaps[i])
    # 모두 추출
    while heaps[0]:
        heaps[0].pop()
    elapsed = time.perf_counter() - start
    return elapsed

random.seed(42)
t_leftist = benchmark(LeftistHeap)
t_skew    = benchmark(SkewHeap)
print(f"Leftist Tree: {t_leftist:.3f}s")
print(f"Skew Heap:    {t_skew:.3f}s")


# 경쟁 프로그래밍 패턴: 여러 힙을 하나로 순차 병합
def merge_all_and_sort(values_list):
    """여러 개의 값 목록을 별도 힙으로 만든 후 병합하여 정렬."""
    heaps = []
    for vals in values_list:
        h = SkewHeap()
        for v in vals:
            h.push(v)
        heaps.append(h)

    # 순차 병합
    result_heap = heaps[0]
    for h in heaps[1:]:
        result_heap.merge(h)

    sorted_vals = []
    while result_heap:
        sorted_vals.append(result_heap.pop())
    return sorted_vals

groups = [[5, 1, 3], [8, 2], [7, 4, 6]]
print("병합 후 정렬:", merge_all_and_sort(groups))
# [1, 2, 3, 4, 5, 6, 7, 8]
```

---

## 주의사항과 팁

### 1. 재귀 깊이 한계 (Python)

두 구현 모두 재귀로 작성되었습니다. Python의 기본 재귀 한계는 약 1,000이므로, 대용량 데이터에는 `sys.setrecursionlimit`을 조정하거나 **반복적(iterative) 구현**으로 변환해야 합니다. C++이나 Java로 작성하면 이 문제가 없습니다.

### 2. Leftist Tree vs Skew Heap 선택 기준

- **최악 시간 보장이 중요**한 실시간 시스템 → Leftist Tree
- **코드 간결성과 평균 성능**이 중요한 경우 → Skew Heap
- **경쟁 프로그래밍** → Skew Heap (구현이 더 짧고 실수가 적음)

### 3. 피보나치 힙과의 차이

피보나치 힙(Fibonacci Heap)은 `decrease-key` 연산을 O(1) 상각으로 지원하여 다익스트라 알고리즘을 이론적으로 O(E + V log V)로 만들지만, 구현 복잡도가 매우 높습니다. `decrease-key`가 필요 없고 `merge`만 필요하다면 Leftist Tree나 Skew Heap이 실용적입니다.

### 4. 경쟁 프로그래밍에서의 활용

다음 유형의 문제에서 Skew Heap 또는 Leftist Tree가 핵심 알고리즘입니다.
- **[BOJ 11003] 최솟값 찾기** 계열에서 세그먼트 트리 대신 힙 병합
- **오프라인 최단 경로 / 그래프 절단 문제**에서 힙 병합
- **[Codeforces] Cherries Eating** 유형: 여러 그룹의 우선순위 큐를 합칠 때

### 5. STL / 표준 라이브러리 지원

C++ 표준 라이브러리에는 병합 가능한 힙이 없습니다. `std::priority_queue`는 이진 힙 기반으로 `merge`를 지원하지 않습니다. C++에서 Skew Heap을 직접 구현하거나, Boost 라이브러리의 `boost::heap::leftist_heap`을 사용할 수 있습니다.

---

## 참고 자료

- [Leftist tree — Wikipedia](https://en.wikipedia.org/wiki/Leftist_tree)
- [Skew heap — Wikipedia](https://en.wikipedia.org/wiki/Skew_heap)
- [Leftist Heaps — University of Waterloo AADS](https://ece.uwaterloo.ca/~dwharder/aads/Algorithms/Leftist_heaps/)
- [Leftist Heaps — University of Washington CSE 326 Lecture Notes](https://courses.cs.washington.edu/courses/cse326/07au/lectures/lect06.pdf)
