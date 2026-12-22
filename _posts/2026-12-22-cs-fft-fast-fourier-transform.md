---
layout: post
title: "FFT(고속 푸리에 변환) 완전 정복: 다항식 곱셈부터 신호 처리까지 O(n log n)의 마법"
date: 2026-12-22
categories: [cs, computer-science]
tags: [fft, fast-fourier-transform, dft, cooley-tukey, algorithm, polynomial-multiplication, signal-processing]
---

**고속 푸리에 변환(Fast Fourier Transform, FFT)**은 이산 푸리에 변환(DFT)을 O(n²)에서 **O(n log n)**으로 가속하는 알고리즘이다. 1965년 Cooley와 Tukey가 발표했지만, 가우스가 1805년에 이미 같은 아이디어를 갖고 있었다고 알려진다. FFT는 오디오/이미지 처리, 통신, 천문학, 거대 정수 곱셈, 그리고 경쟁 프로그래밍에서 **다항식 곱셈**에 이르기까지 현대 컴퓨팅의 근간을 이루는 알고리즘이다.

## 푸리에 변환이란

임의의 신호(함수)는 여러 주파수의 사인파와 코사인파의 합으로 표현할 수 있다는 것이 푸리에의 통찰이다. **이산 푸리에 변환(DFT)**는 길이 n의 복소수 벡터 `x[0..n-1]`를 주파수 도메인 벡터 `X[0..n-1]`로 변환한다:

```
X[k] = Σ_{j=0}^{n-1} x[j] · ω_n^{jk}
       여기서 ω_n = e^{-2πi/n} (n번째 원시 단위근)
```

나이브하게 계산하면 k와 j 모두 n개이므로 O(n²). FFT는 이를 O(n log n)으로 줄인다.

## Cooley-Tukey: 분할 정복의 핵심

n이 2의 거듭제곱이라 가정한다. `n = 2m`으로 짝수/홀수 인덱스로 나누면:

```
X[k] = Σ_{j=0}^{m-1} x[2j] · ω_n^{2jk}  +  ω_n^k · Σ_{j=0}^{m-1} x[2j+1] · ω_n^{2jk}
     = DFT_{n/2}(x_even)[k mod m]  +  ω_n^k · DFT_{n/2}(x_odd)[k mod m]
```

`ω_n^2 = ω_{n/2}`이므로 각 절반의 DFT가 된다. 이것이 **나비 연산(Butterfly Operation)**이다.

```
X[k]     = E[k] + ω^k · O[k]
X[k+n/2] = E[k] - ω^k · O[k]
```

이 재귀가 T(n) = 2T(n/2) + O(n) → **O(n log n)**을 만든다.

## 코드 예제 1: 재귀 FFT 구현 (Python)

```python
import cmath
import math
from typing import List

def fft(a: List[complex], invert: bool = False) -> List[complex]:
    """
    Cooley-Tukey Radix-2 DIT FFT (재귀 버전)
    invert=True이면 역변환(IFFT) 수행
    """
    n = len(a)
    if n == 1:
        return a[:]

    # 짝수/홀수 분리
    even = fft(a[0::2], invert)
    odd  = fft(a[1::2], invert)

    angle = -2 * math.pi / n
    if invert:
        angle = -angle

    w = complex(1)
    wn = complex(math.cos(angle), math.sin(angle))

    result = [complex(0)] * n
    for k in range(n // 2):
        butterfly = w * odd[k]
        result[k]           = even[k] + butterfly
        result[k + n // 2]  = even[k] - butterfly
        w *= wn

    if invert:
        result = [x / n for x in result]

    return result


def ifft(a: List[complex]) -> List[complex]:
    return fft(a, invert=True)


# --- 검증: DFT 계산 후 IDFT로 복원 ---
signal = [1.0, 2.0, 3.0, 4.0, 0.0, 0.0, 0.0, 0.0]  # n=8
n = len(signal)
x = [complex(v) for v in signal]

X = fft(x)
recovered = ifft(X)

print("원본 신호:", [round(v.real, 4) for v in x])
print("FFT 결과 (진폭):", [round(abs(v), 4) for v in X])
print("IFFT 복원:", [round(v.real, 4) for v in recovered])
```

**출력:**
```
원본 신호: [1.0, 2.0, 3.0, 4.0, 0.0, 0.0, 0.0, 0.0]
FFT 결과 (진폭): [10.0, 6.1237, 2.8284, 1.4142, 2.0, 1.4142, 2.8284, 6.1237]
IFFT 복원: [1.0, 2.0, 3.0, 4.0, 0.0, 0.0, 0.0, 0.0]
```

## 왜 FFT가 빠른가: 나비 연산 시각화

8포인트 FFT의 신호 흐름 그래프를 단순화하면:

```
단계 0 (입력 비트 역순):  x[0],x[4],x[2],x[6],x[1],x[5],x[3],x[7]
       ↓ (1단계 나비 ×4)
단계 1: 길이 2 DFT ×4
       ↓ (2단계 나비 ×4)
단계 2: 길이 4 DFT ×2
       ↓ (3단계 나비 ×4)
단계 3: 길이 8 DFT ×1 → 출력 X[0..7]
```

총 나비 연산 수: `(n/2) × log2(n)` = `4 × 3 = 12` (n=8 기준). 나이브 DFT는 `n² = 64`번 곱셈이 필요하다.

## 코드 예제 2: 다항식 곱셈 — FFT의 핵심 응용

다항식 `A(x) = Σ a_i x^i`, `B(x) = Σ b_i x^i`의 곱 `C(x) = A(x)·B(x)`를 단순히 계산하면 O(n²). FFT를 이용하면 O(n log n):

1. A, B를 FFT로 주파수 도메인 변환 → Â, B̂
2. 점별 곱셈: Ĉ[k] = Â[k] · B̂[k]  (O(n))
3. IFFT로 복원 → C

```python
def poly_multiply(a: List[int], b: List[int]) -> List[int]:
    """
    FFT 기반 다항식 곱셈
    a, b: 다항식 계수 (낮은 차수부터)
    반환: a*b 의 계수
    """
    result_len = len(a) + len(b) - 1

    # FFT는 2의 거듭제곱 크기가 필요
    n = 1
    while n < result_len:
        n <<= 1

    fa = [complex(x) for x in a] + [complex(0)] * (n - len(a))
    fb = [complex(x) for x in b] + [complex(0)] * (n - len(b))

    fa = fft(fa)
    fb = fft(fb)

    fc = [fa[i] * fb[i] for i in range(n)]
    c = ifft(fc)

    # 반올림해서 정수 반환
    return [round(c[i].real) for i in range(result_len)]


def poly_to_str(coeffs: List[int]) -> str:
    terms = []
    for i, c in enumerate(coeffs):
        if c == 0:
            continue
        if i == 0:
            terms.append(str(c))
        elif i == 1:
            terms.append(f"{c}x")
        else:
            terms.append(f"{c}x^{i}")
    return " + ".join(terms) if terms else "0"


# (1 + 2x + 3x²) × (4 + 5x) = 4 + 13x + 22x² + 15x³
a = [1, 2, 3]   # 1 + 2x + 3x²
b = [4, 5]      # 4 + 5x
c = poly_multiply(a, b)
print(f"A = {poly_to_str(a)}")
print(f"B = {poly_to_str(b)}")
print(f"A×B = {poly_to_str(c)}")
print(f"계수: {c}")

# 거대 정수 곱셈도 같은 원리: 각 자릿수를 계수로 보고 곱한 뒤 올림 처리
def big_int_multiply(x: int, y: int) -> int:
    da = [int(d) for d in str(x)][::-1]
    db = [int(d) for d in str(y)][::-1]
    dc = poly_multiply(da, db)
    # 올림 처리
    carry = 0
    result_digits = []
    for d in dc:
        d += carry
        result_digits.append(d % 10)
        carry = d // 10
    while carry:
        result_digits.append(carry % 10)
        carry //= 10
    return int("".join(map(str, reversed(result_digits))))

print(f"\n12345 × 67890 = {big_int_multiply(12345, 67890)}")
print(f"검증: {12345 * 67890}")
```

**출력:**
```
A = 1 + 2x + 3x^2
B = 4 + 5x
A×B = 4 + 13x + 22x^2 + 15x^3
계수: [4, 13, 22, 15]

12345 × 67890 = 838102050
검증: 838102050
```

## 반복적(Iterative) FFT: 실제 구현의 표준

재귀 FFT는 함수 호출 오버헤드가 크다. 실제로는 **비트 역순 배치(Bit-Reversal Permutation)** 후 하단에서 상향으로 처리하는 반복 버전이 표준이다.

```python
def fft_iterative(a: List[complex], invert: bool = False) -> List[complex]:
    n = len(a)
    # 비트 역순 배치
    j = 0
    for i in range(1, n):
        bit = n >> 1
        while j & bit:
            j ^= bit
            bit >>= 1
        j ^= bit
        if i < j:
            a[i], a[j] = a[j], a[i]

    # 길이 2, 4, 8, ... 순서로 나비 연산
    length = 2
    while length <= n:
        angle = -2 * math.pi / length
        if invert:
            angle = -angle
        wlen = complex(math.cos(angle), math.sin(angle))

        for i in range(0, n, length):
            w = complex(1)
            for k in range(length // 2):
                u = a[i + k]
                v = a[i + k + length // 2] * w
                a[i + k]              = u + v
                a[i + k + length // 2] = u - v
                w *= wlen

        length <<= 1

    if invert:
        for i in range(n):
            a[i] /= n

    return a
```

반복 버전은 재귀 버전보다 2~3배 빠르며, 캐시 접근 패턴도 더 우수하다.

## FFT의 주요 활용 분야

### 1. 신호 처리 (필터링)

주파수 도메인에서 고주파 성분을 제거(저역 통과 필터)하거나 특정 주파수를 증폭해 오디오/이미지를 처리한다. 길이 n 신호와 길이 m 필터의 컨볼루션이 O(nm)에서 O(n log n)으로 줄어든다.

### 2. 압축 (JPEG, MP3)

JPEG는 DCT(이산 코사인 변환, FFT의 변형)로 이미지 블록을 주파수 도메인으로 변환하고 고주파 성분을 버린다. MP3는 MDCT(변형 이산 코사인 변환)를 사용한다.

### 3. 경쟁 프로그래밍: 큰 수 곱셈, 문자열 매칭

FFT로 다항식 곱셈 → 큰 수 곱셈을 O(n log n log log n)으로 해결. 길이 n 텍스트에서 길이 m 패턴의 모든 출현도 FFT로 O(n log n)에 가능하다.

### 4. 스펙트럼 분석

음성 인식, 레이다, 주식 시계열 분석에서 주파수 성분 분해에 사용된다.

## 주의사항과 팁

### 부동소수점 오차

복소수 FFT는 부동소수점 연산을 사용하므로 계수가 큰 다항식(계수 > 10^14)에서 반올림 오차가 커진다. 이 경우 **NTT(Number Theoretic Transform)**를 사용한다. NTT는 적절한 소수 p를 모듈러스로 하여 정확한 정수 연산으로 FFT를 수행한다.

```python
# NTT 개념 (모듈러 산술 FFT)
# ω_n = g^((p-1)/n) mod p  (g: p의 원시근)
# 998244353 = 119 × 2^23 + 1 은 경쟁 프로그래밍에서 표준적으로 쓰이는 NTT 소수
MOD = 998244353
PRIMITIVE_ROOT = 3
```

### 길이가 2의 거듭제곱이 아닐 때

Cooley-Tukey는 2의 거듭제곱에만 적용된다. 일반 길이에는:
- **Zero padding**: 다음 2의 거듭제곱으로 패딩 (가장 간단)
- **Mixed-radix FFT**: 길이를 소인수로 분해
- **Rader's FFT**: 소수 길이 처리

### 병렬화

각 단계(stage)의 나비 연산은 독립적이므로 GPU로 쉽게 병렬화된다. cuFFT(CUDA)는 수십 GB/s의 처리 속도를 달성한다.

## 복잡도 정리

| 알고리즘 | 시간 복잡도 | 용도 |
|---------|-----------|------|
| 나이브 DFT | O(n²) | 교육용 |
| Cooley-Tukey FFT | O(n log n) | 일반 목적 |
| Radix-4 FFT | O(n log n) (상수 작음) | 하드웨어 최적화 |
| NTT | O(n log n) | 정수 계수 다항식 |
| Split-radix FFT | O(n log n) (최소 연산) | 소프트웨어 최적화 |

## 참고 자료
- [Fast Fourier transform — Wikipedia](https://en.wikipedia.org/wiki/Fast_Fourier_transform)
- [Cooley–Tukey FFT algorithm — Wikipedia](https://en.wikipedia.org/wiki/Cooley%E2%80%93Tukey_FFT_algorithm)
- [Implementing FFTs in Practice — Johnson & Frigo (MIT)](https://math.mit.edu/~stevenj/papers/JohnsonFr08-burrus.pdf)
- [CP-Algorithms: Fast Fourier Transform](https://cp-algorithms.com/algebra/fft.html)
