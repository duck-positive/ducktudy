---
layout: post
title: "Mixture of Experts(MoE): 조건부 연산으로 LLM을 스케일하는 아키텍처"
date: 2026-12-31
categories: [cs, computer-science]
tags: [mixture-of-experts, moe, large-language-models, transformer, sparse-computation, llm-architecture]
---

GPT-4, Gemini, DeepSeek-V3, Mixtral과 같은 최신 대형 언어 모델(LLM)들이 공통적으로 채택하고 있는 아키텍처 기법이 있습니다. 바로 **Mixture of Experts(MoE, 전문가 혼합)**입니다. MoE는 모델의 전체 파라미터 수를 늘리면서도, 각 입력에 대해서는 일부 파라미터만 활성화시켜 연산 비용(FLOPs)을 고정하는 조건부 연산(Conditional Computation) 기법입니다. 685B 파라미터를 가진 DeepSeek-V3도 토큰당 활성 파라미터는 37B에 불과합니다. 이 아티클에서는 MoE의 구조, 핵심 알고리즘, 실제 구현, 그리고 엔지니어링 도전과제를 심층적으로 살펴봅니다.

## 왜 Mixture of Experts인가?

### 조밀 모델(Dense Model)의 비효율성

기존 Transformer의 FFN(Feed-Forward Network) 레이어는 모든 입력 토큰에 대해 동일한 가중치를 사용합니다. "고양이"와 "미적분학"이라는 토큰을 처리할 때 완전히 다른 지식이 필요함에도, 같은 FFN이 모두 처리합니다. 이는 근본적으로 비효율적입니다.

### Scaling Law와 MoE의 관계

Chinchilla(2022) 스케일링 법칙은 Dense 모델에 대해 최적 파라미터 수와 학습 토큰 수의 관계를 제시했습니다. MoE는 이 법칙을 우회합니다:

- **Dense 모델**: 파라미터 수 ↑ → FLOPs ↑ (선형 비례)
- **MoE 모델**: 파라미터 수 ↑ → FLOPs 증가 최소화 (활성 전문가 고정)

총 파라미터 N개, k개 전문가 활성화, 전문가당 파라미터 d개일 때:
- Dense 대비 같은 FLOPs → N/k배 더 많은 파라미터 수용 가능
- 같은 파라미터 수 → 1/k의 FLOPs로 추론 가능

---

## MoE 아키텍처의 핵심 구성요소

### 1. 전문가 (Experts)

FFN 레이어를 E개의 독립적인 FFN으로 대체합니다. 각 전문가는 독립적인 가중치를 보유합니다.

```
Standard FFN:  x → W2 · ReLU(W1 · x)

MoE Layer:     x → Σᵢ gᵢ(x) · FFNᵢ(x)
                       ↑
              게이팅 함수 (라우터)
```

### 2. 라우터/게이팅 함수 (Router / Gating Function)

입력 토큰을 어떤 전문가에게 보낼지 결정합니다.

**Top-K 소프트맥스 게이팅** (Shazeer et al. 2017의 초기 방식):
```
h(x) = x · Wg + ε                    # ε: 탐색용 노이즈
G(x) = Softmax(TopK(h(x), k))        # 상위 k개 선택
```

**전문가 선택(Expert Choice)**: 토큰이 전문가를 선택하는 대신, 각 전문가가 처리할 토큰을 선택하는 방식 (부하 균형 개선).

### 3. 보조 손실 (Auxiliary Loss) — 부하 균형

라우터가 항상 소수의 "인기 있는" 전문가만 선택하면 모델 용량을 낭비합니다. 이를 **전문가 붕괴(Expert Collapse)**라 합니다. 균등 활용을 강제하는 보조 손실이 필요합니다.

**Switch Transformer(2021) Load Balancing Loss**:
```
L_balance = α · E · Σᵢ fᵢ · Pᵢ
  fᵢ = (토큰 중 expert i가 선택된 비율)
  Pᵢ = (라우터의 expert i 평균 확률)
  E  = 전문가 수, α = 하이퍼파라미터
```

---

## 실제 구현 예제

### 예제 1: 기본 MoE 레이어 구현 (PyTorch)

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class Expert(nn.Module):
    """단일 전문가 — 2층 FFN"""
    def __init__(self, d_model: int, d_ff: int):
        super().__init__()
        self.w1 = nn.Linear(d_model, d_ff, bias=False)
        self.w2 = nn.Linear(d_ff, d_model, bias=False)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.w2(F.silu(self.w1(x)))  # SwiGLU 대신 단순 SiLU 사용


class TopKRouter(nn.Module):
    """Top-K 라우터: 각 토큰을 k개의 전문가에 배정"""
    def __init__(self, d_model: int, num_experts: int, top_k: int):
        super().__init__()
        self.top_k = top_k
        self.num_experts = num_experts
        self.gate = nn.Linear(d_model, num_experts, bias=False)

    def forward(self, x: torch.Tensor):
        # x: (batch_size * seq_len, d_model)
        logits = self.gate(x)                              # (T, E)
        probs = F.softmax(logits, dim=-1)                  # (T, E)
        topk_weights, topk_indices = torch.topk(probs, self.top_k, dim=-1)
        topk_weights = topk_weights / topk_weights.sum(dim=-1, keepdim=True)
        return topk_weights, topk_indices, probs


class MoELayer(nn.Module):
    """희소 MoE 레이어"""
    def __init__(self, d_model: int, d_ff: int,
                 num_experts: int, top_k: int, aux_loss_coef: float = 0.01):
        super().__init__()
        self.num_experts = num_experts
        self.top_k = top_k
        self.aux_loss_coef = aux_loss_coef
        self.router = TopKRouter(d_model, num_experts, top_k)
        self.experts = nn.ModuleList([
            Expert(d_model, d_ff) for _ in range(num_experts)
        ])

    def _load_balance_loss(self, router_probs: torch.Tensor,
                           expert_indices: torch.Tensor) -> torch.Tensor:
        """Switch Transformer 스타일 보조 손실"""
        T = router_probs.shape[0]  # 총 토큰 수
        # f_i: expert i를 선택한 토큰 비율
        expert_mask = F.one_hot(expert_indices, self.num_experts).float()
        # expert_mask: (T, top_k, E) → (T, E) for top-1 or summed for top-k
        expert_mask_flat = expert_mask.reshape(T, -1, self.num_experts).sum(dim=1)
        f = expert_mask_flat.mean(dim=0)   # (E,)
        P = router_probs.mean(dim=0)        # (E,)
        loss = self.num_experts * (f * P).sum()
        return self.aux_loss_coef * loss

    def forward(self, x: torch.Tensor):
        batch, seq, d = x.shape
        x_flat = x.reshape(-1, d)          # (T, d_model)  T = batch * seq

        weights, indices, probs = self.router(x_flat)
        # weights: (T, top_k), indices: (T, top_k)

        output = torch.zeros_like(x_flat)

        # 토큰을 전문가별로 그룹화해 배치 처리
        for expert_idx in range(self.num_experts):
            # 이 전문가를 선택한 (토큰, top_k 위치) 쌍 찾기
            mask = (indices == expert_idx)          # (T, top_k) bool
            token_mask = mask.any(dim=-1)           # (T,) bool
            if not token_mask.any():
                continue
            token_input = x_flat[token_mask]        # (n, d)
            expert_out = self.experts[expert_idx](token_input)  # (n, d)

            # 해당 토큰들의 가중치 합산
            token_weights = weights[token_mask] * mask[token_mask].float()
            expert_weight = token_weights.sum(dim=-1, keepdim=True)  # (n, 1)
            output[token_mask] += expert_weight * expert_out

        aux_loss = self._load_balance_loss(probs, indices)
        return output.reshape(batch, seq, d), aux_loss


# --- 사용 예 ---
d_model, d_ff = 512, 2048
num_experts, top_k = 8, 2
moe = MoELayer(d_model, d_ff, num_experts, top_k)

x = torch.randn(4, 32, d_model)  # (batch=4, seq=32, d_model=512)
out, aux_loss = moe(x)
print(f"Output shape: {out.shape}")          # (4, 32, 512)
print(f"Aux loss: {aux_loss.item():.4f}")

# 학습 시 total_loss = task_loss + aux_loss
```

### 예제 2: 전문가 병렬화 시뮬레이션과 용량 계수(Capacity Factor)

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

def simulate_expert_dispatch(
    num_tokens: int,
    num_experts: int,
    top_k: int,
    capacity_factor: float = 1.25,
    verbose: bool = True,
) -> dict:
    """
    MoE 토큰 디스패치 시뮬레이션
    capacity_factor: 각 전문가가 처리 가능한 최대 토큰 비율
                     (1.0 = 균등 분배 가정, >1.0 = 오버플로우 허용)
    """
    # 균등 분배 가정 시 전문가당 토큰 수 (capacity)
    capacity = int(capacity_factor * num_tokens * top_k / num_experts)

    # 무작위 라우팅 시뮬레이션
    # 실제로는 라우터 소프트맥스 출력에서 결정
    routing = torch.randint(0, num_experts, (num_tokens, top_k))

    # 전문가별 토큰 수 집계
    expert_counts = torch.zeros(num_experts, dtype=torch.long)
    for e in range(num_experts):
        expert_counts[e] = (routing == e).sum()

    # 용량 초과 토큰(드롭)
    overflow_tokens = (expert_counts - capacity).clamp(min=0).sum().item()
    overflow_rate = overflow_tokens / (num_tokens * top_k)

    # 활용률 (가장 적은 토큰을 받은 전문가 / 가장 많이 받은 전문가)
    utilization = expert_counts.float().min() / expert_counts.float().max()

    result = {
        "expert_counts": expert_counts.tolist(),
        "capacity": capacity,
        "overflow_tokens": overflow_tokens,
        "overflow_rate": f"{overflow_rate:.2%}",
        "load_imbalance": f"{utilization.item():.2f}",
    }

    if verbose:
        print(f"Tokens={num_tokens}, Experts={num_experts}, Top-K={top_k}")
        print(f"Capacity per expert: {capacity}")
        print(f"Expert loads: {expert_counts.tolist()}")
        print(f"Overflow rate: {overflow_rate:.2%} (dropped tokens)")
        print(f"Load imbalance (min/max): {utilization.item():.2f}")
        print()

    return result

# capacity_factor 비교
print("=== Capacity Factor = 1.0 (엄격) ===")
simulate_expert_dispatch(256, 8, 2, capacity_factor=1.0)

print("=== Capacity Factor = 1.25 (여유) ===")
simulate_expert_dispatch(256, 8, 2, capacity_factor=1.25)

print("=== Capacity Factor = 2.0 (관대) ===")
simulate_expert_dispatch(256, 8, 2, capacity_factor=2.0)

# DeepSeek-V3 스타일: 세밀 전문가(Fine-Grained Expert)
class DeepSeekMoEConfig:
    """DeepSeek-V3 MoE 설정 (공개된 정보 기반 추정)"""
    num_total_experts: int = 256     # 전체 전문가 수
    num_activated_experts: int = 8   # 활성화 전문가 수 (top-k)
    num_shared_experts: int = 1      # 항상 활성화되는 공유 전문가
    expert_intermediate_size: int = 2048
    hidden_size: int = 7168

    @classmethod
    def compute_flops_ratio(cls) -> float:
        """Dense 대비 MoE FLOPs 비율"""
        # Dense FFN FLOPs: 2 * hidden * ffn_intermediate
        dense_ffn = cls.hidden_size * cls.expert_intermediate_size * 4

        # MoE 활성 FLOPs: (top_k + shared) experts
        active_experts = cls.num_activated_experts + cls.num_shared_experts
        moe_ffn = active_experts * cls.hidden_size * cls.expert_intermediate_size

        ratio = moe_ffn / dense_ffn
        print(f"DeepSeek-V3 MoE: activates {active_experts}/{cls.num_total_experts} experts")
        print(f"FLOPs vs Dense FFN: {ratio:.2f}x")
        print(f"Parameter efficiency: {cls.num_total_experts / active_experts:.1f}x more params for same FLOPs")
        return ratio

DeepSeekMoEConfig.compute_flops_ratio()
```

---

## MoE의 엔지니어링 도전과제

### 1. 분산 학습에서의 Expert Parallelism

MoE를 여러 GPU에서 학습할 때, 각 전문가를 다른 GPU에 배치하는 **Expert Parallelism(EP)**을 사용합니다. 토큰 디스패치에 All-to-All 통신이 필요하며, 이는 통신 오버헤드를 발생시킵니다.

```
GPU 0: Expert 0, 1    GPU 1: Expert 2, 3
GPU 2: Expert 4, 5    GPU 3: Expert 6, 7

[토큰 → 라우터] → All-to-All 통신 → [각 GPU가 해당 Expert로 처리] → All-to-All 통신 → [출력 합산]
```

### 2. 용량 계수와 토큰 드롭

부하가 불균등하면 일부 전문가에 토큰이 집중됩니다. 용량 초과 토큰은 **드롭(drop)**되거나 다른 전문가로 넘겨집니다. `capacity_factor`를 높이면 드롭을 줄이지만 메모리 사용량이 증가합니다.

### 3. 추론 최적화

학습 시에는 배치 단위 처리로 GPU 활용률이 높지만, 추론 시 작은 배치에서는 각 전문가로 보내지는 토큰이 너무 적어 GPU가 비효율적으로 동작합니다. MoE 추론 최적화는 활발한 연구 분야입니다:
- **Expert Offloading**: CPU ↔ GPU 전문가 동적 로드
- **vLLM MoE Support**: PagedAttention과 MoE 결합
- **Expert Fusion**: 소규모 배치에서 여러 전문가 계산 융합

---

## MoE vs Dense 모델 비교

| 항목 | Dense 모델 | MoE 모델 |
|------|-----------|----------|
| 같은 FLOPs에서 파라미터 수 | 기준 | E/k배 많음 |
| 추론 메모리 | 적음 | 많음 (전문가 전체 로드) |
| 학습 속도 | 기준 | 빠름 (같은 FLOPs) |
| 구현 복잡도 | 낮음 | 높음 |
| 하드웨어 효율 | 높음 | 낮음 (소규모 배치) |
| 대표 모델 | GPT-3, Llama | Mixtral, DeepSeek-V3, Gemini 1.5 |

## 주의사항 및 팁

1. **보조 손실 계수(α) 튜닝**: α가 너무 크면 태스크 성능이 저하, 너무 작으면 전문가 붕괴 발생. 보통 0.01~0.001 범위에서 시작.
2. **전문가 수 선택**: 전문가 수는 2의 제곱수가 하드웨어 친화적. 너무 많으면(>256) 각 전문가가 충분한 학습 기회를 못 얻음.
3. **Router Jitter**: 초기 학습에서 모든 토큰이 같은 전문가로 쏠리는 문제 방지를 위해 초기화 시 작은 노이즈 추가.
4. **Fine-tuning 주의**: MoE 모델 파인튜닝 시 Auxiliary Loss를 약화시키거나 꺼서 도메인 특화 전문가 편향을 허용하는 전략 고려.

## 결론

Mixture of Experts는 "더 많은 파라미터, 같은 FLOPs"라는 아이디어를 현실화하여 LLM 스케일링의 새 지평을 열었습니다. 조건부 연산으로 모델 용량과 연산 비용을 분리하고, 각 전문가가 특정 도메인이나 패턴에 특화되도록 훈련합니다. Expert Parallelism, 부하 균형, 토큰 드롭이라는 엔지니어링 도전이 있지만, DeepSeek-V3, Mixtral 8×22B, Gemini 1.5 같은 최신 모델들이 MoE를 적극 채택하며 그 가치를 증명하고 있습니다.

## 참고 자료
- [Mixture of Experts in Large Language Models — Survey (arXiv 2507.11181)](https://arxiv.org/abs/2507.11181)
- [A Survey on Mixture of Experts (arXiv 2407.06204)](https://arxiv.org/abs/2407.06204)
- [Switch Transformers: Scaling to Trillion Parameter Models (arXiv 2101.03961)](https://arxiv.org/abs/2101.03961)
- [Towards a Comprehensive Scaling Law of Mixture-of-Experts (arXiv 2509.23678)](https://arxiv.org/abs/2509.23678)
