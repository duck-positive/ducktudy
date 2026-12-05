---
layout: post
title: "선형 프로그래밍과 심플렉스 알고리즘 완전 정복: 최적화 문제를 다항 시간에 해결하는 수학적 방법"
date: 2026-12-05
categories: [cs, computer-science]
tags: [linear-programming, simplex, optimization, algorithm, operations-research, duality, LP]
---

물류 회사가 배송 비용을 최소화하면서 모든 주문을 처리하려면 어떻게 해야 할까? 반도체 공장이 한정된 장비로 이익을 극대화하려면? 광고 예산을 각 채널에 어떻게 배분해야 클릭률이 최대가 될까? 이 모든 문제는 수학적으로 같은 구조를 가진다. 바로 **선형 프로그래밍(Linear Programming, LP)** 문제다. 이 글에서는 LP의 수학적 기반부터 심플렉스 알고리즘의 작동 원리, 그리고 실전 구현까지 완전히 해부한다.

---

## 1. 선형 프로그래밍이란?

선형 프로그래밍은 **선형 목적함수를 선형 제약 조건 하에서 최적화(최대화 또는 최소화)**하는 문제다.

### 표준형(Standard Form)

최소화 문제의 표준형은 다음과 같다.

```
최소화: c^T x
제약:   Ax ≥ b
        x ≥ 0
```

- `x`: n차원 결정 변수 벡터
- `c`: 비용 계수 벡터
- `A`: m×n 제약 행렬
- `b`: m차원 우변 벡터

### 직관적인 예제

제과점이 케이크와 쿠키를 생산한다.

| | 케이크 1개 | 쿠키 1개 | 가용 자원 |
|--|----------|----------|----------|
| 밀가루 (kg) | 2 | 1 | 10 |
| 설탕 (kg) | 1 | 2 | 8 |
| 이익 (천원) | 5 | 4 | - |

**LP 모델링:**
- 결정 변수: x₁ = 케이크 수량, x₂ = 쿠키 수량
- 목적함수: 최대화 5x₁ + 4x₂
- 제약 조건:
  - 2x₁ + x₂ ≤ 10 (밀가루)
  - x₁ + 2x₂ ≤ 8 (설탕)
  - x₁, x₂ ≥ 0

---

## 2. 기하학적 직관: 최적해는 꼭짓점에 있다

2변수 LP는 2차원 평면에서 시각화할 수 있다. 각 제약 조건은 반평면(half-plane)을 정의하고, 모든 제약을 만족하는 영역이 **실현 가능 영역(Feasible Region)**이다.

```
x₂
 |
8|    *실현 가능 영역*
 |   /
4|  B(2,4)        목적함수 등가선: 5x₁+4x₂=k
 | /
 |/
 ----A(5,0)------> x₁
 O(0,0)
```

**LP의 핵심 정리**: 최적해는 반드시 실현 가능 영역의 **꼭짓점(vertex/corner point)** 중 하나에 존재한다.

이 정리가 중요한 이유: 꼭짓점의 수는 유한하므로, 모든 꼭짓점을 열거하면 최적해를 찾을 수 있다. 심플렉스 알고리즘은 이 아이디어를 체계화한다.

---

## 3. 심플렉스 알고리즘: 꼭짓점을 따라 걷기

**George Dantzig**이 1947년 개발한 심플렉스(Simplex) 알고리즘은 실현 가능 영역의 한 꼭짓점에서 시작해, 목적함수를 개선하는 인접 꼭짓점으로 계속 이동하다가 더 이상 개선이 불가능할 때 멈추는 방법이다.

### 슬랙 변수(Slack Variable) 도입

부등호 제약을 등호로 바꾸기 위해 슬랙 변수를 추가한다.

```
2x₁ + x₂ ≤ 10  →  2x₁ + x₂ + s₁ = 10,  s₁ ≥ 0
x₁ + 2x₂ ≤ 8   →  x₁ + 2x₂ + s₂ = 8,   s₂ ≥ 0
```

이제 4개의 변수(x₁, x₂, s₁, s₂)와 2개의 등식 제약이 있다. 등식의 수보다 변수가 많으므로, 일부 변수를 0으로 고정하고 나머지를 풀 수 있다.

**기저 변수(Basic Variable)**: 등식에서 0이 아닐 수 있는 변수
**비기저 변수(Non-basic Variable)**: 현재 0으로 고정된 변수

초기 기저 실현 가능해: x₁=0, x₂=0 → s₁=10, s₂=8 (원점 꼭짓점)

### 심플렉스 태블로(Tableau)

알고리즘은 태블로 형식으로 표현된다.

```
기저 | x₁  x₂  s₁  s₂ | RHS
-----|------------------|----
 s₁ |  2   1   1   0  |  10
 s₂ |  1   2   0   1  |   8
-----|------------------|----
  z |  -5  -4  0   0  |   0  ← 목적함수행 (최대화는 음수 계수)
```

**피벗 선택 규칙**:
1. **입력 변수(Entering)**: 목적함수행에서 가장 음수 계수를 가진 변수 선택 → x₁ (계수 -5)
2. **출력 변수(Leaving)**: 최소비율검정(Minimum Ratio Test)으로 결정
   - s₁행: 10/2 = 5
   - s₂행: 8/1 = 8
   - 최솟값 5인 s₁행 선택 → s₁이 나가고 x₁이 들어옴
3. **피벗 연산**: x₁의 열을 단위벡터로 만드는 행 연산

### 1차 피벗 후 태블로

```
기저 | x₁  x₂  s₁   s₂ | RHS
-----|-------------------|----
 x₁ |  1  1/2  1/2  0  |   5   ← s₁행 ÷ 2
 s₂ |  0  3/2  -1/2 1  |   3   ← s₂행 - x₁행
-----|-------------------|----
  z |  0  -3/2  5/2 0  |  25   ← z행 + 5×x₁행
```

현재 해: x₁=5, x₂=0, z=25. x₂의 계수가 아직 음수이므로 계속 진행.

### 2차 피벗 후

```
기저 | x₁  x₂  s₁    s₂   | RHS
-----|---------------------|----
 x₁ |  1   0   2/3  -1/3  |   4
 x₂ |  0   1  -1/3   2/3  |   2
-----|---------------------|----
  z |  0   0   2     1    |  28  ← 목적함수행의 모든 계수 ≥ 0
```

목적함수행에 음수 계수가 없다. **최적해 도달!**

**최적해**: x₁=4 (케이크 4개), x₂=2 (쿠키 2개), 최대 이익 = 28천원

---

## 4. Python으로 구현하는 심플렉스 알고리즘

### 코드 예제 2: 심플렉스 알고리즘 직접 구현

```python
import numpy as np

def simplex(c, A, b):
    """
    최대화 c^T x, 제약: Ax <= b, x >= 0
    반환: (최적값, 최적 결정변수 벡터)
    """
    m, n = A.shape
    
    # 슬랙 변수 추가하여 태블로 구성
    # [A | I | b] 형태, 목적함수행: [-c | 0 | 0]
    tableau = np.zeros((m + 1, n + m + 1))
    tableau[:m, :n] = A
    tableau[:m, n:n+m] = np.eye(m)
    tableau[:m, -1] = b
    tableau[m, :n] = -c  # 최대화: 음수 비용
    
    basis = list(range(n, n + m))  # 초기 기저: 슬랙 변수들
    
    while True:
        # 1. 피벗 열 선택: 목적함수행에서 가장 음수 계수
        pivot_col = np.argmin(tableau[m, :-1])
        if tableau[m, pivot_col] >= -1e-9:
            break  # 최적해 도달
        
        # 2. 피벗 행 선택: 최소비율검정
        ratios = []
        for i in range(m):
            if tableau[i, pivot_col] > 1e-9:
                ratios.append(tableau[i, -1] / tableau[i, pivot_col])
            else:
                ratios.append(float('inf'))
        
        pivot_row = np.argmin(ratios)
        if ratios[pivot_row] == float('inf'):
            raise ValueError("문제가 비유계(Unbounded)입니다")
        
        # 3. 피벗 연산 (행 감소)
        pivot_val = tableau[pivot_row, pivot_col]
        tableau[pivot_row] /= pivot_val
        
        for i in range(m + 1):
            if i != pivot_row:
                tableau[i] -= tableau[i, pivot_col] * tableau[pivot_row]
        
        basis[pivot_row] = pivot_col
    
    # 결과 추출
    optimal_value = tableau[m, -1]
    x = np.zeros(n)
    for i, b_var in enumerate(basis):
        if b_var < n:
            x[b_var] = tableau[i, -1]
    
    return optimal_value, x


# 제과점 예제 실행
c = np.array([5.0, 4.0])  # 목적함수 계수
A = np.array([
    [2.0, 1.0],  # 밀가루 제약
    [1.0, 2.0],  # 설탕 제약
])
b = np.array([10.0, 8.0])

opt_val, x_opt = simplex(c, A, b)
print(f"최대 이익: {opt_val:.1f} 천원")
print(f"케이크: {x_opt[0]:.1f}개, 쿠키: {x_opt[1]:.1f}개")
# 출력:
# 최대 이익: 28.0 천원
# 케이크: 4.0개, 쿠키: 2.0개
```

### 코드 예제 3: SciPy를 활용한 실전 LP

대규모 문제에는 `scipy.optimize.linprog`를 사용한다. 내부적으로 HiGHS 솔버를 사용하여 훨씬 강인하다.

```python
from scipy.optimize import linprog
import numpy as np

# 운송 문제: 3개 공장에서 4개 창고로 최소 비용 운송
# 변수: x[i][j] = 공장 i → 창고 j 운송량

costs = np.array([
    [2, 3, 1, 5],   # 공장 1 → 각 창고
    [4, 1, 3, 2],   # 공장 2 → 각 창고
    [1, 4, 2, 3],   # 공장 3 → 각 창고
]).flatten()  # 12개 변수로 평탄화

supply = [120, 80, 100]    # 각 공장 공급량
demand = [70, 90, 60, 80]  # 각 창고 수요량

n_factories, n_warehouses = 3, 4
n_vars = n_factories * n_warehouses

# 등식 제약: 각 공장의 공급량 = 운송 합계
A_eq = np.zeros((n_factories + n_warehouses, n_vars))
b_eq = supply + demand

# 공장 공급 제약
for i in range(n_factories):
    A_eq[i, i*n_warehouses:(i+1)*n_warehouses] = 1

# 창고 수요 제약
for j in range(n_warehouses):
    A_eq[n_factories + j, j::n_warehouses] = 1

result = linprog(
    c=costs,
    A_eq=A_eq,
    b_eq=b_eq,
    bounds=[(0, None)] * n_vars,  # x >= 0
    method='highs'
)

print(f"최소 운송 비용: {result.fun:.0f}")
x_matrix = result.x.reshape(n_factories, n_warehouses)
print("운송 계획:")
for i in range(n_factories):
    for j in range(n_warehouses):
        if x_matrix[i, j] > 0.01:
            print(f"  공장{i+1} → 창고{j+1}: {x_matrix[i, j]:.0f}톤")
```

---

## 5. LP 쌍대성(Duality): 모든 LP에는 쌍대 문제가 있다

LP의 가장 아름다운 이론 중 하나가 **쌍대성(Duality)**이다. 모든 최소화 LP(원문제, Primal)에는 대응하는 최대화 LP(쌍대문제, Dual)가 존재한다.

**원문제 (Primal):**
```
최소화: c^T x
제약:   Ax ≥ b, x ≥ 0
```

**쌍대문제 (Dual):**
```
최대화: b^T y
제약:   A^T y ≤ c, y ≥ 0
```

**강쌍대성(Strong Duality)**: 원문제의 최적값 = 쌍대문제의 최적값

이것의 실용적 의미: 쌍대변수 y의 값이 각 자원(제약 조건)의 **잠재 가격(Shadow Price)**이다. "밀가루를 1kg 더 확보하면 이익이 얼마나 증가하는가?"라는 질문에 답을 준다.

---

## 6. 심플렉스의 한계와 대안

### 최악의 경우 지수 시간

심플렉스는 최악의 경우 O(2^n)의 꼭짓점을 방문할 수 있다(Klee-Minty 예제). 하지만 **실제 실무에서는 대부분의 문제에서 다항 시간**에 가깝게 동작한다.

### 내점법(Interior Point Method)

**Karmarkar 알고리즘(1984)**은 최악의 경우에도 다항 시간을 보장한다. 꼭짓점이 아닌 실현 가능 영역의 내부를 통과하면서 최적해에 접근한다.

| 방법 | 최악 복잡도 | 실전 성능 | 특징 |
|------|-----------|----------|------|
| 심플렉스 | 지수 | 보통 빠름 | 작은 문제, 쌍대 정보 쉽게 획득 |
| 내점법 | 다항 | 대형 문제에 강함 | 쌍대 정보 추가 처리 필요 |

현대 솔버(CPLEX, Gurobi, HiGHS)는 두 방법 모두 구현하고 문제에 따라 자동 선택한다.

---

## 7. 정수 프로그래밍: LP의 확장

현실 문제에서는 변수가 정수이거나 0/1 이진값이어야 하는 경우가 많다(직원 수, 차량 수 등). 이를 **정수 프로그래밍(Integer Programming, IP)**이라 한다.

LP 완화(relaxation)로 초기 해를 구한 뒤 **분기한계법(Branch and Bound)**으로 정수해를 탐색하는 것이 일반적 접근이다.

```python
from scipy.optimize import milp, LinearConstraint, Bounds

# 배낭 문제(0/1 Knapsack): 무게 한도 내에서 가치 최대화
values  = [10, 20, 15, 25, 30]  # 각 아이템 가치
weights = [ 5, 10,  7, 12, 15]  # 각 아이템 무게
capacity = 30

n = len(values)
result = milp(
    c=-np.array(values, dtype=float),  # 최소화 → 음수 취함
    constraints=LinearConstraint(
        A=[weights],
        lb=[-np.inf],
        ub=[capacity]
    ),
    integrality=[1] * n,  # 모든 변수를 정수(0 or 1)로
    bounds=Bounds(lb=[0]*n, ub=[1]*n)
)

selected = [i for i in range(n) if result.x[i] > 0.5]
print(f"선택 아이템: {[i+1 for i in selected]}")
print(f"총 가치: {-result.fun:.0f}, 총 무게: {sum(weights[i] for i in selected)}")
```

---

## 8. 주의사항과 실전 팁

### 수치 안정성

부동소수점 오차로 인해 LP 솔버가 잘못된 해를 반환할 수 있다. 제약 계수의 크기 차이가 클수록 위험하다. 변수와 계수를 적절히 스케일링하거나, 솔버의 허용 오차(tolerance) 파라미터를 조정한다.

### 비현실적 모델 주의

LP 모델이 `Infeasible`(실현 불가)이나 `Unbounded`(비유계)를 반환하면 모델링 오류를 의심한다. 특히 부등호 방향 실수, 단위 불일치, 누락된 제약 조건이 흔한 원인이다.

### 대규모 희소 문제

물류·전력망 등 현실 LP는 수백만 개의 변수와 제약을 가질 수 있다. 이때 scipy보다 HiGHS, GLPK, Gurobi 같은 전문 솔버를 직접 사용하고, 행렬을 `scipy.sparse`로 표현해야 한다.

---

## 9. 정리

선형 프로그래밍은 현실 최적화 문제의 핵심 도구다. 심플렉스 알고리즘은 이론적으로는 지수 시간이지만 실무에서 놀라운 효율을 보여준다. LP 쌍대성은 비용 분석과 민감도 분석에 필수적이다.

| 개념 | 핵심 |
|------|------|
| LP 표준형 | 선형 목적함수 + 선형 제약 |
| 심플렉스 | 꼭짓점 순회, 태블로 피벗 |
| 쌍대성 | 원문제 최적 = 쌍대 최적, 그림자 가격 |
| 내점법 | 다항 시간 보장, 대형 문제 |
| 정수 LP | 분기한계법으로 정수해 탐색 |

---

## 참고 자료
- [Simplex Algorithm - Baeldung CS](https://www.baeldung.com/cs/simplex-algorithm-linear-programming)
- [Linear Programming - Cambridge Advanced Algorithms](https://www.cl.cam.ac.uk/teaching/1819/AdvAlgo/lp.pdf)
- [Simplex Method Notes - University of Washington](https://www.math.washington.edu/~burke/crs/407/notes/section2.pdf)
- [SciPy linprog Documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linprog.html)
