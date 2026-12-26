---
layout: post
title: "CRDT 완전 정복: 분산 시스템에서 충돌 없는 복제 데이터 타입의 수학과 구현"
date: 2026-12-26
categories: [cs, computer-science]
tags: [crdt, distributed-systems, consistency, eventual-consistency, collaborative-editing, yjs, automerge]
---

## CRDT란 무엇인가

CRDT(Conflict-free Replicated Data Type, 충돌 없는 복제 데이터 타입)는 2011년 Marc Shapiro와 그의 동료들이 발표한 개념으로, **분산 시스템에서 여러 노드가 동시에 같은 데이터를 수정하더라도 최종적으로 모든 노드가 동일한 상태로 수렴**하는 것을 수학적으로 보장하는 자료구조 설계 패러다임입니다.

Google Docs와 같은 실시간 협업 편집기, Redis의 분산 자료구조, Apple Notes의 동기화, Figma의 다중 사용자 편집, Riak 데이터베이스 등에서 광범위하게 사용됩니다.

CRDT의 핵심 아이디어는 **"병합(merge) 연산이 교환 가능하고(commutative), 결합 가능하며(associative), 멱등적(idempotent)이어야 한다"**는 것입니다. 이 세 성질을 만족하면, 어떤 순서로 업데이트를 적용해도, 중복 적용해도 결과가 동일합니다.

---

## 왜 CRDT가 필요한가

### 분산 시스템의 근본적인 딜레마

CAP 정리에 따르면, 분산 시스템은 네트워크 파티션 발생 시 **일관성(Consistency)** 또는 **가용성(Availability)** 중 하나를 희생해야 합니다.

기존 접근법들의 한계:

**1. 비관적 잠금(Pessimistic Locking)**:
- 쓰기 전에 분산 락 획득 → 가용성 저하, 단일 장애점
- 오프라인 편집 불가능 (Figma에서 Wi-Fi 끊어지면 편집 불가?)

**2. OT(Operational Transformation)**:
- Google Docs 초기에 사용, Jupiter 알고리즘
- 2개 이상의 클라이언트 동시 충돌 처리가 수학적으로 복잡
- 중앙 서버를 통한 직렬화 필요 → 서버가 단일 장애점

**3. Last-Write-Wins (LWW)**:
- 타임스탬프 기반 충돌 해결 → 데이터 손실 가능
- 클럭 동기화 문제 (NTP의 한계)

### CRDT의 해결책

CRDT는 **수렴을 수학적으로 보장**합니다:

```
정리: 임의의 순서로 업데이트를 적용하더라도,
     모든 복제본에 동일한 업데이트 집합이 적용되면
     최종 상태는 동일하다.
```

이를 **Strong Eventual Consistency (SEC)**라고 합니다.

---

## CRDT의 두 가지 분류

### 1. State-based CRDT (CvRDT)

노드 간에 **전체 상태**를 공유하고 `merge()` 함수로 합칩니다.

```
조건:
- 상태 공간이 단조 증가하는 반격자(join-semilattice)를 형성
- merge(a, b) = join(a, b): 두 상태의 최소 상한(LUB)
- merge는 교환 가능, 결합 가능, 멱등적
```

**장점**: 간단한 구현, 중복 메시지에 안전  
**단점**: 전체 상태 전송으로 대역폭 비효율

### 2. Operation-based CRDT (CmRDT)

**연산(operation)**만 전파하고, 연산들이 교환 가능하도록 설계합니다.

```
조건:
- 모든 동시(concurrent) 연산이 교환 가능(commutative)
- 각 연산은 정확히 1번 전달 (at-least-once + 중복 제거)
```

**장점**: 메시지가 작음  
**단점**: 중복 메시지 처리 필요, 더 복잡한 설계

### 3. Delta-state CRDT

State-based와 Operation-based의 중간. **변경된 부분(델타)**만 전파합니다. 현대 CRDT 구현의 주류.

---

## 주요 CRDT 구현들

### G-Counter (Grow-only Counter)

각 노드가 자신의 카운터만 증가시키고, 전체 카운터는 합산합니다:

```
상태: [v₀, v₁, ..., vₙ] (노드별 카운터 벡터)
increment(i): vᵢ += 1
value(): Σvᵢ
merge(X, Y): [max(X[0],Y[0]), max(X[1],Y[1]), ...]
```

### PN-Counter (Positive-Negative Counter)

G-Counter 두 개(증가용, 감소용)를 결합:

```
상태: (P, N) = ([p₀,...,pₙ], [n₀,...,nₙ])
increment(i): P[i] += 1
decrement(i): N[i] += 1
value(): ΣP - ΣN
merge(X,Y): (merge_G(X.P, Y.P), merge_G(X.N, Y.N))
```

### 2P-Set (Two-Phase Set)

원소 추가만 가능한 G-Set과 삭제 집합을 결합. **한 번 삭제된 원소는 재추가 불가**:

```
상태: (A, R) where A = 추가 집합, R = 삭제 집합
add(e): A.add(e)
remove(e): R.add(e)   // precondition: e ∈ A
lookup(e): e ∈ A AND e ∉ R
merge(X,Y): (X.A ∪ Y.A, X.R ∪ Y.R)
```

### OR-Set (Observed-Remove Set)

현실적인 집합 CRDT. 각 추가에 고유 태그를 붙여 "어떤 추가 작업을 관찰한 후 삭제했는지"를 추적합니다. **추가와 삭제의 동시 충돌 시 추가 우선**.

---

## 실제 구현 예제

### 예제 1: Python으로 G-Counter와 PN-Counter 구현

```python
from dataclasses import dataclass, field
from typing import List
import copy

@dataclass
class GCounter:
    """Grow-only Counter CRDT"""
    node_id: int
    n_nodes: int
    counters: List[int] = field(default_factory=list)
    
    def __post_init__(self):
        if not self.counters:
            self.counters = [0] * self.n_nodes
    
    def increment(self):
        self.counters[self.node_id] += 1
    
    def value(self) -> int:
        return sum(self.counters)
    
    def merge(self, other: 'GCounter') -> 'GCounter':
        """두 상태의 최소 상한(LUB) = 각 위치의 최대값"""
        merged = GCounter(self.node_id, self.n_nodes)
        merged.counters = [
            max(a, b) 
            for a, b in zip(self.counters, other.counters)
        ]
        return merged
    
    def __repr__(self):
        return f"GCounter(value={self.value()}, counters={self.counters})"


@dataclass  
class PNCounter:
    """Positive-Negative Counter CRDT"""
    node_id: int
    n_nodes: int
    
    def __post_init__(self):
        self.positive = GCounter(self.node_id, self.n_nodes)
        self.negative = GCounter(self.node_id, self.n_nodes)
    
    def increment(self):
        self.positive.increment()
    
    def decrement(self):
        self.negative.increment()
    
    def value(self) -> int:
        return self.positive.value() - self.negative.value()
    
    def merge(self, other: 'PNCounter') -> 'PNCounter':
        result = PNCounter(self.node_id, self.n_nodes)
        result.positive = self.positive.merge(other.positive)
        result.negative = self.negative.merge(other.negative)
        return result


# 시뮬레이션: 3개 노드가 독립적으로 카운터 조작
def simulate_pn_counter():
    # 각 노드가 자신의 복사본을 보유
    node0 = PNCounter(node_id=0, n_nodes=3)
    node1 = PNCounter(node_id=1, n_nodes=3)
    node2 = PNCounter(node_id=2, n_nodes=3)
    
    # 오프라인 상태에서 독립적으로 조작
    node0.increment()   # +1
    node0.increment()   # +2
    node1.increment()   # +1
    node1.decrement()   # -1 (다시 0)
    node2.decrement()   # -1
    
    print(f"동기화 전:")
    print(f"  Node0: {node0.value()}")  # 2
    print(f"  Node1: {node1.value()}")  # 0
    print(f"  Node2: {node2.value()}")  # -1
    
    # 동기화 (어떤 순서로 merge해도 동일한 결과)
    merged = node0.merge(node1).merge(node2)
    print(f"\n동기화 후: {merged.value()}")  # 2 + 1 - 1 - 1 = 1
    
    # 멱등성 검증: 두 번 merge해도 같은 결과
    merged2 = merged.merge(node0)
    print(f"재병합 후: {merged2.value()}")  # 여전히 1


simulate_pn_counter()
```

### 예제 2: Rust로 OR-Set (Observed-Remove Set) 구현

```rust
use std::collections::{HashMap, HashSet};
use uuid::Uuid;

/// OR-Set CRDT: 추가와 삭제의 동시 충돌 시 추가 우선
#[derive(Debug, Clone)]
pub struct ORSet<T: Clone + Eq + std::hash::Hash> {
    node_id: String,
    /// 각 원소별로 (추가 태그 UUID 집합) 보관
    entries: HashMap<T, HashSet<String>>,
    /// 삭제된 태그들의 묘지(tombstone)
    tombstones: HashSet<String>,
}

impl<T: Clone + Eq + std::hash::Hash + std::fmt::Debug> ORSet<T> {
    pub fn new(node_id: &str) -> Self {
        ORSet {
            node_id: node_id.to_string(),
            entries: HashMap::new(),
            tombstones: HashSet::new(),
        }
    }
    
    /// 원소 추가: 고유 UUID 태그를 부여
    pub fn add(&mut self, element: T) {
        let tag = Uuid::new_v4().to_string();
        self.entries
            .entry(element)
            .or_insert_with(HashSet::new)
            .insert(tag);
    }
    
    /// 원소 삭제: 현재 관찰된 모든 태그를 tombstone으로 이동
    pub fn remove(&mut self, element: &T) {
        if let Some(tags) = self.entries.remove(element) {
            self.tombstones.extend(tags);
        }
    }
    
    /// 원소 존재 여부: 살아있는 태그가 있으면 true
    pub fn contains(&self, element: &T) -> bool {
        self.entries
            .get(element)
            .map(|tags| !tags.is_empty())
            .unwrap_or(false)
    }
    
    /// 현재 집합의 모든 원소
    pub fn elements(&self) -> Vec<&T> {
        self.entries
            .iter()
            .filter(|(_, tags)| !tags.is_empty())
            .map(|(elem, _)| elem)
            .collect()
    }
    
    /// State-based merge: 두 OR-Set을 병합
    /// - 추가된 태그: 합집합
    /// - tombstone: 합집합
    /// - 최종 살아있는 태그: 추가 태그 - tombstone
    pub fn merge(&self, other: &ORSet<T>) -> ORSet<T> {
        let mut result = ORSet::new(&self.node_id);
        
        // tombstone 합집합
        result.tombstones = self.tombstones
            .union(&other.tombstones)
            .cloned()
            .collect();
        
        // 모든 태그 합집합 수집
        let mut all_entries: HashMap<T, HashSet<String>> = HashMap::new();
        
        for (elem, tags) in &self.entries {
            all_entries
                .entry(elem.clone())
                .or_insert_with(HashSet::new)
                .extend(tags.iter().cloned());
        }
        for (elem, tags) in &other.entries {
            all_entries
                .entry(elem.clone())
                .or_insert_with(HashSet::new)
                .extend(tags.iter().cloned());
        }
        
        // tombstone에 없는 태그만 살아있음
        for (elem, tags) in all_entries {
            let alive: HashSet<String> = tags
                .into_iter()
                .filter(|tag| !result.tombstones.contains(tag))
                .collect();
            if !alive.is_empty() {
                result.entries.insert(elem, alive);
            }
        }
        
        result
    }
}

fn main() {
    let mut replica_a: ORSet<String> = ORSet::new("node-A");
    let mut replica_b: ORSet<String> = ORSet::new("node-B");
    
    // replica_a에서 "apple" 추가
    replica_a.add("apple".to_string());
    replica_a.add("banana".to_string());
    
    // 동기화
    replica_b = replica_b.merge(&replica_a);
    
    // 동시 충돌: replica_a에서 "apple" 삭제, replica_b에서 "apple" 추가
    replica_a.remove(&"apple".to_string());
    replica_b.add("apple".to_string());  // 새 태그로 추가
    
    // 최종 병합
    let final_state = replica_a.merge(&replica_b);
    
    let mut elements: Vec<_> = final_state.elements();
    elements.sort();
    println!("최종 상태: {:?}", elements);
    // "apple"은 B에서 새로 추가되었으므로 살아있음
    // 출력: ["apple", "banana"]
    
    println!("'apple' 존재: {}", final_state.contains(&"apple".to_string()));
}
```

---

## 실제 CRDT 라이브러리

### Yjs (JavaScript/TypeScript)

가장 널리 사용되는 CRDT 라이브러리. 협업 텍스트 편집에 특화:

```javascript
import * as Y from 'yjs';
import { WebsocketProvider } from 'y-websocket';

// CRDT 문서 생성
const ydoc = new Y.Doc();

// WebSocket으로 실시간 동기화
const provider = new WebsocketProvider(
    'ws://localhost:1234', 'my-room', ydoc
);

// 공유 텍스트 타입 (실시간 협업 편집)
const ytext = ydoc.getText('content');

// 변경 감지
ytext.observe(event => {
    console.log('텍스트 변경:', ytext.toString());
});

// 텍스트 편집 (어디서 수정해도 자동 병합)
ytext.insert(0, 'Hello, World!');
ytext.delete(7, 6);  // "World!" 삭제
ytext.insert(7, 'CRDT!');

// 공유 맵 (key-value 스토어)
const ymap = ydoc.getMap('metadata');
ymap.set('author', 'Alice');
ymap.set('version', 1);

// 공유 배열
const yarray = ydoc.getArray('items');
yarray.push(['item1', 'item2']);

console.log('현재 텍스트:', ytext.toString());
```

---

## 주의사항과 한계

### Tombstone 축적 문제

삭제된 원소의 tombstone이 무한히 쌓입니다. 주기적인 가비지 컬렉션이 필요하지만, 모든 복제본이 tombstone을 받았음을 확인하기 전에는 삭제할 수 없어 복잡도가 올라갑니다.

### 의도 보존(Intent Preservation)의 한계

CRDT는 수렴을 보장하지만, 반드시 사용자의 의도를 반영하는 것은 아닙니다. 예를 들어 OR-Set에서 "추가 우선" 정책이 항상 올바른 선택이 아닐 수 있습니다. 도메인에 따라 적절한 충돌 해결 정책을 선택해야 합니다.

### 메타데이터 오버헤드

각 연산에 UUID, 벡터 클럭 등의 메타데이터가 붙어 실제 데이터보다 메타데이터가 훨씬 클 수 있습니다. Yjs는 이를 최적화하여 delta compression을 적용합니다.

### 적합한 사용 사례

| 적합 | 부적합 |
|------|--------|
| 협업 텍스트 편집 | 은행 계좌 (정확한 잔액 보장 필요) |
| 분산 카운터/통계 | 재고 관리 (음수 방지) |
| 오프라인 우선 앱 | 순서가 중요한 큐 |
| 메시 네트워크 | 강한 일관성이 필요한 시스템 |

---

## 참고 자료

- [Yjs 공식 GitHub — 협업 편집 CRDT 라이브러리](https://github.com/yjs/yjs)
- [Automerge 공식 GitHub — JSON CRDT 라이브러리](https://github.com/automerge/automerge)
- [Shapiro et al. 2011 — CRDT 원논문 (HAL Archives)](https://hal.science/inria-00555588v1)
- [CRDT.tech — CRDT 리소스 허브](https://crdt.tech/)
