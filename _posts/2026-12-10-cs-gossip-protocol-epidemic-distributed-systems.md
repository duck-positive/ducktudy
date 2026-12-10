---
layout: post
title: "가십 프로토콜 완전 정복: 소문처럼 퍼지는 분산 시스템 정보 전파의 수학과 구현"
date: 2026-12-10
categories: [cs, computer-science]
tags: [distributed-systems, gossip-protocol, epidemic-algorithm, cassandra, redis-cluster, consul, membership, anti-entropy]
---

전교생 천 명에게 소식을 전달하는 가장 빠른 방법은 무엇일까요? 한 명씩 직접 전달하면 선형 시간이 걸립니다. 하지만 한 명에게 알려주고, 그 사람이 또 두 명에게 알려주고, 그 두 명이 각각 두 명에게 알려주면 로그 시간 만에 전교생이 압니다. 이것이 **가십 프로토콜(Gossip Protocol)**의 직관입니다. Apache Cassandra, Redis Cluster, HashiCorp Consul, Amazon S3 등 현대 분산 시스템의 핵심 메커니즘입니다.

## 가십 프로토콜이란?

가십 프로토콜은 **전염병 알고리즘(Epidemic Algorithm)**이라고도 불립니다. 1987년 Demers et al.의 논문 *"Epidemic Algorithms for Replicated Database Maintenance"*에서 처음 체계화되었습니다. 이름처럼 정보가 전염병이 퍼지듯 확산됩니다:

- 각 노드는 주기적으로 랜덤하게 소수의 이웃 노드를 선택
- 선택된 이웃에게 자신이 아는 정보를 공유(push) 또는 이웃의 정보를 요청(pull)
- 이 과정이 반복되면서 전체 클러스터에 정보가 퍼짐

### 핵심 특성

가십 프로토콜이 주목받는 이유는 세 가지 특성 때문입니다:

1. **확장성(Scalability)**: O(log N) 라운드 만에 N개 노드 전체에 정보 전파
2. **내결함성(Fault Tolerance)**: 일부 노드가 죽어도 정보 전파가 계속됨
3. **탈중앙화(Decentralization)**: 단일 협조자나 중앙 서버 불필요

## 가십의 수학적 토대

### 전염병 모델(SIR Model)

가십 프로토콜은 역학(疫學)의 SIR 모델과 같은 수학적 기반을 공유합니다:

- **Susceptible(S)**: 아직 정보를 모르는 노드
- **Infected(I)**: 정보를 알고 있으며 전파 중인 노드
- **Removed(R)**: 정보를 알지만 더 이상 전파하지 않는 노드

단순 Push 가십 모델의 경우, t번째 라운드 후 감염된 노드 비율 `p(t)`는:

```
p(t+1) = p(t) + p(t) * (1 - p(t)) * fanout / N
```

여기서 fanout은 각 라운드에서 연락하는 이웃 수입니다. fanout = O(log N)이면 O(log N) 라운드 후 모든 노드가 감염됩니다.

### 수렴 보장

이 모델에서 중요한 관찰:
- **기대 전파 시간**: O(log N) 라운드
- **전파 실패 확률**: 지수적으로 감소 (N이 클수록 더욱 신뢰적)
- **메시지 복잡도**: 각 라운드에서 O(N log N) 메시지 (각 노드가 fanout만큼 전송)

## 세 가지 가십 패턴

### 1. Push 가십

정보를 가진 노드가 능동적으로 이웃에게 밀어넣는 방식:

```python
import random
import time
from dataclasses import dataclass, field
from typing import Dict, Set, List, Optional
from copy import deepcopy

@dataclass
class NodeState:
    node_id: str
    version: int = 0
    is_alive: bool = True
    data: Dict = field(default_factory=dict)

class GossipNode:
    """Push 가십 프로토콜 구현"""
    
    def __init__(self, node_id: str, all_nodes: List['GossipNode'], fanout: int = 2):
        self.node_id = node_id
        self.all_nodes = all_nodes
        self.fanout = fanout
        # 클러스터 멤버십 테이블: node_id -> (버전, 상태)
        self.membership: Dict[str, NodeState] = {
            node_id: NodeState(node_id=node_id, version=1)
        }
        self.round = 0
    
    def update_local_state(self, key: str, value):
        """로컬 상태 업데이트"""
        local = self.membership[self.node_id]
        local.version += 1
        local.data[key] = value
    
    def get_peers(self) -> List['GossipNode']:
        """랜덤하게 fanout만큼 피어 선택 (자기 자신 제외)"""
        candidates = [n for n in self.all_nodes if n.node_id != self.node_id]
        return random.sample(candidates, min(self.fanout, len(candidates)))
    
    def push_gossip(self):
        """현재 멤버십 테이블을 랜덤 피어에게 전송"""
        self.round += 1
        peers = self.get_peers()
        for peer in peers:
            peer.receive_gossip(deepcopy(self.membership), self.node_id)
    
    def receive_gossip(self, remote_membership: Dict[str, NodeState], from_id: str):
        """수신된 멤버십 테이블로 로컬 상태 업데이트"""
        for node_id, remote_state in remote_membership.items():
            if node_id not in self.membership:
                self.membership[node_id] = remote_state
                print(f"[{self.node_id}] ← [{from_id}]: 새 노드 발견 {node_id}")
            elif remote_state.version > self.membership[node_id].version:
                self.membership[node_id] = remote_state
                print(f"[{self.node_id}] ← [{from_id}]: {node_id} 상태 업데이트 v{remote_state.version}")
    
    def convergence_ratio(self, source_node_id: str) -> float:
        """source_node의 최신 정보를 아는 비율"""
        source_version = None
        for node in self.all_nodes:
            if node.node_id == source_node_id:
                source_version = node.membership[source_node_id].version
                break
        if source_version is None:
            return 0.0
        
        known = sum(
            1 for node in self.all_nodes
            if source_node_id in node.membership
            and node.membership[source_node_id].version >= source_version
        )
        return known / len(self.all_nodes)


# 시뮬레이션: 10개 노드, 한 노드에서 정보 발생
nodes = [GossipNode(f"node-{i}", [], fanout=2) for i in range(10)]
for n in nodes:
    n.all_nodes = nodes  # 순환 참조 설정

# 노드-0에서 새 정보 발생
nodes[0].update_local_state("leader", "node-0")
nodes[0].update_local_state("term", 42)

print("=== 가십 전파 시뮬레이션 ===\n")
for round_num in range(1, 8):
    print(f"--- Round {round_num} ---")
    for node in nodes:
        node.push_gossip()
    ratio = nodes[0].convergence_ratio("node-0")
    known_count = sum(
        1 for n in nodes
        if "node-0" in n.membership and "leader" in n.membership["node-0"].data
    )
    print(f"수렴률: {known_count}/{len(nodes)} 노드가 최신 정보 보유\n")
```

### 2. Pull 가십

정보가 없는 노드가 능동적으로 이웃에게 요청하는 방식입니다. 초기에는 Push가 빠르지만, 거의 모든 노드가 감염된 마지막 단계에서는 Pull이 더 효율적입니다:

```python
class PullGossipNode(GossipNode):
    """Pull 가십 - 무작위 피어에게 상태를 요청"""
    
    def pull_gossip(self):
        """랜덤 피어에게 최신 멤버십 정보를 요청"""
        peers = self.get_peers()
        for peer in peers:
            # 피어의 멤버십 테이블을 가져와 머지
            remote = deepcopy(peer.membership)
            self.receive_gossip(remote, peer.node_id)
            
            # 피어도 나의 정보로 업데이트 (Push-Pull)
            peer.receive_gossip(deepcopy(self.membership), self.node_id)
```

### 3. Push-Pull (Anti-Entropy) 가십

가장 흔히 쓰이는 방식으로, 두 노드가 서로의 상태를 교환하고 차이를 동기화합니다. Cassandra의 Anti-Entropy Repair가 이 방식입니다.

## 실제 활용 사례와 구현

### Apache Cassandra의 가십

Cassandra는 가십을 사용해:
1. **멤버십(Membership)**: 어떤 노드가 살아있는지
2. **상태(State)**: 각 노드의 토큰 범위, 로드, 버전 등
3. **스키마(Schema)**: 데이터 구조 변경 전파

```python
from enum import Enum
from time import time

class NodeStatus(Enum):
    NORMAL = "NORMAL"
    LEAVING = "LEAVING"
    LEFT = "LEFT"
    JOINING = "JOINING"
    BOOTSTRAPPING = "BOOTSTRAPPING"

@dataclass  
class HeartbeatState:
    generation: int  # 노드 재시작 횟수 (단조 증가)
    version: int     # 각 generation 내 버전
    
    def is_newer(self, other: 'HeartbeatState') -> bool:
        if self.generation != other.generation:
            return self.generation > other.generation
        return self.version > other.version

@dataclass
class EndpointState:
    heartbeat: HeartbeatState
    status: NodeStatus = NodeStatus.NORMAL
    tokens: List[int] = field(default_factory=list)  # 가상 노드 토큰
    load: float = 0.0
    schema_version: str = ""

class CassandraStyleGossip:
    """Cassandra 스타일 가십 (단순화)"""
    
    GOSSIP_INTERVAL_MS = 1000  # 1초마다 가십
    
    def __init__(self, node_id: str):
        self.node_id = node_id
        self.generation = int(time())  # 재시작마다 증가
        self.endpoint_state_map: Dict[str, EndpointState] = {
            node_id: EndpointState(
                heartbeat=HeartbeatState(generation=self.generation, version=0),
                status=NodeStatus.NORMAL
            )
        }
    
    def do_gossip_round(self, peers: List['CassandraStyleGossip']):
        """한 라운드의 가십 실행"""
        # 1. 로컬 하트비트 증가
        local = self.endpoint_state_map[self.node_id]
        local.heartbeat.version += 1
        
        # 2. 세 종류의 피어 선택 (Cassandra 실제 방식)
        targets = self._select_gossip_targets(peers)
        
        for target in targets:
            # SYN: 내가 가진 각 엔드포인트의 (generation, version) 전송
            syn = {
                ep_id: (state.heartbeat.generation, state.heartbeat.version)
                for ep_id, state in self.endpoint_state_map.items()
            }
            # ACK: 대상이 더 오래된 엔드포인트만 선별해서 응답
            ack = target.handle_syn(syn)
            # 받은 최신 상태로 업데이트
            self.handle_ack(ack)
    
    def _select_gossip_targets(self, peers: List['CassandraStyleGossip']):
        """
        Cassandra는 1개의 살아있는 노드 + 1개의 시드 노드 +
        확률적으로 1개의 비활성 노드를 선택
        """
        return random.sample(peers, min(2, len(peers)))
    
    def handle_syn(self, syn: Dict[str, tuple]) -> Dict[str, EndpointState]:
        """SYN 처리: 더 최신 정보를 ACK로 반환"""
        ack = {}
        for ep_id, (gen, ver) in syn.items():
            if ep_id in self.endpoint_state_map:
                local_state = self.endpoint_state_map[ep_id]
                local_hb = local_state.heartbeat
                # 상대방이 더 오래된 정보를 가지면 최신 상태 전송
                if local_hb.generation > gen or (local_hb.generation == gen and local_hb.version > ver):
                    ack[ep_id] = deepcopy(local_state)
        return ack
    
    def handle_ack(self, ack: Dict[str, EndpointState]):
        """ACK 처리: 받은 최신 상태로 로컬 업데이트"""
        for ep_id, remote_state in ack.items():
            if ep_id not in self.endpoint_state_map:
                self.endpoint_state_map[ep_id] = remote_state
            else:
                local = self.endpoint_state_map[ep_id]
                if remote_state.heartbeat.is_newer(local.heartbeat):
                    self.endpoint_state_map[ep_id] = remote_state
```

### Redis Cluster의 가십

Redis Cluster는 가십으로 클러스터 멤버십과 슬롯 할당을 전파합니다. 각 노드는 다른 노드에게 `PING`을 보내고, `PONG`으로 클러스터 상태를 교환합니다:

```python
# Redis Cluster 가십 패킷 구조 (단순화)
@dataclass
class ClusterGossipSection:
    node_name: str       # 40바이트 노드 이름
    ping_sent: int       # 마지막 PING 전송 시간 (Unix ms)
    pong_recv: int       # 마지막 PONG 수신 시간 (Unix ms)
    ip: str              # 노드 IP
    port: int            # 노드 포트
    flags: int           # 상태 플래그 (FAIL, PFAIL 등)

@dataclass
class ClusterMsg:
    # 헤더
    type: str            # PING, PONG, MEET, FAIL 등
    sender_name: str
    slots: bytes         # 2048바이트 슬롯 비트맵
    myip: str
    myport: int
    # 가십 섹션 (랜덤 선택한 노드들의 상태)
    gossip: List[ClusterGossipSection]

# 장애 감지: PFAIL → FAIL 승격
# 하나의 노드가 NODE_TIMEOUT 이내 응답 없음 → PFAIL(가능한 장애)
# 과반수 노드가 PFAIL 보고 → FAIL(확정 장애) → 클러스터 전파
```

## 가십의 장애 감지 패턴

### Phi Accrual Failure Detector

Cassandra와 Akka는 단순한 타임아웃 대신 **Phi Accrual Failure Detector**를 사용합니다:

```python
import math
from collections import deque

class PhiAccrualFailureDetector:
    """
    하트비트 도착 간격의 통계를 사용해 
    노드 장애 의심 정도(phi)를 연속값으로 계산
    """
    
    def __init__(self, threshold: float = 8.0, window_size: int = 100):
        self.threshold = threshold  # phi > threshold → 장애로 판단
        self.window_size = window_size
        self.intervals: deque = deque(maxlen=window_size)
        self.last_heartbeat: Optional[float] = None
    
    def heartbeat(self, timestamp: float):
        if self.last_heartbeat is not None:
            interval = timestamp - self.last_heartbeat
            self.intervals.append(interval)
        self.last_heartbeat = timestamp
    
    def phi(self, now: float) -> float:
        """현재 시각 기준 phi 값 계산 (클수록 장애 의심)"""
        if not self.intervals or self.last_heartbeat is None:
            return 0.0
        
        t = now - self.last_heartbeat
        mean = sum(self.intervals) / len(self.intervals)
        variance = sum((x - mean) ** 2 for x in self.intervals) / len(self.intervals)
        std = math.sqrt(variance) if variance > 0 else 1.0
        
        # 정규분포 기반 누적 분포 함수
        y = (t - mean) / std
        # 로그 스케일로 phi 계산 (수치 안정성)
        phi = -math.log10(1 - self._normal_cdf(y))
        return phi
    
    def _normal_cdf(self, x: float) -> float:
        return 0.5 * (1 + math.erf(x / math.sqrt(2)))
    
    def is_available(self, now: float) -> bool:
        return self.phi(now) < self.threshold


# 사용 예
detector = PhiAccrualFailureDetector(threshold=8.0)
# 정상 하트비트 (1초 간격)
t = 0.0
for _ in range(50):
    detector.heartbeat(t)
    t += 1.0 + random.gauss(0, 0.05)  # 약간의 지터

# 50초 동안 하트비트 없음
print(f"phi after 1s silence: {detector.phi(t + 1):.2f}")   # ~1
print(f"phi after 5s silence: {detector.phi(t + 5):.2f}")   # ~8 (장애 임계값)
print(f"phi after 10s silence: {detector.phi(t + 10):.2f}") # ~15
```

## 주의사항과 성능 튜닝

### 1. Fanout과 수렴 속도의 트레이드오프

fanout이 클수록 빠르게 수렴하지만 네트워크 트래픽이 증가합니다. 실제로는 fanout = 2~3이 대부분의 경우 충분합니다. 1000노드 클러스터에서 fanout=3이면 약 7라운드(7초) 만에 99.9% 수렴합니다.

```
수렴 라운드 수 ≈ log(N) / log(fanout)
1000개 노드, fanout=3: log(1000)/log(3) ≈ 6.3 라운드
```

### 2. 메시지 크기 제한

Cassandra는 가십 메시지를 최대 1MB로 제한하고, 큰 상태는 별도 채널로 전송합니다. 멤버십 테이블이 클 경우 **델타 가십(Delta Gossip)** — 전체 상태 대신 변경분만 전송 — 을 고려하세요.

### 3. 네트워크 토폴로지 인식

전통적 가십은 네트워크 토폴로지를 무시하고 랜덤 피어를 선택합니다. 데이터센터를 넘나드는 불필요한 가십을 줄이려면, **가중치 있는 피어 선택** — 같은 랙/DC 내 피어에 높은 가중치 — 을 적용하세요. Cassandra의 `prefer_local` 옵션이 이를 구현합니다.

### 4. 가십 폭풍(Gossip Storm) 방지

토폴로지 변경(노드 추가/제거) 시 가십이 급격히 증가합니다. **지수 백오프** 또는 **가십 주기의 랜덤 지터**를 추가해 동기화를 방지하세요.

### 5. SWIM 프로토콜

Cassandra 3.0+부터는 순수 가십 대신 **SWIM(Scalable Weakly-consistent Infection-style process group Membership)** 프로토콜을 채택했습니다. SWIM은 가십의 O(log N) 수렴을 유지하면서 장애 감지 정확도를 높이고, 가십 트래픽을 애플리케이션 메시지에 편승(piggybacking)시켜 오버헤드를 줄입니다.

## 정리

가십 프로토콜은 중앙 집중 없이 O(log N) 시간 복잡도로 정보를 전파하는 우아한 알고리즘입니다. Cassandra의 클러스터 멤버십, Redis Cluster의 슬롯 전파, Consul의 헬스체크, Kubernetes Cilium의 네트워크 정책 전파 등에 쓰입니다. 단순히 "랜덤하게 이웃에게 말한다"는 아이디어 뒤에는 역학(疫學)과 확률론의 탄탄한 수학이 있으며, 그 덕분에 수천 노드 클러스터에서도 견고하게 동작합니다.

## 참고 자료
- [Epidemic Algorithms for Replicated Database Maintenance (Demers et al., 1987)](https://www.cs.cornell.edu/home/rvr/papers/flowgossip.pdf)
- [SWIM: Scalable Weakly-consistent Infection-style Membership Protocol](https://www.cs.cornell.edu/projects/Quicksilver/public_pdfs/SWIM.pdf)
- [Apache Cassandra Gossip 공식 문서](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)
- [Redis Cluster 사양 (가십 섹션)](https://redis.io/docs/reference/cluster-spec/)
