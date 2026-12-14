---
layout: post
title: "HotStuff: 선형 통신 복잡도 BFT 합의 알고리즘 심층 분석"
date: 2026-12-14
categories: [cs, computer-science]
tags: [consensus, bft, distributed-systems, blockchain, hotstuff, fault-tolerance]
---

## 비잔틴 장애 허용(BFT) 합의란?

분산 시스템에서 **합의(Consensus)**란 여러 노드가 하나의 값에 동의하는 과정입니다. 여기서 단순한 충돌(crash)뿐 아니라 **비잔틴 장애(Byzantine Fault)**, 즉 노드가 악의적으로 거짓 메시지를 보내거나 불일치하는 응답을 돌려주는 상황까지 견디는 프로토콜을 **BFT(Byzantine Fault Tolerant)** 합의라고 합니다.

BFT 합의의 핵심 조건:
- **Safety**: 올바른 노드들은 절대 서로 다른 값에 합의하지 않는다
- **Liveness**: 결국 어떤 값에 합의에 도달한다
- `n ≥ 3f + 1`이어야 `f`개의 비잔틴 노드를 허용할 수 있다

---

## 기존 PBFT의 문제점

**PBFT(Practical Byzantine Fault Tolerance, 1999)**는 최초의 실용적 BFT 프로토콜이지만 두 가지 중요한 성능 병목이 있습니다.

### O(n²) 통신 복잡도

PBFT의 normal case에서 한 번의 합의는 3-phase(Pre-Prepare → Prepare → Commit)로 이루어지며, Prepare와 Commit 단계에서 모든 노드가 모든 노드에게 메시지를 보냅니다.

```
Prepare 단계: 각 노드가 n-1개 노드에게 메시지 전송
              총 메시지: O(n²)

Commit  단계: 각 노드가 n-1개 노드에게 메시지 전송
              총 메시지: O(n²)
```

n=100이면 약 10,000개, n=1000이면 100만 개의 메시지가 필요합니다.

### O(n³) View Change 복잡도

리더(Primary)가 장애나면 발생하는 뷰 체인지(View Change)에서 PBFT는 `O(n³)` 메시지가 필요합니다. 대규모 클러스터에서 리더 교체 비용이 매우 큽니다.

---

## HotStuff의 핵심 혁신

HotStuff(2018, Maofan Yin, Dahlia Malkhi et al.)는 **쿼럼 인증서(QC, Quorum Certificate)**라는 개념을 도입하여 통신 복잡도를 O(n)으로 줄입니다.

### 쿼럼 인증서(QC)

QC는 `2f+1`개 노드의 서명을 하나의 집계 서명(Aggregate Signature)으로 압축한 것입니다. 임계값 서명(BLS Threshold Signature) 등의 암호학적 기법을 사용합니다.

```
기존 PBFT: 각 노드가 (2f+1)개의 개별 서명 메시지를 모아야 함
           → 전체 O(n²) 통신

HotStuff:  리더 하나가 서명을 수집 → QC 생성 → 모든 노드에게 전파
           → 전체 O(n) 통신
```

### Star 토폴로지

HotStuff에서 모든 메시지는 리더를 통해 흐릅니다. 복제자(replica)는 리더에게만 메시지를 보내고, 리더가 QC를 만들어 모두에게 브로드캐스트합니다. 복제자-복제자 직접 통신이 없습니다.

```
         Replica 1 ──▶│
         Replica 2 ──▶│  Leader  ──(QC 브로드캐스트)──▶ 모든 Replica
         Replica N ──▶│
```

---

## HotStuff 프로토콜 단계

HotStuff는 Basic HotStuff와 Chained HotStuff 두 가지 변형이 있습니다.

### Basic HotStuff: 4단계

```
Phase 1: PREPARE
  - 리더: 새 블록(proposal) 전파
  - 복제자: prepare vote 서명 → 리더에게 전송
  - 리더: 2f+1개 vote 수집 → prepareQC 생성

Phase 2: PRE-COMMIT
  - 리더: prepareQC 전파
  - 복제자: pre-commit vote → 리더에게 전송
  - 리더: 2f+1개 vote → precommitQC 생성

Phase 3: COMMIT
  - 리더: precommitQC 전파
  - 복제자: commit vote → 리더에게 전송
  - 리더: 2f+1개 vote → commitQC 생성

Phase 4: DECIDE
  - 리더: commitQC 전파 → 모든 노드 블록 커밋
```

각 단계가 `O(n)` 통신이므로 전체 합의 비용은 `O(n)`입니다.

### Safety 보장: Lock 메커니즘

HotStuff의 안전성은 **locked QC** 개념으로 보장됩니다.

- 각 노드는 현재까지 수신한 가장 높은 `precommitQC`를 `lockedQC`로 저장
- 새 리더의 proposal을 투표할 때, `lockedQC.view ≤ proposal.view` 조건 검사
- 이 단조성(monotonicity)이 두 올바른 노드가 서로 다른 값에 커밋하는 것을 방지

---

## 실제 구현 예제 1: HotStuff 메시지 구조 (Python)

```python
import hashlib
import time
from dataclasses import dataclass, field
from enum import Enum
from typing import Optional, List, Dict, Set
import json

class MsgType(Enum):
    NEW_VIEW    = "NEW_VIEW"
    PREPARE     = "PREPARE"
    PREPARE_VOTE= "PREPARE_VOTE"
    PRE_COMMIT  = "PRE_COMMIT"
    PC_VOTE     = "PC_VOTE"
    COMMIT      = "COMMIT"
    COMMIT_VOTE = "COMMIT_VOTE"
    DECIDE      = "DECIDE"

@dataclass
class Block:
    view: int
    parent_hash: str
    payload: str
    proposer_id: int
    timestamp: float = field(default_factory=time.time)

    def hash(self) -> str:
        content = f"{self.view}:{self.parent_hash}:{self.payload}:{self.proposer_id}"
        return hashlib.sha256(content.encode()).hexdigest()[:16]

@dataclass
class QC:
    """쿼럼 인증서: 2f+1개 서명의 집계"""
    view: int
    block_hash: str
    phase: str
    signatures: Dict[int, str]  # {replica_id: signature}

    @classmethod
    def empty(cls) -> "QC":
        return cls(view=0, block_hash="genesis", phase="PREPARE", signatures={})

    def __repr__(self):
        return f"QC(view={self.view}, phase={self.phase}, sigs={len(self.signatures)})"

@dataclass
class HotStuffMessage:
    type: MsgType
    view: int
    sender: int
    block: Optional[Block] = None
    justify: Optional[QC] = None   # 이전 단계 QC
    signature: str = ""            # 간소화: 실제는 BLS/ECDSA

    def sign(self, private_key: str) -> "HotStuffMessage":
        content = f"{self.type.value}:{self.view}:{self.sender}"
        if self.block:
            content += f":{self.block.hash()}"
        self.signature = hashlib.sha256(
            f"{private_key}:{content}".encode()
        ).hexdigest()[:16]
        return self

class HotStuffReplica:
    """HotStuff 복제자 (단순화된 구현)"""

    def __init__(self, node_id: int, n: int, f: int):
        self.id = node_id
        self.n = n
        self.f = f
        self.quorum = 2 * f + 1  # 쿼럼 크기

        self.view = 1
        self.phase = "PREPARE"
        self.locked_qc: QC = QC.empty()
        self.prepare_qc: QC = QC.empty()

        self.vote_pool: Dict[str, Dict[int, str]] = {}  # {phase_view: {id: sig}}
        self.committed_blocks: List[Block] = []

        self._private_key = f"privkey_{node_id}"  # 간소화

    def is_leader(self) -> bool:
        # Round-robin 리더 선출
        return self.id == (self.view % self.n)

    def on_receive_new_view(self, msg: HotStuffMessage) -> Optional[HotStuffMessage]:
        """리더: NEW_VIEW 메시지를 수신하여 PREPARE 단계 시작"""
        if not self.is_leader():
            return None

        # 2f+1개 NEW_VIEW 수신 후 highest QC 선택
        # (간소화: 즉시 PREPARE 전송)
        new_block = Block(
            view=self.view,
            parent_hash=self.prepare_qc.block_hash,
            payload=f"txs_view_{self.view}",
            proposer_id=self.id
        )

        prepare_msg = HotStuffMessage(
            type=MsgType.PREPARE,
            view=self.view,
            sender=self.id,
            block=new_block,
            justify=self.prepare_qc  # 가장 높은 prepareQC 첨부
        ).sign(self._private_key)

        print(f"  [리더 {self.id}] PREPARE 전파: 블록 {new_block.hash()}")
        return prepare_msg

    def on_receive_prepare(self, msg: HotStuffMessage) -> Optional[HotStuffMessage]:
        """복제자: PREPARE 메시지 수신 → 투표 여부 결정"""
        if msg.block is None or msg.justify is None:
            return None

        # Safety 조건: justify.view >= lockedQC.view
        if msg.justify.view < self.locked_qc.view:
            print(f"  [노드 {self.id}] PREPARE 거부: justify.view={msg.justify.view} < locked={self.locked_qc.view}")
            return None

        # Liveness 조건 (HighQC 확인)
        # 간소화: 항상 투표
        vote = HotStuffMessage(
            type=MsgType.PREPARE_VOTE,
            view=self.view,
            sender=self.id,
            block=msg.block
        ).sign(self._private_key)

        print(f"  [노드 {self.id}] PREPARE_VOTE 전송")
        return vote

    def collect_vote(self, phase: str, view: int, sender: int, sig: str) -> Optional[QC]:
        """리더: 투표 수집 → 쿼럼 도달 시 QC 반환"""
        key = f"{phase}:{view}"
        if key not in self.vote_pool:
            self.vote_pool[key] = {}
        self.vote_pool[key][sender] = sig

        if len(self.vote_pool[key]) >= self.quorum:
            block_hash = f"block_view_{view}"  # 간소화
            qc = QC(view=view, block_hash=block_hash,
                    phase=phase, signatures=dict(self.vote_pool[key]))
            print(f"  [리더 {self.id}] {phase} QC 생성: {len(qc.signatures)}개 서명")
            return qc
        return None

    def commit(self, block: Block):
        self.committed_blocks.append(block)
        print(f"  [노드 {self.id}] ✅ 블록 커밋: view={block.view}, payload={block.payload}")

def simulate_hotstuff():
    """3f+1=4 노드 (f=1) HotStuff 시뮬레이션"""
    n, f = 4, 1
    print(f"=== HotStuff 합의 시뮬레이션 (n={n}, f={f}) ===\n")

    replicas = [HotStuffReplica(i, n, f) for i in range(n)]
    leader = replicas[1 % n]  # view=1의 리더

    print(f"[View 1] 리더: 노드 {leader.id}\n")

    # Phase 1: PREPARE
    print("--- Phase 1: PREPARE ---")
    dummy_new_view = HotStuffMessage(type=MsgType.NEW_VIEW, view=1, sender=0)
    prepare_msg = leader.on_receive_new_view(dummy_new_view)

    # 복제자들이 PREPARE 메시지 수신 및 투표
    print("\n--- Phase 2: PREPARE_VOTE 수집 ---")
    prepare_qc = None
    for replica in replicas:
        if replica.id != leader.id:
            vote = replica.on_receive_prepare(prepare_msg)
            if vote:
                prepare_qc = leader.collect_vote(
                    "PREPARE", 1, vote.sender, vote.signature
                )

    if prepare_qc:
        print(f"\n--- Phase 3: PRE-COMMIT (QC={prepare_qc}) ---")
        # precommitQC 생성 시뮬레이션 (간소화)
        for replica in replicas:
            replica.locked_qc = prepare_qc  # lock 업데이트

        # 최종 커밋
        print("\n--- Phase 4: COMMIT & DECIDE ---")
        for replica in replicas:
            replica.commit(prepare_msg.block)

    print(f"\n합의 완료! 커밋된 블록: {len(leader.committed_blocks)}개")

simulate_hotstuff()
```

---

## 실제 구현 예제 2: Chained HotStuff 파이프라인 (Go)

Chained HotStuff는 각 라운드가 이전 라운드의 단계를 중첩(pipeline)하여 처리량을 3배 향상합니다.

```go
package main

import (
	"crypto/sha256"
	"fmt"
	"sync"
	"time"
)

// Block represents a HotStuff block
type Block struct {
	View      int
	ParentHash string
	Payload   string
}

func (b *Block) Hash() string {
	h := sha256.Sum256([]byte(fmt.Sprintf("%d:%s:%s", b.View, b.ParentHash, b.Payload)))
	return fmt.Sprintf("%x", h[:8])
}

// ChainedQC은 Chained HotStuff의 쿼럼 인증서
type ChainedQC struct {
	View      int
	BlockHash string
	Votes     map[int]string // replica_id → signature
}

// ChainedNode는 Chained HotStuff 노드
type ChainedNode struct {
	mu       sync.Mutex
	id       int
	n, f     int
	quorum   int

	view         int
	highQC       *ChainedQC
	lockedBlock  *Block
	decidedBlock *Block

	// 파이프라인 상태 (3개 연속 QC → commit)
	phase1QC *ChainedQC // 1-chain
	phase2QC *ChainedQC // 2-chain  → lock
	phase3QC *ChainedQC // 3-chain  → commit

	blockStore map[string]*Block
	voteStore  map[string]map[int]string
}

func NewChainedNode(id, n, f int) *ChainedNode {
	return &ChainedNode{
		id:         id,
		n:          n,
		f:          f,
		quorum:     2*f + 1,
		view:       0,
		blockStore: make(map[string]*Block),
		voteStore:  make(map[string]map[int]string),
	}
}

func (cn *ChainedNode) IsLeader() bool {
	return cn.id == cn.view%cn.n
}

// UpdateChain은 새 QC를 받아 3-chain 파이프라인 처리
// Chained HotStuff의 핵심: 뷰 k의 QC가 뷰 k-1을 prepare,
// k-2를 pre-commit(lock), k-3을 commit함
func (cn *ChainedNode) UpdateChain(newQC *ChainedQC) {
	cn.mu.Lock()
	defer cn.mu.Unlock()

	// 3-chain 파이프라인 슬라이딩
	cn.phase3QC = cn.phase2QC
	cn.phase2QC = cn.phase1QC
	cn.phase1QC = newQC

	// 2-chain → lock
	if cn.phase2QC != nil {
		if b, ok := cn.blockStore[cn.phase2QC.BlockHash]; ok {
			cn.lockedBlock = b
			fmt.Printf("  [노드 %d] 🔒 Lock: view=%d, block=%s\n",
				cn.id, cn.phase2QC.View, cn.phase2QC.BlockHash)
		}
	}

	// 3-chain → commit
	if cn.phase3QC != nil {
		if b, ok := cn.blockStore[cn.phase3QC.BlockHash]; ok {
			if cn.decidedBlock == nil || cn.decidedBlock.View < b.View {
				cn.decidedBlock = b
				fmt.Printf("  [노드 %d] ✅ Commit: view=%d, payload=%s\n",
					cn.id, b.View, b.Payload)
			}
		}
	}

	// highQC 업데이트
	if cn.highQC == nil || newQC.View > cn.highQC.View {
		cn.highQC = newQC
	}
}

func (cn *ChainedNode) ProposeBlock() *Block {
	cn.view++
	parentHash := "genesis"
	if cn.highQC != nil {
		parentHash = cn.highQC.BlockHash
	}
	block := &Block{
		View:       cn.view,
		ParentHash: parentHash,
		Payload:    fmt.Sprintf("txs_v%d", cn.view),
	}
	cn.blockStore[block.Hash()] = block
	return block
}

func (cn *ChainedNode) Vote(block *Block) (int, string) {
	sig := fmt.Sprintf("sig_%d_v%d", cn.id, block.View)
	return cn.id, sig
}

func (cn *ChainedNode) CollectVote(blockHash string, voterID int, sig string) *ChainedQC {
	cn.mu.Lock()
	defer cn.mu.Unlock()
	if cn.voteStore[blockHash] == nil {
		cn.voteStore[blockHash] = make(map[int]string)
	}
	cn.voteStore[blockHash][voterID] = sig
	if len(cn.voteStore[blockHash]) >= cn.quorum {
		return &ChainedQC{
			View:      cn.view,
			BlockHash: blockHash,
			Votes:     cn.voteStore[blockHash],
		}
	}
	return nil
}

func main() {
	n, f := 4, 1
	fmt.Printf("=== Chained HotStuff 시뮬레이션 (n=%d, f=%d) ===\n\n", n, f)

	nodes := make([]*ChainedNode, n)
	for i := 0; i < n; i++ {
		nodes[i] = NewChainedNode(i, n, f)
	}

	// 5개 뷰 시뮬레이션
	for view := 1; view <= 5; view++ {
		leaderID := view % n
		leader := nodes[leaderID]
		leader.view = view

		fmt.Printf("\n[View %d] 리더: 노드 %d\n", view, leaderID)

		// 리더: 블록 제안
		block := leader.ProposeBlock()
		fmt.Printf("  제안: 블록 %s (payload=%s)\n", block.Hash(), block.Payload)

		// 모든 노드가 블록 저장 및 투표
		var newQC *ChainedQC
		for _, node := range nodes {
			node.blockStore[block.Hash()] = block
			node.view = view
			voterID, sig := node.Vote(block)
			if qc := leader.CollectVote(block.Hash(), voterID, sig); qc != nil {
				newQC = qc
			}
		}

		// QC 생성 완료 → 모든 노드 chain 업데이트
		if newQC != nil {
			fmt.Printf("  QC 생성: view=%d, 서명=%d개\n", newQC.View, len(newQC.Votes))
			for _, node := range nodes {
				node.UpdateChain(newQC)
			}
		}

		time.Sleep(10 * time.Millisecond) // 네트워크 지연 시뮬레이션
	}

	fmt.Printf("\n=== 최종 결과 ===\n")
	for _, node := range nodes {
		if node.decidedBlock != nil {
			fmt.Printf("노드 %d: 커밋된 블록 view=%d\n", node.id, node.decidedBlock.View)
		}
	}
}
```

---

## HotStuff의 Liveness: Pacemaker

HotStuff의 Safety는 프로토콜 자체가 보장하지만, **Liveness(진행 보장)**는 별도의 Pacemaker 모듈이 담당합니다.

Pacemaker의 역할:
1. 타임아웃 감지: 일정 시간 내 QC가 도달하지 않으면 새 리더로 전환
2. View 동기화: 모든 노드가 같은 view에서 동작하도록 조율
3. 비잔틴 리더 교체: 악의적 리더가 진행을 막으면 타임아웃으로 교체

이 덕분에 **부분 동기(Partially Synchronous)** 네트워크 모델에서 안전하게 동작합니다.

---

## 실제 활용 사례

| 프로젝트 | 사용 형태 |
|---------|---------|
| Diem (Libra) | LibraBFT — HotStuff 직접 구현 |
| Aptos | AptosBFT v4 — Chained HotStuff 기반 |
| Sui | Bullshark / Narwhal — HotStuff 위에 DAG-BFT |
| Tendermint / Cosmos | 유사한 star 토폴로지 + 집계 서명 |

---

## 주의사항 및 팁

- **BLS 집계 서명 필수**: QC의 O(n) 이점을 실현하려면 BLS(Boneh-Lynn-Shacham) 같은 집계 가능한 서명이 필요합니다. ECDSA는 집계 불가
- **리더 로테이션 전략**: Round-robin은 단순하나 악의적 노드가 리더가 될 수 있음. VRF(Verifiable Random Function) 기반 무작위 선출 권장
- **네트워크 가정**: HotStuff는 GST(Global Stabilization Time) 이후 메시지가 도달한다는 부분 동기 모델 가정. 무한 비동기 환경에서는 FLP 불가능 정리로 liveness 보장 불가
- **메시지 인증**: 비잔틴 노드가 위조 서명을 보내는 것을 막기 위해 모든 메시지에 반드시 서명 검증 필요

---

## 참고 자료

- [HotStuff 원본 논문 (arXiv)](https://arxiv.org/abs/1803.05069)
- [MIT 6.824 HotStuff 강의 자료](https://pdos.csail.mit.edu/6.824/papers/hotstuff.pdf)
- [ACM PODC 2019 발표 버전](https://www.doi.org/10.1145/3293611.3331591)
