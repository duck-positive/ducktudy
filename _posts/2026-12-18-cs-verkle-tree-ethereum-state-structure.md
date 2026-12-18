---
layout: post
title: "Verkle Tree: 이더리움의 차세대 상태 자료구조와 무상태 클라이언트"
date: 2026-12-18
categories: [cs, computer-science]
tags: [verkle-tree, ethereum, cryptography, blockchain, stateless-client, polynomial-commitment, pedersen-commitment]
---

이더리움은 모든 계정의 잔액, 스마트 컨트랙트 코드, 스토리지를 하나의 거대한 상태(State)로 관리한다. 현재 이 상태는 **Merkle Patricia Trie(MPT)**에 저장된다. MPT는 훌륭한 자료구조이지만, 블록 하나를 검증하기 위해 필요한 **상태 증명(witness)**의 크기가 너무 크다는 치명적인 약점이 있다. **Verkle Tree**는 이 문제를 타원곡선 기반 벡터 커밋먼트(Vector Commitment)로 해결하여, 증명 크기를 1/10 이하로 줄이고 완전한 **무상태 클라이언트(Stateless Client)**의 길을 여는 자료구조다.

## 왜 필요한가: MPT의 한계와 무상태 클라이언트

### Merkle Patricia Trie의 증명 비용

현재 이더리움의 MPT에서 하나의 계정 잔액을 증명하려면 루트에서 해당 리프까지의 경로 위에 있는 모든 형제 해시(sibling hashes)를 제공해야 한다. 20바이트 주소의 각 hex 자리(16진수)가 한 레벨씩 내려가므로 트리 깊이는 최대 64레벨이다. 각 내부 노드는 최대 16개의 자식 해시(32바이트씩)를 가지므로, 하나의 계정 증명 크기는 평균 **1~3KB**에 달한다.

한 블록에 수백 개의 계정이 접근된다면 증명 크기는 수백 KB가 된다. 이것이 현재 이더리움 풀 노드가 반드시 전체 상태(현재 약 수백 GB)를 로컬에 저장해야 하는 이유다. 증명 없이 블록을 검증할 수 없기 때문이다.

**무상태 클라이언트**는 이 문제를 뒤집는다: 블록을 제안하는 노드(block proposer)가 블록과 함께 증인(witness)을 첨부하면, 검증 노드는 로컬 상태를 전혀 보지 않고 오직 witness만으로 블록을 검증할 수 있다. 이를 위해서 witness는 반드시 작아야 한다.

### Verkle Tree가 가져오는 개선

| 항목 | Merkle Patricia Trie | Verkle Tree |
|------|---------------------|-------------|
| 증명 크기 (1 계정) | ~2.5 KB | ~150 B |
| 증명 크기 (1 블록) | ~수백 KB ~ 수 MB | ~100~200 KB |
| 노드 너비 | 16 (hex) | 256 (1바이트) |
| 커밋먼트 타입 | SHA-256 해시 | Pedersen commitment |
| 증명 집계 | 불가능 | 가능 (하나의 증명으로 묶음) |

Verkle Tree는 각 내부 노드가 모든 자식 값을 하나의 **다항식 커밋먼트(polynomial commitment)**로 표현한다. 이를 통해 여러 경로의 증명을 단 하나의 증명으로 집계할 수 있다.

## Pedersen 커밋먼트: Verkle의 수학적 기반

Verkle Tree의 핵심은 **Pedersen 벡터 커밋먼트**다. 간단히 말하면:

**C = v₀·G₀ + v₁·G₁ + ... + v₂₅₅·G₂₅₅**

여기서:
- `vᵢ`는 커밋할 값 (자식 노드의 커밋먼트 등)
- `Gᵢ`는 미리 정해진 타원곡선 위의 점(generator points)
- `C`는 타원곡선 위의 점(32바이트)

이 공식의 핵심 성질:
1. **바인딩(Binding)**: C를 다른 (v'₀, ..., v'₂₅₅)로 위조할 수 없다.
2. **은닉(Hiding)**: C만 보고 vᵢ를 알아낼 수 없다.
3. **준동형(Homomorphic)**: C(a+b) = C(a) + C(b). 증명 집계에 사용된다.

이더리움 Verkle Tree는 **IPA(Inner Product Argument)** 증명 시스템을 사용하여, "커밋먼트 C에서 위치 i의 값이 v이다"를 로그 크기의 증명으로 나타낸다.

## 코드 예제 1: Python으로 Verkle Trie 구조 시뮬레이션

```python
"""
Verkle Trie 교육용 구현
실제 타원곡선 연산 대신 해시로 커밋먼트를 시뮬레이션
실제 구현: https://github.com/ethereum/py_ecc
"""
import hashlib
from dataclasses import dataclass, field
from typing import List, Optional

VERKLE_WIDTH = 256  # 각 내부 노드의 자식 수 (1바이트 = 256가지)
STEM_LENGTH  = 31   # key의 첫 31바이트가 stem (경로)


@dataclass
class VerkleLeafNode:
    """리프 노드: 하나의 stem에 최대 256개 slot 저장"""
    stem: bytes                           # 31바이트 경로
    values: List[Optional[bytes]]         # 256개 슬롯 (각 32바이트)
    commitment: bytes = field(default=b'\x00' * 32)

    def compute_commitment(self) -> bytes:
        """
        실제: C = sum(values[i] * G[i]) — Pedersen commitment
        시뮬레이션: SHA-256으로 대체
        """
        h = hashlib.sha256()
        h.update(self.stem)
        for i, v in enumerate(self.values):
            h.update(bytes([i]))
            h.update(v if v is not None else b'\x00' * 32)
        self.commitment = h.digest()
        return self.commitment


@dataclass
class VerkleInternalNode:
    """내부 노드: 256개 자식의 Pedersen 벡터 커밋먼트"""
    children: List[Optional['VerkleInternalNode | VerkleLeafNode']] = \
        field(default_factory=lambda: [None] * VERKLE_WIDTH)
    commitment: bytes = field(default=b'\x00' * 32)

    def compute_commitment(self) -> bytes:
        """
        C = sum(child[i].commitment 를 scalar로 변환 * Gᵢ)
        시뮬레이션: 자식 커밋먼트들의 해시로 대체
        """
        h = hashlib.sha256()
        for i, child in enumerate(self.children):
            h.update(bytes([i]))
            h.update(child.commitment if child else b'\x00' * 32)
        self.commitment = h.digest()
        return self.commitment


class VerkleTrie:
    """
    이더리움 EIP-6800 스타일 Verkle Trie
    Key: 32바이트 — 첫 31바이트(stem)가 경로, 마지막 1바이트가 slot index
    """
    def __init__(self):
        self.root = VerkleInternalNode()

    def _get_or_create_path(
        self, stem: bytes
    ) -> tuple[VerkleInternalNode, VerkleLeafNode]:
        """stem까지의 경로를 따라 내려가며 노드를 생성"""
        node = self.root
        path: list[tuple[VerkleInternalNode, int]] = []

        # stem의 각 바이트를 인덱스로 사용하여 경로 탐색
        for i, byte in enumerate(stem):
            path.append((node, byte))
            child = node.children[byte]

            if child is None:
                # 마지막 레벨이면 LeafNode, 아니면 InternalNode 생성
                if i == len(stem) - 1:
                    new_node = VerkleLeafNode(
                        stem=stem,
                        values=[None] * VERKLE_WIDTH
                    )
                else:
                    new_node = VerkleInternalNode()
                node.children[byte] = new_node
                child = new_node

            if isinstance(child, VerkleLeafNode):
                # 리프에 도달
                return path, child  # type: ignore

            node = child  # type: ignore

        # 경로 끝에 도달하면 리프 생성
        last_node, last_idx = path[-1]
        if last_node.children[last_idx] is None:
            leaf = VerkleLeafNode(stem=stem, values=[None] * VERKLE_WIDTH)
            last_node.children[last_idx] = leaf
        return path[:-1], last_node.children[last_idx]  # type: ignore

    def insert(self, key: bytes, value: bytes) -> None:
        """32바이트 키에 32바이트 값 저장 후 커밋먼트 갱신"""
        assert len(key) == 32, "Key must be 32 bytes"
        assert len(value) == 32, "Value must be 32 bytes"

        stem = key[:STEM_LENGTH]       # 첫 31바이트: 경로
        slot = key[STEM_LENGTH]        # 마지막 1바이트: 슬롯 인덱스

        path, leaf = self._get_or_create_path(stem)
        leaf.values[slot] = value
        leaf.compute_commitment()

        # 경로를 거슬러 올라가며 커밋먼트 재계산
        for parent, idx in reversed(path):
            parent.compute_commitment()

        self.root.compute_commitment()

    def get(self, key: bytes) -> Optional[bytes]:
        """키에 해당하는 값 조회"""
        stem = key[:STEM_LENGTH]
        slot = key[STEM_LENGTH]
        node = self.root
        for byte in stem:
            child = node.children[byte] if isinstance(node, VerkleInternalNode) else None
            if child is None:
                return None
            if isinstance(child, VerkleLeafNode):
                return child.values[slot]
            node = child  # type: ignore
        return None


# 사용 예시: 이더리움 계정 상태 저장
def demo_account_storage():
    trie = VerkleTrie()

    # EIP-6800에서 계정 주소는 get_tree_key()로 32바이트 키 생성
    # get_tree_key(address, tree_index, sub_index)
    # 여기서는 단순화하여 직접 32바이트 키 사용

    address = b'\xde\xad\xbe\xef' + b'\x00' * 16  # 20바이트 주소 (패딩)

    # Balance key: (hash(address), 0, BALANCE_SLOT=1)
    balance_key = hashlib.sha256(address + b'\x00' * 11 + bytes([1])).digest()
    nonce_key   = hashlib.sha256(address + b'\x00' * 11 + bytes([0])).digest()

    # 잔액 1000 ETH (wei 단위), 논스 5
    balance_val = (1000 * 10**18).to_bytes(32, 'big')
    nonce_val   = (5).to_bytes(32, 'big')

    trie.insert(balance_key, balance_val)
    trie.insert(nonce_key, nonce_val)

    root_commitment = trie.root.commitment
    print(f"루트 커밋먼트: 0x{root_commitment.hex()[:16]}...")
    print(f"잔액 조회: {int.from_bytes(trie.get(balance_key) or b'\\x00', 'big') // 10**18} ETH")
    print(f"논스 조회: {int.from_bytes(trie.get(nonce_key) or b'\\x00', 'big')}")


demo_account_storage()
```

## 코드 예제 2: Verkle 증명 구조와 MPT 증명 크기 비교

```python
"""
Verkle Proof 구조와 Merkle Patricia Proof 크기 비교
"""
from dataclasses import dataclass
from typing import List, Optional
import hashlib
import struct


@dataclass
class VerkleProof:
    """
    EIP-6800 Verkle Witness 구조체 (단순화)
    실제 구조: https://eips.ethereum.org/EIPS/eip-6800
    """
    # 접근된 모든 stem 목록
    stems: List[bytes]

    # stem별 존재 여부 비트맵 (256비트 = 32바이트)
    extension_present: List[int]

    # 각 stem에서 접근된 suffix 값들 (lo/hi 쌍)
    suffix_diffs: List[List[tuple]]

    # 경로 위의 커밋먼트 목록 (각 32바이트)
    commitments_by_path: List[bytes]

    # D 다항식 커밋먼트 (32바이트)
    d: bytes

    # IPA(Inner Product Argument) 증명 (약 544바이트 고정)
    ipa_proof: bytes

    def estimated_size_bytes(self) -> int:
        size = 0
        size += 31 * len(self.stems)                        # stems
        size += 4 * len(self.extension_present)             # 비트맵
        size += sum(len(diffs) * 66 for diffs in self.suffix_diffs)  # suffix
        size += 32 * len(self.commitments_by_path)          # 커밋먼트들
        size += 32   # D
        size += len(self.ipa_proof)  # IPA (~544 bytes 고정)
        return size


@dataclass
class MPTMerkleProof:
    """기존 Merkle Patricia Trie 증명 구조체"""
    # 경로 위의 모든 노드들 (RLP 인코딩)
    nodes: List[bytes]  # 각 32~512 바이트

    def estimated_size_bytes(self) -> int:
        return sum(len(n) for n in self.nodes)


def simulate_proof_comparison(num_accounts: int = 10):
    """
    한 블록에서 num_accounts개 계정 접근 시 증명 크기 비교
    """
    print(f"=== {num_accounts}개 계정 접근 시 증명 크기 비교 ===\n")

    # --- MPT Merkle Proof ---
    # 각 계정당 평균 ~15개 노드, 각 노드 평균 ~200바이트
    # (공통 접두사 공유로 실제보다 약간 작음)
    mpt_per_account_bytes = 15 * 200  # ~3,000 bytes
    # num_accounts개 계정, 경로 공유 없다고 가정 (worst case)
    mpt_total = mpt_per_account_bytes * num_accounts
    # 실제로는 공통 경로 공유로 약 50~70% 중복 발생
    mpt_shared = int(mpt_total * 0.65)

    # --- Verkle Proof ---
    # 증명은 집계 가능: 여러 계정을 하나의 IPA 증명으로 묶음
    # 각 계정당 한두 개 stem + suffix 접근
    stems = [hashlib.sha256(f"account_{i}".encode()).digest()[:31]
             for i in range(num_accounts)]
    verkle_proof = VerkleProof(
        stems=stems,
        extension_present=[1] * num_accounts,
        suffix_diffs=[[(0, b'\x00' * 16, b'\x00' * 16),  # balance
                       (1, b'\x00' * 16, b'\x00' * 16)]  # nonce
                      for _ in range(num_accounts)],
        commitments_by_path=[b'\x00' * 32] * (num_accounts * 3),  # ~3 per path
        d=b'\x00' * 32,
        ipa_proof=b'\x00' * 544  # IPA proof: 고정 크기 ~544 bytes
    )
    verkle_total = verkle_proof.estimated_size_bytes()

    print(f"계정 수: {num_accounts}")
    print()
    print(f"MPT Merkle 증명:")
    print(f"  계정당 평균: {mpt_per_account_bytes:,} bytes (~{mpt_per_account_bytes/1024:.1f} KB)")
    print(f"  총 (공유 없음): {mpt_total:,} bytes ({mpt_total/1024:.1f} KB)")
    print(f"  총 (경로 공유): {mpt_shared:,} bytes ({mpt_shared/1024:.1f} KB)")
    print()
    print(f"Verkle 증명:")
    print(f"  IPA 증명 (집계, 고정): {len(verkle_proof.ipa_proof)} bytes")
    print(f"  커밋먼트 체인: {32 * len(verkle_proof.commitments_by_path):,} bytes")
    print(f"  총: {verkle_total:,} bytes ({verkle_total/1024:.1f} KB)")
    print()
    reduction = mpt_shared / verkle_total
    print(f"크기 감소: {reduction:.1f}배")
    print()

    # 블록당 추정 (1블록 ~200 계정 접근)
    print("=== 1블록 (200 계정 접근) 추정 ===")
    block_mpt = mpt_per_account_bytes * 200 * 0.65 / 1024
    # Verkle는 집계 가능: 추가 계정당 ~100~150바이트만 증가
    block_verkle = (544 + 32 * 200 * 3 + 200 * 31 + 200 * 2 * 66) / 1024
    print(f"MPT:    ~{block_mpt:.0f} KB")
    print(f"Verkle: ~{block_verkle:.0f} KB")
    print(f"감소:   {block_mpt/block_verkle:.1f}배")


simulate_proof_comparison(num_accounts=10)
simulate_proof_comparison(num_accounts=100)
```

## Verkle Tree의 구조적 특징

### Stem과 Extension Node

이더리움 Verkle Tree는 32바이트 키를 두 부분으로 나눈다:
- **Stem (31바이트)**: 트리 내 경로. 같은 stem을 가진 키들은 같은 리프 노드에 모인다.
- **Suffix (1바이트)**: 리프 노드 내의 슬롯 인덱스. 하나의 리프에 최대 256개의 값이 저장된다.

이 구조로 한 계정의 잔액(slot 1), 논스(slot 0), 코드(slot 2+), 스토리지를 같은 리프에 묶어 증명을 하나로 집약할 수 있다.

### IPA vs KZG: 증명 시스템 선택

Verkle Tree의 증명 시스템으로는 두 가지 후보가 있었다:
- **KZG(Kate, Zaverucha, Goldberg)**: 증명이 48바이트로 더 작다. EIP-4844(Danksharding)에서 채택. 단, trusted setup이 필요하다.
- **IPA(Inner Product Argument)**: trusted setup 불필요. 증명 크기 ~544바이트. 현재 EIP-6800에서 채택.

## 현황과 향후 방향

EIP-6800이 현재 Stagnant(정체) 상태이며, 커뮤니티 연구는 **EIP-7864(이진 트리 기반)** 쪽으로 이동했다. 이진 트리는 Verkle보다 단순하지만 증명 크기는 비슷한 수준을 목표로 한다. 어느 방식이 채택되더라도, 궁극적인 목표인 무상태 클라이언트는 이더리움의 탈중앙화를 크게 강화할 것이다: 누구나 32바이트 state root만 알면 블록을 검증할 수 있게 된다.

## 주의사항과 팁

1. **마이그레이션 복잡도**: 기존 MPT에서 Verkle로 전환 시 전체 상태를 변환해야 하며, 이는 하드포크로 처리해야 한다.
2. **타원곡선 연산 비용**: Pedersen 커밋먼트는 SHA-256 해시보다 연산 비용이 높다. 하드웨어 가속(SIMD, GPU)이 필요할 수 있다.
3. **코드 청크 증명**: 스마트 컨트랙트 코드 접근 시 코드를 31바이트 청크로 나눠 각각 별도 stem에 저장한다. 코드가 큰 컨트랙트는 증명 크기가 그만큼 커진다.

## 참고 자료

- [Ethereum Verkle Trees Roadmap — ethereum.org](https://ethereum.org/roadmap/verkle-trees)
- [EIP-6800: Ethereum state using a unified verkle trie](https://eips.ethereum.org/EIPS/eip-6800)
- [Verkle tree structure — ethereum.org developer docs](https://ethereum.org/en/developers/docs/data-structures-and-encoding/verkle-trees)
- [IPA multipoint argument — Dankrad Feist](https://dankradfeist.de/ethereum/2021/06/18/inner-product-arguments.html)
