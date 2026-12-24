---
layout: post
title: "확산 모델(Diffusion Models) 완전 정복: DDPM부터 DDIM까지, 노이즈에서 이미지를 복원하는 수학"
date: 2026-12-24
categories: [cs, computer-science]
tags: [diffusion-model, ddpm, ddim, generative-model, deep-learning, score-matching, python]
---

2020년 Ho et al.이 발표한 **DDPM(Denoising Diffusion Probabilistic Models)**은 생성 모델의 판도를 바꿨다. GAN 계열 모델들이 지배하던 이미지 생성 분야에서 CIFAR-10 FID 3.17이라는 당시 최고 수준의 성능을 달성했고, 이후 Stable Diffusion, DALL·E 2, Imagen 등 현대 이미지 생성 AI의 근간이 되었다.

확산 모델의 핵심 아이디어는 의외로 단순하다. 데이터에 점진적으로 노이즈를 추가하는 **순방향 과정(forward process)**을 정의하고, 그 역과정인 **역방향 과정(reverse process)**을 신경망으로 학습한다. 그러나 이 단순한 아이디어 뒤에는 마르코프 체인, 변분 추론, 스코어 매칭 등의 풍부한 수학이 숨어 있다.

## 순방향 과정: 데이터를 노이즈로

순방향 과정은 원본 데이터 `x₀`에 T 스텝에 걸쳐 가우시안 노이즈를 조금씩 추가하는 마르코프 체인이다.

```
q(xₜ | xₜ₋₁) = N(xₜ; √(1-βₜ) xₜ₋₁, βₜI)
```

여기서 `βₜ ∈ (0, 1)`는 노이즈 스케줄(noise schedule)이며, 스텝마다 미리 정의된다. 충분히 큰 T(일반적으로 T=1000)에서 `xₜ`는 사실상 순수한 가우시안 노이즈 `N(0, I)`가 된다.

이 과정의 중요한 성질은 **중간 스텝을 뛰어넘어 임의의 타임스텝 t의 노이즈 이미지를 한 번에 계산**할 수 있다는 점이다. `ᾱₜ = Πₛ₌₁ᵗ (1-βₛ)`로 정의하면:

```
q(xₜ | x₀) = N(xₜ; √ᾱₜ x₀, (1-ᾱₜ)I)
```

따라서 `xₜ = √ᾱₜ x₀ + √(1-ᾱₜ) ε`, `ε ~ N(0, I)`로 단 한 번의 연산으로 얻을 수 있다.

```python
import torch
import numpy as np

class NoiseSchedule:
    """DDPM 노이즈 스케줄 (선형 β 스케줄)"""
    def __init__(self, T=1000, beta_start=1e-4, beta_end=0.02):
        self.T = T
        # 선형 스케줄: β₁=0.0001 → βT=0.02
        self.betas = torch.linspace(beta_start, beta_end, T)
        self.alphas = 1 - self.betas
        # ᾱₜ = Π αₛ (누적 곱)
        self.alpha_bars = torch.cumprod(self.alphas, dim=0)
        self.sqrt_alpha_bars = torch.sqrt(self.alpha_bars)
        self.sqrt_one_minus_alpha_bars = torch.sqrt(1 - self.alpha_bars)

    def add_noise(self, x0, t):
        """순방향 과정: xₜ = √ᾱₜ x₀ + √(1-ᾱₜ) ε"""
        noise = torch.randn_like(x0)
        sqrt_ab = self.sqrt_alpha_bars[t].view(-1, 1, 1, 1)
        sqrt_1mab = self.sqrt_one_minus_alpha_bars[t].view(-1, 1, 1, 1)
        xt = sqrt_ab * x0 + sqrt_1mab * noise
        return xt, noise  # 추가된 노이즈도 반환 (학습 타겟)


# 사용 예시
schedule = NoiseSchedule(T=1000)
x0 = torch.randn(4, 3, 64, 64)       # 배치 크기 4, 64x64 RGB 이미지
t  = torch.randint(0, 1000, (4,))    # 랜덤 타임스텝

xt, noise = schedule.add_noise(x0, t)
print(f"xₜ shape: {xt.shape}, 노이즈 shape: {noise.shape}")
```

## 역방향 과정: 노이즈에서 데이터 복원

역방향 과정은 `xₜ`에서 `xₜ₋₁`을 예측하는 마르코프 체인이다.

```
p_θ(xₜ₋₁ | xₜ) = N(xₜ₋₁; μ_θ(xₜ, t), Σ_θ(xₜ, t))
```

DDPM의 핵심 통찰은 `μ_θ`를 직접 예측하는 대신, **t 스텝에서 추가된 노이즈 ε을 예측**하도록 훈련하면 더 잘 작동한다는 것이다. 예측된 노이즈 `ε_θ(xₜ, t)`로부터 평균을 계산한다.

```
μ_θ(xₜ, t) = (1/√αₜ)(xₜ - βₜ/√(1-ᾱₜ) × ε_θ(xₜ, t))
```

**훈련 목표(단순화된 손실)**:

```
L_simple = E[||ε - ε_θ(√ᾱₜ x₀ + √(1-ᾱₜ) ε, t)||²]
```

단순히 추가된 노이즈와 예측된 노이즈 사이의 MSE다. 놀랍도록 단순하지만 실제로 매우 효과적이다.

## U-Net 노이즈 예측 네트워크

노이즈 예측 네트워크 `ε_θ`는 일반적으로 **U-Net 구조**를 사용한다. 타임스텝 t를 sinusoidal 임베딩으로 변환하여 네트워크에 주입한다.

```python
import torch.nn as nn
import math

class SinusoidalPosEmb(nn.Module):
    """타임스텝을 주파수 기반 임베딩으로 변환"""
    def __init__(self, dim):
        super().__init__()
        self.dim = dim

    def forward(self, t):
        device = t.device
        half_dim = self.dim // 2
        emb = math.log(10000) / (half_dim - 1)
        emb = torch.exp(torch.arange(half_dim, device=device) * -emb)
        emb = t[:, None].float() * emb[None, :]
        return torch.cat([emb.sin(), emb.cos()], dim=-1)


class ResBlock(nn.Module):
    """타임스텝 조건을 받는 잔차 블록"""
    def __init__(self, in_ch, out_ch, time_emb_dim):
        super().__init__()
        self.conv1 = nn.Conv2d(in_ch, out_ch, 3, padding=1)
        self.conv2 = nn.Conv2d(out_ch, out_ch, 3, padding=1)
        self.time_proj = nn.Linear(time_emb_dim, out_ch)
        self.norm1 = nn.GroupNorm(8, out_ch)
        self.norm2 = nn.GroupNorm(8, out_ch)
        self.skip = nn.Conv2d(in_ch, out_ch, 1) if in_ch != out_ch else nn.Identity()

    def forward(self, x, t_emb):
        h = self.norm1(self.conv1(x)).relu()
        h = h + self.time_proj(t_emb).relu()[:, :, None, None]
        h = self.norm2(self.conv2(h)).relu()
        return h + self.skip(x)


class SimpleUNet(nn.Module):
    """간략화된 U-Net (실제 DDPM은 Attention 레이어 포함)"""
    def __init__(self, img_ch=3, base_ch=64, time_emb_dim=256):
        super().__init__()
        self.time_mlp = nn.Sequential(
            SinusoidalPosEmb(time_emb_dim),
            nn.Linear(time_emb_dim, time_emb_dim * 4),
            nn.GELU(),
            nn.Linear(time_emb_dim * 4, time_emb_dim),
        )
        # 인코더 (다운샘플링)
        self.enc1 = ResBlock(img_ch, base_ch, time_emb_dim)
        self.enc2 = ResBlock(base_ch, base_ch * 2, time_emb_dim)
        self.down = nn.AvgPool2d(2)
        # 디코더 (업샘플링)
        self.dec1 = ResBlock(base_ch * 2, base_ch, time_emb_dim)
        self.up   = nn.Upsample(scale_factor=2, mode='bilinear', align_corners=False)
        self.out  = nn.Conv2d(base_ch * 2, img_ch, 1)

    def forward(self, x, t):
        t_emb = self.time_mlp(t)
        e1 = self.enc1(x, t_emb)
        e2 = self.enc2(self.down(e1), t_emb)
        d1 = self.dec1(self.up(e2), t_emb)
        # skip connection 연결
        return self.out(torch.cat([d1, e1], dim=1))


def ddpm_train_step(model, schedule, x0, optimizer):
    """DDPM 훈련 스텝"""
    B = x0.shape[0]
    # 랜덤 타임스텝 샘플링
    t = torch.randint(0, schedule.T, (B,), device=x0.device)
    # 순방향 과정으로 노이즈 추가
    xt, noise = schedule.add_noise(x0, t)
    # 노이즈 예측
    noise_pred = model(xt, t)
    # MSE 손실 (단순화된 목표)
    loss = F.mse_loss(noise_pred, noise)
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
    return loss.item()
```

## DDPM 샘플링

학습된 모델로 샘플을 생성하는 역방향 과정은 T 스텝(일반적으로 1000번)의 반복 디노이징이다.

```python
@torch.no_grad()
def ddpm_sample(model, schedule, shape, device='cpu'):
    """DDPM 역방향 샘플링: xT ~ N(0,I)에서 출발하여 x0 생성"""
    model.eval()
    # T 단계: 순수 노이즈에서 시작
    x = torch.randn(*shape, device=device)
    
    for t in reversed(range(schedule.T)):
        t_batch = torch.full((shape[0],), t, device=device, dtype=torch.long)
        
        # ε_θ(xₜ, t) 예측
        eps_pred = model(x, t_batch)
        
        alpha     = schedule.alphas[t]
        alpha_bar = schedule.alpha_bars[t]
        beta      = schedule.betas[t]
        
        # μ_θ 계산
        coef = beta / torch.sqrt(1 - alpha_bar)
        mean = (1 / torch.sqrt(alpha)) * (x - coef * eps_pred)
        
        if t > 0:
            noise = torch.randn_like(x)
            x = mean + torch.sqrt(beta) * noise
        else:
            x = mean  # 마지막 스텝은 노이즈 없이
    return x
```

## DDIM: 훨씬 빠른 결정론적 샘플링

DDPM의 큰 단점은 1000번의 역방향 스텝이 필요하다는 것이다. **DDIM(Denoising Diffusion Implicit Models)**은 비-마르코프(non-Markovian) 역방향 과정을 도입하여 **수십 스텝(10~50)만으로도** 품질 좋은 샘플을 생성한다.

DDIM은 `ε_θ`로부터 `x₀`를 예측하고, 이를 이용해 큰 보폭으로 역방향 추론을 한다.

```python
@torch.no_grad()
def ddim_sample(model, schedule, shape, ddim_steps=50, eta=0.0, device='cpu'):
    """DDIM 가속 샘플링"""
    model.eval()
    # 균등 간격으로 타임스텝 선택 (1000 스텝 중 50개)
    step_size = schedule.T // ddim_steps
    timesteps = list(reversed(range(0, schedule.T, step_size)))
    
    x = torch.randn(*shape, device=device)
    
    for i, t in enumerate(timesteps):
        t_batch = torch.full((shape[0],), t, device=device, dtype=torch.long)
        alpha_bar_t = schedule.alpha_bars[t]
        
        # 노이즈 예측
        eps = model(x, t_batch)
        
        # x₀ 예측: x0_pred = (xₜ - √(1-ᾱₜ) ε) / √ᾱₜ
        x0_pred = (x - torch.sqrt(1 - alpha_bar_t) * eps) / torch.sqrt(alpha_bar_t)
        x0_pred = x0_pred.clamp(-1, 1)
        
        if i < len(timesteps) - 1:
            t_prev = timesteps[i + 1]
            alpha_bar_prev = schedule.alpha_bars[t_prev]
            # DDIM 업데이트 (eta=0이면 완전 결정론적)
            sigma = eta * torch.sqrt(
                (1 - alpha_bar_prev) / (1 - alpha_bar_t) *
                (1 - alpha_bar_t / alpha_bar_prev)
            )
            noise = torch.randn_like(x) if eta > 0 else 0
            x = (torch.sqrt(alpha_bar_prev) * x0_pred +
                 torch.sqrt(1 - alpha_bar_prev - sigma**2) * eps +
                 sigma * noise)
        else:
            x = x0_pred
    return x
```

## 조건부 생성: Classifier-Free Guidance

텍스트 프롬프트나 클래스 레이블 조건으로 생성을 제어하는 기법이다. 조건부 예측과 무조건 예측을 보간하여 조건 충실도를 높인다.

```
ε̃ = ε_θ(xₜ, ∅) + w × (ε_θ(xₜ, c) - ε_θ(xₜ, ∅))
```

여기서 `c`는 조건(텍스트 임베딩 등), `∅`은 null 조건, `w`는 가이던스 스케일(w > 1일수록 조건에 충실하지만 다양성 감소)이다.

## 주의사항과 실용 팁

1. **코사인 노이즈 스케줄**: 선형 스케줄 대신 코사인 스케줄(`ᾱₜ = cos²(t/T × π/2)`)을 사용하면 고해상도 이미지에서 성능이 향상된다.

2. **v-prediction 목표**: x₀ 예측, ε 예측, v 예측(= √ᾱₜ ε - √(1-ᾱₜ) x₀) 등 다양한 훈련 목표가 있으며 상황에 따라 성능 차이가 있다.

3. **잠재 공간 확산**: 픽셀 공간 대신 VAE 인코더로 얻은 잠재 공간에서 확산 과정을 수행하면(Latent Diffusion Model) 메모리와 연산 비용이 크게 줄어든다. Stable Diffusion이 이 방식을 사용한다.

4. **EMA(Exponential Moving Average)**: 모델 가중치에 EMA를 적용하면 샘플 품질이 안정적으로 향상된다.

확산 모델은 이미지 외에도 오디오(WaveGrad), 비디오(Video Diffusion), 단백질 구조(RFDiffusion), 소분자 생성 등 다양한 도메인으로 빠르게 확장되고 있다.

## 참고 자료
- [Denoising Diffusion Probabilistic Models - Ho et al. 2020](https://arxiv.org/abs/2006.11239)
- [Denoising Diffusion Implicit Models - Song et al. 2020](https://arxiv.org/abs/2010.02502)
- [High-Resolution Image Synthesis with Latent Diffusion Models](https://arxiv.org/abs/2112.10752)
- [DDPM NeurIPS 2020 Proceedings](https://papers.nips.cc/paper/2020/hash/4c5bcfec8584af0d967f1ab10179ca4b-Abstract.html)
