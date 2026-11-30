---
layout: post
title: "Raft 합의 알고리즘 완전 정복: 분산 시스템에서 리더 선출과 로그 복제의 모든 것"
date: 2026-11-30
categories: [cs, computer-science]
tags: [raft, consensus, distributed-systems, leader-election, log-replication, fault-tolerance]
---

분산 시스템에서 여러 노드가 하나의 일관된 상태를 유지하려면 **합의 알고리즘(Consensus Algorithm)**이 필요합니다. 대표적인 합의 알고리즘인 Paxos는 이론적으로 강력하지만 이해하기 어렵기로 유명합니다. 이 한계를 극복하기 위해 Diego Ongaro와 John Ousterhout가 2014년 발표한 것이 바로 **Raft**입니다. "이해하기 쉬운 합의 알고리즘을 찾아서(In Search of an Understandable Consensus Algorithm)"라는 부제가 말해주듯, Raft는 Paxos보다 훨씬 명확하게 설계되었습니다.

## 왜 합의 알고리즘이 필요한가

분산 환경에서는 네트워크 장애, 노드 장애, 패킷 손실 등 다양한 문제가 발생합니다. 클라이언트가 여러 서버에 데이터를 쓸 때, 모든 서버가 동일한 순서로 동일한 데이터를 갖고 있어야 합니다. 이를 **복제 상태 머신(Replicated State Machine)** 모델이라고 합니다.

예를 들어 etcd, Consul, ZooKeeper 같은 분산 키-값 저장소가 대표적인 사례입니다. 이들은 클러스터 설정, 서비스 디스커버리, 분산 락 같은 중요한 역할을 합니다. 이때 모든 노드가 동일한 상태를 유지해야 하며, 과반수 이상의 노드가 살아있는 한 서비스가 중단되어서는 안 됩니다.

## Raft의 핵심 개념

Raft는 세 가지 핵심 문제를 명확히 분리해서 해결합니다.

### 1. 리더 선출 (Leader Election)

Raft는 클러스터 내의 모든 노드를 세 가지 역할 중 하나로 구분합니다:
- **리더(Leader)**: 클라이언트 요청을 받고 로그를 복제하는 주체
- **팔로워(Follower)**: 리더의 명령에 따르는 수동적 역할
- **후보자(Candidate)**: 리더 선출에 참여 중인 상태

노드들은 **임기(Term)**라는 단조 증가하는 번호로 시간을 관리합니다. 임기가 시작될 때 리더 선출이 일어나며, 임기마다 최대 한 명의 리더만 존재합니다.

**타임아웃 메커니즘**: 팔로워는 리더로부터 일정 시간(보통 150ms~300ms) 내에 하트비트를 받지 못하면, 자신을 후보자로 전환하고 새로운 선거를 시작합니다. 이 시간을 **선거 타임아웃(Election Timeout)**이라고 합니다.

### 2. 로그 복제 (Log Replication)

리더는 클라이언트로부터 요청을 받으면 자신의 로그에 항목을 추가하고, 팔로워들에게 `AppendEntries` RPC를 보내 복제를 요청합니다. 과반수 이상(N/2 + 1)의 노드가 로그 항목을 저장하면 **커밋(Committed)** 상태가 되고, 상태 머신에 적용됩니다.

### 3. 안전성 보장 (Safety)

Raft는 한 임기에 한 명의 리더만 허용하며, 리더는 항상 가장 최신의 커밋된 로그를 보유하고 있음을 보장합니다(**Leader Completeness**). 덕분에 로그 엔트리는 한 번 커밋되면 절대 덮어쓰이지 않습니다.

## 코드 예제 1: Go로 구현하는 Raft 노드 상태 머신

아래 코드는 Raft 노드의 기본 상태 전이와 타임아웃 처리를 간략하게 표현한 것입니다.

```go
package raft

import (
    "math/rand"
    "sync"
    "time"
)

type NodeState int

const (
    Follower  NodeState = iota
    Candidate
    Leader
)

type LogEntry struct {
    Term    int
    Command interface{}
}

type RaftNode struct {
    mu          sync.Mutex
    id          int
    state       NodeState
    currentTerm int
    votedFor    int
    log         []LogEntry
    commitIndex int
    lastApplied int
    peers       []int
    votes       int
    electionTimeout  time.Duration
    heartbeatInterval time.Duration
    lastHeartbeat time.Time
}

func NewRaftNode(id int, peers []int) *RaftNode {
    return &RaftNode{
        id:                id,
        state:             Follower,
        currentTerm:       0,
        votedFor:          -1,
        peers:             peers,
        electionTimeout:   randomTimeout(150, 300),
        heartbeatInterval: 50 * time.Millisecond,
        lastHeartbeat:     time.Now(),
    }
}

func randomTimeout(min, max int) time.Duration {
    return time.Duration(min+rand.Intn(max-min)) * time.Millisecond
}

// 선거 시작: 팔로워 → 후보자 전환
func (r *RaftNode) startElection() {
    r.mu.Lock()
    r.state = Candidate
    r.currentTerm++
    r.votedFor = r.id // 자신에게 투표
    r.votes = 1
    term := r.currentTerm
    r.mu.Unlock()

    // 다른 노드에게 투표 요청 전송 (실제 구현에서는 RPC 사용)
    for _, peer := range r.peers {
        go r.requestVote(peer, term)
    }
}

func (r *RaftNode) requestVote(peer, term int) {
    // RPC 호출 생략 (실제 구현에서는 gRPC/net/rpc 사용)
    // 응답으로 voteGranted를 받으면:
    r.mu.Lock()
    defer r.mu.Unlock()

    if r.state != Candidate || r.currentTerm != term {
        return
    }

    r.votes++
    // 과반수 이상이면 리더로 전환
    if r.votes > (len(r.peers)+1)/2 {
        r.becomeLeader()
    }
}

func (r *RaftNode) becomeLeader() {
    r.state = Leader
    // 하트비트 전송 시작
    go r.sendHeartbeats()
}

func (r *RaftNode) sendHeartbeats() {
    for r.state == Leader {
        for _, peer := range r.peers {
            go r.sendAppendEntries(peer)
        }
        time.Sleep(r.heartbeatInterval)
    }
}

func (r *RaftNode) sendAppendEntries(peer int) {
    // 실제 구현에서는 로그 항목을 포함한 RPC 전송
    _ = peer
}

// 하트비트 수신 처리
func (r *RaftNode) onReceiveHeartbeat(term int) {
    r.mu.Lock()
    defer r.mu.Unlock()

    if term >= r.currentTerm {
        r.currentTerm = term
        r.state = Follower
        r.lastHeartbeat = time.Now()
    }
}
```

이 코드에서 핵심은 임기(Term)를 단조 증가시키며, 더 높은 임기를 가진 노드의 요청을 우선시한다는 점입니다. 이를 통해 분할된 네트워크가 복구될 때 오래된 리더가 자동으로 팔로워로 전환됩니다.

## 코드 예제 2: Python으로 Raft 로그 복제 시뮬레이션

```python
from dataclasses import dataclass, field
from typing import List, Optional
from enum import Enum

class State(Enum):
    FOLLOWER = "follower"
    CANDIDATE = "candidate"
    LEADER = "leader"

@dataclass
class LogEntry:
    term: int
    command: str

@dataclass
class RaftLog:
    entries: List[LogEntry] = field(default_factory=list)
    commit_index: int = -1
    last_applied: int = -1

    def append(self, entry: LogEntry) -> int:
        self.entries.append(entry)
        return len(self.entries) - 1

    def get_last_log_info(self) -> tuple:
        if not self.entries:
            return 0, -1
        last = self.entries[-1]
        return last.term, len(self.entries) - 1

    def is_up_to_date(self, last_log_term: int, last_log_index: int) -> bool:
        """후보자의 로그가 자신의 로그보다 최신인지 확인 (안전성 보장)"""
        my_last_term, my_last_index = self.get_last_log_info()
        if last_log_term != my_last_term:
            return last_log_term > my_last_term
        return last_log_index >= my_last_index

    def append_entries(
        self,
        prev_log_index: int,
        prev_log_term: int,
        entries: List[LogEntry],
        leader_commit: int,
    ) -> bool:
        """리더의 AppendEntries RPC 처리"""
        # 일관성 검사
        if prev_log_index >= 0:
            if prev_log_index >= len(self.entries):
                return False
            if self.entries[prev_log_index].term != prev_log_term:
                # 충돌하는 항목 삭제
                self.entries = self.entries[:prev_log_index]
                return False

        # 새 항목 추가 (충돌 항목 덮어쓰기)
        insert_index = prev_log_index + 1
        for i, entry in enumerate(entries):
            idx = insert_index + i
            if idx < len(self.entries):
                if self.entries[idx].term != entry.term:
                    self.entries = self.entries[:idx]
                    self.entries.append(entry)
            else:
                self.entries.append(entry)

        # 커밋 인덱스 업데이트
        if leader_commit > self.commit_index:
            self.commit_index = min(leader_commit, len(self.entries) - 1)

        return True

    def apply_committed(self, state_machine: dict) -> List[str]:
        """커밋된 항목을 상태 머신에 적용"""
        applied = []
        while self.last_applied < self.commit_index:
            self.last_applied += 1
            cmd = self.entries[self.last_applied].command
            # 간단한 key=value 명령 처리
            if "=" in cmd:
                key, value = cmd.split("=", 1)
                state_machine[key.strip()] = value.strip()
                applied.append(f"Applied: {cmd}")
        return applied


# 시뮬레이션
def simulate_raft_log():
    log = RaftLog()
    state_machine = {}

    # 리더가 로그 항목 추가
    entries = [
        LogEntry(term=1, command="x = 1"),
        LogEntry(term=1, command="y = 2"),
        LogEntry(term=2, command="x = 10"),
    ]

    for entry in entries:
        log.append(entry)

    print(f"로그 항목 수: {len(log.entries)}")

    # AppendEntries 성공 시뮬레이션
    success = log.append_entries(
        prev_log_index=-1,
        prev_log_term=0,
        entries=entries,
        leader_commit=2,
    )

    print(f"AppendEntries 성공: {success}")
    print(f"커밋 인덱스: {log.commit_index}")

    # 상태 머신 적용
    results = log.apply_committed(state_machine)
    for r in results:
        print(r)
    print(f"최종 상태: {state_machine}")


if __name__ == "__main__":
    simulate_raft_log()
```

출력 결과:
```
로그 항목 수: 3
AppendEntries 성공: True
커밋 인덱스: 2
Applied: x = 1
Applied: y = 2
Applied: x = 10
최종 상태: {'x': '10', 'y': '2'}
```

## Raft가 처리하는 주요 장애 시나리오

### 리더 장애와 재선출

리더가 장애를 일으키면, 팔로워들은 선거 타임아웃 후 새로운 선거를 시작합니다. **투표 제한** 덕분에 최신 로그를 가진 노드만 리더가 될 수 있으므로, 커밋된 항목은 절대 소실되지 않습니다.

### 네트워크 분할 (Split Brain)

5노드 클러스터에서 네트워크가 3+2로 분할되면, 2 노드 쪽은 과반수를 채우지 못해 새로운 리더를 선출할 수 없습니다. 3 노드 쪽에서 새 리더가 선출되어 계속 작동합니다. 네트워크가 복구되면, 오래된 리더(임기가 낮음)는 새 리더의 하트비트를 받고 팔로워로 전환됩니다.

## 주의사항과 실전 팁

**1. 선거 타임아웃 조정**: 타임아웃이 너무 짧으면 불필요한 선거가 자주 발생하고, 너무 길면 장애 복구가 느립니다. 일반적으로 하트비트 간격의 10배 이상으로 설정하고, 각 노드마다 무작위 편차를 줍니다.

**2. 클러스터 멤버십 변경**: 노드를 동적으로 추가/제거하려면 **공동 합의(Joint Consensus)** 또는 **단일 서버 변경** 방식을 사용해야 합니다. 한 번에 한 노드씩 추가/제거하는 단일 서버 변경이 구현이 더 단순합니다.

**3. 로그 압축 (Snapshotting)**: 로그가 무한히 쌓이면 디스크와 메모리를 소모합니다. 주기적으로 현재 상태 머신을 스냅샷으로 저장하고 그 이전 로그를 삭제해야 합니다.

**4. 선형성 읽기**: 리더에게 읽기 요청을 보낼 때도 최신 커밋 상태를 반환하려면, 읽기 직전에 하트비트를 보내 현재 자신이 리더임을 확인해야 합니다(**ReadIndex** 또는 **Lease Read**).

**5. 실전 구현체 활용**: 처음부터 구현하기보다 `etcd/raft`, `hashicorp/raft`, `tikv/raft-rs` 같은 검증된 라이브러리를 활용하세요.

Raft는 명확한 설계와 충분한 문서화 덕분에 분산 시스템을 처음 배우는 개발자에게 최적의 출발점입니다. 개념을 이해했다면 Raft의 시각적 시뮬레이터(raft.github.io)로 실제 동작을 눈으로 확인해 보세요.

## 참고 자료
- [Raft 원본 논문 (Stanford)](https://www.scs.stanford.edu/~zyedidia/docs/papers/raft.pdf)
- [Raft 알고리즘 강의 노트 (Rutgers University)](https://people.cs.rutgers.edu/pxk/417/notes/raft.html)
- [TiKV Raft-rs 구현 (GitHub)](https://github.com/tikv/raft-rs)
- [Raft Consensus in Kudu (Cloudera Docs)](https://docs.cloudera.com/runtime/7.0.2/kudu-overview/topics/kudu-raft-consensus-algorithm.html)
