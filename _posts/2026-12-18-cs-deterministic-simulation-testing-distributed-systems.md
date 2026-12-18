---
layout: post
title: "결정적 시뮬레이션 테스팅(DST): 분산 시스템의 카오스를 통제하는 법"
date: 2026-12-18
categories: [cs, computer-science]
tags: [dst, deterministic-simulation, testing, distributed-systems, foundationdb, tigerbeetle, fault-injection, reliability]
---

분산 시스템을 테스트하는 것은 근본적으로 어렵다. 타이밍이 조금 달라지면 버그가 나타났다가 사라지고, CI에서 멀쩡하던 코드가 프로덕션에서 갑자기 데이터를 잃는다. 이 비결정성(non-determinism)이 분산 시스템 버그의 핵심 특성이다. **결정적 시뮬레이션 테스팅(Deterministic Simulation Testing, DST)**은 이 비결정성을 완전히 제거하여, 수년치 프로덕션 운영에서나 나타날 법한 버그를 개발 단계에서 체계적으로 찾아내는 기법이다.

## 비결정성이란 무엇인가

분산 시스템에서 비결정성의 원천은 크게 세 가지다:

1. **시간**: `System.currentTimeMillis()`, 타임아웃, 일렉션 타이머 — 실행마다 다른 값
2. **네트워크**: 패킷 순서, 지연, 패킷 드롭, 중복 — 환경마다 다름
3. **스레딩**: OS 스케줄러가 결정하는 스레드 실행 순서 — 절대 재현 불가

기존 테스트 접근법들의 한계:

- **단위 테스트**: 개별 컴포넌트는 테스트하지만 컴포넌트 간 타이밍 버그는 잡지 못한다.
- **통합 테스트**: 실제 클러스터를 구성하지만 재현성이 없다. "오늘은 안 나타나네요"가 반복된다.
- **카오스 엔지니어링(Chaos Monkey)**: 프로덕션 클러스터에 무작위 결함을 주입한다. 버그를 발견하면 보통 이미 늦었다.

## DST의 핵심 아이디어

DST는 한 문장으로 요약된다:

> **실제 OS, 네트워크, 디스크를 단일 프로세스 안의 결정적 시뮬레이터로 교체하고, 모든 비결정성을 제어 가능한 의사 난수(PRNG)로 대체한다.**

덕분에:
- 동일한 seed → 동일한 실행 결과가 100% 보장된다
- 버그 발견 시 seed 하나로 완전히 재현할 수 있다
- "가상 시간"을 사용하므로 수년치 운영을 수 초 만에 시뮬레이션할 수 있다
- 단일 프로세스이므로 디버거로 단계별 실행이 가능하다

### FoundationDB의 선구적 사례

FoundationDB는 2013년 DST를 처음 공개적으로 채택한 사례다. 그들의 시뮬레이터는 FoundationDB 클러스터 전체(여러 노드, 디스크, 네트워크)를 단일 프로세스 안에서 실행한다. 약 1조 CPU-시간의 시뮬레이션을 통해 FoundationDB 팀은 "시뮬레이터 없이는 FoundationDB를 만들 수 없었을 것"이라고 말한다.

### TigerBeetle의 VOPR

TigerBeetle(금융용 분산 데이터베이스)은 VOPR(Viewstamped Operation Protocol Replicator)이라는 프로토콜 인식(protocol-aware) 시뮬레이터를 사용한다. 단일 프로세스 안에서 여러 TigerBeetle 클러스터를 동시에 퍼징하며, 개별 복제본 수준의 안전성(Safety)과 활성도(Liveness) 불변성을 검증한다.

## 코드 예제 1: 결정적 시뮬레이터 구현 (Python)

```python
"""
Deterministic Event-Driven Simulator
모든 시간, 네트워크, 결함이 단일 의사 난수 생성기로 제어된다
"""
import heapq
import random
from dataclasses import dataclass, field
from typing import Callable, Dict, List, Optional, Any
from enum import Enum, auto


class EventKind(Enum):
    MESSAGE_DELIVER  = auto()
    TIMER_FIRE       = auto()
    DISK_IO_COMPLETE = auto()
    NODE_CRASH       = auto()
    NODE_RECOVER     = auto()
    PARTITION_START  = auto()
    PARTITION_HEAL   = auto()


@dataclass(order=True)
class SimEvent:
    """이벤트 큐의 원소: 가상 시간 순으로 정렬"""
    time: float
    seq: int               # 동시각 이벤트의 결정적 순서
    kind: EventKind        = field(compare=False)
    callback: Callable     = field(compare=False)
    metadata: dict         = field(compare=False, default_factory=dict)


class DeterministicSimulator:
    """
    단일 프로세스 결정적 시뮬레이터
    모든 비결정성은 self.rng(seed 고정)으로 제어된다
    """
    def __init__(self, seed: int = 42):
        self.rng     = random.Random(seed)
        self.seed    = seed
        self.time    = 0.0        # 가상 시계
        self._seq    = 0          # 이벤트 시퀀스 번호 (동시각 순서 결정)
        self._queue: List[SimEvent] = []
        self.nodes:  Dict[str, 'SimNode'] = {}
        self._partitions: set = set()
        self._event_log: List[dict] = []  # 재현용 로그

    # ── 이벤트 스케줄 ──────────────────────────────────────────
    def schedule(self, delay: float, kind: EventKind,
                 fn: Callable, **meta) -> None:
        self._seq += 1
        ev = SimEvent(self.time + delay, self._seq, kind, fn, meta)
        heapq.heappush(self._queue, ev)

    # ── 메시지 전송 ────────────────────────────────────────────
    def send(self, src: str, dst: str, msg: Any) -> None:
        """결정적 네트워크 지연 + 결함 시뮬레이션"""
        # 파티션 체크
        if (src, dst) in self._partitions:
            return  # 조용히 드롭 (실제 네트워크처럼)

        # 결정적 지연: 1~10ms
        delay = self.rng.uniform(0.001, 0.010)

        # 패킷 중복 (1% 확률)
        if self.rng.random() < 0.01:
            self.schedule(delay * self.rng.uniform(1.1, 2.0),
                         EventKind.MESSAGE_DELIVER,
                         lambda: self._deliver(dst, msg),
                         duplicate=True)

        self.schedule(delay, EventKind.MESSAGE_DELIVER,
                     lambda: self._deliver(dst, msg),
                     src=src, dst=dst)

        self._event_log.append({
            'time': self.time, 'kind': 'send',
            'src': src, 'dst': dst, 'msg': repr(msg)[:60]
        })

    def _deliver(self, dst: str, msg: Any) -> None:
        node = self.nodes.get(dst)
        if node and not node.crashed:
            node.on_message(msg)

    # ── 결함 주입 ──────────────────────────────────────────────
    def crash_node(self, node_id: str) -> None:
        node = self.nodes.get(node_id)
        if node:
            node.crashed = True
            self._event_log.append(
                {'time': self.time, 'kind': 'crash', 'node': node_id})

    def recover_node(self, node_id: str) -> None:
        node = self.nodes.get(node_id)
        if node:
            node.crashed = False
            node.on_recover()
            self._event_log.append(
                {'time': self.time, 'kind': 'recover', 'node': node_id})

    def partition(self, a: str, b: str) -> None:
        """양방향 네트워크 파티션"""
        self._partitions |= {(a, b), (b, a)}

    def heal_partition(self, a: str, b: str) -> None:
        self._partitions -= {(a, b), (b, a)}

    # ── 디스크 I/O 시뮬레이션 ──────────────────────────────────
    def disk_write(self, node_id: str, data: bytes,
                   callback: Callable) -> None:
        """결정적 디스크 지연 (1~5ms) + 가끔 실패"""
        delay = self.rng.uniform(0.001, 0.005)

        # 0.1% 확률로 디스크 오류 (EIO)
        if self.rng.random() < 0.001:
            self.schedule(delay, EventKind.DISK_IO_COMPLETE,
                         lambda: callback(IOError("Simulated disk failure")))
        else:
            self.schedule(delay, EventKind.DISK_IO_COMPLETE,
                         lambda: callback(None))

    # ── 메인 루프 ──────────────────────────────────────────────
    def run(self, until: float = 10.0, max_events: int = 1_000_000) -> int:
        """
        결정적 이벤트 루프: 항상 가장 이른 이벤트를 먼저 처리
        동일한 seed → 동일한 순서 → 동일한 결과
        """
        processed = 0
        while self._queue and self.time < until and processed < max_events:
            ev = heapq.heappop(self._queue)
            self.time = ev.time
            try:
                ev.callback()
            except Exception as e:
                # 버그 발견! seed를 기록하면 100% 재현 가능
                raise RuntimeError(
                    f"[seed={self.seed}] Bug at t={self.time:.4f}: {e}"
                ) from e
            processed += 1
        return processed


class SimNode:
    """시뮬레이터에 등록되는 노드 추상 기반 클래스"""
    def __init__(self, node_id: str, sim: DeterministicSimulator):
        self.id = node_id
        self.sim = sim
        self.crashed = False
        sim.nodes[node_id] = self

    def on_message(self, msg: Any) -> None: ...
    def on_recover(self) -> None: ...
```

## 코드 예제 2: Raft 클러스터 DST — 안전성·활성도 검증

```python
"""
간략한 Raft 노드를 DST로 테스트
동일 seed → 동일 결함 주입 패턴 → 동일 버그 재현
"""
from typing import Set


class RaftNode(SimNode):
    FOLLOWER  = 'follower'
    CANDIDATE = 'candidate'
    LEADER    = 'leader'

    # Raft 타이머 구간 (가상 시간, 초 단위)
    ELECTION_TIMEOUT_MIN = 0.15
    ELECTION_TIMEOUT_MAX = 0.30
    HEARTBEAT_INTERVAL   = 0.05

    def __init__(self, node_id: str, peers: List[str],
                 sim: DeterministicSimulator):
        super().__init__(node_id, sim)
        self.peers         = peers
        self.state         = self.FOLLOWER
        self.term          = 0
        self.voted_for: Optional[str] = None
        self.log: List[dict] = []
        self.commit_index  = 0
        self.votes: Set[str] = set()
        self._reset_election_timer()

    def _election_timeout(self) -> float:
        """결정적 타임아웃: 노드마다 다르지만 seed로 고정"""
        return self.sim.rng.uniform(
            self.ELECTION_TIMEOUT_MIN, self.ELECTION_TIMEOUT_MAX
        )

    def _reset_election_timer(self):
        timeout = self._election_timeout()
        self.sim.schedule(timeout, EventKind.TIMER_FIRE, self._on_election_timeout)

    def _on_election_timeout(self):
        if self.crashed or self.state == self.LEADER:
            return
        self._start_election()

    def _start_election(self):
        self.state     = self.CANDIDATE
        self.term     += 1
        self.voted_for = self.id
        self.votes     = {self.id}

        for peer in self.peers:
            self.sim.send(self.id, peer, {
                'type': 'RequestVote',
                'term': self.term,
                'candidate': self.id,
                'last_log_index': len(self.log),
                'last_log_term':  self.log[-1]['term'] if self.log else 0,
            })
        self._reset_election_timer()

    def on_message(self, msg: dict):
        mtype = msg['type']
        # 오래된 텀 메시지 무시
        if msg.get('term', 0) > self.term:
            self.term     = msg['term']
            self.state    = self.FOLLOWER
            self.voted_for = None

        if mtype == 'RequestVote':
            self._handle_request_vote(msg)
        elif mtype == 'VoteGranted':
            self._handle_vote_granted(msg)
        elif mtype == 'AppendEntries':
            self._handle_append_entries(msg)

    def _handle_request_vote(self, msg: dict):
        grant = (
            msg['term'] >= self.term and
            self.voted_for in (None, msg['candidate']) and
            msg['last_log_index'] >= len(self.log)  # 로그 완전성 체크
        )
        if grant:
            self.voted_for = msg['candidate']
            self._reset_election_timer()

        self.sim.send(self.id, msg['candidate'], {
            'type': 'VoteGranted' if grant else 'VoteRejected',
            'term': self.term,
            'voter': self.id,
        })

    def _handle_vote_granted(self, msg: dict):
        if self.state != self.CANDIDATE or msg['term'] != self.term:
            return
        self.votes.add(msg['voter'])
        quorum = (len(self.peers) + 1) // 2 + 1
        if len(self.votes) >= quorum:
            self._become_leader()

    def _become_leader(self):
        self.state = self.LEADER
        print(f"[t={self.sim.time:.3f}s] ✓ {self.id} became LEADER "
              f"(term={self.term}, votes={self.votes})")
        self._send_heartbeats()

    def _send_heartbeats(self):
        if self.crashed or self.state != self.LEADER:
            return
        for peer in self.peers:
            self.sim.send(self.id, peer, {
                'type': 'AppendEntries',
                'term': self.term,
                'leader': self.id,
                'entries': [],
                'commit_index': self.commit_index,
            })
        self.sim.schedule(self.HEARTBEAT_INTERVAL, EventKind.TIMER_FIRE,
                         self._send_heartbeats)

    def _handle_append_entries(self, msg: dict):
        if msg['term'] >= self.term:
            self.state = self.FOLLOWER
            self._reset_election_timer()

    def on_recover(self):
        """크래시 복구 후 Follower로 재시작"""
        self.state     = self.FOLLOWER
        self.voted_for = None
        self.votes     = set()
        self._reset_election_timer()


# ─── DST 테스트 하네스 ────────────────────────────────────────────

def assert_safety(nodes: Dict[str, RaftNode]) -> None:
    """
    안전성(Safety) 불변성: 한 텀에 리더는 최대 1명
    이 조건이 깨지면 Raft 구현에 버그가 있는 것
    """
    leaders_by_term: Dict[int, List[str]] = {}
    for nid, node in nodes.items():
        if node.state == RaftNode.LEADER and not node.crashed:
            leaders_by_term.setdefault(node.term, []).append(nid)

    for term, leaders in leaders_by_term.items():
        assert len(leaders) <= 1, (
            f"🚨 Safety Violation! Term {term} has {len(leaders)} leaders: {leaders}"
        )


def run_raft_dst(seed: int, num_nodes: int = 5,
                 duration: float = 10.0) -> dict:
    """
    결정적 Raft 클러스터 시뮬레이션
    seed만 바꾸면 완전히 다른 결함 시나리오가 만들어진다
    """
    sim = DeterministicSimulator(seed=seed)
    node_ids = [f'n{i}' for i in range(1, num_nodes + 1)]
    nodes: Dict[str, RaftNode] = {}

    # 노드 생성
    for nid in node_ids:
        peers = [p for p in node_ids if p != nid]
        nodes[nid] = RaftNode(nid, peers, sim)

    # ── 무작위 결함 주입 (seed로 결정적) ──────────────────────
    for t in [1.0, 2.5, 4.0, 6.0, 8.0]:
        # 무작위 노드 크래시
        crash_node = sim.rng.choice(node_ids)
        sim.schedule(t, EventKind.NODE_CRASH,
                    lambda n=crash_node: sim.crash_node(n))

        # 2초 후 복구
        sim.schedule(t + 2.0, EventKind.NODE_RECOVER,
                    lambda n=crash_node: sim.recover_node(n))

    # 네트워크 파티션
    for t in [3.0, 7.0]:
        a, b = sim.rng.sample(node_ids, 2)
        sim.schedule(t, EventKind.PARTITION_START,
                    lambda x=a, y=b: sim.partition(x, y))
        sim.schedule(t + 1.5, EventKind.PARTITION_HEAL,
                    lambda x=a, y=b: sim.heal_partition(x, y))

    # 1초마다 안전성 검증 스케줄
    def check_safety():
        assert_safety(nodes)
        if sim.time < duration - 1:
            sim.schedule(1.0, EventKind.TIMER_FIRE, check_safety)

    sim.schedule(1.0, EventKind.TIMER_FIRE, check_safety)

    # 시뮬레이션 실행
    events_processed = sim.run(until=duration)

    # 최종 상태 검증
    assert_safety(nodes)
    leaders = [nid for nid, n in nodes.items()
               if n.state == RaftNode.LEADER and not n.crashed]

    return {
        'seed': seed,
        'events': events_processed,
        'leaders': leaders,
        'duration_virtual_s': sim.time,
    }


def fuzz_raft(num_seeds: int = 20, num_nodes: int = 5):
    """
    여러 seed로 퍼징: 각각 완전히 다른 결함 시나리오
    버그 발견 시 seed 하나로 100% 재현 가능
    """
    print(f"=== Raft DST Fuzzing: {num_seeds} seeds × {num_nodes} nodes ===\n")
    passed = 0
    for seed in range(num_seeds):
        try:
            result = run_raft_dst(seed=seed, num_nodes=num_nodes, duration=10.0)
            status = "✓ PASS"
            passed += 1
        except AssertionError as e:
            status = f"✗ FAIL (seed={seed}): {e}"
        except RuntimeError as e:
            status = f"✗ BUG  (seed={seed}): {e}"
        print(f"  seed={seed:3d}: {status}")

    print(f"\n결과: {passed}/{num_seeds} 통과")

    # 재현성 검증: 동일 seed → 동일 결과
    r1 = run_raft_dst(seed=42, num_nodes=num_nodes)
    r2 = run_raft_dst(seed=42, num_nodes=num_nodes)
    assert r1['events'] == r2['events'], "비결정적 동작 감지!"
    print(f"\n✓ 재현성 확인: seed=42 → {r1['events']}개 이벤트 (두 번 실행 동일)")


# 실행
fuzz_raft(num_seeds=5, num_nodes=5)
```

## DST 구현의 핵심 패턴

### 1. 추상화 레이어 분리 (Seam 패턴)

DST가 작동하려면 프로덕션 코드가 처음부터 "교체 가능한 추상화"를 통해 시간, 네트워크, 디스크에 접근해야 한다:

```python
class Network:
    """프로덕션: 실제 TCP/UDP 사용. 테스트: 시뮬레이터에 연결"""
    def send(self, src: str, dst: str, msg: bytes) -> None: ...

class Clock:
    """프로덕션: time.monotonic(). 테스트: 시뮬레이터 가상 시계"""
    def now(self) -> float: ...
    def sleep(self, seconds: float) -> None: ...

class Storage:
    """프로덕션: fsync 호출. 테스트: 시뮬레이터 디스크"""
    def write(self, key: str, data: bytes) -> None: ...
    def read(self, key: str) -> bytes: ...
```

TigerBeetle과 FoundationDB는 이 패턴을 극단까지 밀어붙여, 시뮬레이터 모드에서는 소켓 시스템 콜 자체를 사용하지 않는다.

### 2. 불변성(Invariant) 명세

테스트의 핵심은 "무엇이 옳은가"를 코드로 표현하는 것이다:

```python
def check_all_invariants(nodes: dict, state_machine: dict):
    # 안전성: 동시에 활성 리더 ≤ 1
    assert_at_most_one_leader(nodes)
    # 활성도: 결국 리더가 선출됨
    assert_leader_eventually_elected(nodes, state_machine)
    # 선형화 가능성: 커밋된 항목은 절대 사라지지 않음
    assert_log_monotonicity(nodes)
    # 상태 일관성: 모든 복제본이 같은 커밋 인덱스까지 같은 로그를 가짐
    assert_replicated_state_machine_consistency(nodes)
```

### 3. 시간 가속

가상 시간을 사용하면 수년치 운영을 수 초 만에 시뮬레이션할 수 있다:

```python
# "10년치" 운영 = 10년 × 365일 × 86400초 = 315,360,000초
result = simulator.run(until=315_360_000.0)
# 실제 소요 시간: CPU 성능에 따라 수 분
```

## 주의사항과 팁

### 1. 모든 비결정성을 제거해야 한다

PRNG를 세심하게 사용해도 `HashMap`의 반복 순서, `HashSet`의 순서처럼 언어/라이브러리가 숨겨진 비결정성을 도입할 수 있다. Java의 `HashMap`은 JVM마다 반복 순서가 다를 수 있다. `TreeMap`(정렬 보장)이나 삽입 순서 보장 컬렉션을 써야 한다.

### 2. 현실적인 결함 모델

시뮬레이터가 현실을 얼마나 잘 모델링하느냐에 테스트 가치가 달려있다. 패킷 드롭, 중복, 재정렬, 지연, 노드 크래시, 디스크 오류 외에도:
- **Partial write**: 디스크에 부분적으로만 쓰여진 경우
- **Clock skew**: 각 노드의 시계가 조금씩 다른 경우
- **Process pause**: GC stop-the-world처럼 노드가 잠시 멈추는 경우

### 3. 버그 최소화(Shrinking)

버그를 발견한 seed에서 불필요한 이벤트를 제거하여 최소 재현 사례를 만드는 것이 중요하다. `hypothesis` 같은 property-based testing 프레임워크가 이 "shrinking"을 자동화한다.

### 4. 프로덕션 코드와의 갭

시뮬레이터가 실제 TCP, fsync, 멀티스레딩을 완벽히 모델링하지는 못한다. DST는 "논리적 버그"(프로토콜 위반, 상태 기계 오류)를 잡는 데 탁월하지만, OS 수준의 성능 문제나 메모리 오염 버그는 별도 도구(Valgrind, ThreadSanitizer)가 필요하다.

---

결정적 시뮬레이션 테스팅은 단순한 테스트 기법이 아니다. 분산 시스템을 설계하는 방식 자체를 바꾼다. 처음부터 "이 코드는 시뮬레이터에서도 실행 가능해야 한다"는 제약을 두면, 자연스럽게 추상화 레이어가 명확해지고, 사이드 이펙트가 통제되며, 코드 품질이 높아진다. FoundationDB와 TigerBeetle이 보여줬듯이, 이 투자는 프로덕션 사고 없는 수년간의 안정 운영으로 돌아온다.

## 참고 자료

- [Deterministic Simulation Testing — Martin Fowler](https://martinfowler.com/articles/deterministic-simulation-testing.html)
- [Simulation and Testing — FoundationDB Documentation](https://apple.github.io/foundationdb/testing.html)
- [Protocol-Aware DST — TigerBeetle Blog](https://tigerbeetle.com/blog/2026-08-20-protocol-aware-dst)
- [Deterministic Simulation Testing (video) — FoundationDB @ NSDI](https://de.slideshare.net/FoundationDB/deterministic-simulation-testing)
