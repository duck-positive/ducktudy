---
layout: post
title: "연합 학습(Federated Learning) 심화: FedAvg 알고리즘과 프라이버시 보존 분산 ML의 내부 원리"
date: 2026-12-01
categories: [cs, computer-science]
tags: [federated-learning, fedavg, machine-learning, distributed, privacy, differential-privacy, non-iid]
---

## 연합 학습이란 무엇인가?

연합 학습(Federated Learning, FL)은 중앙 서버에 원본 데이터를 집중시키지 않고, 데이터가 있는 각 클라이언트(스마트폰, 엣지 디바이스 등) 위에서 모델을 로컬로 훈련한 뒤, 그 결과만을 집계하는 분산 머신러닝 패러다임입니다.

Google의 McMahan 등이 2017년 발표한 논문 "Communication-Efficient Learning of Deep Networks from Decentralized Data"에서 처음 형식화된 이 개념은, 이후 의료, 금융, 모바일 키보드 예측 등 다양한 분야에서 채택되었습니다.

```
┌──────────────────────────────────────────────────────┐
│                   Central Server                      │
│   글로벌 모델 w_global 보관 및 집계                    │
└───────────┬────────────────────────────┬─────────────┘
            │ 모델 배포 (Broadcast)       │ 집계 (Aggregate)
            ▼                             ▲
  ┌─────────────────┐           ┌─────────────────┐
  │   Client A      │           │   Client B      │
  │ 로컬 데이터 D_A  │   ...     │ 로컬 데이터 D_B  │
  │ 로컬 SGD 훈련    │           │ 로컬 SGD 훈련    │
  │ Δw_A 업로드      │           │ Δw_B 업로드      │
  └─────────────────┘           └─────────────────┘
```

**핵심 원칙**: 원본 데이터는 클라이언트를 절대 떠나지 않습니다. 서버는 모델 가중치(weight)나 그래디언트(gradient) 업데이트만 받습니다.

## 왜 연합 학습이 필요한가?

### 데이터 프라이버시와 규제 요건

GDPR(EU), CCPA(캘리포니아), 국내 개인정보보호법은 개인 데이터의 국외 이전과 중앙 수집에 엄격한 제한을 둡니다. 의료 기록, 금융 거래, 사용자 행동 데이터를 중앙 서버에 모으는 것은 법적 위험이 큽니다.

### 데이터 사일로(Data Silo) 문제

병원 A, B, C가 각자 환자 데이터를 보유하고 있지만, 이 데이터를 하나로 합칠 수 없을 때, 연합 학습을 사용하면 세 병원의 데이터를 모두 활용한 강력한 진단 모델을 훈련할 수 있습니다.

### 통신 비용과 엣지 AI

스마트폰의 타이핑 데이터, 음성 데이터를 모두 클라우드로 전송하면 네트워크 비용과 프라이버시 문제가 심각합니다. 연합 학습은 모델 업데이트(수 KB~MB)만 전송하므로 훨씬 효율적입니다.

## FedAvg 알고리즘 — 핵심 메커니즘

FedAvg(Federated Averaging)는 연합 학습의 가장 기본적인 집계 알고리즘입니다.

**알고리즘 개요:**

```
서버 초기화: 글로벌 모델 w_0

for round t = 1, 2, ..., T:
    1. 서버: 현재 글로벌 모델 w_t를 K개 클라이언트에 배포
    2. 각 클라이언트 k: 로컬 데이터로 E 에폭 SGD 수행
       w_k ← w_t - η · ∇L(w_t; D_k)
    3. 각 클라이언트 k: 업데이트된 w_k를 서버로 전송
    4. 서버: 가중 평균으로 글로벌 모델 업데이트
       w_{t+1} = Σ_k (n_k / n) · w_k
       (n_k: 클라이언트 k의 샘플 수, n = Σ n_k)
```

FedSGD(라운드당 1 에폭)에 비해 FedAvg는 로컬 에폭 수 E를 늘려 **통신 횟수를 대폭 줄이는** 것이 핵심입니다.

## 실제 구현 예제

### 예제 1: FedAvg 완전 구현 (Python)

```python
import numpy as np
from typing import List, Tuple

# 간단한 선형 모델: y = X @ w + b (이진 분류)
class LinearModel:
    def __init__(self, n_features: int):
        self.w = np.zeros(n_features)
        self.b = 0.0

    def predict_proba(self, X: np.ndarray) -> np.ndarray:
        return 1 / (1 + np.exp(-(X @ self.w + self.b)))  # sigmoid

    def get_params(self) -> dict:
        return {"w": self.w.copy(), "b": self.b}

    def set_params(self, params: dict):
        self.w = params["w"].copy()
        self.b = params["b"]

    def local_train(self, X: np.ndarray, y: np.ndarray,
                    lr: float = 0.01, epochs: int = 5):
        """클라이언트 로컬 SGD 훈련"""
        n = len(X)
        for _ in range(epochs):
            # 그래디언트 계산 (Binary Cross-Entropy)
            pred = self.predict_proba(X)
            err = pred - y                    # (n,)
            grad_w = (X.T @ err) / n
            grad_b = err.mean()
            self.w -= lr * grad_w
            self.b -= lr * grad_b

def fedavg_aggregate(global_params: dict,
                     client_updates: List[Tuple[dict, int]]) -> dict:
    """
    FedAvg 집계: 샘플 수 기반 가중 평균
    client_updates: [(params, n_samples), ...]
    """
    total_samples = sum(n for _, n in client_updates)
    new_params = {k: np.zeros_like(v) for k, v in global_params.items()}

    for params, n_k in client_updates:
        weight = n_k / total_samples
        for key in new_params:
            new_params[key] += weight * params[key]

    return new_params

def evaluate(model: LinearModel, X: np.ndarray, y: np.ndarray) -> float:
    pred = (model.predict_proba(X) >= 0.5).astype(int)
    return (pred == y).mean()

# ── 시뮬레이션 설정 ──
np.random.seed(42)
N_CLIENTS = 5
N_FEATURES = 10
N_ROUNDS = 20
LOCAL_EPOCHS = 5
LEARNING_RATE = 0.05

# 각 클라이언트의 데이터 생성 (Non-IID 시뮬레이션)
# 클라이언트마다 양성/음성 비율이 다름
clients_data = []
for i in range(N_CLIENTS):
    n_samples = np.random.randint(100, 500)
    X = np.random.randn(n_samples, N_FEATURES)
    # 클라이언트마다 다른 가중치 벡터로 레이블 생성 (Non-IID)
    true_w = np.random.randn(N_FEATURES) * (i + 1) * 0.3
    y = (X @ true_w > 0).astype(float)
    clients_data.append((X, y))

# 테스트 데이터
X_test = np.random.randn(1000, N_FEATURES)
true_w_global = np.ones(N_FEATURES) * 0.5
y_test = (X_test @ true_w_global > 0).astype(float)

# ── FedAvg 훈련 루프 ──
global_model = LinearModel(N_FEATURES)
print(f"{'Round':>5} | {'Test Accuracy':>14}")
print("-" * 24)

for t in range(N_ROUNDS):
    global_params = global_model.get_params()
    client_updates = []

    # 각 클라이언트 로컬 훈련
    for X_k, y_k in clients_data:
        local_model = LinearModel(N_FEATURES)
        local_model.set_params(global_params)          # 글로벌 모델 복사
        local_model.local_train(X_k, y_k,
                                lr=LEARNING_RATE,
                                epochs=LOCAL_EPOCHS)
        client_updates.append((local_model.get_params(), len(X_k)))

    # FedAvg 집계
    new_params = fedavg_aggregate(global_params, client_updates)
    global_model.set_params(new_params)

    if (t + 1) % 5 == 0:
        acc = evaluate(global_model, X_test, y_test)
        print(f"{t+1:>5} | {acc:>14.4f}")
```

**출력 예시:**
```
Round | Test Accuracy
------------------------
    5 |         0.7230
   10 |         0.7890
   15 |         0.8120
   20 |         0.8340
```

### 예제 2: 차등 프라이버시(Differential Privacy) 적용 FedAvg

FedAvg는 그래디언트 업데이트가 개별 사용자 정보를 노출할 수 있습니다. DP-FedAvg는 그래디언트 클리핑과 가우시안 노이즈 추가로 이를 방지합니다.

```python
import numpy as np

def clip_gradients(grads: np.ndarray, clip_norm: float) -> np.ndarray:
    """L2 노름 기반 그래디언트 클리핑 (sensitivity 한정)"""
    norm = np.linalg.norm(grads)
    if norm > clip_norm:
        grads = grads * (clip_norm / norm)
    return grads

def add_gaussian_noise(grads: np.ndarray, clip_norm: float,
                       noise_multiplier: float, n_clients: int) -> np.ndarray:
    """
    DP 가우시안 메커니즘:
    σ = noise_multiplier * clip_norm / n_clients
    """
    sigma = noise_multiplier * clip_norm / n_clients
    noise = np.random.normal(0, sigma, grads.shape)
    return grads + noise

class DPLinearModel(LinearModel):
    """차등 프라이버시 적용 로컬 훈련"""

    def dp_local_train(self, X: np.ndarray, y: np.ndarray,
                       lr: float = 0.01, epochs: int = 5,
                       clip_norm: float = 1.0,
                       noise_multiplier: float = 1.1,
                       n_clients: int = 10):
        n = len(X)
        for _ in range(epochs):
            pred = self.predict_proba(X)
            err = pred - y
            grad_w = (X.T @ err) / n
            grad_b = np.array([err.mean()])

            # 1단계: 그래디언트 클리핑 (sensitivity 제한)
            grad_w = clip_gradients(grad_w, clip_norm)
            grad_b = clip_gradients(grad_b, clip_norm)

            # 2단계: 가우시안 노이즈 추가 (프라이버시 예산 소모)
            grad_w = add_gaussian_noise(grad_w, clip_norm, noise_multiplier, n_clients)
            grad_b = add_gaussian_noise(grad_b, clip_norm, noise_multiplier, n_clients)

            self.w -= lr * grad_w
            self.b -= lr * float(grad_b)

def compute_epsilon(noise_multiplier: float, n_rounds: int,
                    n_clients: int, delta: float = 1e-5) -> float:
    """
    간략화된 ε 추정 (실제 DP 분석은 moments accountant 사용 권장)
    ε ≈ √(2 * T * log(1/δ)) / (noise_multiplier * √n_clients)
    """
    return np.sqrt(2 * n_rounds * np.log(1 / delta)) / (noise_multiplier * np.sqrt(n_clients))

# DP 파라미터 설정
CLIP_NORM = 1.0
NOISE_MULT = 1.1
N_CLIENTS = 10
N_ROUNDS = 50
DELTA = 1e-5

epsilon = compute_epsilon(NOISE_MULT, N_ROUNDS, N_CLIENTS, DELTA)
print(f"프라이버시 예산 (ε, δ-DP): ε={epsilon:.4f}, δ={DELTA}")
print(f"해석: ε={epsilon:.2f}이면 각 개인의 참여 여부 노출 위험이")
print(f"      참여하지 않은 경우보다 최대 e^{epsilon:.2f}={np.exp(epsilon):.2f}배 높아짐")

# DP-FedAvg 훈련 (N_FEATURES, clients_data, X_test, y_test는 예제 1에서 계속)
dp_global = LinearModel(N_FEATURES)
dp_global_params = dp_global.get_params()

for t in range(N_ROUNDS):
    dp_updates = []
    for X_k, y_k in clients_data:
        dp_client = DPLinearModel(N_FEATURES)
        dp_client.set_params(dp_global_params)
        dp_client.dp_local_train(
            X_k, y_k, lr=0.05, epochs=5,
            clip_norm=CLIP_NORM, noise_multiplier=NOISE_MULT,
            n_clients=N_CLIENTS
        )
        dp_updates.append((dp_client.get_params(), len(X_k)))

    dp_global_params = fedavg_aggregate(dp_global_params, dp_updates)

dp_global.set_params(dp_global_params)
dp_acc = evaluate(dp_global, X_test, y_test)
print(f"\nDP-FedAvg 최종 정확도: {dp_acc:.4f}")
print(f"(DP 없는 FedAvg 대비 약간의 성능 저하는 프라이버시의 대가)")
```

## Non-IID 문제와 해결책

FedAvg의 가장 큰 도전은 **Non-IID(Non-Independent and Identically Distributed)** 데이터입니다. 실제 사용자의 데이터 분포는 사람마다 천차만별입니다. 예를 들어 어떤 사용자는 주로 영어를 타이핑하고, 다른 사용자는 한국어만 사용합니다.

이 경우 로컬 모델이 서버 집계 방향과 반대로 훈련(client drift)되어 수렴이 느려지거나 정확도가 저하됩니다.

**주요 해결 기법:**

| 기법 | 아이디어 |
|------|----------|
| FedProx | 로컬 목적함수에 근접 항(proximal term) 추가로 client drift 억제 |
| SCAFFOLD | 제어 변량(control variates)으로 그래디언트 보정 |
| FedNova | 로컬 업데이트 수 차이를 정규화하여 집계 |
| Personalized FL | 각 클라이언트별 개인화 레이어 유지 |
| Data Augmentation | 서버에서 소량의 공개 데이터로 균형 보정 |

## 보안 위협과 방어

**역공격(Inversion Attack):** 그래디언트에서 훈련 데이터를 역추적하는 공격. 특히 배치 크기가 1일 때 위험합니다.

**독성 공격(Poisoning Attack):** 악의적인 클라이언트가 고의로 오염된 업데이트를 보내 글로벌 모델을 망가뜨립니다.

**방어 기법:**
- **차등 프라이버시 (DP)**: 위에서 살펴본 것처럼 그래디언트에 노이즈 추가
- **안전한 집계 (Secure Aggregation)**: 서버가 개별 클라이언트 업데이트를 볼 수 없도록 암호학적 마스킹
- **Byzantine-Robust 집계**: Krum, Bulyan, Coordinate-wise Median 등 이상치 클라이언트 감지 및 제외

## 주의사항과 팁

**1. 통신 비용 최적화**  
FedAvg에서 로컬 에폭 수 E를 늘리면 통신 횟수가 줄지만 client drift가 커집니다. E=5~10이 실험적으로 균형점인 경우가 많습니다.

**2. 클라이언트 선택(Client Selection)**  
매 라운드마다 모든 클라이언트를 참여시키면 느린 클라이언트가 병목이 됩니다(Straggler 문제). 무작위로 일부(10~30%)만 선택하면 속도와 성능 균형을 맞출 수 있습니다.

**3. 클라이언트 비동기화(Asynchronous FL)**  
동기식 FedAvg는 가장 느린 클라이언트를 기다려야 합니다. 비동기 방식은 오래된 업데이트 처리 문제가 있지만, 실제 배포 환경에서 필수입니다.

**4. 모델 압축**  
업로드 대역폭이 제한적인 환경에서는 그래디언트 양자화(Quantization)와 희소화(Sparsification)로 통신량을 10~100배 줄일 수 있습니다.

**5. 프라이버시 예산 관리**  
DP를 사용할 때 ε(epsilon)이 작을수록 프라이버시가 강하지만 모델 성능이 저하됩니다. ε < 10 정도면 의미 있는 프라이버시 보호로 여겨집니다.

## 참고 자료
- [McMahan et al. 2017 - Communication-Efficient Learning (arXiv:1602.05629)](https://arxiv.org/abs/1602.05629)
- [Flower: A Friendly Federated Learning Framework](https://flower.ai/docs/)
- [Google AI Blog: Federated Learning](https://ai.googleblog.com/2017/04/federated-learning-collaborative.html)
- [An Empirical Study of FL Algorithms (arXiv:2312.15375)](https://arxiv.org/abs/2312.15375)
