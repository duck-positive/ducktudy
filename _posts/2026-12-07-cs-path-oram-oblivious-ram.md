---
layout: post
title: "Path ORAM 완전 정복: 메모리 접근 패턴을 숨기는 암호학적 자료구조"
date: 2026-12-07
categories: [cs, computer-science]
tags: [oram, oblivious-ram, path-oram, cryptography, security, trusted-execution, sgx, privacy]
---

클라우드 서버나 신뢰할 수 없는 하드웨어에 데이터를 저장할 때, 데이터 자체를 암호화하는 것만으로는 충분하지 않습니다. 공격자는 **어떤 메모리 주소에 얼마나 자주 접근하는지** 를 관찰하는 것만으로도 민감한 정보를 유추할 수 있습니다. 예를 들어 의료 데이터베이스에서 특정 환자 레코드를 반복적으로 조회한다면, 접근 패턴 자체가 그 환자가 중증 질환임을 암시할 수 있습니다. **Oblivious RAM(ORAM)** 은 이 문제를 해결하기 위한 암호학적 자료구조로, 그 중 **Path ORAM** 은 2013년 Emil Stefanov 등이 발표한 가장 간결하고 실용적인 구현입니다.

## 개념 설명: Oblivious RAM이란?

ORAM은 클라이언트가 서버에 저장된 데이터에 접근할 때, 서버가 접근 패턴을 전혀 알 수 없도록 보장하는 프로토콜입니다. 형식적으로는 다음을 보장합니다:

- **접근 패턴 은닉**: 어떤 두 연산 시퀀스 `(op₁, op₂, ..., opₙ)`에 대해, 서버가 관찰하는 메모리 접근 패턴의 분포가 통계적으로 구별 불가능해야 합니다.
- **데이터 기밀성**: 서버는 저장된 데이터의 내용을 알 수 없습니다(암호화로 보장).

ORAM이 없는 단순 암호화 방식에서는, 서버가 클라이언트의 `read(addr)` 요청 패턴을 로그로 남기면 어떤 데이터가 얼마나 자주 쓰이는지 파악할 수 있습니다. ORAM은 모든 접근을 **재배열, 더미 접근 삽입, 데이터 이동**을 통해 혼란스럽게 만듭니다.

## 왜 Path ORAM인가?

초기 ORAM 프로토콜(Goldreich & Ostrovsky, 1996)은 $O(\log^3 N)$의 대역폭 오버헤드를 가졌으나 구현이 복잡했습니다. 이후 여러 개선이 있었지만, Path ORAM은 단 **16줄의 의사코드**로 $O(\log N)$ 대역폭 오버헤드를 달성하며 혁신적이었습니다.

Path ORAM의 핵심 구조는 다음과 같습니다:

**서버 측**:
- 완전 이진 트리 형태로 $N$개의 버킷(bucket)을 저장
- 각 버킷은 최대 $Z$개의 블록(block)을 포함 (일반적으로 Z=4~5)
- 모든 블록은 AES 등으로 암호화되어 저장

**클라이언트 측**:
- **Position Map**: 각 블록 $b$가 현재 어느 리프(leaf) 노드와 대응되는지 기록 (`pos[b] = leaf`)
- **Stash**: 최근 접근한 블록들을 임시 저장하는 작은 로컬 버퍼

**접근 연산 (read/write)**:
1. Position Map에서 블록 $b$의 현재 리프 번호 `l = pos[b]`를 조회
2. `pos[b]`에 새로운 무작위 리프를 배정 (rerandomization)
3. 루트부터 리프 `l`까지의 경로(path) 전체를 서버에서 읽어 Stash에 추가
4. Stash에서 블록 $b$를 찾아 조작(read/write)
5. Stash 내 블록들을 가능한 한 경로 버킷에 집어넣으면서(eviction) 서버에 쓰기

이 과정에서 서버는 항상 "루트~특정 리프"의 경로 전체를 읽는 것만 볼 수 있으며, 어떤 블록이 실제 대상인지 알 수 없습니다.

## 실제 구현 예제

### 예제 1: Path ORAM 핵심 연산 (Python)

```python
import random
import hashlib
from typing import Optional

class Block:
    DUMMY = -1

    def __init__(self, block_id: int, data: bytes):
        self.block_id = block_id  # -1 means dummy
        self.data = data

class Bucket:
    def __init__(self, capacity: int = 4):
        self.capacity = capacity
        self.blocks: list[Block] = [Block(Block.DUMMY, b'\x00' * 64)] * capacity

    def add(self, block: Block) -> bool:
        for i, b in enumerate(self.blocks):
            if b.block_id == Block.DUMMY:
                self.blocks[i] = block
                return True
        return False  # bucket full

class PathORAM:
    def __init__(self, n: int, bucket_size: int = 4):
        self.n = n  # 블록 개수
        self.height = max(1, (n - 1).bit_length())  # 트리 높이
        self.num_leaves = 1 << self.height
        self.num_buckets = 2 * self.num_leaves - 1

        # 서버: 이진 트리 형태의 버킷 배열
        self.server: list[Bucket] = [Bucket(bucket_size) for _ in range(self.num_buckets)]

        # 클라이언트 측 상태
        self.position_map: dict[int, int] = {}  # block_id -> leaf
        self.stash: list[Block] = []

        # 모든 블록에 초기 무작위 리프 배정
        for block_id in range(n):
            self.position_map[block_id] = self._random_leaf()

    def _random_leaf(self) -> int:
        return random.randint(0, self.num_leaves - 1)

    def _path_buckets(self, leaf: int) -> list[int]:
        """리프 인덱스에서 루트까지의 버킷 인덱스 목록 반환"""
        # 리프는 num_leaves-1 + leaf 위치
        node = self.num_leaves - 1 + leaf
        path = []
        while node > 0:
            path.append(node)
            node = (node - 1) // 2
        path.append(0)  # 루트
        return path

    def _bucket_for_leaf_at_level(self, leaf: int, level: int) -> int:
        """특정 레벨에서 리프 경로 상의 버킷 인덱스"""
        node = self.num_leaves - 1 + leaf
        for _ in range(self.height - level):
            node = (node - 1) // 2
        return node

    def access(self, block_id: int, new_data: Optional[bytes] = None) -> bytes:
        """
        블록 접근 (read or write)
        new_data=None이면 read, 아니면 write
        """
        # Step 1: 현재 리프 조회 및 재배정
        leaf = self.position_map[block_id]
        self.position_map[block_id] = self._random_leaf()

        # Step 2: 경로 전체를 Stash로 읽기
        path = self._path_buckets(leaf)
        for bucket_idx in path:
            for block in self.server[bucket_idx].blocks:
                if block.block_id != Block.DUMMY:
                    self.stash.append(block)
            self.server[bucket_idx] = Bucket()  # 버킷 초기화

        # Step 3: Stash에서 블록 조작
        result_data = b'\x00' * 64
        for block in self.stash:
            if block.block_id == block_id:
                result_data = block.data
                if new_data is not None:
                    block.data = new_data
                break
        else:
            # 블록이 없으면 새로 생성 (초기 write)
            data = new_data if new_data is not None else b'\x00' * 64
            self.stash.append(Block(block_id, data))

        # Step 4: Stash -> 서버 Eviction (경로의 가장 깊은 버킷부터)
        for level in range(self.height, -1, -1):
            bucket_idx = self._bucket_for_leaf_at_level(leaf, level)
            remaining = []
            for block in self.stash:
                target_leaf = self.position_map.get(block.block_id, -1)
                # 이 블록이 현재 경로의 이 레벨 이하에 속하는지 확인
                if (target_leaf != -1 and
                        self._bucket_for_leaf_at_level(target_leaf, level) == bucket_idx
                        and not self.server[bucket_idx].add(block)):
                    remaining.append(block)
                else:
                    remaining.append(block)

            # 버킷에 넣을 수 있는 블록 넣기
            new_stash = []
            for block in self.stash:
                target_leaf = self.position_map.get(block.block_id, -1)
                if (target_leaf != -1 and
                        self._bucket_for_leaf_at_level(target_leaf, level) == bucket_idx):
                    if not self.server[bucket_idx].add(block):
                        new_stash.append(block)
                else:
                    new_stash.append(block)
            self.stash = new_stash

        return result_data


# 사용 예시
oram = PathORAM(n=8)

# 쓰기
oram.access(3, b'Secret medical record'.ljust(64))
oram.access(5, b'Financial data xyz'.ljust(64))

# 읽기 - 서버는 어느 블록에 접근했는지 알 수 없음
data = oram.access(3)
print(f"Block 3: {data[:30]}")  # Secret medical record
```

### 예제 2: Position Map 압축 (재귀 ORAM)

실제로 $N$개 블록에 대해 Position Map 자체도 $O(N)$ 크기를 가집니다. 이를 클라이언트에 저장하면 의미가 없으므로, **재귀적 ORAM**으로 Position Map 자체도 작은 ORAM에 저장합니다.

```python
class RecursivePathORAM:
    """
    Position Map을 재귀적으로 ORAM에 저장하는 구조.
    각 레벨의 ORAM은 상위 레벨의 Position Map을 저장.
    최하위 레벨의 Position Map만 클라이언트 메모리에 유지.
    """

    RECURSION_BLOCK_SIZE = 8  # 하나의 블록에 저장되는 엔트리 수

    def __init__(self, n: int):
        self.levels: list[PathORAM] = []
        current_n = n

        # 레벨을 쌓아올리기: N -> N/8 -> N/64 -> ...
        while current_n > self.RECURSION_BLOCK_SIZE:
            self.levels.append(PathORAM(current_n))
            current_n = (current_n + self.RECURSION_BLOCK_SIZE - 1) // self.RECURSION_BLOCK_SIZE

        # 최하위 Position Map은 클라이언트 메모리에
        self.top_level_posmap: dict[int, int] = {}
        for i in range(current_n):
            self.top_level_posmap[i] = random.randint(0, (1 << self.levels[-1].height) - 1) if self.levels else 0

    def access(self, block_id: int, new_data: Optional[bytes] = None) -> bytes:
        # Position Map 조회 체인
        current_id = block_id // self.RECURSION_BLOCK_SIZE
        for level_oram in reversed(self.levels[1:]):
            # 상위 레벨에서 하위 레벨의 position을 조회
            level_oram.access(current_id)
            current_id = current_id // self.RECURSION_BLOCK_SIZE

        # 실제 데이터 ORAM 접근
        return self.levels[0].access(block_id, new_data)
```

## 대역폭 분석

Path ORAM의 핵심 복잡도:

| 연산 | 대역폭 오버헤드 | 설명 |
|------|----------------|------|
| 단순 접근 | $O(Z \cdot \log N)$ | 경로 하나의 모든 버킷 읽기/쓰기 |
| Stash 크기 | $O(\log N)$ 확률로 overflow | $Z=5$이면 무시 가능한 확률 |
| 재귀 적용 후 | $O(\log^2 N / \log \log N)$ | Position Map까지 ORAM화 |

단순 버전에서 $N = 2^{20}$($\approx 100$만 블록)이면, 한 번의 접근마다 약 20개 버킷을 읽고 씁니다. 버킷 하나가 $Z=4$개 블록이고 블록 크기가 4KB라면, 한 접근당 $20 \times 4 \times 4KB = 320KB$를 전송합니다.

## 실제 활용: Intel SGX와 Trusted Execution Environment

Path ORAM은 주로 **Trusted Execution Environment(TEE)** 에서 활용됩니다:

```
┌─────────────────────────────────────┐
│          Untrusted DRAM             │  ← 공격자가 관찰 가능
│  ┌─────────────────────────────┐    │
│  │  Encrypted ORAM Tree        │    │
│  │  (버킷 0~2N-1, 모두 암호화)  │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
              ↑ 접근 패턴 은닉됨
┌─────────────────────────────────────┐
│          SGX Enclave (신뢰 영역)     │  ← 공격자 접근 불가
│  - Position Map (소량)              │
│  - Stash (소량)                     │
│  - ORAM 연산 로직                   │
└─────────────────────────────────────┘
```

**Oblix**, **Opaque**, **Stealthdb** 등의 SGX 기반 데이터베이스들이 Path ORAM을 채용해, 쿼리 처리 중 어떤 레코드에 접근하는지를 하드웨어 레벨에서 숨깁니다.

## 주의사항과 팁

**1. Stash Overflow 처리**  
Stash가 가득 차는 경우는 이론적으로 무시 가능한 확률이지만($Z=5$이면 $2^{-\Omega(Z)}$), 실 구현에서는 Stash 크기를 모니터링하고 임계값 초과 시 오류 처리해야 합니다.

**2. 더미 블록 활용**  
Stash에서 Eviction 시 버킷이 비었을 경우 반드시 더미(dummy) 블록으로 채워야 합니다. 빈 버킷을 그냥 두면 서버가 비어있는 경로를 추적해 역추적이 가능합니다.

**3. 클라이언트 메모리 한계**  
재귀 ORAM을 사용하면 클라이언트 로컬 메모리를 $O(\log^2 N)$로 줄일 수 있으나, 접근 지연이 $O(\log^2 N)$ 왕복으로 증가합니다. SGX의 경우 Enclave 메모리(EPC)가 수백 MB로 제한되므로 적절한 균형이 필요합니다.

**4. 병렬 접근**  
표준 Path ORAM은 순차 접근을 가정합니다. 병렬 환경에서는 **Parallel ORAM** 또는 **Ring ORAM** 변형을 고려해야 하며, 버킷 잠금 전략이 필요합니다.

**5. 실제 성능**  
Path ORAM은 단순 메모리 접근 대비 약 $20\sim100\times$ 느립니다. 접근 패턴 보안이 반드시 필요한 경우(의료, 금융 클라우드)에만 적용하고, 성능 병목이 될 수 있음을 항상 측정해야 합니다.

## 참고 자료
- [Path ORAM: An Extremely Simple Oblivious RAM Protocol (arXiv)](https://arxiv.org/abs/1202.5150)
- [Path ORAM - IACR ePrint 2013/280](https://eprint.iacr.org/2013/280)
- [Path ORAM JACM 버전 (MIT CSAIL)](https://people.csail.mit.edu/devadas/pubs/PathORAMJACM.pdf)
- [Oblix: An Efficient Oblivious Search Index](https://eprint.iacr.org/2018/1056.pdf)
