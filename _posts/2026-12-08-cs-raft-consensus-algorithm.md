---
layout: post
title: "Raft 합의 알고리즘 완전 정복: 분산 시스템에서 리더 선출과 로그 복제의 작동 원리"
date: 2026-12-08
categories: [cs, computer-science]
tags: [raft, consensus, distributed-systems, leader-election, log-replication, fault-tolerance]
---

분산 시스템에서 여러 노드가 동일한 상태를 유지하게 만드는 것은 본질적으로 어려운 문제다. 네트워크 지연, 노드 장애, 메시지 유실이 언제든 발생할 수 있는 환경에서 "모든 노드가 동일한 값에 동의한다"는 보장을 어떻게 만들 수 있을까? 이 문제를 해결하는 핵심이 **합의(Consensus) 알고리즘**이며, 그 중 Paxos와 함께 가장 널리 쓰이는 것이 **Raft**이다.

## Raft가 등장한 배경

Paxos는 Leslie Lamport가 1998년 논문으로 발표한 합의 알고리즘으로, 수학적으로 정확하지만 이해하기 매우 어렵다는 문제가 있었다. Diego Ongaro와 John Ousterhout는 2014년 USENIX ATC에서 발표한 논문 "In Search of an Understandable Consensus Algorithm"에서 Raft를 소개하며 "이해 가능성(Understandability)"을 설계 목표로 명시했다.

Raft는 Paxos와 동일한 수준의 안전성(Safety)을 보장하면서도, 구현자가 직관적으로 이해하고 올바르게 구현할 수 있도록 설계되어 있다. etcd, CockroachDB, TiKV, Consul 등 대부분의 현대적인 분산 시스템이 Raft를 채택했다.

## Raft의 핵심 개념

### 서버 상태(Server State)

Raft 클러스터의 모든 노드는 항상 다음 세 가지 상태 중 하나에 있다:

- **Leader(리더)**: 모든 클라이언트 요청을 처리하고, 로그 항목을 팔로워에게 복제한다. 클러스터 전체에서 최대 1개만 존재한다.
- **Follower(팔로워)**: 리더의 요청을 수동적으로 처리한다. 리더로부터 하트비트를 받지 못하면 Candidate가 된다.
- **Candidate(후보)**: 리더 선출에 참여하는 중간 상태이다. 팔로워가 리더로 직접 전환되지 않고 Candidate를 거친다.

### 임기(Term)

Raft는 시간을 **임기(Term)** 단위로 나눈다. 각 임기는 단조 증가하는 정수이며, 선거로 시작한다. 임기는 다음과 같은 역할을 한다:

- 과거 리더로부터 오는 오래된 메시지를 감지하는 논리적 시계 역할을 한다.
- 각 노드는 현재 임기 번호를 저장하고, 모든 통신 시 임기를 함께 전달한다.
- 자신의 임기보다 작은 임기를 가진 메시지는 무시한다.

### 리더 선출(Leader Election)

Raft의 리더 선출 과정은 다음과 같이 작동한다:

1. 팔로워가 `election timeout`(보통 150ms~300ms) 동안 리더의 하트비트를 받지 못하면 Candidate가 된다.
2. Candidate는 자신의 임기를 1 증가시키고, 자신에게 투표한 뒤 다른 모든 노드에게 `RequestVote` RPC를 보낸다.
3. 각 노드는 주어진 임기에 최대 1표만 투표한다(선착순, 단 로그 최신성 조건 충족 시).
4. 과반수의 투표(N/2+1)를 얻으면 리더가 된다.
5. 과반수를 얻지 못하고 타임아웃이 발생하면 임기를 증가시켜 다시 선거를 시작한다.

**스플릿 보트(Split Vote) 방지**: 각 팔로워의 election timeout을 무작위로 설정하여 동시에 여러 Candidate가 나타나는 상황을 최소화한다.

### 로그 복제(Log Replication)

리더가 선출된 후, 클라이언트 요청은 모두 리더를 통해 처리된다:

1. 클라이언트가 리더에게 명령을 보낸다.
2. 리더는 명령을 자신의 로그에 **미커밋(Uncommitted)** 항목으로 추가한다.
3. 리더는 `AppendEntries` RPC를 통해 모든 팔로워에게 해당 항목을 전달한다.
4. 과반수의 팔로워가 복제를 완료하면 리더는 해당 항목을 **커밋(Commit)**한다.
5. 리더는 커밋 사실을 팔로워들에게 알리고, 모든 노드가 항목을 상태 머신에 적용한다.

## 실제 구현 예제

### 예제 1: Raft 노드 상태와 선거 타이머 (Python)

```python
import threading
import random
import time
from enum import Enum

class NodeState(Enum):
    FOLLOWER = "follower"
    CANDIDATE = "candidate"
    LEADER = "leader"

class RaftNode:
    def __init__(self, node_id: int, peers: list):
        self.node_id = node_id
        self.peers = peers
        self.state = NodeState.FOLLOWER
        self.current_term = 0
        self.voted_for = None
        self.log = []  # [(term, command), ...]
        self.commit_index = -1
        self.last_applied = -1
        self.votes_received = set()
        self.lock = threading.Lock()
        self.election_timer = None
        self._reset_election_timer()

    def _election_timeout(self) -> float:
        # 150~300ms 사이의 무작위 타임아웃
        return random.uniform(0.15, 0.30)

    def _reset_election_timer(self):
        if self.election_timer:
            self.election_timer.cancel()
        self.election_timer = threading.Timer(
            self._election_timeout(),
            self._start_election
        )
        self.election_timer.daemon = True
        self.election_timer.start()

    def _start_election(self):
        with self.lock:
            self.state = NodeState.CANDIDATE
            self.current_term += 1
            self.voted_for = self.node_id
            self.votes_received = {self.node_id}
            print(f"[Node {self.node_id}] Starting election for term {self.current_term}")

        # 다른 노드들에게 RequestVote RPC 전송 (실제 환경에서는 네트워크 호출)
        last_log_index = len(self.log) - 1
        last_log_term = self.log[-1][0] if self.log else 0
        
        for peer in self.peers:
            self._send_request_vote(peer, last_log_index, last_log_term)
        
        self._reset_election_timer()

    def receive_vote(self, voter_id: int, term: int, granted: bool):
        with self.lock:
            if term > self.current_term:
                self.current_term = term
                self.state = NodeState.FOLLOWER
                return
            
            if self.state != NodeState.CANDIDATE:
                return
            
            if granted and term == self.current_term:
                self.votes_received.add(voter_id)
                total_nodes = len(self.peers) + 1
                # 과반수 투표 획득 시 리더로 전환
                if len(self.votes_received) > total_nodes // 2:
                    self._become_leader()

    def _become_leader(self):
        self.state = NodeState.LEADER
        if self.election_timer:
            self.election_timer.cancel()
        print(f"[Node {self.node_id}] Became LEADER for term {self.current_term}")
        self._send_heartbeats()

    def _send_heartbeats(self):
        if self.state != NodeState.LEADER:
            return
        # 주기적으로 빈 AppendEntries를 하트비트로 전송
        print(f"[Node {self.node_id}] Sending heartbeats to {self.peers}")
        threading.Timer(0.05, self._send_heartbeats).start()  # 50ms 주기

    def receive_append_entries(self, leader_term: int, leader_id: int,
                                prev_log_index: int, prev_log_term: int,
                                entries: list, leader_commit: int) -> bool:
        with self.lock:
            if leader_term < self.current_term:
                return False
            
            # 유효한 리더 메시지 → 팔로워 상태 유지
            self.current_term = leader_term
            self.state = NodeState.FOLLOWER
            self._reset_election_timer()
            
            # 로그 일관성 검사
            if prev_log_index >= 0:
                if len(self.log) <= prev_log_index:
                    return False
                if self.log[prev_log_index][0] != prev_log_term:
                    self.log = self.log[:prev_log_index]
                    return False
            
            # 새 항목 추가
            for i, entry in enumerate(entries):
                idx = prev_log_index + 1 + i
                if idx < len(self.log):
                    if self.log[idx][0] != entry[0]:
                        self.log = self.log[:idx]
                        self.log.append(entry)
                else:
                    self.log.append(entry)
            
            if leader_commit > self.commit_index:
                self.commit_index = min(leader_commit, len(self.log) - 1)
            
            return True

    def _send_request_vote(self, peer_id: int, last_log_index: int, last_log_term: int):
        # 실제 구현에서는 gRPC 또는 HTTP 호출
        pass
```

### 예제 2: 로그 복제와 커밋 추적 (Go)

```go
package raft

import (
    "sync"
    "sync/atomic"
)

type LogEntry struct {
    Term    int
    Command interface{}
}

type RaftLeader struct {
    mu          sync.Mutex
    log         []LogEntry
    commitIndex int32
    nextIndex   map[int]int  // peer → 다음에 보낼 로그 인덱스
    matchIndex  map[int]int  // peer → 복제 완료된 최고 인덱스
    peers       []int
    term        int
    applyCh     chan LogEntry
}

// AppendCommand: 리더가 클라이언트 명령을 받아 로그에 추가
func (r *RaftLeader) AppendCommand(command interface{}) (int, int) {
    r.mu.Lock()
    entry := LogEntry{
        Term:    r.term,
        Command: command,
    }
    r.log = append(r.log, entry)
    index := len(r.log) - 1
    r.mu.Unlock()

    // 비동기적으로 팔로워에게 복제 시작
    go r.replicateToAll(index)
    return index, r.term
}

// replicateToAll: 모든 팔로워에 AppendEntries 전송
func (r *RaftLeader) replicateToAll(upToIndex int) {
    var wg sync.WaitGroup
    successCount := int32(1) // 리더 자신은 항상 성공

    for _, peer := range r.peers {
        wg.Add(1)
        go func(peerID int) {
            defer wg.Done()
            if r.sendAppendEntries(peerID) {
                atomic.AddInt32(&successCount, 1)
                r.mu.Lock()
                r.matchIndex[peerID] = upToIndex
                r.nextIndex[peerID] = upToIndex + 1
                r.mu.Unlock()
            }
        }(peer)
    }
    wg.Wait()

    // 과반수 복제 완료 여부 확인
    r.mu.Lock()
    defer r.mu.Unlock()

    total := len(r.peers) + 1
    if int(successCount) > total/2 {
        // commitIndex 갱신 및 상태 머신에 적용
        for i := int(r.commitIndex) + 1; i <= upToIndex; i++ {
            if r.log[i].Term == r.term {
                atomic.StoreInt32(&r.commitIndex, int32(i))
                r.applyCh <- r.log[i]
            }
        }
    }
}

// findMajorityCommitIndex: N/2+1 이상이 복제한 최고 인덱스 계산
func (r *RaftLeader) findMajorityCommitIndex() int {
    r.mu.Lock()
    defer r.mu.Unlock()

    n := len(r.log) - 1
    for ; n > int(r.commitIndex); n-- {
        count := 1 // 리더 자신
        for _, peer := range r.peers {
            if r.matchIndex[peer] >= n {
                count++
            }
        }
        total := len(r.peers) + 1
        if count > total/2 && r.log[n].Term == r.term {
            return n
        }
    }
    return int(r.commitIndex)
}

func (r *RaftLeader) sendAppendEntries(peerID int) bool {
    // 실제 구현에서는 gRPC 호출
    return true
}
```

## 안전성 보장: Raft의 5가지 속성

Raft는 다음 다섯 가지 안전성 속성을 보장한다:

1. **Election Safety**: 주어진 임기에 최대 1명의 리더만 선출된다.
2. **Leader Append-Only**: 리더는 자신의 로그에만 항목을 추가하며, 덮어쓰거나 삭제하지 않는다.
3. **Log Matching**: 두 로그가 같은 인덱스와 같은 임기의 항목을 가진다면, 해당 인덱스까지의 모든 항목이 동일하다.
4. **Leader Completeness**: 주어진 임기에 커밋된 항목은 이후 모든 임기의 리더 로그에 반드시 포함된다.
5. **State Machine Safety**: 모든 서버가 동일한 인덱스에 동일한 항목을 상태 머신에 적용한다.

## 로그 압축(Log Compaction)과 스냅샷

Raft 로그는 시간이 지날수록 무한히 늘어난다. 실제 시스템에서는 **스냅샷(Snapshot)** 메커니즘으로 이를 해결한다:

- 노드는 현재 상태 머신의 스냅샷을 찍고, 해당 시점까지의 로그를 삭제한다.
- 새로 참여한 노드 또는 너무 뒤처진 노드에게는 `InstallSnapshot` RPC로 스냅샷을 전송한다.
- etcd의 경우 기본적으로 로그 항목이 10,000개를 초과하면 자동으로 스냅샷을 생성한다.

## 클러스터 멤버십 변경

운영 중 노드를 추가/제거하는 것은 까다로운 문제다. Raft는 **Joint Consensus(공동 합의)** 방식을 사용한다:

1. `C_old,new` 설정을 로그에 추가하고 커밋한다. 이 기간 동안 과반수는 구 클러스터와 신 클러스터 모두에서 필요하다.
2. `C_old,new`가 커밋되면 `C_new` 설정을 로그에 추가한다.
3. `C_new`가 커밋되면 멤버십 변경이 완료된다.

## 주의사항과 운영 팁

**타임아웃 설정의 중요성**
- `broadcastTime << electionTimeout << MTBF` 조건을 만족해야 한다.
- 네트워크 왕복 시간(RTT)이 1~5ms라면 election timeout은 150~300ms가 적절하다.
- heartbeat 간격은 election timeout의 1/10 이하로 설정한다.

**선형성(Linearizability) 보장**
- 클라이언트 재시도 시 중복 명령 적용을 방지하기 위해 세션 기반 중복 제거가 필요하다.
- 읽기 요청은 리더에서만 처리하되, 임기 확인(`ReadIndex`)이나 임대(Lease) 메커니즘을 사용해야 한다.

**Raft vs Paxos**
- Raft는 리더 중심 설계로 단순하지만, 리더 병목이 발생할 수 있다.
- Multi-Paxos는 더 유연하지만 구현 복잡도가 높다.
- 성능이 중요한 금융 시스템에서는 Paxos 변형이, 안정성과 운영 편의성이 중요한 경우에는 Raft가 선호된다.

## 참고 자료

- [In Search of an Understandable Consensus Algorithm (USENIX ATC 2014)](https://www.cs.bu.edu/~jappavoo/Resources/451/papers/raft-atc14.pdf)
- [Raft Algorithm - Wikipedia](https://en.wikipedia.org/wiki/Raft_(algorithm))
- [The Raft Consensus Algorithm (Extended Version)](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf)
- [etcd Raft Library](https://pkg.go.dev/go.etcd.io/etcd/raft/v3)
