---
layout: post
title: "뉴럴 네트워크 프루닝: 모델을 가볍게 만드는 희소화 기법 완전 정복"
date: 2026-12-31
categories: [cs, computer-science]
tags: [neural-network-pruning, model-compression, sparsity, deep-learning, machine-learning]
---

대형 딥러닝 모델은 뛰어난 성능을 보이지만, 수십억 개의 파라미터는 추론 비용과 메모리 사용량 면에서 큰 부담입니다. **뉴럴 네트워크 프루닝(Neural Network Pruning)**은 모델의 중요도가 낮은 가중치를 제거(0으로 설정)해 희소한(sparse) 모델을 만드는 기법으로, 모델 경량화의 핵심 방법론 중 하나입니다. 적절한 프루닝은 정확도 손실을 최소화하면서 모델 크기를 50~90%까지 줄이고, 적합한 하드웨어에서는 추론 속도도 대폭 향상시킵니다.

## 왜 프루닝이 필요한가?

### 과잉 파라미터화(Over-parameterization) 현상

현대 딥러닝 모델은 의도적으로 과잉 파라미터화합니다. 더 많은 파라미터는 학습 과정을 안정시키고 더 나은 손실 경관(loss landscape)을 제공합니다. 그러나 학습이 완료된 후에는 많은 가중치가 사실상 불필요합니다.

**복권 가설(Lottery Ticket Hypothesis, Frankle & Carlin 2019)**: 초기화된 대규모 신경망 안에 "당첨 복권(winning ticket)"이라 불리는 소규모 서브네트워크가 존재하며, 이 서브네트워크만 독립적으로 학습해도 전체 네트워크와 비슷한 성능을 달성할 수 있다. 프루닝은 이 서브네트워크를 찾아내는 과정으로 볼 수 있습니다.

### 엣지 추론 환경의 요구

스마트폰, 임베디드 디바이스, IoT 기기에서 LLM이나 비전 모델을 실행하려면 모델이 충분히 작아야 합니다. 양자화(Quantization)와 함께 프루닝은 온디바이스 AI의 핵심 기술입니다.

---

## 프루닝의 종류

### 1. 비구조적 프루닝 (Unstructured Pruning)

개별 가중치를 선택적으로 0으로 만들어 희소 행렬을 생성합니다. 가장 유연하지만, 일반 하드웨어에서는 성능 이득이 작습니다(희소 행렬 연산이 비효율적).

- **크기 기반 (Magnitude-based)**: 절댓값이 작은 가중치부터 제거
- **그래디언트 기반 (Gradient-based)**: 손실 함수 민감도가 낮은 가중치 제거
- **2:4 반구조적 희소성 (NVIDIA)**: 4개 연속 가중치 중 2개를 0으로 — Tensor Core에서 2배 가속

### 2. 구조적 프루닝 (Structured Pruning)

채널, 필터, 헤드, 레이어 전체를 제거합니다. 희소 행렬 없이 일반 밀집 연산으로 추론 가능해 범용 하드웨어에서 즉시 가속 효과를 얻습니다.

- **채널/필터 프루닝**: CNN에서 출력 채널 중요도 평가 후 제거
- **어텐션 헤드 프루닝**: Transformer에서 중요도 낮은 헤드 제거
- **레이어 드랍**: 얕은 레이어 전체 제거

### 3. 프루닝 시점에 따른 분류

| 방법 | 시점 | 특징 |
|------|------|------|
| Post-training Pruning | 학습 완료 후 | 간단, 정확도 손실 가능성 높음 |
| Pruning during Training | 학습 중 점진적 | 모델이 희소성에 적응 가능 |
| Pruning at Initialization | 학습 전 | 복권 가설 기반, 연구 단계 |

---

## 실제 구현 예제

### 예제 1: PyTorch를 이용한 비구조적 프루닝

```python
import torch
import torch.nn as nn
import torch.nn.utils.prune as prune
from torchvision import models, datasets, transforms
from torch.utils.data import DataLoader

# 간단한 CNN 정의
class SimpleCNN(nn.Module):
    def __init__(self, num_classes=10):
        super().__init__()
        self.features = nn.Sequential(
            nn.Conv2d(1, 32, 3, padding=1), nn.ReLU(),
            nn.Conv2d(32, 64, 3, padding=1), nn.ReLU(),
            nn.MaxPool2d(2),
        )
        self.classifier = nn.Sequential(
            nn.Linear(64 * 14 * 14, 256), nn.ReLU(),
            nn.Linear(256, num_classes)
        )

    def forward(self, x):
        return self.classifier(self.features(x).flatten(1))

model = SimpleCNN()

# --- 크기 기반 비구조적 프루닝 ---
# Conv 레이어의 50%를 프루닝
prune.l1_unstructured(model.features[0], name='weight', amount=0.5)
prune.l1_unstructured(model.features[2], name='weight', amount=0.5)
# Linear 레이어의 30%를 프루닝
prune.l1_unstructured(model.classifier[0], name='weight', amount=0.3)

# 희소성 확인
def sparsity(module, name='weight'):
    w = getattr(module, name)
    total = w.numel()
    zeros = (w == 0).sum().item()
    return zeros / total

print(f"Conv1 sparsity: {sparsity(model.features[0]):.1%}")
print(f"Conv2 sparsity: {sparsity(model.features[2]):.1%}")
print(f"Linear sparsity: {sparsity(model.classifier[0]):.1%}")

# 프루닝 마스크 영구화 (버퍼에서 파라미터로)
prune.remove(model.features[0], 'weight')
prune.remove(model.features[2], 'weight')
prune.remove(model.classifier[0], 'weight')

# --- 전역 프루닝 (Global Pruning): 전체 모델에서 가장 작은 20% 제거 ---
parameters_to_prune = [
    (model.features[0], 'weight'),
    (model.features[2], 'weight'),
    (model.classifier[0], 'weight'),
    (model.classifier[2], 'weight'),
]
prune.global_unstructured(
    parameters_to_prune,
    pruning_method=prune.L1Unstructured,
    amount=0.2,
)

# 모델 파라미터 수 비교
def count_nonzero_params(model):
    total = sum(p.numel() for p in model.parameters())
    nonzero = sum((p != 0).sum().item() for p in model.parameters())
    return total, nonzero

total, nonzero = count_nonzero_params(model)
print(f"Total params: {total:,}, Non-zero: {nonzero:,}, Sparsity: {1-nonzero/total:.1%}")
```

### 예제 2: 점진적 프루닝 (Gradual Magnitude Pruning)

```python
import torch
import torch.nn as nn
import torch.nn.utils.prune as prune
import torch.optim as optim
import math

class GradualPruner:
    """점진적으로 희소성을 증가시키는 프루너 (Zhu & Gupta 2017 방식)"""

    def __init__(self, model, initial_sparsity=0.0, final_sparsity=0.9,
                 begin_step=0, end_step=10000, frequency=100):
        self.model = model
        self.s_i = initial_sparsity  # 시작 희소성
        self.s_f = final_sparsity    # 최종 희소성
        self.t_0 = begin_step
        self.t_n = end_step
        self.delta_t = frequency     # 프루닝 주기
        self.step = 0

        # 프루닝할 레이어 등록
        self.pruning_params = [
            (m, 'weight') for m in model.modules()
            if isinstance(m, (nn.Linear, nn.Conv2d))
        ]

    def compute_target_sparsity(self):
        """현재 스텝에서의 목표 희소성 계산 (cubic schedule)"""
        if self.step < self.t_0 or self.step > self.t_n:
            return self.s_i if self.step < self.t_0 else self.s_f
        progress = (self.step - self.t_0) / (self.t_n - self.t_0)
        return self.s_f + (self.s_i - self.s_f) * (1 - progress) ** 3

    def step_update(self):
        self.step += 1
        if self.step % self.delta_t == 0 and self.t_0 <= self.step <= self.t_n:
            target = self.compute_target_sparsity()
            # 현재 스텝의 목표 희소성에 맞게 프루닝
            prune.global_unstructured(
                self.pruning_params,
                pruning_method=prune.L1Unstructured,
                amount=target,
            )
            print(f"Step {self.step}: target sparsity = {target:.1%}")

# --- 사용 예 ---
model = SimpleCNN()  # 위에서 정의한 모델 재사용
optimizer = optim.Adam(model.parameters(), lr=1e-3)
criterion = nn.CrossEntropyLoss()
pruner = GradualPruner(model, initial_sparsity=0.0, final_sparsity=0.8,
                        begin_step=500, end_step=5000, frequency=500)

# 학습 루프 (pseudo)
for epoch in range(10):
    for batch_x, batch_y in []:  # 실제 DataLoader로 대체
        optimizer.zero_grad()
        loss = criterion(model(batch_x), batch_y)
        loss.backward()
        optimizer.step()
        pruner.step_update()

# 프루닝 마스크 영구화
for module, name in pruner.pruning_params:
    try:
        prune.remove(module, name)
    except ValueError:
        pass  # 아직 적용 전인 레이어 무시

# 희소 모델 저장 (실제 크기 감소는 sparse tensor 포맷 필요)
torch.save(model.state_dict(), 'pruned_model.pt')

# NVIDIA 2:4 반구조적 희소성 적용 (Ampere GPU 이상)
try:
    from torch.sparse import to_sparse_semi_structured, SparseSemiStructuredTensor
    SparseSemiStructuredTensor._FORCE_CUTLASS = True

    # 가중치를 2:4 희소 패턴으로 변환
    for module in model.modules():
        if isinstance(module, nn.Linear):
            module.weight = nn.Parameter(
                to_sparse_semi_structured(module.weight)
            )
    print("2:4 semi-structured sparsity applied for Tensor Core acceleration")
except ImportError:
    print("torch.sparse semi-structured not available")
```

---

## 프루닝 후 파인튜닝 전략

프루닝만 수행하면 정확도가 크게 떨어질 수 있습니다. **재학습(Fine-tuning)**이 필수입니다:

1. **단순 파인튜닝**: 프루닝 후 낮은 학습률로 재학습
2. **지식 증류 + 프루닝**: 원본 모델(Teacher)이 프루닝 모델(Student)을 가이드
3. **반복 프루닝 (Iterative Pruning)**: 조금 프루닝 → 재학습 → 반복 (최고 성능)

```python
# 반복 프루닝 스케줄 (개념 코드)
def iterative_prune_finetune(model, target_sparsity=0.9, rounds=5):
    sparsity_per_round = 1 - (1 - target_sparsity) ** (1 / rounds)
    for round_idx in range(rounds):
        # 1단계: 현재 라운드의 희소성까지 프루닝
        for module in model.modules():
            if isinstance(module, nn.Linear):
                prune.l1_unstructured(module, 'weight', amount=sparsity_per_round)
        
        # 2단계: 재학습 (fine-tune)
        # train_one_epoch(model, optimizer, dataloader)
        
        total, nonzero = count_nonzero_params(model)
        print(f"Round {round_idx+1}: sparsity = {1-nonzero/total:.1%}")
```

---

## 주의사항 및 팁

### 주의사항

1. **정확도 vs 압축률 트레이드오프**: 90% 이상의 희소성에서는 정확도 하락이 가팔라집니다. 태스크별 허용 정확도를 먼저 정의하세요.
2. **하드웨어 지원 확인**: 비구조적 희소성의 속도 이득은 sparse-aware 하드웨어(NVIDIA A100의 2:4 sparsity)에서만 얻을 수 있습니다. CPU에서는 보통 구조적 프루닝이 유리합니다.
3. **레이어별 민감도 차이**: 첫 번째 레이어와 마지막 레이어는 보통 민감해서 프루닝에 취약합니다. 중간 레이어를 더 공격적으로 프루닝하세요.
4. **배치 정규화(Batch Norm)**: 채널 프루닝 시 대응하는 BN 레이어도 함께 조정해야 합니다.

### 성능 최적화 팁

- **민감도 분석(Sensitivity Analysis)**: 각 레이어를 개별적으로 프루닝해 정확도 하락을 측정한 뒤, 민감하지 않은 레이어를 더 공격적으로 프루닝
- **구조적 + 비구조적 조합**: 구조적 프루닝으로 먼저 모델을 압축 후, 비구조적 프루닝으로 추가 희소화
- **양자화와 병행**: INT8 양자화 + 50% 프루닝 조합으로 최대 10배 이상 압축 가능

## 결론

뉴럴 네트워크 프루닝은 대규모 모델을 실용적인 엣지 환경에서 운용하기 위한 핵심 기술입니다. 단순한 L1 크기 기반 프루닝부터 점진적 프루닝, NVIDIA 2:4 반구조적 희소성까지 다양한 접근법이 있으며, 태스크와 하드웨어 환경에 맞는 방법을 선택해야 합니다. 항상 프루닝 후 파인튜닝을 수행하고, 민감도 분석으로 레이어별 프루닝 비율을 최적화하는 것이 고품질 경량 모델 생성의 핵심입니다.

## 참고 자료
- [Sparsity in Deep Learning: Pruning and growth for efficient inference and training (arXiv 2102.00554)](https://arxiv.org/abs/2102.00554)
- [To prune, or not to prune: exploring the efficacy of pruning for model compression (arXiv 1710.01878)](https://arxiv.org/abs/1710.01878)
- [PyTorch Pruning Tutorial (공식 문서)](https://pytorch.org/tutorials/intermediate/pruning_tutorial.html)
- [Pruning as Evolution: Emergent Sparsity Through Selection Dynamics (arXiv 2601.10765)](https://arxiv.org/abs/2601.10765)
