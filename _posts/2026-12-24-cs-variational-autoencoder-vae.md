---
layout: post
title: "변분 오토인코더(VAE) 완전 정복: ELBO와 재매개변수화 트릭으로 배우는 생성 모델의 수학적 토대"
date: 2026-12-24
categories: [cs, computer-science]
tags: [vae, generative-model, deep-learning, variational-inference, pytorch, elbo, latent-space]
---

생성 모델(Generative Model)은 데이터의 분포를 학습하여 새로운 샘플을 만들어 낼 수 있는 모델이다. GAN(Generative Adversarial Network)이 대중적으로 알려졌지만, 변분 오토인코더(Variational Autoencoder, VAE)는 수학적으로 더 단단한 토대 위에서 작동하며 잠재 공간(latent space)을 명시적으로 학습한다는 점에서 독보적인 위치를 차지한다. 2013년 Diederik P. Kingma와 Max Welling이 발표한 논문 "Auto-Encoding Variational Bayes"는 베이즈 추론과 딥러닝을 결합하여 VAE를 탄생시켰다.

이 글에서는 VAE가 무엇인지, 왜 일반 오토인코더보다 강력한지, 그리고 핵심 수학인 ELBO와 재매개변수화 트릭(reparameterization trick)을 코드와 함께 완벽하게 이해한다.

## 일반 오토인코더의 한계

오토인코더(Autoencoder)는 입력 `x`를 저차원 잠재 벡터 `z`로 압축하는 인코더(encoder)와, `z`에서 입력을 재구성하는 디코더(decoder)로 구성된다. 학습 목표는 재구성 손실(reconstruction loss)을 최소화하는 것이다.

```
x → Encoder → z → Decoder → x̂
```

그러나 일반 오토인코더는 **생성 모델로 사용하기 어렵다**. 이유는 잠재 공간이 비연속적(discontinuous)이기 때문이다. 학습 데이터에서 얻은 `z` 값들 사이의 임의의 점에서 디코더를 돌리면 의미 없는 결과가 나온다. 잠재 공간에 구조(structure)가 없는 것이다.

또한 임의의 잠재 벡터 `z`를 샘플링해서 새로운 데이터를 생성하려 해도, 어떤 분포에서 `z`를 뽑아야 하는지 알 수 없다.

## VAE의 핵심 아이디어

VAE는 이 문제를 **확률적 인코더**로 해결한다. 인코더가 고정된 벡터 `z`를 출력하는 대신, **분포의 파라미터(평균 μ와 분산 σ²)를 출력**한다. 그리고 그 분포에서 `z`를 샘플링한다.

```
x → Encoder → (μ, σ) → 샘플링 z ~ N(μ, σ²) → Decoder → x̂
```

동시에 잠재 분포 `q(z|x)`가 사전 분포(prior) `p(z) = N(0, I)`에 가깝도록 정규화한다. 이렇게 하면 잠재 공간이 표준 정규 분포 형태로 구조화되어, 학습 후 `z ~ N(0, I)`에서 샘플링만 해도 의미 있는 데이터를 생성할 수 있다.

## 수학적 토대: ELBO

VAE의 목표는 데이터의 로그 우도(log-likelihood) `log p(x)`를 최대화하는 것이다. 그러나 `p(x) = ∫ p(x|z)p(z)dz`는 모든 `z`에 대한 적분이므로 직접 계산이 불가능하다.

이를 위해 보조 분포 `q(z|x)`(인코더)를 도입하고, **변분 하한(Evidence Lower Bound, ELBO)**을 유도한다.

```
log p(x) ≥ E_q[log p(x|z)] - KL(q(z|x) || p(z))
              ↑ 재구성 손실         ↑ KL 발산 정규화 항
```

이 부등식에서 좌변은 항상 우변보다 크거나 같으므로, ELBO를 최대화하면 `log p(x)`도 간접적으로 최대화된다.

**첫 번째 항** `E_q[log p(x|z)]`은 주어진 `z`에서 `x`를 얼마나 잘 재구성하는지를 나타내는 재구성 손실이다. 연속형 데이터의 경우 MSE(평균 제곱 오차), 이진 데이터의 경우 이진 교차 엔트로피(BCE)로 구현한다.

**두 번째 항** `KL(q(z|x) || p(z))`은 인코더가 출력하는 분포와 사전 분포 사이의 KL 발산이다. `q(z|x) = N(μ, σ²I)`이고 `p(z) = N(0, I)`일 때 KL 발산은 닫힌 형태(closed form)로 계산된다.

```
KL(q || p) = -½ Σ(1 + log(σ²) - μ² - σ²)
```

## 재매개변수화 트릭(Reparameterization Trick)

훈련 중에 `z ~ N(μ, σ²)`에서 샘플링하는 연산은 미분이 불가능하다. 역전파(backpropagation)가 샘플링 노드를 통과할 수 없기 때문이다.

VAE는 이를 **재매개변수화 트릭**으로 해결한다. `z`를 직접 샘플링하는 대신, 먼저 표준 정규 분포에서 노이즈 `ε ~ N(0, I)`을 샘플링하고, 이를 선형 변환한다.

```
z = μ + σ ⊙ ε
```

이렇게 하면 무작위성(ε)이 그래디언트 흐름 경로에서 분리되어, `μ`와 `σ`에 대한 미분이 가능해진다.

## PyTorch로 구현하는 VAE

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class VAE(nn.Module):
    def __init__(self, input_dim=784, hidden_dim=400, latent_dim=20):
        super().__init__()
        # 인코더: 입력 → (μ, log_var)
        self.fc1 = nn.Linear(input_dim, hidden_dim)
        self.fc_mu = nn.Linear(hidden_dim, latent_dim)
        self.fc_log_var = nn.Linear(hidden_dim, latent_dim)
        # 디코더: z → 재구성
        self.fc2 = nn.Linear(latent_dim, hidden_dim)
        self.fc3 = nn.Linear(hidden_dim, input_dim)

    def encode(self, x):
        h = F.relu(self.fc1(x))
        return self.fc_mu(h), self.fc_log_var(h)

    def reparameterize(self, mu, log_var):
        # 재매개변수화 트릭: z = μ + σ * ε
        std = torch.exp(0.5 * log_var)
        eps = torch.randn_like(std)
        return mu + eps * std

    def decode(self, z):
        h = F.relu(self.fc2(z))
        return torch.sigmoid(self.fc3(h))

    def forward(self, x):
        mu, log_var = self.encode(x.view(-1, 784))
        z = self.reparameterize(mu, log_var)
        x_recon = self.decode(z)
        return x_recon, mu, log_var


def vae_loss(x_recon, x, mu, log_var):
    # 재구성 손실 (이진 교차 엔트로피)
    bce = F.binary_cross_entropy(
        x_recon, x.view(-1, 784), reduction='sum'
    )
    # KL 발산: -½ Σ(1 + log(σ²) - μ² - σ²)
    kld = -0.5 * torch.sum(1 + log_var - mu.pow(2) - log_var.exp())
    return bce + kld


# 학습 루프
model = VAE()
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)

def train_epoch(model, loader, optimizer):
    model.train()
    total_loss = 0
    for x, _ in loader:
        optimizer.zero_grad()
        x_recon, mu, log_var = model(x)
        loss = vae_loss(x_recon, x, mu, log_var)
        loss.backward()
        optimizer.step()
        total_loss += loss.item()
    return total_loss / len(loader.dataset)
```

## 잠재 공간에서의 샘플링과 보간

학습이 완료된 VAE는 두 가지 방식으로 활용된다.

**1. 무작위 샘플링**: 사전 분포에서 `z`를 뽑아 디코더를 통과시킨다.
**2. 잠재 공간 보간(interpolation)**: 두 데이터 포인트의 잠재 벡터 사이를 선형 보간하면 의미 있는 중간 샘플이 생성된다. 예를 들어 숫자 3과 8 사이를 보간하면 두 숫자의 특성을 점진적으로 섞은 이미지가 나온다.

```python
@torch.no_grad()
def generate_samples(model, n=16, latent_dim=20):
    """사전 분포에서 새로운 샘플 생성"""
    model.eval()
    z = torch.randn(n, latent_dim)
    samples = model.decode(z)
    return samples.view(n, 1, 28, 28)


@torch.no_grad()
def interpolate(model, x1, x2, steps=10):
    """두 입력 사이 잠재 공간 보간"""
    model.eval()
    mu1, _ = model.encode(x1.view(-1, 784))
    mu2, _ = model.encode(x2.view(-1, 784))
    
    interpolated = []
    for alpha in torch.linspace(0, 1, steps):
        z = (1 - alpha) * mu1 + alpha * mu2
        x_interp = model.decode(z)
        interpolated.append(x_interp.view(1, 28, 28))
    
    return torch.stack(interpolated)


@torch.no_grad()
def visualize_latent_space(model, loader, device='cpu'):
    """2D 잠재 공간 시각화 (latent_dim=2일 때)"""
    model.eval()
    all_z, all_labels = [], []
    for x, y in loader:
        mu, _ = model.encode(x.to(device).view(-1, 784))
        all_z.append(mu.cpu())
        all_labels.append(y)
    z = torch.cat(all_z).numpy()
    labels = torch.cat(all_labels).numpy()
    return z, labels
```

## 주요 변형과 발전

### β-VAE

β-VAE는 KL 발산에 가중치 β(β > 1)를 적용하여 잠재 공간을 더 강하게 정규화한다. 이를 통해 각 잠재 차원이 독립적인 의미 있는 요인(disentangled factor)을 표현하도록 유도한다.

```python
def beta_vae_loss(x_recon, x, mu, log_var, beta=4.0):
    bce = F.binary_cross_entropy(x_recon, x.view(-1, 784), reduction='sum')
    kld = -0.5 * torch.sum(1 + log_var - mu.pow(2) - log_var.exp())
    return bce + beta * kld
```

### KL 어닐링(KL Annealing)

학습 초반에는 KL 항의 가중치를 0에서 시작해서 점점 늘리는 방법이다. 초반에 재구성 학습에 집중하고 나중에 정규화를 강화하여 **사후 붕괴(posterior collapse)** 문제를 방지한다. 사후 붕괴는 인코더가 사전 분포를 그대로 출력하고 디코더가 잠재 변수를 무시하는 퇴화(degenerate) 현상이다.

### 조건부 VAE(Conditional VAE)

클래스 레이블 등 조건 정보 `c`를 인코더와 디코더에 함께 입력하여 특정 조건에 맞는 샘플을 생성한다.

## 실용적 팁과 주의사항

1. **잠재 차원 선택**: 너무 작으면 정보 손실이, 너무 크면 디코더가 잠재 변수를 무시할 수 있다. 데이터 복잡도에 맞게 조정한다.

2. **재구성 손실 선택**: 연속형 데이터(이미지 픽셀 값)에는 MSE, 이진 데이터에는 BCE를 사용한다. MNIST처럼 픽셀이 0 또는 1에 가까운 경우 BCE가 더 적합하다.

3. **스케일 불일치**: 재구성 손실과 KL 손실의 스케일이 다를 수 있다. `reduction='sum'` 대신 `reduction='mean'`을 쓰거나 KL 가중치를 조정한다.

4. **Free Bits**: KL 발산이 임계값 이하인 차원은 패널티를 주지 않는 방법. 더 풍부한 잠재 표현을 유도한다.

VAE는 잠재 공간의 명시적 구조 덕분에 이미지 생성을 넘어 약물 분자 생성, 이상 탐지, 반지도 학습(semi-supervised learning) 등 다양한 도메인에서 활용된다. 최근의 확산 모델(diffusion model)과도 결합되어 Latent Diffusion Model(LDM)의 형태로 Stable Diffusion의 핵심 구성 요소가 되었다.

## 참고 자료
- [Auto-Encoding Variational Bayes (Kingma & Welling, 2013)](https://arxiv.org/abs/1312.6114)
- [Papers With Code: VAE](https://paperswithcode.com/paper/auto-encoding-variational-bayes)
- [Tutorial on Variational Autoencoders (Doersch, 2016)](https://arxiv.org/abs/1606.05908)
- [β-VAE: Learning Basic Visual Concepts with a Constrained Variational Framework](https://openreview.net/forum?id=Sy2fchgce)
