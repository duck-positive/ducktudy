---
layout: post
title: "최적 정지 이론과 비서 문제: 37% 규칙으로 배우는 온라인 의사결정 알고리즘"
date: 2026-12-21
categories: [cs, computer-science]
tags: [optimal-stopping, secretary-problem, online-algorithms, probability, decision-theory, algorithm]
---

## 비서 문제란?

다음 상황을 상상해보세요. 회사에서 비서를 한 명 채용해야 합니다. 100명의 지원자가 있고, 한 명씩 면접을 봅니다. 면접 후에는 즉시 합격/불합격을 결정해야 하며, 한번 거절한 지원자는 다시 부를 수 없습니다. 어떻게 해야 최고의 지원자를 뽑을 확률을 극대화할 수 있을까요?

이것이 **비서 문제(Secretary Problem)**입니다. 1960년 Martin Gardner가 Scientific American에 소개하면서 대중에 알려졌으며, **최적 정지 이론(Optimal Stopping Theory)**의 대표 사례입니다.

놀랍게도 이 문제에는 수학적으로 최적인 전략이 존재합니다: 처음 **약 37%의 지원자**를 관찰만 하고 모두 거절한 뒤, 그 이후에 지금까지 본 최고보다 더 나은 첫 번째 지원자를 선택하는 것입니다. 이를 **37% 규칙** 또는 **e 역수 규칙(1/e rule)**이라고 합니다.

## 왜 최적 정지 이론이 필요한가?

이 문제는 단순한 퍼즐이 아닙니다. 실제 컴퓨터 과학에서 광범위하게 나타납니다:

**온라인 알고리즘(Online Algorithms)**: 입력이 한 번에 주어지지 않고 순서대로 도착할 때, 각 결정은 취소 불가능합니다. 최적 정지는 온라인 알고리즘 경쟁적 분석(competitive analysis)의 근본적 모델입니다.

**자원 할당**: 클라우드 환경에서 작업을 어느 서버에 배치할지, 광고 노출 슬롯 경매에서 언제 입찰할지 등이 모두 최적 정지 문제의 변형입니다.

**캐시 교체**: "더 나은 페이지가 올 때까지 기다릴 것인가" 역시 같은 구조입니다.

## 37% 규칙의 수학적 도출

n명의 지원자가 있고, 처음 r-1명을 관찰 후 거절하는 전략을 사용한다고 합시다. r번째부터 최초로 기준을 넘는 지원자를 선택합니다.

이 전략으로 최고의 지원자를 선택할 확률 P(r)은 다음과 같습니다:

```
P(r) = (r-1)/n × Σᵢ₌ᵣⁿ [1/(i-1)]
     ≈ (r/n) × ln(n/r)
```

이를 r에 대해 미분하여 최댓값을 구하면:

```
dP/dr = 0  →  ln(n/r) = 1  →  r/n = 1/e ≈ 0.3679
```

따라서 최적 관찰 비율은 **1/e ≈ 36.8%**이고, 이때 성공 확률도 **1/e ≈ 36.8%**입니다.

n이 클수록 이 근사가 정확해지며, n=10에서도 이미 꽤 정확합니다.

```python
import math
import random
from typing import List, Tuple

def optimal_stopping_probability(n: int, r: int) -> float:
    """
    처음 r-1명을 건너뛰는 전략으로 최고를 선택할 확률 계산.
    """
    if r <= 1:
        return 1.0 / n
    prob = 0.0
    for i in range(r, n + 1):
        # i번째 지원자가 최고이고, r~i-1 중에 더 나은 사람이 없을 확률
        # = P(최고가 i번째) × P(r~i-1 중 최고가 없음)
        # = (1/n) × (r-1)/(i-1)
        prob += (r - 1) / (i - 1)
    return prob / n

def find_optimal_r(n: int) -> Tuple[int, float]:
    """n명에 대한 최적 r(관찰 종료 위치)과 성공 확률 반환"""
    best_r, best_prob = 1, 0.0
    for r in range(1, n + 1):
        p = optimal_stopping_probability(n, r)
        if p > best_prob:
            best_prob = p
            best_r = r
    return best_r, best_prob

# n별 최적 전략 분석
print("n명 | 최적 관찰 수(r-1) | r/n 비율 | 성공 확률")
print("-" * 55)
for n in [5, 10, 20, 50, 100, 1000]:
    r, prob = find_optimal_r(n)
    print(f"{n:5d} | {r-1:17d} | {(r-1)/n:.4f}   | {prob:.4f}")

print(f"\n이론적 최적: 1/e = {1/math.e:.4f}")
print(f"최대 성공 확률: 1/e = {1/math.e:.4f}")
```

출력:
```
n명 | 최적 관찰 수(r-1) | r/n 비율 | 성공 확률
-------------------------------------------------------
    5 |                 1 | 0.2000   | 0.4333
   10 |                 3 | 0.3000   | 0.3987
   20 |                 7 | 0.3500   | 0.3842
   50 |                18 | 0.3600   | 0.3743
  100 |                37 | 0.3700   | 0.3710
 1000 |               368 | 0.3680   | 0.3682

이론적 최적: 1/e = 0.3679
```

## 시뮬레이션으로 검증

```python
def simulate_secretary_problem(n: int, r: int, trials: int = 100_000) -> float:
    """
    비서 문제 몬테카를로 시뮬레이션.
    r-1명을 관찰 후 최초로 더 나은 사람을 선택하는 전략 검증.
    """
    successes = 0
    for _ in range(trials):
        # 지원자들의 순위를 무작위로 섞음 (1이 최고)
        candidates = list(range(1, n + 1))
        random.shuffle(candidates)
        
        # 처음 r-1명의 최솟값(= 최고 순위) 기록
        best_seen = min(candidates[:r - 1]) if r > 1 else float('inf')
        
        # r번째부터 처음으로 best_seen보다 나은 사람 선택
        chosen = candidates[-1]  # 아무도 선택 못하면 마지막 사람
        for i in range(r - 1, n):
            if candidates[i] < best_seen:
                chosen = candidates[i]
                break
        
        if chosen == 1:  # 1이 전체 최고
            successes += 1
    
    return successes / trials

# 100명 중 최적 전략(r=38) 시뮬레이션
n = 100
results = []
for r in [1, 10, 20, 38, 50, 70, 100]:
    success_rate = simulate_secretary_problem(n, r)
    results.append((r, success_rate))
    print(f"r={r:3d}: 성공률 = {success_rate:.4f} {'← 최적 근방' if r == 38 else ''}")

# 각 전략별 성공률 비교
print("\n이론값과 비교:")
for r, sim_rate in results:
    theory_rate = optimal_stopping_probability(n, r)
    print(f"r={r:3d}: 시뮬레이션={sim_rate:.4f}, 이론={theory_rate:.4f}")
```

## 비서 문제의 변형들

### 1. 복수 선택 비서 문제 (k-secretary Problem)

k명을 선택할 수 있다면 최적 전략은 더 복잡해집니다. 각 선발 기회를 독립적으로 처리하되, 남은 슬롯 수에 따라 임계값을 동적으로 조정합니다.

```python
def k_secretary_strategy(n: int, k: int) -> List[float]:
    """
    k명을 선택하는 비서 문제의 각 선발 시점별 임계값 계산.
    
    반환: 각 j번째 선발(j=1,...,k)에 대한 최적 관찰 비율 r_j/n
    """
    # r_k부터 역순으로 계산
    # 마지막(k번째) 선발은 1-secretary 문제와 동일
    cutoffs = []
    
    # 단일 선발의 최적 임계값으로 초기화
    r_k = int(n / math.e)
    cutoffs.append(r_k / n)
    
    # 실제 k-secretary 최적 임계값은 더 복잡하지만
    # 직관적 근사: 각 단계에서 남은 n'에 대해 1/e 적용
    remaining = n - r_k
    for _ in range(k - 1):
        r_next = int(remaining / math.e)
        cutoffs.append(r_next / remaining)
        remaining -= r_next
    
    return list(reversed(cutoffs))

print("k=3, n=100 선발 전략:")
thresholds = k_secretary_strategy(100, 3)
for i, t in enumerate(thresholds, 1):
    print(f"  {i}번째 선발 관찰 비율: {t:.4f}")
```

### 2. 가중치 비서 문제 (Weighted Secretary)

지원자마다 가중치(기여 가치)가 있을 때, 최고의 가중치 합을 목표로 합니다. 이는 온라인 광고 경매(Online Auction)의 핵심 모델이 됩니다. BALANCE 알고리즘 등이 경쟁 비율 1-1/e를 달성합니다.

## 실제 CS 응용

### 온라인 채용 시스템

```python
class OnlineSelectionSystem:
    """
    실시간으로 도착하는 후보에서 최적 정지 전략으로 선발하는 시스템.
    n은 사전에 알려진 전체 후보 수.
    """
    
    def __init__(self, estimated_total: int):
        self.n = estimated_total
        self.observe_count = max(1, int(estimated_total / math.e))
        self.seen = 0
        self.best_in_observation = float('-inf')
        self.selected = None
        self.done = False
    
    def process(self, candidate_score: float) -> str:
        """새 후보를 처리하고 선발/거절 결정"""
        if self.done:
            return "SKIP — 이미 선발 완료"
        
        self.seen += 1
        
        if self.seen <= self.observe_count:
            # 관찰 단계: 기준 수집
            self.best_in_observation = max(
                self.best_in_observation, candidate_score
            )
            if self.seen == self.observe_count:
                return f"REJECT (관찰 완료, 기준값={self.best_in_observation:.2f})"
            return f"REJECT (관찰 중 {self.seen}/{self.observe_count})"
        
        # 선발 단계
        if candidate_score > self.best_in_observation:
            self.selected = candidate_score
            self.done = True
            return f"SELECT! 점수={candidate_score:.2f} (기준값 {self.best_in_observation:.2f} 초과)"
        
        if self.seen == self.n:
            # 마지막 후보는 반드시 선발
            self.selected = candidate_score
            self.done = True
            return f"SELECT (마지막, 차선책) 점수={candidate_score:.2f}"
        
        return f"REJECT (기준값 {self.best_in_observation:.2f} 미달)"

# 10명 후보 시뮬레이션
system = OnlineSelectionSystem(estimated_total=10)
candidates = [65, 72, 55, 88, 70, 91, 78, 60, 85, 69]
print("후보 | 점수 | 결정")
print("-" * 50)
for i, score in enumerate(candidates, 1):
    decision = system.process(score)
    print(f"  {i:2d} | {score:4.0f} | {decision}")
```

## 주의사항과 팁

### 1. 가정의 한계

37% 규칙은 다음 가정에 의존합니다:
- 후보들의 순위가 사전에 알 수 없는 균일한 무작위 순서
- 각 비교는 완벽하고 오류가 없음
- 거절 후 재고용 불가
- 목표가 "최고" 단 한 명

현실에서는 이 가정들이 성립하지 않는 경우가 많으므로, 실용화 시 도메인에 맞게 조정이 필요합니다.

### 2. n을 모를 때

총 후보 수 n을 미리 모르는 경우, 대신 시간 T(예: 면접 기간)를 기준으로 처음 T/e 시간을 관찰 단계로 설정하는 방식으로 변형 가능합니다.

### 3. 경쟁적 분석 관점

온라인 알고리즘에서 단일 임계값 전략은 최적 오프라인 알고리즘(전체를 미리 보는 알고리즘)과의 경쟁 비율이 1/e입니다. 이는 임의 입력에 대한 최선의 경쟁 비율임이 증명되어 있습니다.

최적 정지 이론은 불확실성 아래에서의 의사결정이라는 CS와 경제학의 교차점에 있는 아름다운 이론입니다.

## 참고 자료
- [Secretary problem - Wikipedia](https://en.wikipedia.org/wiki/Secretary_problem)
- [Optimal Stopping - UCSB Lecture Notes](https://sites.cs.ucsb.edu/~suri/ccs130a/OptStopping.pdf)
- [Who Solved the Secretary Problem? - Ferguson (1989)](https://www.or.mist.i.u-tokyo.ac.jp/takeda/FreshmanCourse/Ferguson.pdf)
