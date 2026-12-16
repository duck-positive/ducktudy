---
layout: post
title: "이더리움 가상 머신(EVM) 완전 정복: 스마트 컨트랙트 실행 엔진"
date: 2026-12-16
categories: [cs, computer-science]
tags: [evm, ethereum, blockchain, smart-contract, opcodes, gas, solidity, virtual-machine]
---

이더리움의 핵심 혁신은 블록체인 위에서 임의의 프로그램을 실행할 수 있다는 점입니다. 그 가능성을 실현하는 것이 **EVM(Ethereum Virtual Machine)**입니다. EVM은 스택 기반의 가상 머신으로, 모든 이더리움 노드가 동일한 순서로 동일한 코드를 실행하여 동일한 상태(state)에 도달하는 것을 보장합니다. 이 글에서는 EVM의 아키텍처, 명령어 집합(opcodes), 가스(gas) 메커니즘, 그리고 직접 실행 흐름을 시뮬레이션하는 방법까지 깊이 있게 살펴봅니다.

## 1. 왜 EVM을 알아야 하는가

Solidity나 Vyper로 스마트 컨트랙트를 작성하고 Hardhat으로 테스트하다 보면 EVM을 의식할 일이 거의 없습니다. 하지만 다음 상황에서는 EVM 지식이 직결됩니다.

- **가스 최적화**: 어떤 연산이 비싸고 왜 비싼지 이해해야 합니다.
- **보안 취약점 분석**: Reentrancy, Integer Overflow, Delegatecall 오용은 EVM 실행 모델에서 직접 비롯됩니다.
- **EVM 호환 체인 이식**: Polygon, Arbitrum, Optimism, zkEVM 등 모두 EVM을 기반으로 합니다.
- **저수준 최적화**: 어셈블리(`assembly` 블록)를 사용해 Solidity가 생성하는 것보다 효율적인 바이트코드를 직접 작성할 수 있습니다.

## 2. EVM 아키텍처 개요

EVM은 다음 5가지 저장소를 사용합니다.

| 저장소 | 특성 | 연산 |
|---|---|---|
| **Stack** | 최대 1,024 항목, 256비트 word | PUSH, POP, DUP, SWAP |
| **Memory** | 휘발성, 선형 바이트 배열, 호출마다 초기화 | MLOAD, MSTORE, MSTORE8 |
| **Storage** | 영구적, 256비트 → 256비트 키-값 맵 | SLOAD, SSTORE |
| **Calldata** | 읽기 전용, 트랜잭션 입력 데이터 | CALLDATALOAD, CALLDATACOPY |
| **Return data** | 직전 호출의 반환값 | RETURNDATACOPY |

스택은 항상 최상단(top)에서만 연산이 이루어지며, 모든 연산자는 스택에서 피연산자를 꺼내고 결과를 다시 스택에 넣습니다. 예를 들어 `ADD`는 스택 상단의 두 값을 꺼내 더한 뒤, 결과를 다시 올립니다.

### 실행 환경(Execution Context)

EVM이 실행되는 맥락은 다음 정보로 구성됩니다.

```
실행 환경:
  - code:        실행 중인 컨트랙트의 바이트코드
  - pc:          현재 명령어 포인터 (Program Counter)
  - gas:         남은 가스
  - caller:      호출자 주소
  - callvalue:   함께 전송된 Ether(Wei)
  - calldata:    입력 데이터
  - address:     현재 컨트랙트 주소
  - origin:      트랜잭션 발신자(EOA)
  - blockhash:   최근 블록 해시
```

## 3. 핵심 Opcode 분류

EVM의 명령어 집합(EVM ISA)은 약 150개의 opcode로 이루어집니다.

### 산술/비교 연산

```
ADD      (0x01): a + b
SUB      (0x03): a - b
MUL      (0x02): a * b
DIV      (0x04): a / b (정수 나눗셈, 0으로 나누면 0)
MOD      (0x06): a % b
LT       (0x10): a < b (1 또는 0)
EQ       (0x14): a == b
ISZERO   (0x15): a == 0
```

모든 연산은 256비트(32바이트) 단위이며, 오버플로우는 묵시적으로 wrapping됩니다(2²⁵⁶으로 모듈러).

### 스택 조작

```
PUSH1~PUSH32  (0x60~0x7f): 1~32바이트를 스택에 올림
POP           (0x50): 스택 최상단 제거
DUP1~DUP16   (0x80~0x8f): n번째 항목을 복사해 올림
SWAP1~SWAP16  (0x90~0x9f): 최상단과 n+1번째 항목을 교환
```

### 흐름 제어

```
JUMP   (0x56): 스택에서 주소를 꺼내 pc를 그 주소로 이동 (반드시 JUMPDEST 위치)
JUMPI  (0x57): 조건(두 번째 스택 항목)이 0이 아니면 점프
JUMPDEST (0x5b): 점프 목적지 마커 (필수)
STOP   (0x00): 성공적으로 실행 종료
REVERT (0xfd): 가스를 환불하며 상태 변경 취소
RETURN (0xf3): 메모리의 범위를 반환값으로 돌려주고 종료
```

### 스토리지 연산

```
SLOAD  (0x54): storage[key] → stack
SSTORE (0x55): stack_key, stack_value → storage[stack_key] = stack_value
```

SSTORE는 EVM에서 가장 비싼 연산 중 하나로, 처음 쓰는 슬롯이면 20,000 가스, 이미 쓴 슬롯을 수정하면 2,900~5,000 가스입니다.

## 4. 가스 메커니즘

가스는 EVM의 계산 비용 단위입니다. 무한 루프 같은 Halting Problem을 해결하고, 네트워크 자원 남용을 방지합니다.

```
트랜잭션 가스 비용 = Σ(각 opcode 가스) + 기본 트랜잭션 비용(21,000)
                   + calldata 비용(0바이트=4가스, 비영바이트=16가스)
```

가스 소진 시 `out of gas` 예외가 발생하고, 현재 실행 컨텍스트의 모든 상태 변경이 취소됩니다. 단, 가스 자체는 환불되지 않습니다.

```solidity
// 가스 소모 차이 비교 예시
contract GasExample {
    uint256[] public data;

    // 비효율: 매 반복에서 storage read
    function sumBad(uint256 n) public view returns (uint256 s) {
        for (uint256 i = 0; i < n; i++) {
            s += data[i];  // 매번 SLOAD
        }
    }

    // 효율: 로컬 변수(memory)에 캐시
    function sumGood(uint256 n) public view returns (uint256 s) {
        uint256[] memory localData = data;  // 한 번만 storage → memory
        for (uint256 i = 0; i < n; i++) {
            s += localData[i];  // MLOAD (훨씬 저렴)
        }
    }
}
```

## 5. 직접 EVM 실행 시뮬레이션 (Python)

다음은 단순화된 EVM 스택 기계를 Python으로 구현한 예제입니다. 기본 산술과 PUSH, STOP만 지원합니다.

```python
from dataclasses import dataclass, field
from typing import List

@dataclass
class EVM:
    code: bytes
    stack: List[int] = field(default_factory=list)
    memory: bytearray = field(default_factory=lambda: bytearray(1024))
    storage: dict = field(default_factory=dict)
    pc: int = 0
    gas: int = 1_000_000
    stopped: bool = False

    def push(self, val: int):
        if len(self.stack) >= 1024:
            raise RuntimeError("Stack overflow")
        self.stack.append(val & ((1 << 256) - 1))

    def pop(self) -> int:
        if not self.stack:
            raise RuntimeError("Stack underflow")
        return self.stack.pop()

    def step(self):
        op = self.code[self.pc]
        self.pc += 1

        if op == 0x00:  # STOP
            self.stopped = True

        elif 0x60 <= op <= 0x7f:  # PUSH1~PUSH32
            n = op - 0x5f  # 바이트 수
            val = int.from_bytes(self.code[self.pc:self.pc + n], 'big')
            self.pc += n
            self.push(val)
            self.gas -= 3

        elif op == 0x01:  # ADD
            self.push(self.pop() + self.pop())
            self.gas -= 3

        elif op == 0x02:  # MUL
            self.push(self.pop() * self.pop())
            self.gas -= 5

        elif op == 0x03:  # SUB
            a, b = self.pop(), self.pop()
            self.push(a - b)
            self.gas -= 3

        elif op == 0x50:  # POP
            self.pop()
            self.gas -= 2

        else:
            raise NotImplementedError(f"Unknown opcode: 0x{op:02x}")

    def run(self):
        while not self.stopped and self.pc < len(self.code):
            self.step()
        return self.stack[-1] if self.stack else None


# 테스트: (3 + 5) * 2 = 16
# PUSH1 3, PUSH1 5, ADD, PUSH1 2, MUL, STOP
bytecode = bytes([
    0x60, 0x03,  # PUSH1 3
    0x60, 0x05,  # PUSH1 5
    0x01,        # ADD  → stack: [8]
    0x60, 0x02,  # PUSH1 2
    0x02,        # MUL  → stack: [16]
    0x00,        # STOP
])

evm = EVM(code=bytecode)
result = evm.run()
print(f"결과: {result}")   # 결과: 16
print(f"남은 가스: {evm.gas}")  # 남은 가스: 999979
```

## 6. ABI 인코딩과 함수 디스패치

Solidity 컨트랙트에서 함수를 호출할 때, calldata의 첫 4바이트는 **함수 셀렉터(function selector)**입니다. 이는 함수 시그니처의 Keccak-256 해시의 처음 4바이트입니다.

```python
from eth_abi import encode
import sha3  # pip install pysha3

def function_selector(sig: str) -> bytes:
    k = sha3.keccak_256()
    k.update(sig.encode())
    return k.digest()[:4]

# transfer(address,uint256)의 셀렉터
sel = function_selector("transfer(address,uint256)")
print(sel.hex())  # a9059cbb

# ERC-20 transfer 호출 데이터 구성
to_addr = "0xAbCd..." + "0" * 40  # 패딩된 20바이트 주소
amount = 1000 * 10**18  # 1000 토큰 (18 decimals)

# ABI 인코딩: address와 uint256
encoded = encode(['address', 'uint256'],
                 ['0xAbCdEf1234567890AbCdEf1234567890AbCdEf12', amount])
calldata = sel + encoded
print(f"calldata ({len(calldata)} bytes): {calldata.hex()}")
```

컨트랙트 바이트코드의 시작 부분에는 항상 함수 셀렉터를 비교하는 **디스패처** 코드가 있습니다. PUSH4 → CALLDATALOAD → EQ → JUMPI 패턴으로 각 함수 분기를 처리합니다.

## 7. 주의사항과 팁

**Reentrancy 취약점**: `CALL` opcode로 외부 컨트랙트를 호출할 때, 호출된 컨트랙트가 다시 현재 컨트랙트를 호출할 수 있습니다. 상태 변수 업데이트를 외부 호출보다 먼저 수행하는 Checks-Effects-Interactions 패턴이 필수입니다.

**Delegatecall과 스토리지 충돌**: `DELEGATECALL`은 코드를 호출자의 컨텍스트(storage, msg.sender)에서 실행합니다. 프록시 패턴에서 implementation과 proxy의 storage 레이아웃이 충돌하면 치명적입니다.

**스토리지 슬롯 계획**: Solidity에서 상태 변수는 선언 순서대로 slot 0, 1, 2...에 배치됩니다. 32바이트보다 작은 타입들은 같은 슬롯에 패킹됩니다. 이를 활용하면 SSTORE 횟수를 줄일 수 있습니다.

**가스 차별화 EIP**: EIP-2929는 cold vs warm 스토리지 접근 개념을 도입해, 같은 트랜잭션에서 처음 접근하는 슬롯(cold, 2,100 가스)과 이미 접근한 슬롯(warm, 100 가스)의 비용을 다르게 책정합니다.

## 참고 자료

- [go-ethereum EVM opcodes 소스](https://github.com/ethereum/go-ethereum/blob/master/core/vm/opcodes.go)
- [py-evm: Python EVM 구현체](https://github.com/ethereum/py-evm)
- [Ethereum EIPs 저장소](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1.md)
