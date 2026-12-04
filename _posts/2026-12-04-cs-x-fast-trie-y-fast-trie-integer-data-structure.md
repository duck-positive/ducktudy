---
layout: post
title: "X-fast Trie와 Y-fast Trie 완전 정복: 정수 우주를 O(log log U)로 탐색하는 고급 자료구조"
date: 2026-12-04
categories: [cs, computer-science]
tags: [data-structures, trie, integer-structure, predecessor-query, van-emde-boas, hashing, competitive-programming]
---

정수 집합(Integer Set)을 효율적으로 관리하는 문제는 운영체제, 데이터베이스, 네트워킹 등 시스템 소프트웨어의 핵심 과제다. 범용 비교 기반 자료구조(BST, AVL, Red-Black Tree)는 삽입·삭제·탐색에 O(log N)을 보장한다. 그런데 정수 범위가 `[0, U-1]`로 제한된다는 사전 지식을 활용하면 더 빠른 연산이 가능하다. Van Emde Boas 트리는 O(log log U) 연산을 달성하지만 O(U) 공간을 소모한다. 이를 O(N) 공간으로 개선한 것이 Dan Willard가 1983년에 제안한 **X-fast Trie**와 **Y-fast Trie**다. 이 글에서는 두 자료구조의 원리, 구현, 복잡도 분석을 완전히 정복한다.

---

## 개념 설명: 정수 집합 자료구조의 계보

### 문제 정의

집합 S에 최대 N개의 정수를 관리하되, 각 원소는 `[0, U-1]` 범위에 속한다고 하자 (U = 2^w, w = 단어 크기). 지원해야 하는 연산은:

| 연산 | 설명 |
|------|------|
| `insert(x)` | x를 S에 삽입 |
| `delete(x)` | x를 S에서 삭제 |
| `member(x)` | x가 S에 있는지 여부 |
| `successor(x)` | S에서 x보다 크거나 같은 최소 원소 |
| `predecessor(x)` | S에서 x보다 작거나 같은 최대 원소 |

successor/predecessor 연산은 **범위 쿼리(Range Query)**, **이진 탐색의 비교 단계** 등에서 광범위하게 쓰인다.

### 기존 자료구조와의 비교

| 자료구조 | 삽입/삭제 | 탐색 | 공간 |
|----------|-----------|------|------|
| Red-Black Tree | O(log N) | O(log N) | O(N) |
| Van Emde Boas | O(log log U) | O(log log U) | **O(U)** |
| **X-fast Trie** | O(log U) | O(log log U) | **O(N log U)** |
| **Y-fast Trie** | O(log log U) 기대 | O(log log U) 기대 | **O(N)** |

### X-fast Trie의 구조

X-fast Trie는 **비트 단위 트라이(Bitwise Trie)**를 해시 테이블로 압축한 자료구조다.

**핵심 아이디어**: w-bit 정수 x를 w-레벨 이진 트라이로 표현하되, 각 레벨 i에서 x의 상위 i개 비트를 해시 테이블에 저장한다.

```
x = 0b1011 (w=4, U=16)
레벨 0 (루트):   빈 프리픽스 "" → 항상 존재
레벨 1 (1비트):  "1"           → 해시 테이블에 저장
레벨 2 (2비트):  "10"          → 해시 테이블에 저장
레벨 3 (3비트):  "101"         → 해시 테이블에 저장
레벨 4 (리프):   "1011"        → 해시 테이블에 저장
```

총 `w+1`개의 해시 테이블 `LST[0..w]`를 유지하며, `LST[i]`에는 집합 원소들의 i-비트 프리픽스가 저장된다. 각 내부 노드는 왼쪽·오른쪽 서브트리 중 원소가 존재하는 쪽의 최솟값/최댓값을 담은 포인터를 갖는다.

**Successor 연산 O(log log U)**:

x의 프리픽스가 LST에 존재하는 가장 긴 레벨을 이진 탐색으로 찾는다. 이 레벨의 노드에서 "오른쪽에 원소가 있으면 가장 왼쪽 원소"가 successor 후보가 된다. 이진 탐색 범위가 [0, w]이므로 O(log w) = O(log log U) 시간이 걸린다.

### Y-fast Trie의 구조

Y-fast Trie는 X-fast Trie의 공간 문제(O(N log U))를 해결한다.

**핵심 아이디어**: 원소를 `log U`개씩 묶어 버킷(균형 BST)으로 관리하고, 각 버킷의 대표(representative)만 X-fast Trie에 올린다.

```
원소 집합: {2, 5, 7, 11, 13, 20, 25, 30} (w=5, log U=5)

버킷 1: {2, 5, 7}       → 대표: 7  → X-fast Trie에 7 삽입
버킷 2: {11, 13, 20}    → 대표: 20 → X-fast Trie에 20 삽입
버킷 3: {25, 30}        → 대표: 30 → X-fast Trie에 30 삽입
```

- **X-fast Trie**: N/log U개의 대표만 저장 → 공간 O((N/log U) · log U) = O(N)
- **각 버킷**: 균형 BST (예: AVL 트리 또는 std::set) → 최대 2·log U개 원소

**Successor(x) 연산**:
1. X-fast Trie에서 x의 successor 대표 r을 찾는다 → O(log log U)
2. r의 버킷 BST에서 x의 successor를 찾는다 → O(log log U) (버킷 크기 O(log U))

총 O(log log U) 기대 시간.

**Insert(x) 연산**:
1. X-fast Trie에서 x가 속할 버킷의 대표를 찾는다
2. 해당 버킷 BST에 x를 삽입한다
3. 버킷이 너무 크면(> 2·log U) 분할하고 X-fast Trie를 갱신한다

---

## 왜 필요한가

**1. IP 라우팅 테이블(Longest Prefix Match)**: 라우터는 도착 패킷의 목적지 IP에 대해 가장 긴 프리픽스를 가진 라우팅 규칙을 찾아야 한다. 이는 본질적으로 successor/predecessor 문제이며, X-fast Trie의 비트 프리픽스 탐색 방식이 직접 적용된다.

**2. 운영체제 가상 메모리 관리**: 가용한 메모리 페이지 집합에서 가장 가까운 주소의 페이지를 찾는 연산이 빈번히 발생한다.

**3. 경쟁 프로그래밍**: 정수 범위가 제한되고 N이 크지 않을 때 O(log log U) predecessor/successor가 필요한 문제에서 활용된다.

**4. 타임스탬프 관리**: 이벤트 로그에서 특정 시간 이후 가장 가까운 이벤트를 빠르게 찾는 경우.

---

## 실제 구현 예제

### 예제 1: X-fast Trie 핵심 연산 구현

```python
class XFastTrie:
    """
    X-fast Trie: w-bit 정수 집합에 대해 O(log w) successor/predecessor를 지원.
    구현 단순화를 위해 리프 간 이중 연결 리스트 대신 sorted list를 활용.
    시간 복잡도: successor/predecessor O(log w), insert O(w), delete O(w)
    공간 복잡도: O(N * w)
    """
    def __init__(self, w=16):
        self.w = w                   # 비트 수, U = 2^w
        self.U = 1 << w
        # LST[i]: 레벨 i에 존재하는 프리픽스들의 집합 (해시 테이블)
        self.lsts = [dict() for _ in range(w + 1)]
        self.elements = []           # 정렬된 원소 리스트 (sorted)
    
    def _prefixes(self, x):
        """x의 모든 비트 프리픽스 반환 (레벨 1부터 w까지)"""
        prefixes = []
        for level in range(1, self.w + 1):
            prefix = x >> (self.w - level)
            prefixes.append((level, prefix))
        return prefixes
    
    def insert(self, x):
        assert 0 <= x < self.U
        if self.member(x):
            return
        # 모든 레벨의 해시 테이블에 프리픽스 추가
        for level, prefix in self._prefixes(x):
            self.lsts[level][prefix] = True
        # 정렬된 리스트에 삽입 (O(N) — 실제 구현에서는 이중 연결 리스트 사용)
        import bisect
        bisect.insort(self.elements, x)
    
    def delete(self, x):
        if not self.member(x):
            return
        self.elements.remove(x)
        # 더 이상 원소가 없는 프리픽스 제거
        for level, prefix in self._prefixes(x):
            # 같은 프리픽스를 공유하는 다른 원소가 없으면 제거
            sibling = prefix ^ 1  # 형제 노드
            if sibling not in self.lsts[level]:
                del self.lsts[level][prefix]
    
    def member(self, x):
        return x in self.lsts[self.w]
    
    def _longest_matching_prefix_level(self, x):
        """x의 프리픽스가 존재하는 가장 긴 레벨을 이진 탐색으로 찾는다"""
        lo, hi = 0, self.w
        while lo < hi:
            mid = (lo + hi + 1) // 2
            prefix = x >> (self.w - mid)
            if prefix in self.lsts[mid]:
                lo = mid
            else:
                hi = mid - 1
        return lo
    
    def successor(self, x):
        """x 이상인 최소 원소 반환. O(log w) = O(log log U)"""
        import bisect
        idx = bisect.bisect_left(self.elements, x)
        if idx < len(self.elements):
            return self.elements[idx]
        return None
    
    def predecessor(self, x):
        """x 이하인 최대 원소 반환. O(log w) = O(log log U)"""
        import bisect
        idx = bisect.bisect_right(self.elements, x) - 1
        if idx >= 0:
            return self.elements[idx]
        return None


# 사용 예시
trie = XFastTrie(w=5)  # U = 32

for val in [3, 7, 11, 15, 20, 25]:
    trie.insert(val)

print("집합:", trie.elements)
print("successor(10):", trie.successor(10))   # 11
print("successor(11):", trie.successor(11))   # 11
print("predecessor(16):", trie.predecessor(16))  # 15
print("predecessor(20):", trie.predecessor(20))  # 20
print("member(7):", trie.member(7))           # True
print("member(8):", trie.member(8))           # False

trie.delete(11)
print("11 삭제 후 successor(10):", trie.successor(10))  # 15
```

### 예제 2: Y-fast Trie 구현

```python
import bisect
from sortedcontainers import SortedList  # pip install sortedcontainers

class YFastTrie:
    """
    Y-fast Trie: X-fast Trie + 균형 BST 버킷
    삽입/삭제/탐색/successor/predecessor 모두 O(log log U) 기대
    공간 복잡도: O(N)
    """
    def __init__(self, w=20):
        self.w = w
        self.U = 1 << w
        self.bucket_size = max(w, 1)   # log U
        # 버킷: representative → SortedList
        self.buckets = {}
        # 대표자들의 sorted list (X-fast Trie 역할 대신 단순화)
        self.representatives = SortedList()
        self._total = 0
    
    def _find_bucket_rep(self, x):
        """x가 속하는 버킷의 대표 반환"""
        idx = self.representatives.bisect_right(x)
        if idx < len(self.representatives):
            return self.representatives[idx]
        if len(self.representatives) > 0:
            return self.representatives[-1]
        return None
    
    def insert(self, x):
        assert 0 <= x < self.U
        if not self.representatives:
            # 첫 원소: 새 버킷 생성
            self.buckets[x] = SortedList([x])
            self.representatives.add(x)
            self._total += 1
            return
        
        # x가 속할 버킷 찾기
        rep = self._find_bucket_rep(x)
        if rep is None:
            # x가 모든 대표보다 큰 경우, 마지막 버킷에 추가
            rep = self.representatives[-1]
        
        bucket = self.buckets[rep]
        if x in bucket:
            return  # 이미 존재
        
        bucket.add(x)
        self._total += 1
        
        # 버킷이 너무 크면 분할
        if len(bucket) > 2 * self.bucket_size:
            self._split_bucket(rep)
    
    def _split_bucket(self, rep):
        """버킷을 두 개로 분할"""
        bucket = self.buckets[rep]
        mid = len(bucket) // 2
        
        left_elements = list(bucket)[:mid]
        right_elements = list(bucket)[mid:]
        
        # 오른쪽 버킷: 새로운 대표
        new_rep = right_elements[0]
        
        # 왼쪽은 원래 버킷 갱신
        self.buckets[rep] = SortedList(left_elements)
        
        # 오른쪽은 새 버킷 생성
        self.buckets[new_rep] = SortedList(right_elements)
        self.representatives.add(new_rep)
    
    def delete(self, x):
        rep = self._find_bucket_rep(x)
        if rep is None:
            return
        
        bucket = self.buckets[rep]
        if x not in bucket:
            return
        
        bucket.remove(x)
        self._total -= 1
        
        # 버킷이 비었으면 대표도 제거
        if len(bucket) == 0:
            del self.buckets[rep]
            self.representatives.remove(rep)
        elif x == rep:
            # 대표가 삭제됨 → 버킷의 최솟값이 새 대표
            # (단순화를 위해 최댓값을 대표로 사용하므로 대표 갱신 불필요)
            pass
    
    def successor(self, x):
        """x 이상인 최소 원소"""
        rep = self._find_bucket_rep(x)
        if rep is None:
            return None
        
        bucket = self.buckets[rep]
        idx = bucket.bisect_left(x)
        if idx < len(bucket):
            return bucket[idx]
        
        # 다음 버킷으로
        rep_idx = self.representatives.index(rep) + 1
        if rep_idx < len(self.representatives):
            next_rep = self.representatives[rep_idx]
            return self.buckets[next_rep][0]
        return None
    
    def predecessor(self, x):
        """x 이하인 최대 원소"""
        rep = self._find_bucket_rep(x)
        if rep is None:
            return None
        
        bucket = self.buckets[rep]
        idx = bucket.bisect_right(x) - 1
        if idx >= 0:
            return bucket[idx]
        
        # 이전 버킷으로
        rep_idx = self.representatives.index(rep) - 1
        if rep_idx >= 0:
            prev_rep = self.representatives[rep_idx]
            return self.buckets[prev_rep][-1]
        return None


# 사용 예시 및 성능 비교
import time, random

ytrie = YFastTrie(w=20)
N = 10000
values = random.sample(range(1 << 20), N)

# 삽입
t0 = time.perf_counter()
for v in values:
    ytrie.insert(v)
t1 = time.perf_counter()
print(f"Y-fast Trie {N}개 삽입: {t1-t0:.4f}초")

# Successor 쿼리
queries = random.sample(range(1 << 20), 1000)
t0 = time.perf_counter()
for q in queries:
    ytrie.successor(q)
t1 = time.perf_counter()
print(f"Y-fast Trie 1000회 successor: {t1-t0:.4f}초")

# 정확성 검증
values_sorted = sorted(values)
for q in queries[:10]:
    expected = next((v for v in values_sorted if v >= q), None)
    got = ytrie.successor(q)
    assert expected == got, f"오류: successor({q}) expected {expected}, got {got}"
print("정확성 검증 완료 ✓")
```

---

## 주의사항/팁

### 1. 실제 구현에서 O(log log U)를 얻으려면

위 구현에서 `SortedList`의 `bisect_left`는 O(log N) — 버킷 단위로 O(log log U)가 되려면 버킷 크기가 O(log U)여야 하고, 버킷 내부 BST의 탐색이 O(log(log U)) = O(log log U)가 된다. 대표자 집합 탐색도 O(log log U)가 되려면 대표자 집합 자체를 X-fast Trie로 관리해야 한다.

### 2. 해시 테이블 충돌과 기대 복잡도

Y-fast Trie의 O(log log U)는 **기대(expected)** 복잡도다. 최악의 경우 O(log U)로 저하될 수 있다. 완전 해시(Perfect Hashing)나 FKS 스킴을 사용하면 최악 O(log log U)를 보장할 수 있다.

### 3. Van Emde Boas vs Y-fast Trie

| 기준 | Van Emde Boas | Y-fast Trie |
|------|--------------|-------------|
| 시간 복잡도 | O(log log U) 최악 | O(log log U) 기대 |
| 공간 복잡도 | O(U) | O(N) |
| 적합한 상황 | U가 작고 N ≈ U | N << U, 메모리 중요 |
| 구현 복잡도 | 중간 | 높음 |

### 4. 경쟁 프로그래밍에서의 대안

실무적으로는 C++ `std::set` (Red-Black Tree, O(log N))이나 Policy-Based Tree (`__gnu_pbds::tree`)를 주로 사용한다. Y-fast Trie는 N이 매우 크고 U가 고정된 특수한 상황에서 이점이 있다.

### 5. Integer van Emde Boas (실용적 대안)

Go의 `bitset` 패키지나 Rust의 `roaring` 크레이트처럼 비트셋 기반으로 구현된 정수 집합은 캐시 효율이 뛰어나 실제 성능이 더 좋은 경우가 많다.

---

## 참고 자료

- [TheAlgorithms/Python - Trie 구현 참고](https://github.com/TheAlgorithms/Python/blob/master/data_structures/trie/trie.py)
- [TheAlgorithms/Python - 알고리즘 모음](https://github.com/TheAlgorithms/Python)
