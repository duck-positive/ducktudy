---
layout: post
title: "Paxos 합의 알고리즘 완전 정복: 분산 시스템의 전설적인 합의 프로토콜"
date: 2026-12-22
categories: [cs, computer-science]
tags: [paxos, consensus, distributed-systems, fault-tolerance, replication]
---

분산 시스템에서 여러 노드가 하나의 값에 합의(consensus)에 도달하는 문제는 수십 년간 컴퓨터 과학의 핵심 난제였다. Leslie Lamport가 1989년에 고안하고 2001년 "Paxos Made Simple"로 대중화한 **Paxos 알고리즘**은 그 해답 중 가장 영향력 있는 것으로, 오늘날 Google Chubby, Apache ZooKeeper, etcd 등 수많은 프로덕션 시스템의 기초가 되었다.

## 왜 합의 알고리즘이 필요한가

분산 환경에서는 네트워크 지연, 패킷 손실, 서버 장애가 언제든 발생할 수 있다. 이때 복수의 서버가 동일한 상태를 유지해야 하는 상황, 예를 들어 리더 선출, 분산 락, 복제된 상태 머신(Replicated State Machine)에서는 단순한 과반수 투표로는 충분하지 않다. 메시지 중복, 메시지 순서 역전, 노드 재시작 등 다양한 비잔틴이 아닌(Non-Byzantine) 장애 모델에서도 **안전성(Safety)**과 **활성(Liveness)**을 모두 보장해야 한다.

- **안전성**: 두 노드가 서로 다른 값을 최종 결정하는 일이 없다.
- **활성**: 충분한 수의 노드가 살아있으면 언젠가는 결정이 이루어진다.

FLP 불가능성 정리에 의해 순수한 비동기 모델에서는 세 조건(안전성, 활성, 장애 허용)을 동시에 보장하는 결정론적 프로토콜이 존재하지 않는다. Paxos는 이를 "충분한 메시지가 도달하면" 이라는 현실적인 가정으로 우회한다.

## Paxos의 핵심 개념

### 역할

Paxos는 세 가지 역할(role)로 참여자를 나눈다. 한 프로세스가 여러 역할을 동시에 수행할 수 있다.

| 역할 | 설명 |
|------|------|
| **Proposer** | 새 값을 제안한다. 클라이언트 요청을 받아 합의를 시작한다. |
| **Acceptor** | 제안을 수락하거나 거부한다. 쿼럼(과반수)을 형성한다. |
| **Learner** | 최종 결정된 값을 학습한다. 결과를 외부에 적용한다. |

### 쿼럼 (Quorum)

Paxos의 핵심은 과반수(majority quorum) 개념이다. N개의 Acceptor 중 임의의 두 쿼럼은 반드시 1개 이상의 공통 멤버를 가진다. 이 성질 덕분에 이전에 약속된 값의 정보가 항상 다음 Proposer에게 전달될 수 있다.

## Basic Paxos: 2단계 프로토콜

기본 Paxos는 하나의 값에 대한 합의를 위해 두 단계로 진행된다.

### Phase 1: Prepare / Promise

**Proposer**는 고유한 제안 번호 `n`을 선택하고, 모든 Acceptor에게 `Prepare(n)` 메시지를 보낸다.

**Acceptor**는 `n`이 자신이 이전에 응답한 최대 번호보다 크면:
1. 앞으로 `n`보다 작은 번호를 가진 Prepare에는 응답하지 않겠다고 약속한다.
2. 자신이 지금까지 수락한 가장 높은 번호의 값 `(n', v')`을 함께 반환한다 (없으면 `null`).

### Phase 2: Accept / Accepted

Proposer가 과반수 Acceptor로부터 Promise를 받으면:
- 받은 Promise 중 가장 높은 번호의 값 `v'`가 있으면 그것을 사용한다.
- 없으면 자신이 원하는 값 `v`를 사용한다.
- `Accept(n, v)` 메시지를 쿼럼에 보낸다.

**Acceptor**는 `n`이 자신의 최대 약속 번호 이상이면 `(n, v)`를 수락하고 `Accepted(n, v)`를 Proposer와 Learner에게 전송한다.

Proposer가 과반수 Acceptor로부터 `Accepted`를 받으면 값 `v`가 **선택(chosen)**된다.

## 코드 예제 1: Basic Paxos Python 구현

```python
import threading
from dataclasses import dataclass, field
from typing import Optional, Tuple

@dataclass
class Promise:
    promised_id: int
    accepted_id: Optional[int] = None
    accepted_val: Optional[str] = None

@dataclass
class Acceptor:
    promised_id: int = -1
    accepted_id: Optional[int] = None
    accepted_val: Optional[str] = None
    lock: threading.Lock = field(default_factory=threading.Lock)

    def prepare(self, proposal_id: int) -> Optional[Promise]:
        with self.lock:
            if proposal_id > self.promised_id:
                self.promised_id = proposal_id
                return Promise(proposal_id, self.accepted_id, self.accepted_val)
            return None  # Reject

    def accept(self, proposal_id: int, value: str) -> bool:
        with self.lock:
            if proposal_id >= self.promised_id:
                self.promised_id = proposal_id
                self.accepted_id = proposal_id
                self.accepted_val = value
                return True
            return False


class Proposer:
    def __init__(self, uid: int, acceptors: list[Acceptor]):
        self.uid = uid
        self.acceptors = acceptors
        self.quorum = len(acceptors) // 2 + 1
        self.proposal_counter = 0

    def _next_id(self) -> int:
        self.proposal_counter += 1
        # Proposal ID: (counter * 100 + uid) 형식으로 고유성 보장
        return self.proposal_counter * 100 + self.uid

    def propose(self, value: str) -> Optional[str]:
        proposal_id = self._next_id()

        # Phase 1: Prepare
        promises = []
        for acc in self.acceptors:
            result = acc.prepare(proposal_id)
            if result is not None:
                promises.append(result)

        if len(promises) < self.quorum:
            print(f"[Proposer {self.uid}] Phase 1 실패: 쿼럼 미달 ({len(promises)}/{self.quorum})")
            return None

        # 가장 높은 accepted_id의 값을 사용
        best = max(
            (p for p in promises if p.accepted_id is not None),
            key=lambda p: p.accepted_id,
            default=None,
        )
        chosen_value = best.accepted_val if best else value
        print(f"[Proposer {self.uid}] Phase 1 성공, 제안값: '{chosen_value}'")

        # Phase 2: Accept
        accepts = sum(
            1 for acc in self.acceptors if acc.accept(proposal_id, chosen_value)
        )

        if accepts >= self.quorum:
            print(f"[Proposer {self.uid}] 합의 성공: '{chosen_value}'")
            return chosen_value

        print(f"[Proposer {self.uid}] Phase 2 실패")
        return None


if __name__ == "__main__":
    acceptors = [Acceptor() for _ in range(5)]  # 5개 Acceptor, 쿼럼=3

    p1 = Proposer(uid=1, acceptors=acceptors)
    p2 = Proposer(uid=2, acceptors=acceptors)

    result1 = p1.propose("hello")
    result2 = p2.propose("world")  # 이미 합의된 값으로 오버라이드 불가

    print(f"\n최종 결과: p1={result1}, p2={result2}")
```

## Multi-Paxos: 복제된 로그로의 확장

Basic Paxos는 단일 값에 대한 합의만 처리한다. 실제 시스템에서는 연속적인 명령 시퀀스(로그 엔트리)에 합의해야 하므로 **Multi-Paxos**가 필요하다.

Multi-Paxos의 핵심 최적화는 **안정적인 리더(Leader)** 개념이다. 한 Proposer가 리더가 되어 Phase 1을 한 번만 수행하고, 이후에는 Phase 2만 반복하며 각 로그 슬롯에 값을 채워간다.

```
슬롯 1: [리더 선출 / Phase 1 수행]
슬롯 2: Phase 2만 (n 고정) → Accept(n, cmd1)
슬롯 3: Phase 2만 → Accept(n, cmd2)
슬롯 4: Phase 2만 → Accept(n, cmd3)
...
```

리더가 장애를 일으키면, 새 Proposer가 더 높은 번호 `n'`으로 Phase 1을 다시 수행해 리더십을 획득한다.

## 코드 예제 2: Paxos 타임아웃 충돌 시나리오

두 Proposer가 동시에 제안할 때의 활성 문제(Liveness issue)를 보여주는 예제다.

```python
import time
import random

class SlowAcceptor:
    """일부 메시지를 무시하여 실패를 시뮬레이션"""
    def __init__(self, failure_rate: float = 0.3):
        self.promised_id = -1
        self.accepted_id = None
        self.accepted_val = None
        self.failure_rate = failure_rate

    def prepare(self, pid: int):
        if random.random() < self.failure_rate:
            return None  # 네트워크 손실 시뮬레이션
        if pid > self.promised_id:
            self.promised_id = pid
            return (self.accepted_id, self.accepted_val)
        return None

    def accept(self, pid: int, val: str) -> bool:
        if random.random() < self.failure_rate:
            return False
        if pid >= self.promised_id:
            self.promised_id = pid
            self.accepted_id = pid
            self.accepted_val = val
            return True
        return False


def paxos_with_retry(proposer_id: int, value: str, acceptors, quorum: int, max_rounds: int = 10):
    """재시도 로직이 포함된 Paxos Proposer"""
    counter = 0
    for round_num in range(max_rounds):
        pid = round_num * 10 + proposer_id
        # Phase 1
        promises = [a.prepare(pid) for a in acceptors if a.prepare(pid) is not None]
        # 참고: 실제로는 별도 호출 필요; 여기서는 시뮬레이션 단순화
        promises = []
        for a in acceptors:
            r = a.prepare(pid)
            if r is not None:
                promises.append(r)

        if len(promises) < quorum:
            backoff = 0.01 * (2 ** round_num) + random.uniform(0, 0.01)
            time.sleep(backoff)
            continue

        # 최고 번호의 이전 값 선택
        best_accepted = max(
            (p for p in promises if p[0] is not None),
            key=lambda p: p[0],
            default=None,
        )
        v = best_accepted[1] if best_accepted else value

        # Phase 2
        accepts = sum(1 for a in acceptors if a.accept(pid, v))
        if accepts >= quorum:
            print(f"[Proposer {proposer_id}] Round {round_num}: '{v}' 합의 완료")
            return v

    print(f"[Proposer {proposer_id}] 최대 재시도 초과 — 합의 실패")
    return None


# 5 Acceptors, 30% 실패율
accs = [SlowAcceptor(failure_rate=0.3) for _ in range(5)]
quorum = 3

results = []
for pid, val in [(1, "set x=1"), (2, "set x=2")]:
    res = paxos_with_retry(pid, val, accs, quorum)
    results.append(res)
print(f"\n결과: {results}")
```

## Paxos의 핵심 불변식 증명 스케치

**정리**: 한 번 선택된 값 `v`는 절대 변경되지 않는다.

**증명 스케치**:
1. 값 `v`가 선택됐다는 것은 쿼럼 Q1이 `Accept(n, v)`를 수락했음을 의미한다.
2. 이후 Proposer P2가 번호 `n' > n`으로 Phase 1을 시작하면, 쿼럼 Q2의 Promise를 받아야 한다.
3. 임의의 두 쿼럼은 공통 멤버를 가지므로, Q1 ∩ Q2 ≠ ∅.
4. 공통 멤버는 이미 `(n, v)`를 수락했으므로 P2에게 `(n, v)`를 반환한다.
5. P2는 가장 높은 번호의 이전 값 `v`를 사용해야 하므로, 결과적으로 `v`만 선택 가능하다.

이 귀납적 불변식이 Paxos 안전성의 핵심이다.

## 실제 구현 시 주의사항

### 1. 제안 번호의 전역 고유성 보장

여러 서버가 동시에 Proposer로 동작할 때 제안 번호가 충돌하면 안 된다. 보통 `(논리시간, 서버ID)` 쌍을 사용하거나 디스크에 최대 번호를 영속화한다.

```python
# 고유 제안 번호 생성 패턴
# 서버 ID가 0~N-1일 때: proposal_id = round * N + server_id
def unique_proposal_id(round: int, num_servers: int, server_id: int) -> int:
    return round * num_servers + server_id
```

### 2. 디스크 영속화 (Durability)

Acceptor의 `promised_id`, `accepted_id`, `accepted_val`은 반드시 디스크에 `fsync`해야 한다. 메모리에만 보관하면 재시작 후 약속을 잊어버려 안전성이 깨진다.

### 3. 활성 문제 (Dueling Proposers)

두 Proposer가 서로 번호를 높여가며 Phase 1을 반복하면 영원히 합의에 실패할 수 있다 (Liveness violation). 해결책:
- **리더 선출**: 한 번에 하나의 Proposer만 활성화한다.
- **랜덤 백오프**: 충돌 시 랜덤 시간 대기.

### 4. Paxos vs. Raft

| 특성 | Paxos | Raft |
|------|-------|------|
| 이해 용이성 | 어려움 (역할 분리, 슬롯 채우기 등 복잡) | 더 쉬움 (리더 중심 설계) |
| 리더 선출 | 명시적 메커니즘 없음 | 명시적 term 기반 선출 |
| 로그 복제 | 슬롯 단위, 순서 불일치 허용 | 엄격한 순서 보장 |
| 성능 | 최적화 여지 많음 | 구현이 단순해 대부분의 경우 충분 |

## 참고 자료
- [Paxos Made Simple — Leslie Lamport, Microsoft Research](https://www.microsoft.com/en-us/research/publication/paxos-made-simple/)
- [Revisiting the Paxos Algorithm — de Prisco, Lampson, Lynch, Microsoft Research](https://www.microsoft.com/en-us/research/publication/revisiting-paxos-algorithm/)
- [Paxos (computer science) — Wikipedia](https://en.wikipedia.org/wiki/Paxos_(computer_science))
- [Paxos Made Simple (PDF) — Princeton CS](https://www.cs.princeton.edu/courses/archive/fall07/cos518/papers/paxos-simple.pdf)
