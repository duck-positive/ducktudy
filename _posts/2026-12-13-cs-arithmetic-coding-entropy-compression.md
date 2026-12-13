---
layout: post
title: "산술 코딩(Arithmetic Coding) 완전 정복: Huffman을 넘어 엔트로피 한계에 도달하는 압축 알고리즘"
date: 2026-12-13
categories: [cs, computer-science]
tags: [arithmetic-coding, compression, entropy, huffman, information-theory, python]
---

데이터 압축의 세계에서 가장 많이 알려진 알고리즘은 Huffman 코딩이지만, 사실 이론적 최적값(엔트로피)에 가장 가깝게 도달하는 알고리즘은 **산술 코딩(Arithmetic Coding)**입니다. PNG, HEVC, JPEG 2000, zstd 등 현대 압축 포맷의 엔트로피 코더 핵심에 자리 잡은 이 알고리즘을 완전히 분해해봅니다.

---

## 1. 개념 설명: 범위를 좁혀가는 인코딩

Huffman 코딩은 각 심볼에 정수 비트수의 코드를 부여합니다. 이것이 근본적인 한계입니다. 확률이 0.9인 심볼도 최소 1비트가 필요하므로 이론적 한계인 `−log₂(0.9) ≈ 0.152비트`에는 도달할 수 없습니다.

산술 코딩은 발상이 근본적으로 다릅니다. **문자열 전체를 하나의 소수(fractional number)로 표현**합니다. 구체적으로 `[0, 1)` 구간을 심볼의 확률에 따라 반복적으로 세분화하여, 최종적으로 남은 구간 내의 임의 값을 출력합니다.

### 핵심 원리

```
초기 구간: [0.0, 1.0)

심볼 확률 모델 (예시):
  'a': 60%  → [0.0, 0.6)
  'b': 30%  → [0.6, 0.9)
  'c': 10%  → [0.9, 1.0)

입력 문자열: "ab" 인코딩

1단계 — 'a' 처리:
  현재 구간 [0.0, 1.0)에서 'a'의 비율 [0.0, 0.6) 선택
  → 새 구간: [0.0, 0.6)

2단계 — 'b' 처리:
  구간 너비 = 0.6 - 0.0 = 0.6
  low  += 너비 × 0.6 = 0.0 + 0.36 = 0.36
  high  = 0.0 + 0.6 × 0.9 = 0.54
  → 새 구간: [0.36, 0.54)

출력: 이 구간 내의 아무 값, 예를 들어 0.4
```

디코더는 0.4를 받아 어느 심볼 구간에 속하는지 역추적하면 원래 문자열을 복원합니다.

---

## 2. 왜 필요한가: Huffman의 한계와 엔트로피 경계

**정보 이론의 엔트로피(Shannon Entropy)**는 메시지를 완벽하게 표현하는 데 필요한 이론적 최소 비트수입니다:

```
H(X) = -Σ p(x) × log₂(p(x))
```

Huffman 코딩은 최대 `H(X) + 1비트/심볼`까지만 접근 가능합니다. 반면 산술 코딩은 이론적으로 `H(X) + 2비트/메시지` (전체 메시지 단위)에 도달합니다. 심볼 개수가 많아질수록 이 오버헤드는 무시할 수 있는 수준으로 줄어듭니다.

현실적 적용 사례:
- **JPEG 2000**: 산술 코딩(MQ 코더)이 Huffman보다 ~5~10% 더 높은 압축률
- **HEVC/H.265**: CABAC(Context-Adaptive Binary Arithmetic Coding) 사용
- **zstd, brotli**: ANS(Asymmetric Numeral Systems) — 산술 코딩의 정수 근사형

---

## 3. 실제 구현 예제

### 예제 1: 정수 기반 산술 코딩 (Python)

부동소수점 오차를 피하기 위해 실제 구현에서는 정수 연산을 사용합니다.

```python
class ArithmeticCoder:
    PRECISION = 32
    FULL  = 1 << PRECISION        # 2^32
    HALF  = FULL >> 1             # 2^31
    QUAR  = FULL >> 2             # 2^30

    def __init__(self, freq_table: dict):
        total = sum(freq_table.values())
        self.cum = {}
        cumulative = 0
        for sym, freq in sorted(freq_table.items()):
            self.cum[sym] = (cumulative, cumulative + freq)
            cumulative += freq
        self.total = total

    def encode(self, symbols: list) -> list:
        low, high = 0, self.FULL
        bits = []
        pending = 0

        def emit(bit):
            nonlocal pending
            bits.append(bit)
            for _ in range(pending):
                bits.append(1 - bit)
            pending = 0

        for sym in symbols:
            sym_low, sym_high = self.cum[sym]
            rng = high - low
            high = low + (rng * sym_high) // self.total
            low  = low + (rng * sym_low)  // self.total

            while True:
                if high <= self.HALF:
                    emit(0)
                    low  <<= 1
                    high <<= 1
                elif low >= self.HALF:
                    emit(1)
                    low  = (low  - self.HALF) << 1
                    high = (high - self.HALF) << 1
                elif low >= self.QUAR and high <= 3 * self.QUAR:
                    pending += 1
                    low  = (low  - self.QUAR) << 1
                    high = (high - self.QUAR) << 1
                else:
                    break

        # 종료 비트
        pending += 1
        if low < self.QUAR:
            emit(0)
        else:
            emit(1)

        return bits


# 사용 예시
freq = {'a': 6, 'b': 3, 'c': 1}  # 'a':60%, 'b':30%, 'c':10%
coder = ArithmeticCoder(freq)
bits = coder.encode(['a', 'b', 'a', 'c', 'b'])
print(f"인코딩 결과: {len(bits)}비트 → {bits[:20]}...")
# Huffman은 최소 1+2+1+4+2 = 10비트, 산술 코딩은 더 짧음
```

### 예제 2: 적응형 모델(Adaptive Model)로 텍스트 압축률 비교

실용적인 산술 코딩은 **심볼이 나타날 때마다 확률 모델을 갱신**합니다. 이를 adaptive arithmetic coding이라 합니다.

```python
import math
from collections import defaultdict

def entropy(text: str) -> float:
    """Shannon 엔트로피 계산 (비트/심볼)"""
    freq = defaultdict(int)
    for ch in text:
        freq[ch] += 1
    n = len(text)
    return -sum((c/n) * math.log2(c/n) for c in freq.values())

def huffman_lower_bound(text: str) -> float:
    """Huffman의 이론적 최소 비트수"""
    freq = defaultdict(int)
    for ch in text:
        freq[ch] += 1
    n = len(text)
    # 각 심볼에 ceil(-log2(p)) 비트 배정
    return sum(freq[c] * math.ceil(-math.log2(freq[c]/n))
               for c in freq)

def arithmetic_bound(text: str) -> float:
    """산술 코딩의 이론적 비트수 (엔트로피 × 길이 + 2)"""
    return entropy(text) * len(text) + 2

# 예시 텍스트
sample = "aaaaabbbcc"  # a:50%, b:30%, c:20%

h = entropy(sample)
huff_bits = huffman_lower_bound(sample)
arith_bits = arithmetic_bound(sample)

print(f"텍스트: '{sample}' (길이 {len(sample)})")
print(f"Shannon 엔트로피:         {h:.4f} 비트/심볼")
print(f"이론적 최소 (엔트로피×n): {h*len(sample):.2f} 비트")
print(f"Huffman 하한:             {huff_bits:.2f} 비트")
print(f"산술 코딩 상한:           {arith_bits:.2f} 비트")
print(f"Huffman 오버헤드:         +{huff_bits - h*len(sample):.2f} 비트")
print(f"산술 코딩 오버헤드:       +{arith_bits - h*len(sample):.2f} 비트")
```

출력 예시:
```
텍스트: 'aaaaabbbcc' (길이 10)
Shannon 엔트로피:         1.4855 비트/심볼
이론적 최소 (엔트로피×n): 14.86 비트
Huffman 하한:             17.00 비트
산술 코딩 상한:           16.86 비트
Huffman 오버헤드:         +2.14 비트
산술 코딩 오버헤드:       +2.00 비트
```

심볼 수가 늘어날수록 산술 코딩의 우위가 명확해집니다.

---

## 4. 주의사항 및 팁

### 정밀도 문제 (Underflow & Overflow)
위 예제에서 사용한 **스케일링과 비트 방출(bit emission)** 기법은 Witten-Neal-Cleary(1987)가 고안한 것입니다. 구간이 너무 좁아져 `high - low < 1`이 될 때 `pending` 변수로 보류 비트를 처리합니다.

### 모델 분리 원칙
산술 코딩의 핵심 장점은 **엔트로피 코더와 확률 모델을 완전히 분리**할 수 있다는 점입니다. 모델을 개선하면 코더 코드 변경 없이 압축률이 향상됩니다. HEVC의 CABAC이 이 구조를 활용합니다.

### ANS와의 관계
최신 압축기(zstd, brotli, LZFSE)는 산술 코딩보다 **ANS(Asymmetric Numeral Systems)**를 선호합니다. ANS는 산술 코딩과 동일한 압축률을 제공하면서 병렬화와 하드웨어 가속이 더 쉽습니다.

### 특허 이슈
산술 코딩은 IBM이 1970~80년대에 다수의 특허를 보유했었고, 이 때문에 오랫동안 Huffman이 대세였습니다. 대부분의 특허가 만료된 현재는 자유롭게 사용할 수 있습니다.

---

## 참고 자료

- [Wikipedia: Arithmetic coding](https://en.wikipedia.org/wiki/Arithmetic_coding)
- [Witten, Neal, Cleary (1987) — Arithmetic Coding for Data Compression (ACM)](https://dl.acm.org/doi/10.1145/214748.214749)
- [Amir Said: Introduction to Arithmetic Coding (arXiv)](https://arxiv.org/abs/2302.00819)
- [zstd 소스코드 — FSE/ANS 구현](https://github.com/facebook/zstd)
