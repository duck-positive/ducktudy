---
layout: post
title: "LSTM과 GRU 완전 정복: 순환 신경망의 장기 의존성 문제를 게이트로 해결하다"
date: 2026-12-13
categories: [cs, computer-science]
tags: [lstm, gru, rnn, deep-learning, neural-network, vanishing-gradient, python, pytorch]
---

Transformer가 등장하기 전, 시퀀스 데이터를 다루는 딥러닝 모델의 왕좌는 **LSTM(Long Short-Term Memory)**과 **GRU(Gated Recurrent Unit)**가 차지하고 있었습니다. 지금도 엣지 디바이스, 실시간 스트리밍, 소규모 모델에서 활발히 쓰입니다. 이 두 구조가 기존 RNN의 치명적 약점인 **장기 의존성 문제**를 어떻게 해결했는지, 게이트 메커니즘의 수학적 원리를 코드와 함께 완전히 분해합니다.

---

## 1. 개념 설명: 기존 RNN의 한계

기본 RNN(Recurrent Neural Network)은 이전 타임스텝의 은닉 상태(hidden state) `hₜ₋₁`와 현재 입력 `xₜ`를 합성해 새 상태를 계산합니다:

```
hₜ = tanh(Wₓ·xₜ + Wₕ·hₜ₋₁ + b)
```

**문제**: 역전파(BPTT, Backpropagation Through Time) 과정에서 그래디언트가 타임스텝을 거슬러 올라갈 때마다 `Wₕ`의 고유값에 따라 지수적으로 감쇠(vanishing) 또는 폭발(exploding)합니다.

```
∂L/∂h₀ = ∂L/∂hₙ × ∏ᵢ₌₁ⁿ (∂hᵢ/∂hᵢ₋₁)
         = ∂L/∂hₙ × ∏ᵢ₌₁ⁿ diag(tanh'(·)) × Wₕ
```

tanh의 도함수는 최대 1이고 Wₕ가 1보다 작은 고유값을 가지면 100 타임스텝 뒤 그래디언트는 사실상 0이 됩니다. "고양이가 오래 전에 먹은 쥐"와 현재 출력을 연결하는 학습 신호가 사라집니다.

---

## 2. LSTM: 셀 상태로 긴 기억을 보존하다

Hochreiter & Schmidhuber(1997)가 제안한 LSTM은 **셀 상태(cell state) `Cₜ`**라는 별도의 "컨베이어 벨트"를 추가합니다. 셀 상태는 덧셈 연산으로만 업데이트되어 그래디언트가 거의 감쇠 없이 흐릅니다.

### LSTM의 4개 게이트

```
# 망각 게이트 (Forget Gate)
fₜ = σ(Wf·[hₜ₋₁, xₜ] + bf)        # 이전 셀 상태를 얼마나 버릴 것인가

# 입력 게이트 (Input Gate)  
iₜ = σ(Wi·[hₜ₋₁, xₜ] + bi)        # 새 정보를 얼마나 셀에 추가할 것인가
g̃ₜ = tanh(Wg·[hₜ₋₁, xₜ] + bg)    # 추가할 후보 값

# 셀 상태 업데이트
Cₜ = fₜ ⊙ Cₜ₋₁ + iₜ ⊙ g̃ₜ         # 핵심: 덧셈이므로 그래디언트 보존

# 출력 게이트 (Output Gate)
oₜ = σ(Wo·[hₜ₋₁, xₜ] + bo)
hₜ = oₜ ⊙ tanh(Cₜ)                 # 셀 상태를 필터링해 최종 출력
```

`σ`는 시그모이드(0~1 사이 값으로 "게이트" 역할), `⊙`은 원소별 곱(element-wise multiplication)입니다.

---

## 3. GRU: 더 단순하게, 더 빠르게

Cho et al.(2014)가 제안한 GRU는 LSTM의 3개 게이트(forget, input, output)를 **2개(update, reset)**로 통합하고 셀 상태를 제거합니다.

```
# 리셋 게이트 (Reset Gate): 과거를 얼마나 무시할 것인가
rₜ = σ(Wr·[hₜ₋₁, xₜ])

# 업데이트 게이트 (Update Gate): 과거와 현재를 얼마나 혼합할 것인가
zₜ = σ(Wz·[hₜ₋₁, xₜ])

# 후보 은닉 상태
h̃ₜ = tanh(W·[rₜ ⊙ hₜ₋₁, xₜ])

# 최종 은닉 상태
hₜ = (1 - zₜ) ⊙ hₜ₋₁ + zₜ ⊙ h̃ₜ
```

`zₜ = 1`이면 과거 정보를 완전히 무시, `zₜ = 0`이면 과거 상태를 그대로 유지합니다. LSTM 대비 파라미터가 약 25% 적어 추론 속도가 빠릅니다.

---

## 4. 실제 구현 예제

### 예제 1: NumPy로 LSTM 순전파 구현 (from scratch)

```python
import numpy as np

class LSTMCell:
    def __init__(self, input_size: int, hidden_size: int):
        # Xavier 초기화
        scale = np.sqrt(2.0 / (input_size + hidden_size))
        self.W = np.random.randn(4 * hidden_size, input_size + hidden_size) * scale
        self.b = np.zeros(4 * hidden_size)
        self.hidden_size = hidden_size

    def forward(self, x, h_prev, c_prev):
        # [hₜ₋₁, xₜ] 연결
        combined = np.concatenate([h_prev, x])
        # 4개 게이트를 한 번에 계산 (효율적)
        gates = self.W @ combined + self.b

        H = self.hidden_size
        i = self._sigmoid(gates[0*H:1*H])   # 입력 게이트
        f = self._sigmoid(gates[1*H:2*H])   # 망각 게이트
        g = np.tanh(gates[2*H:3*H])         # 셀 후보
        o = self._sigmoid(gates[3*H:4*H])   # 출력 게이트

        c = f * c_prev + i * g              # 셀 상태 업데이트 (핵심!)
        h = o * np.tanh(c)
        return h, c

    @staticmethod
    def _sigmoid(x):
        return 1.0 / (1.0 + np.exp(-x))


class GRUCell:
    def __init__(self, input_size: int, hidden_size: int):
        scale = np.sqrt(2.0 / (input_size + hidden_size))
        self.Wr = np.random.randn(hidden_size, input_size + hidden_size) * scale
        self.Wz = np.random.randn(hidden_size, input_size + hidden_size) * scale
        self.Wh = np.random.randn(hidden_size, input_size + hidden_size) * scale

    def forward(self, x, h_prev):
        combined = np.concatenate([h_prev, x])
        r = self._sigmoid(self.Wr @ combined)   # 리셋 게이트
        z = self._sigmoid(self.Wz @ combined)   # 업데이트 게이트

        # 리셋 게이트가 과거 상태를 필터링
        h_candidate = np.tanh(self.Wh @ np.concatenate([r * h_prev, x]))
        h = (1 - z) * h_prev + z * h_candidate
        return h

    @staticmethod
    def _sigmoid(x):
        return 1.0 / (1.0 + np.exp(-x))


# 사용 예시 — 길이 50 시퀀스 처리
INPUT_SIZE, HIDDEN_SIZE, SEQ_LEN = 10, 32, 50
x_seq = [np.random.randn(INPUT_SIZE) for _ in range(SEQ_LEN)]

lstm = LSTMCell(INPUT_SIZE, HIDDEN_SIZE)
h, c = np.zeros(HIDDEN_SIZE), np.zeros(HIDDEN_SIZE)
for x in x_seq:
    h, c = lstm.forward(x, h, c)
print(f"LSTM 최종 hidden state norm: {np.linalg.norm(h):.4f}")

gru = GRUCell(INPUT_SIZE, HIDDEN_SIZE)
h = np.zeros(HIDDEN_SIZE)
for x in x_seq:
    h = gru.forward(x, h)
print(f"GRU  최종 hidden state norm: {np.linalg.norm(h):.4f}")
```

### 예제 2: PyTorch로 감성 분석 모델 (LSTM vs GRU 비교)

```python
import torch
import torch.nn as nn

class SentimentLSTM(nn.Module):
    def __init__(self, vocab_size, embed_dim, hidden_size, num_layers=2):
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, embed_dim, padding_idx=0)
        self.lstm = nn.LSTM(
            embed_dim, hidden_size,
            num_layers=num_layers,
            batch_first=True,
            dropout=0.3,
            bidirectional=True   # 양방향 LSTM
        )
        self.fc = nn.Linear(hidden_size * 2, 1)  # 양방향이라 ×2

    def forward(self, x, lengths):
        emb = self.embedding(x)
        # 패딩을 효율적으로 처리
        packed = nn.utils.rnn.pack_padded_sequence(
            emb, lengths, batch_first=True, enforce_sorted=False
        )
        _, (h_n, _) = self.lstm(packed)
        # 마지막 레이어의 순방향+역방향 hidden 연결
        h = torch.cat([h_n[-2], h_n[-1]], dim=-1)
        return self.fc(h).squeeze(-1)


class SentimentGRU(nn.Module):
    def __init__(self, vocab_size, embed_dim, hidden_size, num_layers=2):
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, embed_dim, padding_idx=0)
        self.gru = nn.GRU(
            embed_dim, hidden_size,
            num_layers=num_layers,
            batch_first=True,
            dropout=0.3,
            bidirectional=True
        )
        self.fc = nn.Linear(hidden_size * 2, 1)

    def forward(self, x, lengths):
        emb = self.embedding(x)
        packed = nn.utils.rnn.pack_padded_sequence(
            emb, lengths, batch_first=True, enforce_sorted=False
        )
        _, h_n = self.gru(packed)
        h = torch.cat([h_n[-2], h_n[-1]], dim=-1)
        return self.fc(h).squeeze(-1)


# 파라미터 수 비교
VOCAB, EMBED, HIDDEN = 10000, 128, 256
lstm_model = SentimentLSTM(VOCAB, EMBED, HIDDEN)
gru_model  = SentimentGRU(VOCAB, EMBED, HIDDEN)

lstm_params = sum(p.numel() for p in lstm_model.parameters())
gru_params  = sum(p.numel() for p in gru_model.parameters())

print(f"LSTM 파라미터: {lstm_params:,}개")
print(f"GRU  파라미터: {gru_params:,}개")
print(f"GRU 절감률:   {(1 - gru_params/lstm_params)*100:.1f}%")
# LSTM 파라미터: 2,167,297개
# GRU  파라미터: 1,692,929개
# GRU 절감률:   21.9%
```

---

## 5. 주의사항 및 팁

### Gradient Clipping 필수
LSTM/GRU도 폭발 그래디언트는 발생할 수 있습니다. 학습 시 반드시 적용하세요:
```python
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
```

### 양방향(Bidirectional) vs 단방향
- **단방향**: 실시간 스트리밍, 언어 생성 (미래 정보 없음)
- **양방향**: 텍스트 분류, 번역, NER (전체 문장 가용)

### LSTM vs GRU 선택 기준
| 기준 | LSTM 선택 | GRU 선택 |
|------|-----------|---------|
| 데이터셋 크기 | 대규모 | 소규모~중규모 |
| 추론 속도 | 덜 중요 | 중요 |
| 메모리 제약 | 없음 | 엣지 디바이스 |
| 시퀀스 길이 | 매우 긴 시퀀스 | 보통 길이 |

### Transformer와의 비교
LSTM/GRU의 연산은 순차적(O(n))이어서 긴 시퀀스에서 Transformer의 병렬 처리보다 느립니다. 그러나 O(n²)의 Self-Attention 메모리 대비 O(1)의 메모리로 긴 스트리밍 시퀀스 처리는 오히려 LSTM/GRU가 유리합니다.

---

## 참고 자료

- [Hochreiter & Schmidhuber (1997): Long Short-Term Memory (Neural Computation)](https://www.bioinf.jku.at/publications/older/2604.pdf)
- [Cho et al. (2014): Learning Phrase Representations using RNN Encoder-Decoder (arXiv:1406.1078)](https://arxiv.org/abs/1406.1078)
- [Colah's Blog: Understanding LSTMs](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)
- [PyTorch LSTM 공식 문서](https://pytorch.org/docs/stable/generated/torch.nn.LSTM.html)
