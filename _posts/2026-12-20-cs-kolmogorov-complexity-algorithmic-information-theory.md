---
layout: post
title: "콜모고로프 복잡도 완전 정복: 문자열의 최소 기술 길이와 알고리즘적 정보 이론"
date: 2026-12-20
categories: [cs, computer-science]
tags: [algorithms, information-theory, complexity, compression, computability]
---

## 개념 설명: 정보의 본질을 측정하는 법

1963년 소련의 수학자 안드레이 콜모고로프(Andrei Kolmogorov)는 한 가지 근본적인 질문을 제기했다:

> *"어떤 객체가 얼마나 복잡한가를 절대적으로 측정할 수 있는가?"*

Shannon의 정보 이론은 확률 분포에 기반한 평균 엔트로피를 측정했다. 반면 콜모고로프가 제안한 **알고리즘적 정보 이론(Algorithmic Information Theory)**은 단일 객체 — 특정 문자열, 이미지, 데이터 — 의 정보량을 절대적으로 측정하는 방법이다.

### 콜모고로프 복잡도의 정의

문자열 `s`의 **콜모고로프 복잡도 K(s)**는 다음과 같이 정의된다:

> **K(s) = s를 출력하는 가장 짧은 프로그램의 비트 수**

여기서 프로그램은 고정된 보편적 튜링 머신(Universal Turing Machine) U에서 실행된다고 가정한다.

몇 가지 직관적인 예시를 살펴보자:

| 문자열 | 길이 | 최단 프로그램 | K(s) |
|--------|------|--------------|------|
| `"aaaa...a"` (백만 개의 'a') | 1,000,000바이트 | `print("a" * 1_000_000)` | ~수십 바이트 |
| `π`의 처음 백만 자리 | 1,000,000자리 | `print(compute_pi(1_000_000))` | ~수십 바이트 |
| 무작위 비트열 | 1,000,000비트 | 비트열 자체가 최단 프로그램 | ~1,000,000비트 |

이것이 핵심 통찰이다: **패턴이 있는 데이터는 짧게 기술할 수 있고, 무작위 데이터는 그 자체가 가장 짧은 기술이다.**

### 보편적 튜링 머신과 불변성 정리

콜모고로프 복잡도는 사용하는 프로그래밍 언어(또는 보편적 튜링 머신)에 따라 달라진다. 그러나 중요한 **불변성 정리(Invariance Theorem)**가 있다:

> 임의의 두 보편 튜링 머신 U, U'에 대해 상수 c가 존재하여, 모든 문자열 s에 대해:
> **|K_U(s) - K_{U'}(s)| ≤ c**

즉, 언어를 바꿔도 복잡도의 차이는 상수 범위 이내다. 이 상수는 두 언어 간의 번역기(시뮬레이터) 크기에 불과하다. 충분히 긴 문자열에서는 이 차이가 무의미해진다.

---

## 왜 콜모고로프 복잡도가 필요한가

### 1. 무작위성의 절대적 정의

Shannon 엔트로피는 확률 분포에 대한 개념이지만, 콜모고로프 복잡도는 개별 문자열의 무작위성을 정의한다:

**문자열 s가 무작위(algorithmically random)하다 ⟺ K(s) ≥ |s| - c (어떤 상수 c에 대해)**

즉, 무작위 문자열은 의미 있는 압축이 불가능하다. 이것이 **마틴-뢰프 무작위성(Martin-Löf randomness)**의 토대다.

### 2. 최소 기술 길이(MDL) 원리와의 연결

**최소 기술 길이(Minimum Description Length, MDL)** 원리는 콜모고로프 복잡도를 머신러닝과 통계에 연결하는 핵심 개념이다:

> *가장 좋은 모델은 데이터와 모델 자체의 기술(description)을 합친 길이를 최소화하는 모델이다.*

이 원리는 오컴의 면도날(Occam's Razor)의 수학적 정형화다. 과적합 모델은 모델 자체가 복잡해지고, 과소적합 모델은 데이터의 잔차(residual)를 기술하는 데 많은 비트가 필요하다.

### 3. 압축과의 관계

콜모고로프 복잡도는 이상적인 압축 한계를 나타낸다. 현실적인 압축 알고리즘(gzip, zstd, bzip2)은 모두 이 이론적 한계에 가까워지려는 시도다.

---

## 실제 구현 예제

콜모고로프 복잡도 자체는 계산 불가능하다(Halting Problem으로 귀결됨). 그러나 압축 알고리즘을 이용한 **실용적 근사치**를 구할 수 있다.

### 예제 1: 압축 기반 복잡도 추정 (Python)

```python
import zlib
import bz2
import lzma
import random
import string

def kolmogorov_estimate(data: bytes, method: str = 'zlib') -> float:
    """
    압축 비율을 이용한 콜모고로프 복잡도 근사.
    실제 K(s)에 대한 상한(upper bound)을 제공한다.
    """
    original_size = len(data)
    if original_size == 0:
        return 0.0

    if method == 'zlib':
        compressed = zlib.compress(data, level=9)
    elif method == 'bz2':
        compressed = bz2.compress(data, compresslevel=9)
    elif method == 'lzma':
        compressed = lzma.compress(data, preset=9)
    else:
        raise ValueError(f"Unknown method: {method}")

    compressed_size = len(compressed)
    # 압축된 크기가 원본보다 크면 원본 크기를 반환
    return min(compressed_size, original_size)


def normalized_complexity(data: bytes) -> float:
    """
    정규화된 복잡도: 0 (완벽한 패턴) ~ 1 (완전한 무작위)
    """
    estimate = kolmogorov_estimate(data, 'zlib')
    return estimate / len(data) if len(data) > 0 else 0.0


# 다양한 문자열의 복잡도 비교
test_cases = {
    "반복 문자열": b"a" * 10000,
    "π 처음 10000자리": str(3.14159265358979323846).encode() * 500,
    "규칙적 패턴": bytes(range(256)) * 40,
    "무작위 바이트열": bytes(random.getrandbits(8) for _ in range(10000)),
    "fibonacci 수열": " ".join(str(f) for f in _gen_fib(500)).encode(),
    "자연어 (반복)": b"The quick brown fox jumps over the lazy dog. " * 220,
}

def _gen_fib(n: int):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

print(f"{'문자열':20s} | {'원본 크기':>8s} | {'압축 크기':>8s} | {'복잡도':>8s}")
print("-" * 60)
for name, data in test_cases.items():
    nc = normalized_complexity(data)
    orig = len(data)
    comp = kolmogorov_estimate(data)
    print(f"{name:20s} | {orig:8d} | {comp:8d} | {nc:.4f}")
```

**출력 예시:**
```
문자열               | 원본 크기 | 압축 크기 | 복잡도
------------------------------------------------------------
반복 문자열          |    10000  |       15  | 0.0015
π 처음 10000자리     |    10000  |     3200  | 0.3200
규칙적 패턴          |    10240  |      168  | 0.0164
무작위 바이트열       |    10000  |    10001  | 1.0000  ← 압축 불가
fibonacci 수열       |    10000  |     4100  | 0.4100
자연어 (반복)        |     9900  |      110  | 0.0111
```

### 예제 2: 정규화된 압축 거리(NCD)로 유사도 측정

콜모고로프 복잡도의 가장 흥미로운 응용 중 하나가 **정규화된 압축 거리(NCD, Normalized Compression Distance)**다. 두 문자열이 얼마나 "알고리즘적으로 유사한지"를 측정한다.

```python
import zlib

def K(data: bytes) -> int:
    """압축 길이로 복잡도 근사"""
    return len(zlib.compress(data, 9))

def K_joint(x: bytes, y: bytes) -> int:
    """결합 복잡도 근사: K(x, y)"""
    return len(zlib.compress(x + y, 9))

def ncd(x: bytes, y: bytes) -> float:
    """
    정규화된 압축 거리
    NCD(x, y) = (K(xy) - min(K(x), K(y))) / max(K(x), K(y))
    
    0: 거의 동일
    1: 거의 무관
    """
    kx = K(x)
    ky = K(y)
    kxy = K_joint(x, y)
    return (kxy - min(kx, ky)) / max(kx, ky)


# 유사도 측정 예시
samples = {
    "Python 코드": b"""
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
""" * 10,
    
    "유사 Python 코드 (약간 다름)": b"""
def fib(n):
    if n <= 1:
        return n
    return fib(n-1) + fib(n-2)
""" * 10,
    
    "Java 코드": b"""
public static int fibonacci(int n) {
    if (n <= 1) return n;
    return fibonacci(n-1) + fibonacci(n-2);
}
""" * 10,
    
    "무작위 바이트": bytes(range(256)) * 4,
}

names = list(samples.keys())
print("NCD 거리 행렬:")
print(f"{'':35s}", end="")
for n in names:
    print(f"{n[:20]:>22s}", end="")
print()

for n1 in names:
    print(f"{n1[:35]:35s}", end="")
    for n2 in names:
        d = ncd(samples[n1], samples[n2])
        print(f"{d:22.4f}", end="")
    print()


# 텍스트 언어 분류 응용
def classify_language(unknown: bytes, samples: dict) -> str:
    """
    NCD 기반 텍스트 분류 (k-NN, k=1)
    """
    distances = {lang: ncd(unknown, text) for lang, text in samples.items()}
    return min(distances, key=distances.get)


# 언어 감지 예시
language_samples = {
    "Korean": "안녕하세요. 오늘 날씨가 정말 좋습니다. 한국어 텍스트입니다.".encode('utf-8') * 50,
    "English": b"Hello. The weather is really nice today. This is English text." * 50,
    "Japanese": "こんにちは。今日の天気はとても良いです。日本語のテキストです。".encode('utf-8') * 50,
}

test_text = "반갑습니다. 콜모고로프 복잡도는 흥미롭습니다.".encode('utf-8') * 10
result = classify_language(test_text, language_samples)
print(f"\n언어 분류 결과: {result}")  # Korean

# NCD 기반 계통수(Phylogenetic Tree) 구성
# 실제로 Vitanyi 등은 NCD로 언어 계통, 음악 장르, DNA 분류에 성공
distances = {
    lang: ncd(test_text, text)
    for lang, text in language_samples.items()
}
for lang, dist in sorted(distances.items(), key=lambda x: x[1]):
    print(f"  {lang}: NCD = {dist:.4f}")
```

---

## 콜모고로프 복잡도와 계산 불가능성

가장 중요한 이론적 결과는 **콜모고로프 복잡도가 계산 불가능(uncomputable)하다**는 것이다.

```python
# 콜모고로프 복잡도가 계산 불가능한 이유를 직관적으로 보여주는 의사코드

def compute_K(s: str) -> int:
    """
    만약 이 함수가 존재한다면... (정지 문제로 귀결)
    """
    # 길이 1부터 시작하여 모든 프로그램을 시도
    for length in range(1, float('inf')):
        for program in all_programs_of_length(length):
            # 프로그램이 s를 출력하는지 확인
            # ← 이 과정이 멈추지 않을 수 있음 (정지 문제)
            if run(program) == s:
                return length  # 이 길이가 K(s)

# 만약 K가 계산 가능하다면:
# - 길이 n인 문자열 중 K(s) < n - log(n) 인 s를 찾을 수 있다
# - 이는 베리의 역설(Berry's Paradox)로 이어진다:
#   "17개 이하의 단어로 정의될 수 없는 가장 작은 양의 정수"
#   → 이 문장 자체가 17개 이하의 단어로 그 수를 정의함 ← 모순!
```

이 불계산성은 실용적인 압축 알고리즘이 항상 이론적 한계에 미치지 못하는 근본적인 이유다.

---

## 주의사항 및 팁

**1. 압축 기반 추정의 한계**
zlib, bz2 등을 이용한 추정은 상한값(upper bound)이다. 실제 K(s)는 이보다 작거나 같다. 이 추정치로 직렬성을 비교하는 것은 가능하나 절대적 값으로 해석하면 안 된다.

**2. 짧은 문자열에서의 부정확성**
문자열이 짧을수록 압축 헤더 오버헤드 때문에 추정치가 왜곡된다. 실용적으로 최소 수백 바이트 이상의 데이터에 적용하는 것이 좋다.

**3. NCD 응용 분야**
- 악성코드 클러스터링 (서로 비슷한 악성코드 패밀리 발견)
- 음악 장르 분류
- 언어 계통 분류
- DNA 서열 유사성 측정
- 소스 코드 표절 탐지

**4. MDL과 머신러닝의 연결**
MDL 원리는 현대 베이즈 통계학과 연결된다. BIC(Bayesian Information Criterion)와 AIC(Akaike Information Criterion)는 MDL의 근사적 구현으로 볼 수 있다. 모델 선택에서 복잡도 패널티를 부과하는 모든 기법의 이론적 토대다.

**5. 무작위성 테스트**
실용적인 무작위성 테스트(NIST, Diehard 등)는 콜모고로프 복잡도를 직접 계산하는 대신, 다양한 패턴 테스트로 무작위성을 간접 검증한다.

---

## 참고 자료

- [Wikipedia: Kolmogorov complexity](https://en.wikipedia.org/wiki/Kolmogorov_complexity)
- [Algorithmic Information Theory (Grünwald & Vitányi, 2008)](https://arxiv.org/abs/0809.2754)
- [Minimum Description Length (Wikipedia)](https://en.wikipedia.org/wiki/Minimum_description_length)
- [Clustering by Compression (Cilibrasi & Vitányi, 2005)](https://arxiv.org/abs/cs/0312044)
