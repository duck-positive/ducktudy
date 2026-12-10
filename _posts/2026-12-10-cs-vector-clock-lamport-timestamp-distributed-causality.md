---
layout: post
title: "벡터 클럭과 Lamport 타임스탬프 완전 정복: 분산 시스템에서 인과 관계를 추적하는 법"
date: 2026-12-10
categories: [cs, computer-science]
tags: [distributed-systems, vector-clock, lamport-timestamp, causality, happens-before, consistency]
---

분산 시스템에서 "무슨 일이 먼저 일어났는가?"라는 질문은 생각보다 훨씬 어렵습니다. 각 서버는 자체 시계를 가지고 있고, NTP로 동기화해도 수 밀리초의 오차가 항상 존재합니다. Google Spanner조차 TrueTime으로 클럭 불확실성을 수십 마이크로초 이내로 줄일 뿐 완전히 없애지는 못합니다. 이 문제를 해결하는 근본적인 접근법이 **논리 시계(Logical Clock)**이며, 그 대표 주자가 **Lamport 타임스탬프**와 **벡터 클럭(Vector Clock)**입니다.

## 먼저 알아야 할 개념: Happened-Before 관계

1978년 Leslie Lamport는 논문 *"Time, Clocks, and the Ordering of Events in a Distributed System"*에서 **happened-before(→)** 관계를 정의했습니다:

이벤트 `a`와 `b`가 있을 때, `a → b`는:
1. `a`와 `b`가 같은 프로세스에 있고, `a`가 `b`보다 먼저 발생했거나
2. `a`가 메시지 송신, `b`가 같은 메시지의 수신이거나
3. `a → c`이고 `c → b`인 `c`가 존재하면 (추이적 폐쇄)

`a → b`도 아니고 `b → a`도 아니면, `a`와 `b`는 **동시(concurrent)** 사건입니다. 이를 `a || b`로 표기합니다. 동시 사건은 인과 관계가 없으므로 어느 것이 "먼저"인지 정의할 수 없습니다.

## Lamport 타임스탬프

### 알고리즘

Lamport 타임스탬프는 각 프로세스가 로컬 카운터를 유지하는 방식입니다:

```
규칙 1 (로컬 이벤트): 이벤트 발생 전에 카운터를 1 증가
규칙 2 (메시지 전송): 현재 카운터를 메시지에 담아 전송
규칙 3 (메시지 수신): max(로컬 카운터, 수신된 카운터) + 1로 업데이트
```

### Python 구현

```python
import threading
from dataclasses import dataclass, field
from typing import List, Tuple

@dataclass
class LamportClock:
    process_id: str
    time: int = 0
    _lock: threading.Lock = field(default_factory=threading.Lock, repr=False)
    
    def tick(self) -> int:
        """로컬 이벤트 발생 시 호출"""
        with self._lock:
            self.time += 1
            return self.time
    
    def send(self) -> int:
        """메시지 전송 시 호출, 타임스탬프 반환"""
        return self.tick()
    
    def receive(self, received_time: int) -> int:
        """메시지 수신 시 호출"""
        with self._lock:
            self.time = max(self.time, received_time) + 1
            return self.time


class DistributedProcess:
    def __init__(self, pid: str):
        self.pid = pid
        self.clock = LamportClock(pid)
        self.events: List[Tuple[int, str]] = []
    
    def local_event(self, description: str):
        ts = self.clock.tick()
        self.events.append((ts, description))
        print(f"[{self.pid}] 로컬 이벤트 '{description}' at t={ts}")
        return ts
    
    def send_message(self, to_process: 'DistributedProcess', msg: str):
        ts = self.clock.send()
        self.events.append((ts, f"SEND '{msg}' to {to_process.pid}"))
        print(f"[{self.pid}] 메시지 전송 '{msg}' at t={ts}")
        # 실제로는 네트워크 전송; 여기서는 직접 호출
        to_process.receive_message(ts, msg, self.pid)
    
    def receive_message(self, sender_ts: int, msg: str, from_pid: str):
        ts = self.clock.receive(sender_ts)
        self.events.append((ts, f"RECV '{msg}' from {from_pid}"))
        print(f"[{self.pid}] 메시지 수신 '{msg}' from {from_pid} at t={ts}")


# 시나리오: 세 프로세스의 통신
p1 = DistributedProcess("P1")
p2 = DistributedProcess("P2")
p3 = DistributedProcess("P3")

p1.local_event("사용자 로그인")
p1.send_message(p2, "세션 생성 요청")
p2.local_event("세션 DB 조회")
p2.send_message(p3, "캐시 갱신")
p3.local_event("캐시 업데이트 완료")
p2.send_message(p1, "세션 생성 완료")
```

출력 예시:
```
[P1] 로컬 이벤트 '사용자 로그인' at t=1
[P1] 메시지 전송 '세션 생성 요청' at t=2
[P2] 메시지 수신 '세션 생성 요청' from P1 at t=3
[P2] 로컬 이벤트 '세션 DB 조회' at t=4
[P2] 메시지 전송 '캐시 갱신' at t=5
[P3] 메시지 수신 '캐시 갱신' from P2 at t=6
[P3] 로컬 이벤트 '캐시 업데이트 완료' at t=7
[P2] 메시지 전송 '세션 생성 완료' at t=6
[P1] 메시지 수신 '세션 생성 완료' from P2 at t=7
```

### Lamport 타임스탬프의 한계

Lamport 타임스탬프는 중요한 성질을 가집니다:
- `a → b` 이면 `L(a) < L(b)` (역은 성립하지 않음)

**역이 성립하지 않는다**는 것이 핵심 문제입니다. `L(a) < L(b)`라고 해서 `a → b`가 아닐 수 있습니다. 타임스탬프만 비교해서는 두 이벤트가 인과 관계인지, 동시 사건인지 구별할 수 없습니다.

## 벡터 클럭(Vector Clock)

벡터 클럭은 이 문제를 해결합니다. 각 프로세스가 **모든 프로세스의 카운터 벡터**를 유지합니다.

### 알고리즘

N개의 프로세스가 있을 때, 각 프로세스 `i`는 벡터 `V[0..N-1]`를 유지합니다:

```
규칙 1 (로컬 이벤트): V[i] += 1
규칙 2 (메시지 전송): V[i] += 1 후 현재 V를 메시지에 담음
규칙 3 (메시지 수신): 각 k에 대해 V[k] = max(V[k], received_V[k])
                      그 후 V[i] += 1
```

### Python 구현

```python
from copy import deepcopy
from typing import Dict, Optional

class VectorClock:
    def __init__(self, process_id: str, all_processes: list):
        self.pid = process_id
        self.processes = all_processes
        self.clock: Dict[str, int] = {p: 0 for p in all_processes}
    
    def tick(self) -> Dict[str, int]:
        self.clock[self.pid] += 1
        return deepcopy(self.clock)
    
    def send(self) -> Dict[str, int]:
        self.clock[self.pid] += 1
        return deepcopy(self.clock)
    
    def receive(self, received_vc: Dict[str, int]) -> Dict[str, int]:
        for p in self.processes:
            self.clock[p] = max(self.clock[p], received_vc.get(p, 0))
        self.clock[self.pid] += 1
        return deepcopy(self.clock)
    
    def __str__(self):
        return str(self.clock)


def compare_vector_clocks(vc1: Dict[str, int], vc2: Dict[str, int]) -> str:
    """두 벡터 클럭의 인과 관계를 판별"""
    processes = set(vc1.keys()) | set(vc2.keys())
    less = any(vc1.get(p, 0) < vc2.get(p, 0) for p in processes)
    greater = any(vc1.get(p, 0) > vc2.get(p, 0) for p in processes)
    
    if not less and not greater:
        return "EQUAL (동일)"
    elif less and not greater:
        return "BEFORE (vc1 → vc2, 인과 관계)"
    elif greater and not less:
        return "AFTER (vc2 → vc1, 인과 관계)"
    else:
        return "CONCURRENT (동시 사건, || )"


# 세 프로세스 시나리오
processes = ["P1", "P2", "P3"]
vc1 = VectorClock("P1", processes)
vc2 = VectorClock("P2", processes)
vc3 = VectorClock("P3", processes)

# P1 로컬 이벤트
ts_p1_a = vc1.tick()
print(f"P1 이벤트 a: {ts_p1_a}")  # {'P1':1, 'P2':0, 'P3':0}

# P2 로컬 이벤트
ts_p2_a = vc2.tick()
print(f"P2 이벤트 a: {ts_p2_a}")  # {'P1':0, 'P2':1, 'P3':0}

# P1이 P2에게 메시지 전송
ts_send = vc1.send()
ts_recv = vc2.receive(ts_send)
print(f"P1 전송: {ts_send}")      # {'P1':2, 'P2':0, 'P3':0}
print(f"P2 수신: {ts_recv}")      # {'P1':2, 'P2':2, 'P3':0}

# P2가 P3에게 메시지 전송
ts_send2 = vc2.send()
ts_recv2 = vc3.receive(ts_send2)
print(f"P2 전송: {ts_send2}")     # {'P1':2, 'P2':3, 'P3':0}
print(f"P3 수신: {ts_recv2}")     # {'P1':2, 'P2':3, 'P3':1}

# 인과 관계 판별
print(compare_vector_clocks(ts_p1_a, ts_recv))    # BEFORE
print(compare_vector_clocks(ts_p1_a, ts_p2_a))    # CONCURRENT
print(compare_vector_clocks(ts_recv, ts_recv2))   # BEFORE
```

벡터 클럭은 다음의 양방향 성질을 보장합니다:
- `a → b` **이면 그리고 그때만** `VC(a) < VC(b)` (컴포넌트별 ≤이고 최소 하나는 <)

이제 두 이벤트의 벡터 클럭만 비교하면 인과 관계인지 동시 사건인지 정확히 판별할 수 있습니다.

## 실제 활용: 충돌 감지와 해소 (Riak/DynamoDB 스타일)

Amazon DynamoDB와 Riak은 벡터 클럭을 사용해 충돌(conflict)을 감지하고 클라이언트에게 "동시에 쓴 버전들"을 알려줍니다.

```python
from dataclasses import dataclass
from typing import List, Dict, Any

@dataclass
class VersionedValue:
    value: Any
    vector_clock: Dict[str, int]

class DistributedKVStore:
    """DynamoDB 스타일의 버전 충돌 감지"""
    
    def __init__(self, node_id: str):
        self.node_id = node_id
        self.store: Dict[str, List[VersionedValue]] = {}
    
    def put(self, key: str, value: Any, client_vc: Optional[Dict[str, int]] = None):
        """
        client_vc가 None이면 새 항목 생성
        client_vc가 있으면 해당 버전 위에 쓰기
        """
        if client_vc is None:
            new_vc = {self.node_id: 1}
        else:
            new_vc = deepcopy(client_vc)
            new_vc[self.node_id] = new_vc.get(self.node_id, 0) + 1
        
        new_version = VersionedValue(value=value, vector_clock=new_vc)
        
        if key not in self.store:
            self.store[key] = [new_version]
            return
        
        # 현재 저장된 버전들 중 새 버전에 의해 지배되는 것 제거
        survivors = []
        for existing in self.store[key]:
            rel = compare_vector_clocks(existing.vector_clock, new_vc)
            if rel != "BEFORE (vc1 → vc2, 인과 관계)":
                survivors.append(existing)  # 동시 버전은 유지
        
        survivors.append(new_version)
        self.store[key] = survivors
    
    def get(self, key: str) -> List[VersionedValue]:
        """여러 버전이 반환되면 충돌 상태"""
        return self.store.get(key, [])


# 시나리오: 두 클라이언트가 동시에 같은 키 수정
node_a = DistributedKVStore("NodeA")
node_b = DistributedKVStore("NodeB")

# 초기 쓰기
node_a.put("user:profile", {"name": "김철수", "age": 30})
initial = node_a.get("user:profile")[0]
print(f"초기값: {initial.value}, VC: {initial.vector_clock}")

# 클라이언트 1: NodeA를 통해 name 수정
node_a.put("user:profile", {"name": "김철수2", "age": 30}, initial.vector_clock)

# 클라이언트 2: (동시에) NodeB를 통해 age 수정 — 같은 초기 VC 기반
node_b.store["user:profile"] = [initial]  # 복제 (단순화)
node_b.put("user:profile", {"name": "김철수", "age": 31}, initial.vector_clock)

# NodeB의 버전을 NodeA로 복제
node_a.store["user:profile"].append(node_b.get("user:profile")[0])

# 충돌 감지
versions = node_a.get("user:profile")
if len(versions) > 1:
    print(f"⚠️ 충돌 감지! {len(versions)}개의 동시 버전 존재")
    for v in versions:
        print(f"  버전: {v.value}, VC: {v.vector_clock}")
    print("→ 애플리케이션이 충돌 해소 로직을 실행해야 합니다")
```

## 버전 벡터(Version Vector)와의 차이

벡터 클럭과 비슷하지만 용도가 다른 개념으로 **버전 벡터(Version Vector)**가 있습니다:

| 개념 | 목적 | 단위 |
|------|------|------|
| 벡터 클럭 | 이벤트 간 인과 순서 추적 | 이벤트마다 |
| 버전 벡터 | 데이터 복제 충돌 감지 | 데이터 항목마다 |

버전 벡터는 각 복제 노드의 쓰기 횟수를 추적하고, 두 복제본의 버전 벡터를 비교해 어느 것이 최신인지, 충돌인지 판단합니다. Git의 DAG 커밋 그래프가 이 개념의 구체적 구현으로 볼 수 있습니다.

## 주의사항과 실전 팁

### 1. 벡터 크기 증가 문제

프로세스 수 N에 비례하는 O(N) 크기의 벡터를 모든 메시지에 담으면 오버헤드가 커집니다. Amazon의 Dynamo 논문에서도 이를 언급하며, 오래된 클라이언트 클럭을 주기적으로 가비지 컬렉션합니다. **Dotted Version Vector**(DVV)같은 최적화 기법으로 오버헤드를 줄일 수 있습니다.

### 2. Lamport 타임스탬프는 전순서, 벡터 클럭은 편순서

Lamport 타임스탬프는 모든 이벤트에 완전한 전순서(total order)를 부여합니다 (동시 사건도 타이브레이킹으로 순서 결정). 반면 벡터 클럭은 편순서(partial order)로 인과 관계가 없는 이벤트 사이에 순서를 강요하지 않습니다. 용도에 따라 선택하세요.

### 3. 물리 시계와의 하이브리드

Google Spanner의 TrueTime, CockroachDB의 하이브리드 논리 클럭(HLC)은 물리 시계와 논리 클럭을 결합해 현실적인 순서 추정을 가능하게 합니다. HLC는 `(물리 시간, 논리 카운터)` 쌍을 사용해 실제 시계와 최대한 가깝게 유지하면서도 Lamport의 correctness를 보장합니다.

## 정리

Lamport 타임스탬프와 벡터 클럭은 "물리 시계 없이 인과 관계를 추적"하는 우아한 해법입니다. Lamport 타임스탬프는 가볍고 전순서를 제공하지만 동시 사건을 구별 못하고, 벡터 클럭은 무겁지만 완전한 인과 정보를 제공합니다. 분산 데이터베이스 충돌 감지(Riak, DynamoDB), 분산 디버깅, 버전 관리 시스템(Git의 DAG)이 모두 이 원리 위에 서 있습니다.

## 참고 자료
- [Leslie Lamport의 원논문: Time, Clocks, and the Ordering of Events (1978)](https://lamport.azurewebsites.net/pubs/time-clocks.pdf)
- [Amazon Dynamo 논문: Eventually Consistent](https://www.allthingsdistributed.com/2007/12/eventually_consistent.html)
- [Martin Kleppmann의 Designing Data-Intensive Applications](https://dataintensive.net/)
- [CockroachDB HLC 설명 블로그](https://www.cockroachlabs.com/blog/living-without-atomic-clocks/)
