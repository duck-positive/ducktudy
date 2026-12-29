---
layout: post
title: "빈 패킹 문제(Bin Packing Problem) 완전 정복: NP-난해를 근사 알고리즘으로 정복하기"
date: 2026-12-29
categories: [cs, computer-science]
tags: [bin-packing, approximation-algorithms, NP-hard, combinatorial-optimization, greedy]
---

**빈 패킹 문제(Bin Packing Problem)**는 용량이 C인 동일한 빈(bin)들에 크기가 각각 다른 아이템들을 넣을 때, 필요한 빈의 최소 개수를 구하는 문제입니다. 단순해 보이지만 NP-난해(NP-hard)에 속하는 조합 최적화 문제로, 클라우드 서버 자원 할당, 파일 블록 배치, 화물 적재, 주파수 대역 할당 등 실제 시스템에서 광범위하게 나타납니다.

## 개념 설명: 문제의 정의

**형식적 정의:**
- 아이템 집합 I = {i₁, i₂, ..., iₙ}이 주어지고, 각 아이템의 크기는 s(iⱼ) ∈ (0, 1]
- 각 빈의 용량은 1 (정규화)
- 목표: 같은 빈에 담긴 아이템들의 크기 합이 1을 초과하지 않도록 하면서, 사용하는 빈의 수 최소화

**왜 NP-난해인가?**

빈 패킹의 결정 문제(k개의 빈으로 충분한가?)는 NP-완전 문제인 **파티션 문제**로 환원됩니다. 따라서 다항 시간 내에 최적해를 보장하는 알고리즘은 존재하지 않습니다(P≠NP 가정 하에).

**하한(Lower Bound):**
```
OPT ≥ ⌈Σs(iⱼ)⌉  (전체 크기의 합의 올림)
```
실제 최적값은 이보다 항상 크거나 같습니다.

## 왜 필요한가?

빈 패킹은 다양한 현실 문제와 직접 연결됩니다.

**1. 클라우드 VM 배치**: 물리 서버(빈)에 CPU·메모리 요구량이 다른 VM들(아이템)을 배치해 서버 수를 최소화합니다. AWS, Azure의 bin-packing 스케줄러가 이 문제를 풀고 있습니다.

**2. 디스크 블록 할당**: 파일 시스템에서 고정 크기 블록에 가변 크기 파일 조각을 배치할 때 단편화를 최소화합니다.

**3. 주파수 스펙트럼 할당**: 무선 통신에서 주파수 대역폭을 여러 사용자에게 배분하는 문제도 빈 패킹으로 모델링됩니다.

**4. 메모리 세그먼트 할당**: NUMA 아키텍처에서 메모리 영역을 프로세스에 배분할 때 단편화를 줄이기 위해 사용됩니다.

## 주요 근사 알고리즘 구현

### 온라인 알고리즘 (Online Algorithms)

아이템이 순서대로 도착하고, 도착 즉시 배치를 결정해야 합니다.

```python
from typing import List, Tuple

class BinPackingSolver:
    """다양한 빈 패킹 근사 알고리즘 구현"""
    
    def __init__(self, bin_capacity: float = 1.0):
        self.bin_capacity = bin_capacity
    
    def next_fit(self, items: List[float]) -> List[List[float]]:
        """
        Next Fit (NF): 현재 빈에 들어가면 넣고, 안 되면 새 빈을 엽니다.
        시간복잡도: O(n)
        근사비율: 2 (OPT의 최대 2배)
        """
        bins = []
        current_bin = []
        current_load = 0.0
        
        for item in items:
            if current_load + item <= self.bin_capacity:
                current_bin.append(item)
                current_load += item
            else:
                if current_bin:
                    bins.append(current_bin)
                current_bin = [item]
                current_load = item
        
        if current_bin:
            bins.append(current_bin)
        return bins
    
    def first_fit(self, items: List[float]) -> List[List[float]]:
        """
        First Fit (FF): 첫 번째로 들어갈 수 있는 빈에 넣습니다.
        시간복잡도: O(n²) (단순 구현), O(n log n) (균형 트리 사용 시)
        근사비율: 1.7 (OPT의 최대 1.7배)
        """
        bins = []
        loads = []  # 각 빈의 현재 적재량
        bin_contents = []
        
        for item in items:
            placed = False
            for i in range(len(bins)):
                if loads[i] + item <= self.bin_capacity:
                    bins[i].append(item)
                    loads[i] += item
                    placed = True
                    break
            
            if not placed:
                bins.append([item])
                loads.append(item)
        
        return bins
    
    def best_fit(self, items: List[float]) -> List[List[float]]:
        """
        Best Fit (BF): 넣었을 때 남은 공간이 가장 작은 빈에 넣습니다.
        시간복잡도: O(n²) (단순 구현)
        근사비율: 1.7
        """
        bins = []
        loads = []
        
        for item in items:
            best_idx = -1
            best_remaining = float('inf')
            
            for i in range(len(bins)):
                remaining = self.bin_capacity - loads[i]
                if remaining >= item and remaining < best_remaining:
                    best_remaining = remaining
                    best_idx = i
            
            if best_idx == -1:
                bins.append([item])
                loads.append(item)
            else:
                bins[best_idx].append(item)
                loads[best_idx] += item
        
        return bins
    
    def first_fit_decreasing(self, items: List[float]) -> List[List[float]]:
        """
        First Fit Decreasing (FFD): 아이템을 내림차순 정렬 후 First Fit 적용.
        시간복잡도: O(n log n)
        근사비율: 11/9 ≈ 1.222 (OPT ≥ 1인 경우, Johnson 1973)
        """
        sorted_items = sorted(items, reverse=True)
        return self.first_fit(sorted_items)
    
    def best_fit_decreasing(self, items: List[float]) -> List[List[float]]:
        """
        Best Fit Decreasing (BFD): 아이템을 내림차순 정렬 후 Best Fit 적용.
        근사비율: 11/9 (FFD와 동일)
        """
        sorted_items = sorted(items, reverse=True)
        return self.best_fit(sorted_items)


# 성능 비교 실험
import random
random.seed(42)

# 100개 아이템, 크기는 (0, 1] 사이 균일 분포
items = [random.uniform(0.1, 0.9) for _ in range(50)]

solver = BinPackingSolver(bin_capacity=1.0)

# 각 알고리즘 실행
nf_result = solver.next_fit(items)
ff_result = solver.first_fit(items)
bf_result = solver.best_fit(items)
ffd_result = solver.first_fit_decreasing(items)
bfd_result = solver.best_fit_decreasing(items)

# 이론적 하한 계산
lower_bound = -(-sum(items) // 1)  # 올림 나눗셈

print("=== 빈 패킹 알고리즘 성능 비교 ===")
print(f"아이템 수: {len(items)}, 전체 크기 합: {sum(items):.2f}")
print(f"이론적 하한(OPT ≥): {int(lower_bound)}")
print(f"Next Fit:            {len(nf_result)} 빈")
print(f"First Fit:           {len(ff_result)} 빈")
print(f"Best Fit:            {len(bf_result)} 빈")
print(f"First Fit Decreasing:{len(ffd_result)} 빈")
print(f"Best Fit Decreasing: {len(bfd_result)} 빈")
```

### 오프라인 알고리즘과 근사비율 증명

FFD의 근사비율 11/9는 Johnson(1973)에 의해 증명되었으며, 이는 다음을 의미합니다:

```
FFD(I) ≤ (11/9) · OPT(I) + 6/9
```

이 경계는 타이트합니다. 즉, 다음과 같은 worst-case 입력이 존재합니다:

```python
def ffd_worst_case_example():
    """
    FFD가 OPT 대비 11/9에 가까운 최악의 경우를 생성합니다.
    6k개 아이템: 2k개는 크기 1/2+ε, 2k개는 1/4+ε, 2k개는 1/4-2ε
    OPT = 3k 빈, FFD = 11k/3 ≈ 11/9 · OPT 빈
    """
    k = 3
    eps = 0.001
    
    items = []
    items.extend([0.5 + eps] * (2 * k))   # 큰 아이템 (각 빈에 1개만 들어감)
    items.extend([0.25 + eps] * (2 * k))  # 중간 아이템
    items.extend([0.25 - 2*eps] * (2 * k)) # 작은 아이템
    
    solver = BinPackingSolver()
    
    # OPT: (1/2+ε) + (1/4+ε) + (1/4-2ε) = 1 → 3k 빈에 모두 들어감
    # FFD: 큰 것 먼저 → 각 빈에 큰 것 1개만, 나머지 넣을 공간 부족
    
    ffd_bins = solver.first_fit_decreasing(items)
    print(f"최악의 경우 (k={k}):")
    print(f"  아이템 수: {len(items)}")
    print(f"  OPT (이론): {3*k} 빈")
    print(f"  FFD 사용: {len(ffd_bins)} 빈")
    print(f"  비율: {len(ffd_bins) / (3*k):.3f} (11/9 ≈ {11/9:.3f})")

ffd_worst_case_example()
```

### 더 나은 근사: Asymptotic PTAS

PTAS(Polynomial-Time Approximation Scheme)를 사용하면 임의의 ε > 0에 대해 (1+ε) · OPT에 근사할 수 있지만, 아이템 크기가 0에 가까울수록 빈 수가 폭발하는 문제가 있습니다. 실용적으로는 **Asymptotic PTAS(APTAS)**가 사용됩니다:

```
A(I) ≤ (1+ε) · OPT(I) + f(1/ε)
```

여기서 f(1/ε)는 ε에만 의존하는 함수입니다.

## 주의사항과 팁

### 1. 온라인 vs 오프라인
모든 아이템을 미리 알 수 있다면 FFD/BFD를 사용하세요. 스트리밍 환경에서는 Next Fit 또는 First Fit을 사용하되, 메모리 제약에 따라 열어둘 빈의 수를 제한해야 합니다.

### 2. 아이템 분류로 성능 향상
아이템을 크기에 따라 그룹화(Large: > 1/2, Medium: > 1/3, Small: ≤ 1/3)하면 더 정교한 배치 전략을 세울 수 있습니다. Modified FFD(MFFD)는 이 아이디어를 활용하여 71/60 OPT + O(1)을 달성합니다.

### 3. 다차원 빈 패킹
실제 클라우드 환경에서는 CPU, 메모리, 네트워크 대역폭을 모두 고려해야 합니다. 이를 **벡터 빈 패킹(Vector Bin Packing)**이라 하며, First Fit Decreasing을 각 차원의 가중합으로 확장합니다.

```python
def vector_bin_packing_first_fit(
    items: List[Tuple[float, float]],  # (CPU 요구량, 메모리 요구량)
    bin_cpu: float = 1.0,
    bin_mem: float = 1.0
) -> List[List[Tuple[float, float]]]:
    """2차원 빈 패킹: CPU와 메모리 양쪽을 고려"""
    bins = []
    loads_cpu = []
    loads_mem = []
    
    # 가중합 기준 내림차순 정렬 (도트 프로덕트)
    sorted_items = sorted(items, key=lambda x: x[0] + x[1], reverse=True)
    
    for cpu, mem in sorted_items:
        placed = False
        for i in range(len(bins)):
            if loads_cpu[i] + cpu <= bin_cpu and loads_mem[i] + mem <= bin_mem:
                bins[i].append((cpu, mem))
                loads_cpu[i] += cpu
                loads_mem[i] += mem
                placed = True
                break
        
        if not placed:
            bins.append([(cpu, mem)])
            loads_cpu.append(cpu)
            loads_mem.append(mem)
    
    return bins

# VM 배치 예제
vm_requests = [
    (0.3, 0.5),   # VM1: CPU 30%, 메모리 50%
    (0.4, 0.2),   # VM2: CPU 40%, 메모리 20%
    (0.1, 0.4),   # VM3: CPU 10%, 메모리 40%
    (0.6, 0.3),   # VM4: CPU 60%, 메모리 30%
    (0.2, 0.6),   # VM5: CPU 20%, 메모리 60%
]

servers = vector_bin_packing_first_fit(vm_requests)
print(f"\n=== 클라우드 VM 배치 (서버 수: {len(servers)}) ===")
for i, server in enumerate(servers):
    total_cpu = sum(vm[0] for vm in server)
    total_mem = sum(vm[1] for vm in server)
    print(f"서버 {i+1}: {len(server)}개 VM, CPU {total_cpu:.1f}, 메모리 {total_mem:.1f}")
```

### 4. 실용적인 선택 가이드

| 상황 | 권장 알고리즘 | 이유 |
|------|-------------|------|
| 아이템을 미리 알 수 있음 | FFD / BFD | 11/9 근사, O(n log n) |
| 실시간 스트리밍 | First Fit | 1.7 근사, 단순 구현 |
| 메모리 제약 (온라인) | Next Fit | O(1) 추가 공간 |
| 최적에 가까운 해 필요 | ILP / DP (소규모) | 최적해, 지수 시간 |
| 매우 큰 문제 | Column Generation | LP 완화 + 제한적 열 생성 |

## 참고 자료

- [Bin Packing Survey - Coffman, Garey, Johnson](https://www.ics.uci.edu/~goodrich/teach/cs165/notes/BinPackingSurvey.pdf)
- [Bin Packing: Two Approximation Algorithms (arXiv:1508.01376)](https://arxiv.org/pdf/1508.01376)
- [A Tight 2-Approximation for Bin Packing with Setups (arXiv:2512.24785)](https://arxiv.org/pdf/2512.24785)
- [Modified First-Fit-Decreasing - Wikipedia](https://www.wikipedia.org/wiki/Modified_first-fit-decreasing)
