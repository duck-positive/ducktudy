---
layout: post
title: "게임 이론과 내시 균형 완전 정복: 알고리즘적 게임 이론과 메커니즘 설계의 수학적 토대"
date: 2026-12-24
categories: [cs, computer-science]
tags: [game-theory, nash-equilibrium, mechanism-design, auction, algorithmic-game-theory, python]
---

게임 이론(Game Theory)은 합리적인 행위자들이 상호작용하는 상황을 수학적으로 분석하는 학문이다. 경제학에서 출발했지만, 컴퓨터 과학에서는 **알고리즘적 게임 이론(Algorithmic Game Theory)**이라는 독립적인 분야로 발전했다. 네트워크 라우팅, 광고 경매, 분산 시스템의 자원 배분, 멀티 에이전트 AI까지 CS의 핵심 문제 상당수가 게임 이론으로 모델링된다.

John Nash가 1951년 증명한 **내시 균형(Nash Equilibrium)**은 "어떤 플레이어도 자신만 전략을 바꿔서는 이득을 볼 수 없는" 안정적인 전략 프로파일로, 게임 이론의 중심 개념이다.

## 게임의 정의: 표준형 게임

**표준형 게임(Normal-form game)**은 세 가지 요소로 구성된다.

- **플레이어 집합** N = {1, 2, ..., n}
- **전략 집합** Sᵢ: 각 플레이어 i의 가능한 행동
- **보상 함수** uᵢ: S₁ × S₂ × ... × Sₙ → ℝ: 전략 프로파일에 대한 플레이어 i의 보상

**죄수의 딜레마(Prisoner's Dilemma)**는 가장 유명한 예시다.

|       | B: 협력 | B: 배신 |
|-------|---------|---------|
| A: 협력 | (3, 3)  | (0, 5)  |
| A: 배신 | (5, 0)  | (1, 1)  |

두 플레이어가 모두 협력하면 (3,3)으로 더 나은 결과지만, 내시 균형은 **(배신, 배신) = (1,1)**이다. 상대가 어떤 전략을 쓰든 배신이 최선 대응(best response)이기 때문이다. 개인 합리성이 집단 최적을 달성하지 못하는 현상을 보여준다.

## 내시 균형의 수학적 정의

전략 프로파일 `s* = (s₁*, s₂*, ..., sₙ*)`가 내시 균형이 되려면, 모든 플레이어 i와 모든 전략 sᵢ ∈ Sᵢ에 대해:

```
uᵢ(sᵢ*, s₋ᵢ*) ≥ uᵢ(sᵢ, s₋ᵢ*)
```

여기서 `s₋ᵢ*`는 플레이어 i를 제외한 나머지 플레이어들의 전략이다.

**혼합 전략(Mixed Strategy)**: 순수 전략(pure strategy, 하나의 행동만 선택)이 존재하지 않는 균형은 혼합 전략으로 보완된다. 혼합 전략은 전략들의 확률 분포다. Nash(1951)는 모든 유한 게임에 최소 하나의 혼합 전략 내시 균형이 존재함을 증명했다(카쿠타니 부동점 정리 이용).

```python
import numpy as np
from scipy.optimize import linprog

def find_nash_2player_zero_sum(payoff_matrix):
    """
    2인 제로섬 게임의 내시 균형 (선형 프로그래밍으로 계산)
    payoff_matrix: 플레이어 1의 보상 행렬 (m x n)
    플레이어 2의 보상 = -payoff_matrix
    """
    m, n = payoff_matrix.shape
    
    # 플레이어 1의 최적 혼합 전략 (minimax)
    # max v s.t. A^T p ≥ v, sum(p)=1, p≥0
    # 선형 프로그래밍으로 변환: min -v
    c = np.zeros(m + 1)
    c[-1] = -1  # -v 최소화 (v 최대화)
    
    # 제약: 각 j에 대해 A[:, j]^T p - v ≥ 0
    A_ub = np.hstack([-payoff_matrix.T, np.ones((n, 1))])
    b_ub = np.zeros(n)
    
    # sum(p) = 1
    A_eq = np.ones((1, m + 1))
    A_eq[0, -1] = 0
    b_eq = np.array([1.0])
    
    bounds = [(0, None)] * m + [(None, None)]  # pᵢ ≥ 0, v 제한 없음
    
    res1 = linprog(c, A_ub=A_ub, b_ub=b_ub, A_eq=A_eq, b_eq=b_eq,
                   bounds=bounds, method='highs')
    p1 = res1.x[:m]  # 플레이어 1의 최적 혼합 전략
    v = -res1.fun    # 게임 값(value)
    
    # 플레이어 2의 최적 혼합 전략 (-payoff_matrix로 같은 계산)
    c2 = np.zeros(n + 1)
    c2[-1] = -1
    A_ub2 = np.hstack([payoff_matrix, np.ones((m, 1))])
    b_ub2 = np.zeros(m)
    A_eq2 = np.ones((1, n + 1))
    A_eq2[0, -1] = 0
    b_eq2 = np.array([1.0])
    bounds2 = [(0, None)] * n + [(None, None)]
    
    res2 = linprog(c2, A_ub=A_ub2, b_ub=b_ub2, A_eq=A_eq2, b_eq=b_eq2,
                   bounds=bounds2, method='highs')
    p2 = res2.x[:n]
    
    return p1, p2, v


# 예시: 가위바위보 (zero-sum)
rps_matrix = np.array([
    [ 0, -1,  1],  # 가위 vs (가위, 바위, 보)
    [ 1,  0, -1],  # 바위
    [-1,  1,  0],  # 보
])
p1, p2, value = find_nash_2player_zero_sum(rps_matrix)
print(f"플레이어1 전략: {p1.round(3)}")  # [1/3, 1/3, 1/3]
print(f"플레이어2 전략: {p2.round(3)}")  # [1/3, 1/3, 1/3]
print(f"게임 값: {value:.3f}")            # 0 (공정한 게임)
```

## 지배 전략과 반복 소거

**강 지배 전략(strictly dominated strategy)**은 다른 전략들에 의해 항상 더 낮은 보상을 주는 전략이다. 합리적인 플레이어는 지배된 전략을 쓰지 않으므로, 반복적으로 지배 전략을 소거하면 게임이 단순화된다.

```python
def iterated_elimination(payoffs, players=2):
    """
    반복 지배 전략 소거 (IESDS)
    payoffs: (보상행렬_플레이어1, 보상행렬_플레이어2) 튜플
    """
    u1, u2 = [p.copy().astype(float) for p in payoffs]
    rows_alive = list(range(u1.shape[0]))
    cols_alive = list(range(u1.shape[1]))
    changed = True
    
    while changed:
        changed = False
        # 행(플레이어1) 지배 검사
        to_remove_rows = []
        for i in rows_alive:
            others = [r for r in rows_alive if r != i]
            # i가 다른 모든 행에 의해 지배되는지 확인
            if any(
                all(u1[i, j] < u1[d, j] for j in cols_alive)
                for d in others
            ):
                to_remove_rows.append(i)
        for r in to_remove_rows:
            rows_alive.remove(r)
            changed = True
        
        # 열(플레이어2) 지배 검사
        to_remove_cols = []
        for j in cols_alive:
            others = [c for c in cols_alive if c != j]
            if any(
                all(u2[i, j] < u2[i, d] for i in rows_alive)
                for d in others
            ):
                to_remove_cols.append(j)
        for c in to_remove_cols:
            cols_alive.remove(c)
            changed = True
    
    return rows_alive, cols_alive
```

## 메커니즘 설계: 역 게임 이론

**메커니즘 설계(Mechanism Design)**는 "원하는 결과를 내시 균형으로 만드는 게임 규칙을 설계하는" 역 게임 이론이다. 행위자들이 자신의 이익을 추구하더라도 사회적으로 바람직한 결과가 나오도록 인센티브를 설계한다.

**비크리 경매(Vickrey Auction, 2등가 경매)**는 메커니즘 설계의 대표적 성공 사례다. 경매 참가자들이 진짜 가치 평가액(true valuation)을 입찰하는 것이 지배 전략이 되도록 설계되었다.

```python
import random

class VickreyAuction:
    """
    단일 품목 비크리 경매 (2등가 밀봉 입찰)
    - 최고가 입찰자가 낙찰
    - 낙찰가 = 2번째로 높은 입찰가
    - 진실 보고(truthful bidding)가 지배 전략
    """
    def __init__(self):
        self.bids = {}     # 입찰자 ID → 입찰가
        self.valuations = {}  # 실제 가치 (시뮬레이션용)

    def add_bidder(self, bidder_id, true_valuation, strategy='truthful'):
        self.valuations[bidder_id] = true_valuation
        if strategy == 'truthful':
            bid = true_valuation
        elif strategy == 'overbid':
            bid = true_valuation * random.uniform(1.0, 1.5)
        elif strategy == 'underbid':
            bid = true_valuation * random.uniform(0.5, 1.0)
        self.bids[bidder_id] = bid
        return bid

    def run(self):
        if not self.bids:
            return None, 0, 0
        sorted_bids = sorted(self.bids.items(), key=lambda x: x[1], reverse=True)
        winner_id, highest_bid = sorted_bids[0]
        second_price = sorted_bids[1][1] if len(sorted_bids) > 1 else 0
        
        winner_true_value = self.valuations[winner_id]
        winner_utility = winner_true_value - second_price  # 낙찰자의 효용
        
        return winner_id, second_price, winner_utility

    def verify_truthfulness(self):
        """진실 보고가 지배 전략임을 수치로 검증"""
        results = {}
        for bidder_id, true_val in self.valuations.items():
            others = [(b, bid) for b, bid in self.bids.items() if b != bidder_id]
            max_other = max(bid for _, bid in others) if others else 0
            
            # 진실 보고 시 효용
            if true_val > max_other:
                utility_truthful = true_val - max_other
            else:
                utility_truthful = 0  # 패배
            
            # 더 낮게 입찰 시 (underbidding): 이미 이기는 경우에 패배할 수 있어 손해
            # 더 높게 입찰 시 (overbidding): 가격은 여전히 2등가이므로 효용 변화 없음
            results[bidder_id] = {
                'true_value': true_val,
                'truthful_utility': utility_truthful,
                'max_other_bid': max_other,
            }
        return results


# 시뮬레이션
auction = VickreyAuction()
auction.add_bidder('A', true_valuation=100, strategy='truthful')
auction.add_bidder('B', true_valuation=80,  strategy='truthful')
auction.add_bidder('C', true_valuation=60,  strategy='truthful')

winner, price, utility = auction.run()
print(f"낙찰자: {winner}, 낙찰가(2등가): {price}")
print(f"낙찰자 효용: {utility} (진짜 가치 - 낙찰가)")

verification = auction.verify_truthfulness()
for bidder, info in verification.items():
    print(f"{bidder}: 진짜 가치={info['true_value']}, 효용={info['truthful_utility']}")
```

## VCG 메커니즘: 비크리의 일반화

**VCG(Vickrey-Clarke-Groves) 메커니즘**은 비크리 경매를 복수 품목, 복잡한 조합 환경으로 일반화한다. Google과 Microsoft의 광고 경매는 VCG 기반이다.

VCG의 핵심은 각 참가자가 받는 보상이 "그 참가자가 없었을 때 사회 후생 손실"만큼이 되도록 설계하는 것이다. 이를 통해 사회 후생 최대화가 개인에게도 최적 전략이 된다.

```python
def vcg_mechanism(bids, items):
    """
    단순화된 VCG 메커니즘 (각 입찰자가 하나의 품목에 관심 있는 경우)
    bids: {입찰자: {품목: 가치}} 딕셔너리
    반환: {입찰자: (할당 품목, 지불 금액)}
    """
    from itertools import permutations
    
    bidders = list(bids.keys())
    
    def total_welfare(assignment):
        return sum(bids[b].get(item, 0) for b, item in assignment.items())
    
    # 최적 할당 (그리디 근사)
    best_assignment = {}
    remaining_items = set(items)
    for bidder in sorted(bidders, key=lambda b: max(bids[b].values()), reverse=True):
        best_item = max(remaining_items, key=lambda i: bids[bidder].get(i, 0), default=None)
        if best_item and bids[bidder].get(best_item, 0) > 0:
            best_assignment[bidder] = best_item
            remaining_items.discard(best_item)
    
    total_w = total_welfare(best_assignment)
    
    # 각 입찰자의 VCG 지불: 자신 없을 때 나머지 후생 - 자신 있을 때 나머지 후생
    payments = {}
    for bidder in best_assignment:
        # 이 입찰자 제외 최적 할당
        excl = {b: v for b, v in bids.items() if b != bidder}
        excl_items = set(items)
        excl_assignment = {}
        for b in sorted(excl, key=lambda bb: max(excl[bb].values()), reverse=True):
            bi = max(excl_items, key=lambda i: excl[b].get(i, 0), default=None)
            if bi and excl[b].get(bi, 0) > 0:
                excl_assignment[b] = bi
                excl_items.discard(bi)
        
        welfare_without = sum(bids[b].get(item, 0) for b, item in excl_assignment.items())
        welfare_others_with = total_w - bids[bidder].get(best_assignment[bidder], 0)
        payments[bidder] = welfare_without - welfare_others_with
    
    return best_assignment, payments
```

## 무정부의 대가(Price of Anarchy)

**무정부의 대가(Price of Anarchy, PoA)**는 최악의 내시 균형에서의 사회 후생이 사회 최적 대비 얼마나 나쁜지를 나타내는 지표다.

```
PoA = 최적 사회 후생 / 최악 내시 균형에서의 사회 후생
```

예를 들어 이기적 라우팅에서 PoA가 4/3임이 증명되었다(Roughgarden & Tardos). 즉 모든 사용자가 자기 최적 경로를 선택하면 최적 대비 최대 33% 성능 저하가 발생한다. 이 분석은 ISP 네트워크 설계나 로드 밸런서 최적화에 직접 활용된다.

## 주의사항과 실용적 팁

1. **내시 균형 계산의 복잡도**: 일반 2인 비제로섬 게임의 내시 균형 계산은 PPAD-완전(PPAD-complete)이다(Daskalakis et al., 2006). 즉 P≠PPAD이면 다항 시간 알고리즘이 없다. 실용적으로는 Support Enumeration, Lemke-Howson 알고리즘 등을 사용한다.

2. **균형 선택 문제**: 게임에 균형이 여러 개일 때 플레이어들이 어느 균형으로 수렴할지는 별개의 문제다. 포컬 포인트(focal point), 정련(refinement) 등의 개념이 필요하다.

3. **반복 게임(Repeated Games)**: 같은 게임이 반복되면 "팃포탯(Tit-for-Tat)" 같은 협력 전략이 균형이 될 수 있다. 블록체인 프로토콜의 인센티브 설계에서 중요하다.

4. **불완전 정보 게임**: 플레이어가 상대 가치 평가를 모를 때는 베이즈 내시 균형(Bayesian Nash Equilibrium)이 필요하다. 광고 경매의 현실적 모델이다.

5. **컴퓨터 과학 응용**:
   - **BGP 라우팅**: 자율 시스템(AS) 간의 전략적 경로 선택
   - **P2P 네트워크**: BitTorrent의 Tit-for-Tat 프로토콜
   - **클라우드 경매**: AWS Spot 인스턴스 가격 결정
   - **멀티 에이전트 강화학습**: 에이전트 간 상호작용 모델링

게임 이론은 "합리적 행위자" 가정이 현실과 다를 수 있다는 한계가 있지만, 최악의 경우(worst case) 보장과 인센티브 호환 설계(incentive-compatible design)라는 CS적 가치를 명확하게 제공한다.

## 참고 자료
- [Algorithmic Game Theory (Nisan, Roughgarden, Tardos, Vazirani)](https://www.cambridge.org/9780521872829)
- [Beyond Nash Equilibrium: Solution Concepts for the 21st Century](https://arxiv.org/abs/0806.2139)
- [CMU CS 15-888 Computational Game Solving](https://www.cs.cmu.edu/~sandholm/cs15-888F26/Lecture_1_Introduction.pdf)
- [The Complexity of Computing a Nash Equilibrium (Daskalakis et al.)](https://arxiv.org/abs/cs/0608006)
