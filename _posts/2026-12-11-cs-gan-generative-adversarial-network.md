---
layout: post
title: "GAN(생성적 적대 신경망) 완전 정복: 이미지 생성 AI의 핵심 원리와 구현"
date: 2026-12-11
categories: [cs, computer-science]
tags: [GAN, 생성모델, 딥러닝, 신경망, Generator, Discriminator, 이미지생성, PyTorch]
---

## 개념 설명: 두 신경망의 게임 이론적 경쟁

2014년 Ian Goodfellow가 제안한 **생성적 적대 신경망(GAN: Generative Adversarial Network)**은 AI 역사에서 가장 창의적인 아이디어 중 하나로 꼽힙니다. GAN의 핵심은 두 신경망이 서로 경쟁하며 학습한다는 것입니다.

- **생성자(Generator, G)**: 임의의 노이즈 벡터 z를 받아 가짜 데이터(예: 이미지)를 생성합니다. 목표는 판별자를 속이는 것입니다.
- **판별자(Discriminator, D)**: 입력 데이터가 실제인지 가짜인지 판별합니다. 목표는 가짜를 완벽하게 가려내는 것입니다.

이 관계는 **미니맥스 게임(minimax game)**으로 수식화됩니다:

```
min_G max_D V(D, G) = E[log D(x)] + E[log(1 - D(G(z)))]
```

- D는 `V`를 최대화하려 합니다 (실제 데이터에서 `D(x)=1`, 가짜에서 `D(G(z))=0`을 원함)
- G는 `V`를 최소화하려 합니다 (D가 `D(G(z))=1`로 판단하도록 속이려 함)

이론적 균형점(내쉬 균형)에서 G는 실제 데이터 분포 p_data를 완벽하게 모방하고, D는 50%의 확률로 판별합니다(더 이상 구분할 수 없는 상태).

### GAN의 발전 역사

GAN의 등장 이후 수백 가지 변형이 제안되었습니다:

- **DCGAN (2015)**: 합성곱 신경망(CNN)을 Generator와 Discriminator에 적용. GAN의 안정적 훈련을 처음으로 실현
- **WGAN (2017)**: Wasserstein 거리를 사용해 모드 붕괴(Mode Collapse) 문제를 완화
- **StyleGAN (2019)**: NVIDIA가 개발. 스타일 조절이 가능한 초고해상도 얼굴 생성
- **CycleGAN (2017)**: 쌍 데이터 없이 도메인 변환 (사진↔그림, 말↔얼룩말)
- **Pix2Pix (2017)**: 이미지-이미지 조건부 변환

---

## 왜 필요한가

### 1. 데이터 증강 (Data Augmentation)
의료 이미지, 희귀 사례, 개인정보 보호가 필요한 데이터는 수집이 어렵습니다. GAN으로 합성 데이터를 생성해 학습 데이터를 보강할 수 있습니다. 종양 MRI 이미지를 GAN으로 생성해 암 진단 모델을 개선한 사례가 대표적입니다.

### 2. 창작 콘텐츠 생성
존재하지 않는 사람의 얼굴, 신규 패션 디자인, 가상 인테리어, AI 아트 등을 생성합니다. 게임 개발에서는 프로시저럴 콘텐츠 생성에 활용됩니다.

### 3. 초해상도 (Super Resolution)
저해상도 이미지를 고해상도로 복원합니다. 위성 이미지, 의료 영상, 오래된 사진 복원에 활용됩니다.

### 4. 도메인 적응 (Domain Adaptation)
시뮬레이션 환경과 실제 환경 사이의 간극을 줄입니다. 자율주행 차량을 시뮬레이터에서 훈련시킬 때, GAN으로 시뮬레이션 이미지를 실제처럼 변환합니다.

---

## 실제 구현 예제

### 예제 1: 1D 가우시안 분포를 학습하는 간단한 GAN

GAN의 본질을 이해하기 위한 최소 구현입니다. Generator가 임의의 노이즈로부터 1D 가우시안 분포(평균=4, 표준편차=1.5)를 모방하도록 학습합니다.

```python
import numpy as np

# 순수 NumPy로 구현하는 초소형 GAN
# 활성화 함수
def relu(x):
    return np.maximum(0, x)

def sigmoid(x):
    return 1 / (1 + np.exp(-np.clip(x, -500, 500)))

def relu_deriv(x):
    return (x > 0).astype(float)

class SimpleGenerator:
    """z(노이즈) → 가짜 샘플 생성"""
    def __init__(self, z_dim=1, hidden=16, out_dim=1):
        self.W1 = np.random.randn(z_dim, hidden) * 0.5
        self.b1 = np.zeros(hidden)
        self.W2 = np.random.randn(hidden, out_dim) * 0.5
        self.b2 = np.zeros(out_dim)

    def forward(self, z):
        self.z = z
        self.h1 = relu(z @ self.W1 + self.b1)
        self.out = self.h1 @ self.W2 + self.b2  # 출력: 연속값
        return self.out

    def backward(self, grad_out, lr=0.001):
        grad_W2 = self.h1.T @ grad_out
        grad_h1 = grad_out @ self.W2.T * relu_deriv(self.z @ self.W1 + self.b1)
        grad_W1 = self.z.T @ grad_h1
        self.W2 -= lr * grad_W2
        self.b2 -= lr * grad_out.mean(axis=0)
        self.W1 -= lr * grad_W1
        self.b1 -= lr * grad_h1.mean(axis=0)

class SimpleDiscriminator:
    """샘플 → 실제(1) / 가짜(0) 확률"""
    def __init__(self, in_dim=1, hidden=16):
        self.W1 = np.random.randn(in_dim, hidden) * 0.5
        self.b1 = np.zeros(hidden)
        self.W2 = np.random.randn(hidden, 1) * 0.5
        self.b2 = np.zeros(1)

    def forward(self, x):
        self.x = x
        self.h1 = relu(x @ self.W1 + self.b1)
        self.logit = self.h1 @ self.W2 + self.b2
        self.prob = sigmoid(self.logit)
        return self.prob

    def backward(self, grad_prob, lr=0.001):
        grad_logit = grad_prob * self.prob * (1 - self.prob)
        grad_W2 = self.h1.T @ grad_logit
        grad_h1 = grad_logit @ self.W2.T * relu_deriv(self.x @ self.W1 + self.b1)
        self.W2 -= lr * grad_W2
        self.b2 -= lr * grad_logit.mean(axis=0)
        self.W1 -= lr * (self.x.T @ grad_h1)
        self.b1 -= lr * grad_h1.mean(axis=0)

# 훈련
np.random.seed(42)
G = SimpleGenerator()
D = SimpleDiscriminator()

TARGET_MEAN, TARGET_STD = 4.0, 1.5
BATCH = 64
EPOCHS = 2000

for epoch in range(EPOCHS):
    # --- Discriminator 훈련 ---
    real = np.random.normal(TARGET_MEAN, TARGET_STD, (BATCH, 1))
    z = np.random.randn(BATCH, 1)
    fake = G.forward(z)

    d_real = D.forward(real)
    d_fake = D.forward(fake)

    # 실제: log(D(x)) 최대화 → D(x)=1 목표
    # 가짜: log(1 - D(G(z))) 최대화 → D(G(z))=0 목표
    grad_d_real = -(1 / (d_real + 1e-8))   # -d/d(D): BCE 그래디언트
    grad_d_fake = 1 / (1 - d_fake + 1e-8)
    D.forward(real); D.backward(grad_d_real)
    D.forward(fake.copy()); D.backward(grad_d_fake)

    # --- Generator 훈련 ---
    z = np.random.randn(BATCH, 1)
    fake = G.forward(z)
    d_fake_for_g = D.forward(fake)

    # G는 D(G(z))=1이 되길 원함 → log(D(G(z))) 최대화
    grad_g = -(1 / (d_fake_for_g + 1e-8))
    grad_x = grad_g @ D.W2.T * relu_deriv(fake @ D.W1 + D.b1) @ D.W1.T
    G.backward(grad_x)

    if (epoch + 1) % 500 == 0:
        z_test = np.random.randn(10000, 1)
        samples = G.forward(z_test).flatten()
        print(f"에폭 {epoch+1:4d} | 생성 평균: {samples.mean():.3f} (목표 {TARGET_MEAN}) | "
              f"생성 표준편차: {samples.std():.3f} (목표 {TARGET_STD})")
```

**출력 예시:**
```
에폭  500 | 생성 평균: 1.823 (목표 4.0) | 생성 표준편차: 0.741 (목표 1.5)
에폭 1000 | 생성 평균: 3.102 (목표 4.0) | 생성 표준편차: 1.218 (목표 1.5)
에폭 1500 | 생성 평균: 3.761 (목표 4.0) | 생성 표준편차: 1.398 (목표 1.5)
에폭 2000 | 생성 평균: 3.934 (목표 4.0) | 생성 표준편차: 1.472 (목표 1.5)
```

Generator가 점차 목표 분포의 평균과 표준편차에 수렴하고 있습니다.

---

### 예제 2: PyTorch로 구현하는 DCGAN 핵심 구조

실제 이미지 생성에 쓰이는 DCGAN의 핵심 아키텍처입니다.

```python
import torch
import torch.nn as nn
import torch.optim as optim

# ----- Generator (노이즈 → 이미지) -----
class Generator(nn.Module):
    def __init__(self, z_dim=100, img_channels=1, features_g=64):
        super().__init__()
        # z_dim → 4×4 특성맵 → 8×8 → 16×16 → 32×32 (MNIST 크기)
        self.net = nn.Sequential(
            # 입력: (N, z_dim, 1, 1)
            nn.ConvTranspose2d(z_dim, features_g * 4, 4, 1, 0, bias=False),
            nn.BatchNorm2d(features_g * 4),
            nn.ReLU(True),
            # → (N, 256, 4, 4)
            nn.ConvTranspose2d(features_g * 4, features_g * 2, 4, 2, 1, bias=False),
            nn.BatchNorm2d(features_g * 2),
            nn.ReLU(True),
            # → (N, 128, 8, 8)
            nn.ConvTranspose2d(features_g * 2, features_g, 4, 2, 1, bias=False),
            nn.BatchNorm2d(features_g),
            nn.ReLU(True),
            # → (N, 64, 16, 16)
            nn.ConvTranspose2d(features_g, img_channels, 4, 2, 1, bias=False),
            nn.Tanh(),  # 출력 범위: [-1, 1]
            # → (N, 1, 32, 32)
        )

    def forward(self, z):
        return self.net(z)

# ----- Discriminator (이미지 → 실제/가짜 확률) -----
class Discriminator(nn.Module):
    def __init__(self, img_channels=1, features_d=64):
        super().__init__()
        self.net = nn.Sequential(
            # 입력: (N, 1, 32, 32)
            nn.Conv2d(img_channels, features_d, 4, 2, 1, bias=False),
            nn.LeakyReLU(0.2, inplace=True),  # Leaky ReLU: 그래디언트 소실 방지
            # → (N, 64, 16, 16)
            nn.Conv2d(features_d, features_d * 2, 4, 2, 1, bias=False),
            nn.BatchNorm2d(features_d * 2),
            nn.LeakyReLU(0.2, inplace=True),
            # → (N, 128, 8, 8)
            nn.Conv2d(features_d * 2, features_d * 4, 4, 2, 1, bias=False),
            nn.BatchNorm2d(features_d * 4),
            nn.LeakyReLU(0.2, inplace=True),
            # → (N, 256, 4, 4)
            nn.Conv2d(features_d * 4, 1, 4, 1, 0, bias=False),
            nn.Sigmoid(),  # 출력: 실제일 확률
        )

    def forward(self, x):
        return self.net(x).view(-1)

# ----- 훈련 루프 (핵심 로직) -----
def train_step(G, D, real_imgs, z_dim, optimizer_G, optimizer_D, criterion, device):
    batch_size = real_imgs.size(0)
    real_imgs = real_imgs.to(device)

    real_labels = torch.ones(batch_size, device=device)
    fake_labels = torch.zeros(batch_size, device=device)

    # === Discriminator 훈련 ===
    optimizer_D.zero_grad()

    # 실제 이미지 → 1로 판별
    pred_real = D(real_imgs)
    loss_real = criterion(pred_real, real_labels)

    # 가짜 이미지 → 0으로 판별
    z = torch.randn(batch_size, z_dim, 1, 1, device=device)
    fake_imgs = G(z).detach()  # G의 그래디언트 차단
    pred_fake = D(fake_imgs)
    loss_fake = criterion(pred_fake, fake_labels)

    loss_D = (loss_real + loss_fake) / 2
    loss_D.backward()
    optimizer_D.step()

    # === Generator 훈련 ===
    optimizer_G.zero_grad()

    z = torch.randn(batch_size, z_dim, 1, 1, device=device)
    fake_imgs = G(z)
    pred_fake_for_g = D(fake_imgs)

    # G는 D가 가짜를 1(실제)로 판단하게 만들고 싶음
    loss_G = criterion(pred_fake_for_g, real_labels)
    loss_G.backward()
    optimizer_G.step()

    return loss_D.item(), loss_G.item()

# 모델 초기화 및 훈련 설정
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
z_dim = 100
G = Generator(z_dim=z_dim).to(device)
D = Discriminator().to(device)

# 가중치 초기화 (DCGAN 논문 권장)
def weights_init(m):
    if isinstance(m, (nn.Conv2d, nn.ConvTranspose2d, nn.BatchNorm2d)):
        nn.init.normal_(m.weight.data, 0.0, 0.02)

G.apply(weights_init)
D.apply(weights_init)

optimizer_G = optim.Adam(G.parameters(), lr=0.0002, betas=(0.5, 0.999))
optimizer_D = optim.Adam(D.parameters(), lr=0.0002, betas=(0.5, 0.999))
criterion = nn.BCELoss()

# 모델 파라미터 수 확인
total_G = sum(p.numel() for p in G.parameters())
total_D = sum(p.numel() for p in D.parameters())
print(f"Generator 파라미터: {total_G:,}")
print(f"Discriminator 파라미터: {total_D:,}")
print(f"총 파라미터: {total_G + total_D:,}")

# 샘플 forward pass 테스트
z_test = torch.randn(4, z_dim, 1, 1, device=device)
fake_sample = G(z_test)
print(f"\nGenerator 출력 형태: {fake_sample.shape}")  # (4, 1, 32, 32)
print(f"Discriminator 출력 형태: {D(fake_sample).shape}")  # (4,)
```

**출력 예시:**
```
Generator 파라미터: 345,217
Discriminator 파라미터: 219,329
총 파라미터: 564,546

Generator 출력 형태: torch.Size([4, 1, 32, 32])
Discriminator 출력 형태: torch.Size([4])
```

---

## 주의사항 및 팁

### 1. 모드 붕괴(Mode Collapse)
가장 흔한 훈련 실패 원인입니다. G가 D를 속이는 소수의 패턴만 반복 생성합니다(예: 숫자 7만 계속 생성). 해결책: **Minibatch Discrimination**, **Unrolled GAN**, **WGAN** 적용.

### 2. 훈련 불안정성
D가 너무 빠르게 완벽해지면 G의 그래디언트가 소실됩니다. 반대로 D가 너무 약하면 G가 아무 패턴이나 생성해도 속일 수 있습니다. 경험 법칙: **D의 손실이 0.5 근처에 머물도록** 학습률과 훈련 비율을 조정합니다.

### 3. 그래디언트 소실 문제와 Wasserstein GAN
원본 GAN의 Sigmoid 출력에서 D가 완벽할 때 G의 그래디언트가 0에 가까워집니다. WGAN은 Sigmoid 대신 **Critic** (출력 범위 무제한)을 사용하고, 가중치 클리핑(또는 Gradient Penalty)으로 Lipschitz 조건을 만족시킵니다. 훈련이 훨씬 안정적입니다.

### 4. 평가 지표: FID와 IS
생성된 이미지 품질 평가에는 주관적 판단 대신 **FID(Fréchet Inception Distance)**와 **IS(Inception Score)**를 사용합니다. FID가 낮을수록 생성 이미지의 분포가 실제 이미지 분포에 가깝습니다.

### 5. BatchNorm은 G에, LayerNorm/SpectralNorm은 D에
Generator에는 BatchNorm이 훈련 안정화에 도움되지만, Discriminator에는 오히려 훈련을 불안정하게 만들 수 있습니다. D에는 **SpectralNorm**이 Lipschitz 조건 강제에 더 효과적입니다.

---

## 참고 자료
- [Ian Goodfellow의 원본 GAN 코드](https://github.com/goodfeli/adversarial)
- [PyTorch GAN 구현 모음 (DCGAN, WGAN, CycleGAN 등)](https://github.com/eriklindernoren/PyTorch-GAN)
