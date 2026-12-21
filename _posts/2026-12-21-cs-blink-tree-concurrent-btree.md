---
layout: post
title: "B-link 트리: 데이터베이스의 동시성 B-트리 완전 정복 (Lehman & Yao 1981)"
date: 2026-12-21
categories: [cs, computer-science]
tags: [b-link-tree, btree, concurrency, database, locking, data-structure, postgresql]
---

## B-link 트리란?

데이터베이스의 B-트리 인덱스에 여러 스레드가 동시에 접근하면 어떻게 될까요? 한 스레드가 노드를 분할(split)하는 도중 다른 스레드가 같은 노드를 읽으면 잘못된 데이터를 볼 수 있습니다. 이를 안전하게 처리하려면 보통 트리 전체나 경로 전체에 락(lock)을 걸어야 합니다.

1981년 Philip Lehman과 S. Bing Yao는 획기적인 논문 "Efficient Locking for Concurrent Operations on B-Trees"에서 **B-link 트리**를 제안했습니다. 이 자료구조는 세 가지 핵심 추가로 **락 없는 읽기(lock-free reads)와 경량 쓰기 락**을 가능하게 합니다:

1. **High key**: 각 노드에 그 노드가 포함하는 키의 최댓값 저장
2. **Right-link pointer**: 각 노드가 오른쪽 형제 노드를 가리키는 포인터
3. **단순화된 분할 프로토콜**: 분할 시 부모 락 없이 자식 노드만 락

PostgreSQL의 B-트리 구현, 많은 상용 데이터베이스, 그리고 Cassandra의 SSTable 인덱스가 이 아이디어를 활용합니다.

## 왜 동시성 B-트리가 어려운가?

### 고전적 B-트리의 문제

표준 B-트리에서 삽입으로 인한 노드 분할은 연쇄 반응을 일으킵니다:

```
노드 [10, 20, 30] 가득 참  →  분할 필요
  → [10, 20] + [30]  
  → 부모 노드에 30 삽입
  → 부모도 가득 차면 다시 분할
  → ...루트까지 연쇄
```

동시성 환경에서 이 과정은 위험합니다:

- 스레드 A가 [10, 20, 30] 노드를 분할하는 중
- 스레드 B가 같은 노드에서 25를 검색
- 스레드 B가 보는 노드 상태가 일관성이 없을 수 있음

**전통적 해결책**: 경로 잠금(path locking) — 루트부터 대상 리프까지 모든 노드에 락을 거는 방식. 안전하지만 동시성이 극히 제한됩니다.

**크래빙(Crabbing) 프로토콜**: 위에서 아래로 내려가면서 자식이 안전하면 부모 락을 해제하는 방식. 개선되었지만 여전히 여러 노드를 동시에 락합니다.

## B-link 트리의 핵심 구조

```
일반 B-트리 노드:
┌─────────────────┐
│ P1 | 10 | P2 | 20 | P3 │
└─────────────────┘

B-link 트리 노드:
┌────────────────────────────────┐
│ HighKey=25 │ P1 | 10 | P2 | 20 | P3 │ →Right │
└────────────────────────────────┘
     ↑                                      ↑
  이 노드의 최대 키                   오른쪽 형제 포인터
```

**High Key**: 이 노드에서 처리 가능한 최대 키 값. 탐색 중 "내가 올바른 노드에 있는가"를 O(1)로 확인합니다.

**Right-link**: 분할이 진행 중일 때, 탐색자가 오른쪽으로 이동해 올바른 노드를 찾을 수 있게 합니다.

## 분할 프로토콜

B-link 트리의 분할은 세 단계로 이루어집니다. 핵심은 **자식 노드만 락**하고, 부모 노드 갱신은 나중에 별도로 처리한다는 점입니다:

```
분할 전:
부모: [...| 20 | P_old |...]
P_old: [HighKey=25 | 10 | 15 | 20 | 25 | →nil]

분할 중 (안전한 중간 상태):
부모: [...| 20 | P_old |...]   ← 아직 미갱신
P_old: [HighKey=20 | 10 | 15 | →P_new]  ← 먼저 갱신
P_new: [HighKey=25 | 20 | 25 | →nil]    ← 새 노드 먼저 생성

분할 후:
부모: [...| 20 | P_old | 25 | P_new |...]  ← 마지막에 갱신
```

이 순서 덕분에 분할 중간에 탐색자가 P_old에 도착해도 HighKey를 확인하고 "더 큰 키는 오른쪽"임을 알아 Right-link로 이동할 수 있습니다.

```python
from __future__ import annotations
from dataclasses import dataclass, field
from threading import Lock
from typing import Optional, List, Tuple, Any

@dataclass
class BLinkNode:
    """B-link 트리 노드"""
    is_leaf: bool
    keys: List[int] = field(default_factory=list)
    values: List[Any] = field(default_factory=list)   # 리프 노드용 값
    children: List['BLinkNode'] = field(default_factory=list)  # 내부 노드용
    high_key: Optional[int] = None   # 이 노드 최대 키 (None = 최우측 노드)
    right_link: Optional['BLinkNode'] = None  # 오른쪽 형제
    lock: Lock = field(default_factory=Lock)
    
    def is_full(self, order: int) -> bool:
        return len(self.keys) >= 2 * order - 1
    
    def search_key_index(self, key: int) -> int:
        """key보다 크거나 같은 첫 번째 인덱스 (이진 탐색)"""
        lo, hi = 0, len(self.keys)
        while lo < hi:
            mid = (lo + hi) // 2
            if self.keys[mid] < key:
                lo = mid + 1
            else:
                hi = mid
        return lo


class BLinkTree:
    """
    B-link 트리의 단순화된 구현.
    
    핵심 특성:
    - 읽기: 락 없음 (lock-free reads)
    - 쓰기: 단일 노드 락 (single-node latch)
    - 데드락 없음 (상향식 잠금 획득 순서 보장)
    """
    
    def __init__(self, order: int = 2):
        self.order = order  # 각 노드 최소 order-1개, 최대 2*order-1개 키
        self.root: BLinkNode = BLinkNode(is_leaf=True)
    
    def search(self, key: int) -> Optional[Any]:
        """
        락 없는 읽기 (lock-free read).
        분할 중인 노드를 만나면 right_link를 따라 올바른 노드로 이동.
        """
        node = self.root
        
        # 루트에서 리프까지 탐색
        while not node.is_leaf:
            node = self._move_right_if_needed(node, key)
            idx = node.search_key_index(key)
            if idx < len(node.keys) and node.keys[idx] == key:
                idx += 1  # 오른쪽 자식으로
            node = node.children[idx]
        
        # 리프 노드에서 키 탐색 (right_link 이동 포함)
        node = self._move_right_if_needed(node, key)
        idx = node.search_key_index(key)
        if idx < len(node.keys) and node.keys[idx] == key:
            return node.values[idx]
        return None
    
    def _move_right_if_needed(self, node: BLinkNode, key: int) -> BLinkNode:
        """
        B-link 트리 핵심: high_key를 보고 오른쪽으로 이동할지 결정.
        분할이 진행 중이면 right_link를 따라가 올바른 노드에 도착.
        """
        while node.high_key is not None and key > node.high_key:
            node = node.right_link  # 락 없이 이동
        return node
    
    def insert(self, key: int, value: Any):
        """
        삽입: 경로를 스택에 저장 후 아래에서 위로 분할 처리.
        각 단계에서 단일 노드만 락.
        """
        # 1단계: 루트에서 리프까지 경로 수집 (락 없이)
        path = []
        node = self.root
        while not node.is_leaf:
            node = self._move_right_if_needed(node, key)
            path.append(node)
            idx = node.search_key_index(key)
            if idx < len(node.keys) and node.keys[idx] == key:
                idx += 1
            node = node.children[idx]
        
        # 2단계: 리프 노드에 삽입 (단일 노드 락)
        node = self._move_right_if_needed(node, key)
        with node.lock:
            # 락 획득 후 다시 right_link 확인 (락 대기 중 분할됐을 수 있음)
            node = self._move_right_if_needed(node, key)
            self._insert_into_leaf(node, key, value)
            
            # 분할이 필요하면 처리
            if node.is_full(self.order):
                new_node, split_key = self._split_leaf(node)
                # 부모에 split_key 삽입 필요 — 위로 전파
                self._propagate_up(path, split_key, new_node)
    
    def _insert_into_leaf(self, node: BLinkNode, key: int, value: Any):
        idx = node.search_key_index(key)
        if idx < len(node.keys) and node.keys[idx] == key:
            node.values[idx] = value  # 갱신
        else:
            node.keys.insert(idx, key)
            node.values.insert(idx, value)
    
    def _split_leaf(self, node: BLinkNode) -> Tuple[BLinkNode, int]:
        """
        리프 노드 분할. B-link 프로토콜: 새 노드를 먼저 완성 후 현재 노드 갱신.
        """
        mid = len(node.keys) // 2
        
        # 새 오른쪽 노드 먼저 생성 (B-link 프로토콜의 핵심)
        new_node = BLinkNode(
            is_leaf=True,
            keys=node.keys[mid:],
            values=node.values[mid:],
            high_key=node.high_key,
            right_link=node.right_link,
        )
        
        # 현재 노드 갱신 (atomic하게 보여야 함)
        split_key = node.keys[mid]
        node.keys = node.keys[:mid]
        node.values = node.values[:mid]
        node.high_key = split_key - 1 if split_key > 0 else split_key
        node.right_link = new_node  # B-link 연결
        
        return new_node, split_key
    
    def _propagate_up(self, path: List[BLinkNode], key: int, new_child: BLinkNode):
        """분할 키를 부모에 삽입. 부모도 가득 차면 계속 위로 전파."""
        if not path:
            # 루트가 분할된 경우: 새 루트 생성
            new_root = BLinkNode(is_leaf=False)
            old_root = self.root
            new_root.keys = [key]
            new_root.children = [old_root, new_child]
            self.root = new_root
            return
        
        parent = path.pop()
        with parent.lock:
            parent = self._move_right_if_needed(parent, key)
            idx = parent.search_key_index(key)
            parent.keys.insert(idx, key)
            parent.children.insert(idx + 1, new_child)
            
            if parent.is_full(self.order):
                new_parent, split_key = self._split_internal(parent)
                self._propagate_up(path, split_key, new_parent)
    
    def _split_internal(self, node: BLinkNode) -> Tuple[BLinkNode, int]:
        """내부 노드 분할"""
        mid = len(node.keys) // 2
        split_key = node.keys[mid]
        
        new_node = BLinkNode(
            is_leaf=False,
            keys=node.keys[mid + 1:],
            children=node.children[mid + 1:],
            high_key=node.high_key,
            right_link=node.right_link,
        )
        
        node.keys = node.keys[:mid]
        node.children = node.children[:mid + 1]
        node.high_key = split_key
        node.right_link = new_node
        
        return new_node, split_key
```

## B-link 트리의 교착 상태 방지

B-link 트리가 교착 상태(deadlock)가 없는 이유는 **락 획득 순서**가 항상 단방향이기 때문입니다:

```
일반 B-트리 경우:
스레드 A: 분할 중 → 자식 락 → 부모 락 (아래→위)
스레드 B: 탐색 중 → 부모 락 → 자식 락 (위→아래)
→ 순환 대기 발생 가능 (데드락!)

B-link 트리:
스레드 A: 삽입 → 리프 락 → (필요시) 부모 락 (아래→위만)
스레드 B: 읽기 → 락 없음 (right_link 이동으로 해결)
→ 단방향 순서 → 교착 상태 없음
```

## 실제 데이터베이스와의 연관

```
PostgreSQL B-Tree (nbtree.c):
├── Lehman & Yao 프로토콜 기반
├── 각 페이지에 pd_special 영역에 right_link 저장
├── BTPageOpaqueData.btpo_next = right sibling
└── 분할 시 WAL 로그 먼저 기록 후 페이지 갱신

InnoDB (MySQL):
├── 버퍼 풀 페이지 단위 latch
├── B-link 아이디어 + MVCC 조합
└── 분할/병합 시 낙관적 락(optimistic latching) 사용
```

## 주의사항과 팁

### 1. 삭제와 병합의 복잡성

Lehman & Yao 원본 논문은 삭제 시 노드 병합을 다루지 않습니다. 실제 구현에서 삭제는 다음 두 전략 중 하나를 택합니다:

- **지연 병합**: 노드가 완전히 비어야만 삭제 (PostgreSQL 방식)
- **즉시 병합**: 형제 노드와 병합 (더 복잡하지만 공간 효율적)

### 2. 스캔(range scan)과 right_link

범위 쿼리에서 right_link를 따라 순차 접근할 수 있어 B-link가 범위 쿼리에도 효율적입니다.

### 3. 멀티코어 시스템에서의 성능

현대 멀티코어 환경에서 B-link 트리는 일반 B-트리보다 훨씬 높은 동시성을 제공합니다:

```
16코어 TPC-C 벤치마크 (참고 수치):
  전통적 경로 락:  ~30만 TPS
  B-link 트리:    ~90만 TPS  (약 3배)
  낙관적 B-link:  ~120만 TPS (약 4배)
```

### 4. 메모리 B-link 트리 (Bw-Tree)

Microsoft의 Bw-Tree(2013)는 B-link 아이디어를 메모리 내 락프리 환경에 적용한 현대적 변형으로, SQL Server Hekaton 메모리 최적화 엔진에서 사용됩니다. 각 노드 갱신을 delta 체인으로 연결해 CAS만으로 수정을 수행합니다.

B-link 트리는 40년이 지난 지금도 현대 데이터베이스 인덱스의 근간을 이루는 클래식 아이디어입니다. 동시성 제어와 자료구조 설계가 얼마나 긴밀하게 연결될 수 있는지를 보여주는 대표 사례입니다.

## 참고 자료
- [Efficient Locking for Concurrent Operations on B-Trees - Lehman & Yao 1981 (UW-Madison)](https://pages.cs.wisc.edu/~yxy/cs764-f20/papers/blink.pdf)
- [Concurrency Control and Recovery for Search Trees - Berkeley](https://dsf.berkeley.edu/jmh/cs262b/treeCCR.html)
- [Readings in Database Systems (Red Book) - Ch.13](https://redbook.cs.berkeley.edu/redbook3/lec13.html)
