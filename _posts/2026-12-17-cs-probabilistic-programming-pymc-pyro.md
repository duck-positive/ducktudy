---
layout: post
title: "확률적 프로그래밍 완전 정복: 베이즈 추론·MCMC·변분 추론으로 불확실성을 모델링하는 패러다임"
date: 2026-12-17
categories: [cs, computer-science]
tags: [probabilistic-programming, bayesian, mcmc, pymc, pyro, inference, statistics, machine-learning]
---

## 개요

**확률적 프로그래밍(Probabilistic Programming)**은 확률 분포와 랜덤 변수를 일급 시민(first-class citizen)으로 취급하는 프로그래밍 패러다임이다. 일반적인 프로그래밍에서 변수에 고정된 값을 할당하는 것처럼, 확률적 프로그래밍에서는 변수에 **확률 분포**를 할당한다. 그리고 관측 데이터가 주어졌을 때 베이즈 정리에 따라 **사후 분포(posterior distribution)**를 자동으로 추론한다.

이 패러다임은 머신러닝, 통계 모델링, 과학적 시뮬레이션, A/B 테스트, 의학 연구 등에서 불확실성을 명시적으로 모델링할 때 핵심 도구로 활용된다.

---

## 1. 왜 확률적 프로그래밍이 필요한가?

### 전통적 ML과의 차이

| 항목 | 전통적 ML | 확률적 프로그래밍 |
|------|----------|-----------------|
| 출력 | 단일 예측값 | 확률 분포 |
| 불확실성 표현 | 어렵다 | 자연스럽다 (credible interval) |
| 소량 데이터 | 취약 | 사전 지식(prior)으로 보완 |
| 모델 해석성 | 블랙박스 가능 | 명시적 모델 구조 |
| 도메인 지식 통합 | 어렵다 | prior distribution으로 직접 명시 |

### 베이즈 정리와의 관계

확률적 프로그래밍의 수학적 토대는 베이즈 정리다:

```
P(θ | D) = P(D | θ) × P(θ) / P(D)

사후 분포 = 우도 × 사전 분포 / 증거
```

- **P(θ)**: 사전 분포 (prior) — 데이터를 보기 전의 믿음
- **P(D | θ)**: 우도 (likelihood) — 파라미터 θ 하에서 데이터 D가 관측될 확률
- **P(θ | D)**: 사후 분포 (posterior) — 데이터를 본 후 업데이트된 믿음
- **P(D)**: 증거 (evidence) — 정규화 상수

문제는 `P(D) = ∫ P(D|θ)P(θ) dθ` 계산이 대부분의 현실 문제에서 **해석적으로 불가능**하다는 것이다. 이를 해결하는 것이 MCMC와 변분 추론이다.

---

## 2. 핵심 추론 알고리즘

### 2.1 MCMC (Markov Chain Monte Carlo)

MCMC는 사후 분포에서 샘플을 추출하는 샘플링 기반 방법이다. 직접 계산하기 어려운 분포에서 연쇄적으로 샘플을 생성하여 사후 분포를 근사한다.

#### Metropolis-Hastings 알고리즘

```
1. 현재 상태 θ_t에서 제안 분포 q(θ'|θ_t)에서 후보 θ' 샘플링
2. 수용 비율 α = min(1, [P(θ') × q(θ_t|θ')] / [P(θ_t) × q(θ'|θ_t)])
3. 균등 분포 U(0,1)에서 u 샘플링
   - u < α 이면: θ_{t+1} = θ' (수용)
   - 그렇지 않으면: θ_{t+1} = θ_t (거부)
4. 반복
```

#### HMC (Hamiltonian Monte Carlo) — 현대적 방법

PyMC, Stan이 기본으로 사용하는 NUTS(No-U-Turn Sampler)의 기반이다.

```
물리 비유:
  - θ: 위치 (position)
  - p: 운동량 (momentum)
  - H(θ, p) = -log P(θ|D) + p²/2  (Hamiltonian)
  
Hamiltonian 역학 방정식으로 위상 공간을 이동하면
사후 분포의 고확률 영역을 효율적으로 탐색한다.
Metropolis-Hastings 대비 훨씬 적은 샘플로 수렴.
```

### 2.2 변분 추론 (Variational Inference)

MCMC 대신 사후 분포를 단순한 분포족(예: 가우시안)으로 근사하여 최적화 문제로 변환한다:

```
q*(θ) = argmin KL[q(θ) || P(θ|D)]
         q ∈ Q
```

MCMC보다 빠르지만 근사 오차가 있다. Pyro, TensorFlow Probability에서 주로 사용하는 방법이다.

---

## 3. 구현 예제

### 예제 1: PyMC로 구현하는 동전 편향 추정

```python
import numpy as np
import pymc as pm
import arviz as az

# 실험: 동전을 100번 던져 65번 앞면
n_flips = 100
n_heads = 65
observed = np.array([1] * n_heads + [0] * (n_flips - n_heads))

# PyMC 모델 정의
with pm.Model() as coin_model:
    # 사전 분포: 편향 θ가 [0,1] 균등 분포라고 가정 (또는 Beta)
    theta = pm.Beta('theta', alpha=1, beta=1)
    # (사전 지식이 있다면: pm.Beta('theta', alpha=5, beta=5))
    
    # 우도: 각 동전 던지기는 Bernoulli 시행
    obs = pm.Bernoulli('obs', p=theta, observed=observed)
    
    # MCMC 샘플링 (NUTS 사용)
    trace = pm.sample(2000, tune=1000, return_inferencedata=True, 
                      random_seed=42, progressbar=False)

# 결과 분석
print(az.summary(trace, var_names=['theta']))
# 출력 예시:
# mean    sd  hdi_3%  hdi_97%
# 0.647  0.047  0.558   0.736

# 95% 신뢰 구간으로 불확실성 표현
theta_samples = trace.posterior['theta'].values.flatten()
ci_low, ci_high = np.percentile(theta_samples, [2.5, 97.5])
print(f"동전 앞면 확률: {np.mean(theta_samples):.3f}")
print(f"95% 신용 구간: [{ci_low:.3f}, {ci_high:.3f}]")
# 동전 앞면 확률: 0.647
# 95% 신용 구간: [0.552, 0.736]
```

### 예제 2: 순수 NumPy로 구현하는 Metropolis-Hastings MCMC

확률적 프로그래밍의 내부 동작을 직접 구현하여 원리를 이해해보자.

```python
import numpy as np
from scipy import stats

def log_posterior(theta, data, prior_alpha=2, prior_beta=2):
    """
    theta: 동전 앞면 확률 (0 ~ 1)
    data: 관측 데이터 (1=앞면, 0=뒷면)
    
    log P(θ|D) ∝ log P(D|θ) + log P(θ)
    """
    if theta <= 0 or theta >= 1:
        return -np.inf
    
    # 로그 우도: sum of log(Bernoulli pmf)
    log_likelihood = np.sum(data * np.log(theta) + 
                            (1 - data) * np.log(1 - theta))
    
    # 로그 사전 분포: Beta(alpha, beta)
    log_prior = stats.beta.logpdf(theta, prior_alpha, prior_beta)
    
    return log_likelihood + log_prior


def metropolis_hastings(data, n_samples=5000, proposal_std=0.05):
    """Metropolis-Hastings MCMC 샘플러"""
    samples = []
    theta_current = 0.5  # 초기값
    
    accepted = 0
    for i in range(n_samples):
        # 제안 분포: 현재 위치에서 가우시안 노이즈
        theta_proposed = theta_current + np.random.normal(0, proposal_std)
        
        # 수용 비율 계산 (로그 공간에서)
        log_alpha = (log_posterior(theta_proposed, data) - 
                     log_posterior(theta_current, data))
        
        # 수용 판단
        if np.log(np.random.uniform()) < log_alpha:
            theta_current = theta_proposed
            accepted += 1
        
        samples.append(theta_current)
    
    print(f"수용률: {accepted / n_samples:.2%}")
    return np.array(samples)


# 실험 데이터 생성 (실제 편향: 0.7)
np.random.seed(42)
true_theta = 0.7
data = np.random.binomial(1, true_theta, size=50)
print(f"데이터: {data.sum()}번 앞면 / 50번")

# MCMC 실행 (burn-in 1000개 버림)
samples = metropolis_hastings(data, n_samples=6000)
samples_post_burnin = samples[1000:]  # burn-in 제거

print(f"\n추정 결과:")
print(f"  평균: {samples_post_burnin.mean():.4f} (실제: {true_theta})")
print(f"  표준편차: {samples_post_burnin.std():.4f}")
ci = np.percentile(samples_post_burnin, [2.5, 97.5])
print(f"  95% 신용 구간: [{ci[0]:.4f}, {ci[1]:.4f}]")

# 출력 예시:
# 데이터: 35번 앞면 / 50번
# 수용률: 72.47%
# 추정 결과:
#   평균: 0.6821 (실제: 0.7)
#   표준편차: 0.0632
#   95% 신용 구간: [0.5572, 0.8028]


# A/B 테스트 응용: 두 버튼 클릭률 비교
def ab_test_bayesian(conversions_a, total_a, conversions_b, total_b, 
                     n_samples=100_000):
    """
    P(B가 A보다 더 좋을 확률)을 베이즈 방식으로 계산
    """
    # 사후 분포: Beta는 Binomial의 켤레 사전 분포 (closed-form 가능!)
    # posterior: Beta(alpha + k, beta + n - k)
    alpha_a = 1 + conversions_a
    beta_a  = 1 + (total_a - conversions_a)
    alpha_b = 1 + conversions_b
    beta_b  = 1 + (total_b - conversions_b)
    
    samples_a = np.random.beta(alpha_a, beta_a, n_samples)
    samples_b = np.random.beta(alpha_b, beta_b, n_samples)
    
    prob_b_better = np.mean(samples_b > samples_a)
    lift = np.mean((samples_b - samples_a) / samples_a)
    
    return prob_b_better, lift

p_b_better, expected_lift = ab_test_bayesian(
    conversions_a=400, total_a=2000,
    conversions_b=450, total_b=2000
)
print(f"\nA/B 테스트 결과:")
print(f"  P(B > A) = {p_b_better:.1%}")
print(f"  예상 개선율 = {expected_lift:.1%}")
# A/B 테스트 결과:
#   P(B > A) = 94.3%
#   예상 개선율 = 12.4%
```

---

## 4. 주요 확률적 프로그래밍 프레임워크 비교

| 프레임워크 | 언어 | 추론 방법 | 특징 |
|-----------|------|----------|------|
| **[PyMC](https://github.com/pymc-devs/pymc)** | Python | NUTS, VI | 사용 편의성 최고, ArviZ 연동 |
| **[Pyro](https://github.com/pyro-ppl/pyro)** | Python/PyTorch | SVI, HMC | 딥러닝 모델과 통합 (VAE 등) |
| Stan | C++/R/Python | HMC/NUTS | 고성능, 복잡한 모델에 적합 |
| Turing.jl | Julia | NUTS, 입자 필터 | Julia 생태계 |
| Edward2 | Python/TF | VI, MCMC | TensorFlow 기반 |

---

## 5. 주의사항과 실전 팁

### 5.1 MCMC 수렴 진단

```python
# R-hat 통계량: 여러 체인이 동일한 분포에 수렴했는지 확인
# R-hat ≈ 1.0: 수렴, R-hat > 1.1: 더 많은 샘플 필요

# Effective Sample Size (ESS): 자기상관을 고려한 유효 샘플 수
# ESS가 너무 낮으면 추론 결과가 부정확할 수 있다

# 체크리스트:
# 1. R-hat < 1.05 (모든 파라미터에 대해)
# 2. ESS > 400 (bulk 및 tail)
# 3. Trace plot에서 체인이 잘 섞이는지 시각적 확인
# 4. Posterior predictive check: 모델이 데이터를 잘 설명하는지 확인
```

### 5.2 흔한 실수

1. **사전 분포 선택**: 너무 정보가 없는(uninformative) 사전 분포는 샘플링 비효율로 이어진다. 도메인 지식을 활용한 weakly informative prior를 권장한다.
2. **스케일 불일치**: 파라미터들의 스케일이 크게 다르면 MCMC가 느려진다. 표준화(standardization)로 사전에 처리해야 한다.
3. **모델 체크 생략**: 사후 분포를 구한 후 반드시 Posterior Predictive Check을 통해 모델이 데이터를 잘 설명하는지 검증해야 한다.

---

## 참고 자료

- [pymc-devs/pymc: Bayesian Modeling and Probabilistic Programming in Python](https://github.com/pymc-devs/pymc)
- [pyro-ppl/pyro: Deep Universal Probabilistic Programming with PyTorch](https://github.com/pyro-ppl/pyro)
- [Stan: A Probabilistic Programming Language](https://github.com/stan-dev/stan)
- Gelman, A. et al. (2013). *Bayesian Data Analysis*, 3rd edition.
