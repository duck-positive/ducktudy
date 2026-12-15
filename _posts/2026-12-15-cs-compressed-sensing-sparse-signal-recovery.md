---
layout: post
title: "압축 센싱(Compressed Sensing) 완전 정복: 나이퀴스트 한계를 깨는 희소 신호 복원 이론"
date: 2026-12-15
categories: [cs, computer-science]
tags: [compressed-sensing, sparse-recovery, signal-processing, linear-algebra, algorithms, machine-learning]
---

## 압축 센싱이란 무엇인가?

1920년대에 정립된 **나이퀴스트-섀넌 샘플링 정리**는 신호를 완벽히 복원하려면 최고 주파수의 2배 이상으로 샘플링해야 한다고 말한다. 수십 년간 이것은 절대 불변의 법칙으로 여겨졌다. 하지만 2004~2006년, Emmanuel Candès, Terence Tao, David Donoho의 연구는 이 상식을 뒤집었다.

**압축 센싱(Compressed Sensing, CS)** 혹은 **압축 샘플링(Compressive Sampling)**은 신호가 어떤 기저(basis)에서 **희소(sparse)**하다면, 나이퀴스트 한계보다 훨씬 적은 측정으로 완벽히 복원할 수 있음을 증명한다.

### 직관적 이해

자연 신호의 대부분은 어떤 변환 도메인에서 희소하다:
- **음성 신호**: 푸리에 도메인에서 적은 주파수 성분만 활성
- **이미지**: 웨이블릿 도메인에서 대부분의 계수가 0 근처
- **MRI 스캔**: k-공간에서 의미 있는 성분이 드문드문 분포
- **추천 시스템**: 사용자-아이템 행렬이 저랭크(low-rank) = 희소

k-희소 신호란 n개의 원소 중 최대 k개만 0이 아닌 신호다 (k << n).

## 왜 필요한가?

### 실용적 응용

1. **MRI 가속화**: 환자가 움직이지 않고 견딜 수 있는 시간이 제한적. CS는 측정 횟수를 1/10로 줄이면서 화질을 유지
2. **단일 픽셀 카메라(Single-Pixel Camera)**: 1개의 광검출기와 디지털 마이크로미러로 고해상도 이미지 획득
3. **IoT 센서**: 배터리 수명이 제한된 환경에서 최소 측정으로 최대 정보 추출
4. **GPS 수신기**: 적은 위성 신호로 정밀 위치 추정
5. **유전체학**: 수백만 개의 SNP 중 질병과 관련된 소수를 적은 테스트로 발견

## 수학적 기초

### 문제 정의

n차원 희소 신호 **x** (‖x‖₀ = k, 즉 k개만 비영)를 측정 행렬 **Φ** (m×n, m << n)로 측정하여 m차원 측정 벡터 **y**를 얻는다:

```
y = Φx        (m << n, 언더결정 시스템)
```

이 시스템은 무수히 많은 해를 가지므로, 희소성 조건을 활용해 유일한 해를 찾아야 한다.

### L0 최소화 (불가능)

이상적으로는 비영 원소 수를 최소화하면 된다:

```
min ‖x‖₀    s.t.  y = Φx
```

그러나 이 문제는 NP-hard다. 가능한 k-희소 부분집합이 C(n,k)가지이기 때문이다.

### L1 완화: Basis Pursuit

Candès와 Tao는 L0을 L1로 완화해도 같은 해를 얻을 수 있음을 증명했다:

```
min ‖x‖₁    s.t.  y = Φx
```

이것이 **Basis Pursuit**이며, 볼록 최적화(convex optimization)로 다항 시간에 풀 수 있다.

### 제한 등장성 조건(RIP: Restricted Isometry Property)

행렬 **Φ**가 k-차 RIP를 만족한다는 것은, 임의의 k-희소 벡터 **x**에 대해:

```
(1 - δₖ)‖x‖₂² ≤ ‖Φx‖₂² ≤ (1 + δₖ)‖x‖₂²
```

가 성립함을 의미한다 (δₖ < 1은 RIP 상수). 직관적으로: **Φ**가 k-희소 신호의 에너지를 근사적으로 보존한다는 뜻이다.

**정리**: δ₂ₖ < √2 - 1 ≈ 0.414이면 Basis Pursuit가 k-희소 신호를 정확히 복원한다.

**어떤 행렬이 RIP를 만족하는가?**
- m × n 가우시안 랜덤 행렬: m = O(k log(n/k)) 행으로 충분
- 부분 푸리에 행렬: m = O(k log⁴ n) 행으로 충분

## 실제 구현 예제

### 예제 1: Python으로 압축 센싱 전체 파이프라인 구현

```python
"""
압축 센싱 완전 구현:
1. 희소 신호 생성
2. 가우시안 랜덤 행렬로 압축 측정
3. L1 최소화(LASSO)로 복원
4. 복원 품질 평가
"""
import numpy as np
from scipy.optimize import linprog

def generate_sparse_signal(n: int, k: int, seed: int = 42) -> np.ndarray:
    """n차원 k-희소 신호 생성"""
    rng = np.random.RandomState(seed)
    x = np.zeros(n)
    support = rng.choice(n, k, replace=False)  # 비영 위치 무작위 선택
    x[support] = rng.randn(k)                  # 비영 값 가우시안
    return x

def compressed_measure(x: np.ndarray, m: int, seed: int = 0) -> tuple:
    """
    가우시안 랜덤 행렬로 압축 측정
    Returns: (y, Phi) — 측정 벡터와 측정 행렬
    """
    n = len(x)
    rng = np.random.RandomState(seed)
    # 각 원소가 N(0, 1/m)인 행렬 → RIP 만족 (m = O(k log n) 행이면 충분)
    Phi = rng.randn(m, n) / np.sqrt(m)
    y = Phi @ x
    return y, Phi

def basis_pursuit_l1(y: np.ndarray, Phi: np.ndarray) -> np.ndarray:
    """
    Basis Pursuit: min ‖x‖₁  s.t.  Φx = y
    
    변수 치환: x = x⁺ - x⁻, t = x⁺ + x⁻ 로 LP로 변환
    min 1ᵀt  s.t.  Φ(x⁺ - x⁻) = y, x⁺,x⁻ ≥ 0, t = x⁺ + x⁻
    """
    m, n = Phi.shape

    # LP 변수: [x+, x-, t] (각 n차원)
    # 목적함수: min t (t = x+ + x-)
    c = np.concatenate([np.zeros(2*n), np.ones(n)])

    # 등호 제약: Phi(x+ - x-) = y
    A_eq = np.hstack([Phi, -Phi, np.zeros((m, n))])
    b_eq = y

    # 부등호 제약: x+ - t ≤ 0, x- - t ≤ 0  → t ≥ |x|
    # (x+ - t ≤ 0): [I, 0, -I]
    # (x- - t ≤ 0): [0, I, -I]
    eye_n = np.eye(n)
    neg_eye = -np.eye(n)
    A_ub = np.block([
        [eye_n, np.zeros((n,n)), neg_eye],
        [np.zeros((n,n)), eye_n, neg_eye]
    ])
    b_ub = np.zeros(2*n)

    bounds = [(0, None)] * (3*n)

    result = linprog(c, A_ub=A_ub, b_ub=b_ub,
                     A_eq=A_eq, b_eq=b_eq,
                     bounds=bounds, method='highs')

    if result.success:
        x_plus = result.x[:n]
        x_minus = result.x[n:2*n]
        return x_plus - x_minus
    else:
        raise ValueError(f"LP 실패: {result.message}")

# --- 실험 실행 ---
if __name__ == "__main__":
    n = 256   # 신호 차원
    k = 10    # 희소도 (비영 원소 수)
    m = 60    # 측정 수 (m << n, 약 나이퀴스트의 23%)

    print(f"신호 차원 n={n}, 희소도 k={k}, 측정 수 m={m}")
    print(f"압축률: {m/n*100:.1f}%\n")

    x_true = generate_sparse_signal(n, k)
    y, Phi = compressed_measure(x_true, m)

    x_recovered = basis_pursuit_l1(y, Phi)

    # 복원 오차 평가
    error = np.linalg.norm(x_recovered - x_true) / np.linalg.norm(x_true)
    support_true = set(np.where(np.abs(x_true) > 1e-6)[0])
    support_rec  = set(np.where(np.abs(x_recovered) > 0.1)[0])
    support_match = len(support_true & support_rec) / k

    print(f"상대 오차:  {error:.2e}")
    print(f"지지집합 정확도: {support_match*100:.1f}%")
    print(f"복원 {'성공' if error < 0.01 else '실패'} (오차 < 1% 기준)")
```

### 예제 2: OMP (Orthogonal Matching Pursuit) 그리디 알고리즘

L1 최소화보다 훨씬 빠른 그리디 방법인 **OMP**를 직접 구현해보자.

```python
"""
OMP (Orthogonal Matching Pursuit): 그리디 압축 센싱 복원
시간복잡도: O(k * m * n) — Basis Pursuit LP보다 훨씬 빠름
"""
import numpy as np

def omp(y: np.ndarray, Phi: np.ndarray, k: int,
        tol: float = 1e-6) -> np.ndarray:
    """
    OMP 알고리즘:
    1. 현재 잔차(residual)와 가장 상관 높은 열(원소) 선택
    2. 선택된 열들로 최소제곱 풀기
    3. 잔차 업데이트
    4. k번 반복
    
    Args:
        y:   m차원 측정 벡터
        Phi: m×n 측정 행렬
        k:   희소도 (최대 비영 원소 수)
    Returns:
        x_hat: n차원 복원 신호
    """
    m, n = Phi.shape
    x_hat = np.zeros(n)
    residual = y.copy()
    support = []

    # 각 열을 단위벡터로 정규화
    norms = np.linalg.norm(Phi, axis=0, keepdims=True)
    Phi_normalized = Phi / (norms + 1e-12)

    for iteration in range(k):
        # Step 1: 잔차와의 내적이 최대인 열 선택
        correlations = np.abs(Phi_normalized.T @ residual)
        correlations[support] = -1  # 이미 선택된 열 제외
        new_idx = int(np.argmax(correlations))
        support.append(new_idx)

        # Step 2: 선택된 열들로 최소제곱 풀기 (orthogonal projection)
        Phi_S = Phi[:, support]  # m × |S| 부분 행렬
        # min ‖y - Phi_S @ c‖₂ → 정규방정식으로 풀기
        c, _, _, _ = np.linalg.lstsq(Phi_S, y, rcond=None)

        # Step 3: 잔차 업데이트
        residual = y - Phi_S @ c

        # 수렴 판정
        if np.linalg.norm(residual) < tol:
            break

    # 복원 신호 조립
    for i, idx in enumerate(support):
        x_hat[idx] = c[i]

    return x_hat

# --- OMP vs Basis Pursuit 비교 ---
def compare_algorithms(n=256, k=10, m=60, n_trials=10):
    import time
    rng = np.random.RandomState(99)

    omp_errors, omp_times = [], []
    for trial in range(n_trials):
        x = np.zeros(n)
        idx = rng.choice(n, k, replace=False)
        x[idx] = rng.randn(k)

        Phi = rng.randn(m, n) / np.sqrt(m)
        y = Phi @ x

        t0 = time.time()
        x_omp = omp(y, Phi, k)
        omp_times.append(time.time() - t0)
        omp_errors.append(np.linalg.norm(x_omp - x) / (np.linalg.norm(x) + 1e-12))

    print(f"OMP (k={k}, m={m}, n={n}):")
    print(f"  평균 상대 오차: {np.mean(omp_errors):.2e} ± {np.std(omp_errors):.2e}")
    print(f"  평균 실행 시간: {np.mean(omp_times)*1000:.2f} ms")
    print(f"  복원 성공률: {sum(e < 0.01 for e in omp_errors)/n_trials*100:.0f}%")

if __name__ == "__main__":
    compare_algorithms()
```

## 주의사항과 실전 팁

### 1. 측정 행렬 선택이 핵심
가우시안 랜덤 행렬은 이론적으로 최적이지만 실용적으로 느리다. 실제로는:
- **부분 하다마르 행렬**: 빠른 Walsh-Hadamard 변환 활용
- **부분 푸리에 행렬**: FFT로 O(m log n) 행렬-벡터 곱
- **구조화된 랜덤 행렬**: 하드웨어 친화적이고 RIP 만족

### 2. 희소성 가정 검증 필수
CS는 신호가 어떤 기저에서 희소해야 한다. 웨이블릿, DCT, 사전 학습된 기저(dictionary learning) 등을 미리 선택해야 한다.

### 3. 노이즈 대응: LASSO
실제 측정에는 항상 노이즈가 있다. 이때는 Basis Pursuit 대신 **LASSO**를 사용한다:

```
min ‖x‖₁    s.t.  ‖y - Φx‖₂ ≤ ε
```

### 4. 복원 알고리즘 선택 기준

| 알고리즘 | 복원 품질 | 속도 | 조건 |
|---|---|---|---|
| Basis Pursuit (LP) | 최고 | 느림 | δ₂ₖ < 0.414 |
| LASSO | 우수 | 중간 | δ₂ₖ < 0.414 |
| OMP | 좋음 | 빠름 | m ≥ 2k log n |
| CoSaMP | 좋음 | 빠름 | δ₄ₖ < 0.472 |
| Subspace Pursuit | 좋음 | 빠름 | δ₃ₖ < 0.577 |

### 5. 딥러닝과의 융합
최근에는 **Learned CS** 연구가 활발하다. LISTA(Learned ISTA), Deep Unfolding 등의 방법으로 CS 복원 네트워크를 종단간(end-to-end) 학습해 더 적은 측정으로도 고품질 복원을 달성한다.

압축 센싱은 나이퀴스트 한계를 넘어서는 것이 불가능하다는 고정관념을 깨고, 희소성이라는 자연의 구조를 적극 활용하는 아름다운 이론이다. MRI에서 이미지 압축, 천문학 데이터까지 다양한 분야에서 혁명을 일으키고 있다.

## 참고 자료

- [Stanford CS265: Compressed Sensing Lecture](https://web.stanford.edu/class/cs265/Lectures/Lecture9/l9.pdf)
- [Piotr Indyk: Tutorial on Compressed Sensing (MIT)](https://people.csail.mit.edu/indyk/princeton.pdf)
- [Sparsity-Aware Learning and Compressed Sensing: An Overview (arXiv)](https://arxiv.org/abs/1211.5231)
- [Princeton COS 521: Compressed Sensing Lecture Notes](https://www.cs.princeton.edu/courses/archive/fall24/cos521/Lectures/lec12.pdf)
