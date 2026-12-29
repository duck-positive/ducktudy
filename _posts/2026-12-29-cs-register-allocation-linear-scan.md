---
layout: post
title: "레지스터 할당(Register Allocation) 완전 정복: 선형 스캔과 그래프 채색 알고리즘"
date: 2026-12-29
categories: [cs, computer-science]
tags: [compiler, register-allocation, linear-scan, graph-coloring, JIT, optimization]
---

컴파일러의 가장 중요한 최적화 중 하나인 **레지스터 할당(Register Allocation)**은 프로그램의 변수를 CPU 레지스터에 배치하는 과정입니다. CPU 레지스터는 메모리보다 수십 배 빠르지만, 그 수는 매우 제한적(x86-64 기준 범용 레지스터 16개)입니다. 레지스터 할당을 얼마나 잘 하느냐가 생성된 코드의 성능을 크게 좌우합니다.

## 개념 설명: 레지스터 할당이란?

컴파일러는 고수준 언어의 변수를 **가상 레지스터(Virtual Register)**로 먼저 변환합니다. 가상 레지스터의 수는 제한이 없지만, 실제 CPU 레지스터는 유한하므로 이를 적절히 매핑해야 합니다. 레지스터가 부족하면 변수를 메모리(스택)에 임시 저장하는데, 이를 **스필(Spill)**이라고 합니다. 스필이 많을수록 메모리 접근이 증가하고 성능이 저하됩니다.

### 라이브 범위(Live Range)

레지스터 할당의 핵심 개념은 **라이브 범위**입니다. 변수가 처음 정의된 시점부터 마지막으로 사용되는 시점까지의 구간으로, 두 변수의 라이브 범위가 겹치면 같은 레지스터에 배치할 수 없습니다.

```
instruction 1:  x = 5        → x의 라이브 범위 시작
instruction 2:  y = 10       → y의 라이브 범위 시작
instruction 3:  z = x + y    → x와 y의 라이브 범위 종료, z의 라이브 범위 시작
instruction 4:  w = z * 2    → z의 라이브 범위 종료, w의 라이브 범위 시작
instruction 5:  print(w)     → w의 라이브 범위 종료
```

위 예에서 instruction 2~3 사이에서 x와 y의 라이브 범위가 겹치므로 서로 다른 레지스터에 배치되어야 합니다.

## 왜 필요한가?

현대 고성능 컴파일러(GCC, LLVM, JVM의 JIT)는 모두 레지스터 할당을 핵심 최적화 패스로 사용합니다. 레지스터에 배치된 변수는:

- **L1 캐시보다 ~5배 빠른** 레지스터에서 직접 접근
- 메모리 트래픽 감소로 **캐시 효율** 극대화
- 로드/스토어 명령 제거로 **코드 크기** 감소

Cornell 대학 연구에 따르면, 최적의 레지스터 할당은 31개 레지스터 머신에서 단순 할당 대비 **12% 이상** 성능 향상을 가져옵니다.

## 두 가지 주요 알고리즘

### 1. 그래프 채색(Graph Coloring) 방식

**이론적으로 최적에 가까운** 방식으로, GCC가 사용합니다. 간섭 그래프(Interference Graph)를 구성하여 색칠 문제로 변환합니다.

**알고리즘 단계:**
1. **빌드**: 각 변수를 노드로, 라이브 범위가 겹치는 변수 쌍을 간선으로 연결
2. **심플리파이**: 차수(degree)가 k(레지스터 수) 미만인 노드를 스택에 삽입하며 제거
3. **스필**: 제거 불가능한 노드를 스필 후보로 선정
4. **셀렉트**: 스택에서 꺼내며 레지스터(색) 배정
5. **스타트 오버**: 스필이 발생하면 처음부터 반복

```python
class InterferenceGraph:
    def __init__(self):
        self.nodes = {}  # variable -> set of interfering variables
    
    def add_interference(self, v1, v2):
        if v1 not in self.nodes:
            self.nodes[v1] = set()
        if v2 not in self.nodes:
            self.nodes[v2] = set()
        self.nodes[v1].add(v2)
        self.nodes[v2].add(v1)
    
    def color_graph(self, num_registers):
        """그리디 그래프 채색 (Chaitin-Briggs 방식의 단순화)"""
        coloring = {}
        
        # 차수 내림차순으로 정렬
        nodes_by_degree = sorted(
            self.nodes.keys(),
            key=lambda n: len(self.nodes[n]),
            reverse=True
        )
        
        for node in nodes_by_degree:
            # 이미 사용된 이웃들의 색(레지스터)
            used_colors = {
                coloring[neighbor]
                for neighbor in self.nodes[node]
                if neighbor in coloring
            }
            
            # 사용 가능한 레지스터 찾기
            assigned = None
            for reg in range(num_registers):
                if reg not in used_colors:
                    assigned = reg
                    break
            
            if assigned is not None:
                coloring[node] = assigned
            else:
                # 스필: 메모리로 내보냄
                coloring[node] = "SPILL"
        
        return coloring


# 예제: 4개 변수, 2개 레지스터
graph = InterferenceGraph()
graph.add_interference("x", "y")  # x와 y가 동시에 살아있음
graph.add_interference("x", "z")  # x와 z가 동시에 살아있음
# y와 z는 겹치지 않음 → 같은 레지스터 가능

result = graph.color_graph(num_registers=2)
print(result)
# {'x': 0, 'y': 1, 'z': 1}  → x=R0, y=R1, z=R1 (y와 z 공유)
```

**단점**: 그래프 채색은 NP-완전 문제입니다. 대규모 함수에서는 컴파일 시간이 급격히 늘어납니다.

### 2. 선형 스캔(Linear Scan) 방식

Poletto와 Sarkar(1999)가 제안한 방식으로, **JIT 컴파일러**에서 주로 사용합니다. Java HotSpot, V8 엔진, LLVM의 RegAllocLinearScan이 이 방식을 채택합니다.

**핵심 아이디어**: 라이브 범위를 단순 구간 [start, end]로 표현하고, 시작점 순서로 정렬하여 한 번의 선형 스캔으로 할당합니다.

```python
from dataclasses import dataclass, field
from typing import List, Optional

@dataclass
class LiveRange:
    variable: str
    start: int   # 라이브 범위 시작 (instruction 번호)
    end: int     # 라이브 범위 끝
    register: Optional[int] = None   # 할당된 레지스터 번호

class LinearScanAllocator:
    def __init__(self, num_registers: int):
        self.num_registers = num_registers
        self.free_registers = list(range(num_registers))
        self.active: List[LiveRange] = []  # 현재 살아있는 라이브 범위들
        self.spilled: List[LiveRange] = []
    
    def allocate(self, live_ranges: List[LiveRange]) -> dict:
        # 시작점 기준으로 정렬
        live_ranges.sort(key=lambda lr: lr.start)
        
        for interval in live_ranges:
            # 1. 만료된 라이브 범위를 정리하고 레지스터 반환
            self._expire_old_intervals(interval)
            
            if not self.free_registers:
                # 2. 레지스터가 없으면 스필 처리
                self._spill_at_interval(interval)
            else:
                # 3. 사용 가능한 레지스터 배정
                reg = self.free_registers.pop(0)
                interval.register = reg
                # active 목록에 추가 (끝점 기준 정렬 유지)
                self.active.append(interval)
                self.active.sort(key=lambda lr: lr.end)
        
        return {lr.variable: lr.register for lr in live_ranges}
    
    def _expire_old_intervals(self, current: LiveRange):
        """현재 시작점보다 일찍 끝난 라이브 범위들을 정리"""
        expired = [
            lr for lr in self.active
            if lr.end < current.start
        ]
        for lr in expired:
            self.active.remove(lr)
            self.free_registers.append(lr.register)
            self.free_registers.sort()
    
    def _spill_at_interval(self, interval: LiveRange):
        """끝점이 가장 먼 라이브 범위를 스필 (Heuristic)"""
        # 끝점이 가장 먼 active 항목 찾기
        spill_candidate = max(self.active, key=lambda lr: lr.end)
        
        if spill_candidate.end > interval.end:
            # active 중 더 긴 것을 스필하고, 현재 interval에 레지스터 양보
            interval.register = spill_candidate.register
            self.active.remove(spill_candidate)
            spill_candidate.register = None  # 스필
            self.spilled.append(spill_candidate)
            self.active.append(interval)
            self.active.sort(key=lambda lr: lr.end)
        else:
            # 현재 interval을 스필
            interval.register = None
            self.spilled.append(interval)


# 실행 예제
live_ranges = [
    LiveRange("a", start=0, end=4),
    LiveRange("b", start=1, end=5),
    LiveRange("c", start=2, end=3),
    LiveRange("d", start=3, end=7),
    LiveRange("e", start=4, end=6),
]

allocator = LinearScanAllocator(num_registers=2)
result = allocator.allocate(live_ranges)

print("할당 결과:")
for var, reg in result.items():
    reg_str = f"R{reg}" if reg is not None else "SPILL(메모리)"
    print(f"  {var}: {reg_str}")

print(f"\n스필된 변수: {[lr.variable for lr in allocator.spilled]}")
```

**선형 스캔의 장점:**
- 시간복잡도 O(N log N) — 그래프 채색 대비 훨씬 빠름
- 구현이 단순하여 JIT에 적합
- 한 번의 패스로 완료

## 두 알고리즘 비교

| 항목 | 그래프 채색 | 선형 스캔 |
|------|------------|---------|
| 시간복잡도 | O(N²) 이상 | O(N log N) |
| 코드 품질 | 높음 (최적에 가까움) | 중간 (약 12% 열세) |
| 적합한 용도 | AOT 컴파일러 (GCC, Clang) | JIT 컴파일러 (HotSpot, V8) |
| 스필 처리 | 정교함 | 휴리스틱 |

## 주의사항과 팁

### 1. 스플릿(Split) 기법
선형 스캔에서 긴 라이브 범위를 중간에 분할하면 스필을 줄일 수 있습니다. LLVM의 `RegAllocGreedy`는 이 기법을 적극적으로 활용합니다.

### 2. 힌트 기반 할당
함수 호출 시 인자 레지스터(x86-64에서 rdi, rsi, rdx...)에 힌트를 주면 불필요한 mov 명령어를 줄일 수 있습니다.

### 3. 복사 합체(Copy Coalescing)
`x = y` 같은 복사 명령에서 x와 y를 같은 레지스터에 배치하면 명령어 자체가 사라집니다. Chaitin-Briggs 알고리즘의 핵심 최적화입니다.

### 4. Callee-saved vs Caller-saved
레지스터는 호출 규약에 따라 역할이 나뉩니다. Callee-saved 레지스터(rbx, r12~r15)를 사용하면 함수 호출 시 보존 비용이 발생하므로, 짧게 살아있는 변수는 Caller-saved 레지스터(rax, rcx, rdx 등)를 선호해야 합니다.

```c
// 컴파일러가 최적화할 때 고려하는 레지스터 선택
// (x86-64 Linux 기준 System V ABI)
// Caller-saved (사용 후 복원 불필요): rax, rcx, rdx, rsi, rdi, r8-r11
// Callee-saved (함수 내에서 보존 필요): rbx, rbp, r12-r15
int compute(int a, int b, int c) {
    // 컴파일러는 a, b, c (rdi, rsi, rdx로 전달됨)를
    // 적절한 레지스터에 재배치하며 최적화
    int temp = a * b;    // rcx에 임시 배치 가능
    return temp + c;     // rax로 반환
}
```

## 참고 자료

- [Linear Scan Register Allocation - Poletto & Sarkar (1999)](https://www.cse.iitm.ac.in/~krishna/cs3300/linearscan.pdf)
- [Register Allocation - Cornell CS4120 Lecture Notes](https://www.cs.cornell.edu/courses/cs4120/2023sp/notes/regalloc/)
- [Second-Chance Binpacking - Traub, Holloway, Smith](https://www.cs.tufts.edu/~nr/cs257/archive/mike-smith/pldi98-binpack.pdf)
- [LLVM Register Allocator Documentation](https://llvm.org/docs/CodeGenerator.html#register-allocator)
