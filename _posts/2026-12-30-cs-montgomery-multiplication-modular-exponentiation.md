---
layout: post
title: "몽고메리 곱셈(Montgomery Multiplication) 완전 정복: RSA와 모듈러 지수의 핵심 엔진"
date: 2026-12-30
categories: [cs, computer-science]
tags: [montgomery, RSA, modular-arithmetic, cryptography, number-theory, elliptic-curve, OpenSSL, side-channel]
---

RSA 암호화, Diffie-Hellman 키 교환, 타원 곡선 암호(ECC) 모두 **모듈러 지수(modular exponentiation)**: `a^e mod n`을 반복적으로 계산한다. 이 연산의 핵심인 **모듈러 곱셈**: `(a × b) mod n`에서, `n`이 2048비트(RSA-2048)라면 나눗셈 비용이 매우 크다. 1985년 Peter L. Montgomery가 고안한 **몽고메리 곱셈**은 이 나눗셈을 비트 시프트로 대체하여 획기적인 속도를 달성한다.

## 개념 설명

### 단순 모듈러 곱셈의 문제

가장 직관적인 `(a × b) mod n` 계산:
1. `t = a × b` 계산 (2k 비트 결과, k는 n의 비트 수)
2. `t / n`의 나머지 계산 → **큰 정수 나눗셈 필요**

2048비트 정수의 나눗셈은 비용이 매우 크며, RSA 개인키 연산에서 최대 4096번 반복된다. 이것이 느린 이유다.

### 몽고메리 형태(Montgomery Form)

`n`을 모듈러스, `R = 2^k (k ≥ log₂(n))`이라 할 때, 정수 `a`의 **몽고메리 형태**는:

```
ā = a·R mod n
```

몽고메리 형태에서의 곱셈 `MonPro(ā, b̄)` 목표: `a·b·R mod n` (즉, `a·b`의 몽고메리 형태) 계산.

### MonPro 알고리즘

사전에 `n' = -n⁻¹ mod R`을 계산해 두면:

```
MonPro(ā, b̄):
    t = ā × b̄            // 2k 비트 곱셈
    u = (t × n') mod R    // 하위 k비트만 사용 (mod R = & (R-1))
    r = (t + u·n) / R     // R로 나눔 = k비트 오른쪽 시프트!
    if r ≥ n: r -= n
    return r              // = a·b·R mod n
```

**핵심**: `/R` 연산이 비트 시프트이므로 나눗셈이 없다! `t + u·n`이 반드시 `R`의 배수가 되도록 `u`를 설계한 것이 몽고메리 곱셈의 핵심 아이디어다.

### 모듈러 지수에서의 이득

단일 곱셈에서는 형태 변환 비용(to/from Montgomery form) 때문에 이득이 없다. 그러나 모듈러 지수 `a^e mod n`에서:

1. `ā = a·R mod n` 변환 (1회)
2. 중간 결과들은 계속 몽고메리 형태로 유지
3. 최종 결과만 일반 형태로 역변환 (1회)
4. 중간 모든 곱셈에서 나눗셈 없음 → **전체적으로 2-4배 빠름**

## 왜 필요한가

**RSA-2048 개인키 연산 비용 분석:**

| 방법 | 연산당 비용 | 총 비용 (최대 4096 곱셈) |
|------|------------|------------------------|
| 단순 나눗셈 | O(k²) = O(2048²) | 매우 큼 |
| 몽고메리 | O(k²) + 비트시프트 | ~50% 감소 |
| Barrett Reduction | O(k²) | ~30% 감소 |
| Montgomery + CIOS | O(k²) with 낮은 상수 | 최적 |

**몽고메리 곱셈이 사용되는 곳:**
- OpenSSL `BN_mod_mul_montgomery()` → RSA, DSA, DH
- Java `BigInteger.modPow()` → 내부적으로 Montgomery 사용
- 스마트카드 / HSM (Hardware Security Module)
- CPU의 PKA(Public Key Accelerator) 하드웨어

## 실제 구현 예제

### 예제 1: Python으로 Montgomery Multiplication 완전 구현

```python
def extended_gcd(a: int, b: int):
    """확장 유클리드: gcd와 ax + by = gcd를 만족하는 (x, y) 반환"""
    if a == 0:
        return b, 0, 1
    g, x, y = extended_gcd(b % a, a)
    return g, y - (b // a) * x, x

def mod_inverse(a: int, m: int) -> int:
    """a^(-1) mod m 계산"""
    g, x, _ = extended_gcd(a % m, m)
    if g != 1:
        raise ValueError(f"역원 없음: gcd({a}, {m}) = {g}")
    return x % m

class MontgomeryMultiplier:
    """
    Montgomery Multiplication 구현
    n: 홀수 모듈러스 (RSA에서 n = p*q)
    R: 2^k (k = n의 비트 수)
    n': -n^(-1) mod R (사전 계산)
    R²: R² mod n (형태 변환용)
    """
    def __init__(self, n: int):
        assert n % 2 == 1, "n은 홀수여야 합니다 (RSA의 p*q는 항상 홀수)"
        assert n > 1
        self.n = n
        self.k = n.bit_length()           # k = ceil(log2(n))
        self.R = 1 << self.k              # R = 2^k
        self.R_mask = self.R - 1          # mod R = & R_mask
        self.R2 = (self.R * self.R) % n   # R² mod n (형태 변환 최적화)
        # n' = -n^(-1) mod R
        self.n_prime = (-mod_inverse(n, self.R)) % self.R

    def monpro(self, a_hat: int, b_hat: int) -> int:
        """
        Montgomery Product: a_hat * b_hat * R^(-1) mod n
        a_hat, b_hat가 몽고메리 형태이면 출력도 몽고메리 형태
        """
        t = a_hat * b_hat
        # u = t * n' mod R (하위 k비트만)
        u = (t * self.n_prime) & self.R_mask
        # r = (t + u*n) >> k  (R로 나눔 = k비트 오른쪽 시프트)
        r = (t + u * self.n) >> self.k
        # 조건부 감산 (r < 2n이 보장되므로 한 번만 필요)
        return r - self.n if r >= self.n else r

    def to_montgomery(self, a: int) -> int:
        """a → a·R mod n"""
        return self.monpro(a % self.n, self.R2)

    def from_montgomery(self, a_hat: int) -> int:
        """a·R mod n → a mod n"""
        return self.monpro(a_hat, 1)

    def mod_mul(self, a: int, b: int) -> int:
        """(a * b) mod n"""
        return self.from_montgomery(
            self.monpro(self.to_montgomery(a), self.to_montgomery(b)))

    def mod_pow(self, base: int, exp: int) -> int:
        """
        base^exp mod n (Square-and-Multiply + 몽고메리)
        일반적으로 Left-to-Right 방식 사용
        """
        result_hat = self.to_montgomery(1)   # 1의 몽고메리 형태 = R mod n
        base_hat = self.to_montgomery(base % self.n)

        while exp > 0:
            if exp & 1:
                result_hat = self.monpro(result_hat, base_hat)
            base_hat = self.monpro(base_hat, base_hat)  # 제곱
            exp >>= 1

        return self.from_montgomery(result_hat)


# ============ 검증 ============
def test_montgomery():
    # RSA 소규모 예제: p=61, q=53, n=3233, e=17, d=2753
    n = 3233
    e, d = 17, 2753
    mont = MontgomeryMultiplier(n)

    # 1. 모듈러 곱셈 검증
    for a, b in [(2790, 2187), (1234, 5678 % n), (100, 200)]:
        expected = (a * b) % n
        result = mont.mod_mul(a, b)
        assert result == expected, f"곱셈 실패: {a}*{b}%{n}: expected={expected}, got={result}"
    print("✓ 모듈러 곱셈 검증 성공")

    # 2. RSA 암복호화 검증
    for m in [65, 100, 1024, 3000]:
        c = mont.mod_pow(m, e)   # 암호화: m^e mod n
        d_m = mont.mod_pow(c, d)  # 복호화: c^d mod n
        assert d_m == m, f"RSA 실패: m={m}, c={c}, decrypted={d_m}"
    print("✓ RSA 암복호화 검증 성공")

    # 3. 큰 수에서의 검증 (256비트)
    import random
    p = 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF75 | 1  # 임의 홀수
    n_big = p
    mont_big = MontgomeryMultiplier(n_big)
    a_big = random.randint(1, n_big - 1)
    b_big = random.randint(1, n_big - 1)
    expected_big = (a_big * b_big) % n_big
    result_big = mont_big.mod_mul(a_big, b_big)
    assert result_big == expected_big, "큰 수 곱셈 실패"
    print("✓ 256비트 모듈러 곱셈 검증 성공")

test_montgomery()
```

### 예제 2: C에서 상수 시간(Constant-Time) 구현 (사이드채널 방어)

```c
#include <stdint.h>
#include <stdio.h>
#include <string.h>
#include <time.h>

// 단순화된 32비트 몽고메리 곱셈 (교육 목적)
// 실제 RSA에서는 64비트 × 멀티림(multi-limb) 구현 필요

typedef uint32_t u32;
typedef uint64_t u64;

typedef struct {
    u32 n;        // 모듈러스 (홀수, 최대 31비트)
    u32 R;        // 2^k
    int k;        // 비트 수
    u32 n_prime;  // -n^(-1) mod R
    u32 R2;       // R^2 mod n
} MontCtx;

// 모듈러 역원 (확장 유클리드)
static u32 mod_inv(u32 a, u32 m) {
    int64_t s = 0, t = 1, r = (int64_t)m, old_r = (int64_t)a;
    while (r != 0) {
        int64_t q = old_r / r;
        int64_t tmp = r; r = old_r - q * r; old_r = tmp;
        tmp = s; s = t - q * s; t = tmp;
    }
    return (u32)((t % (int64_t)m + (int64_t)m) % (int64_t)m);
}

static void mont_init(MontCtx* ctx, u32 n) {
    ctx->n = n;
    ctx->k = 0;
    u32 tmp = n;
    while (tmp > 0) { ctx->k++; tmp >>= 1; }
    ctx->R = 1u << ctx->k;
    ctx->n_prime = ctx->R - mod_inv(n % ctx->R, ctx->R);
    // R^2 mod n
    ctx->R2 = (u32)(((u64)ctx->R * ctx->R) % n);
}

static u32 monpro(const MontCtx* ctx, u32 a_hat, u32 b_hat) {
    u64 t = (u64)a_hat * b_hat;
    u32 u = (u32)((t * ctx->n_prime) & (ctx->R - 1));
    u32 r = (u32)((t + (u64)u * ctx->n) >> ctx->k);

    // 상수 시간 조건부 감산 (타이밍 공격 방지)
    // 취약한 방법: if (r >= ctx->n) r -= ctx->n;
    // 안전한 방법: 비트 마스킹
    u32 mask = -(u32)(r >= ctx->n);  // r >= n 이면 0xFFFFFFFF, 아니면 0
    r -= ctx->n & mask;
    return r;
}

static u32 mont_mod_pow(const MontCtx* ctx, u32 base, u32 exp) {
    u32 result_hat = ctx->R % ctx->n;    // 1의 몽고메리 형태
    u32 base_hat = (u32)(((u64)base * ctx->R2) % ctx->n);
    // 아래는 단순화; 실제로는 monpro(base_hat, ctx->R2) 사용
    base_hat = monpro(ctx, base % ctx->n, ctx->R2);

    // Square-and-Multiply (Left-to-Right)
    while (exp > 0) {
        if (exp & 1) result_hat = monpro(ctx, result_hat, base_hat);
        base_hat = monpro(ctx, base_hat, base_hat);
        exp >>= 1;
    }
    // 역변환: result_hat * 1 의 monpro = result_hat * R^(-1) mod n
    return monpro(ctx, result_hat, 1);
}

// 성능 비교: 단순 pow_mod vs Montgomery
static u32 naive_pow_mod(u32 base, u32 exp, u32 n) {
    u64 result = 1, b = base % n;
    while (exp > 0) {
        if (exp & 1) result = (result * b) % n;
        b = (b * b) % n;
        exp >>= 1;
    }
    return (u32)result;
}

int main() {
    // RSA 소규모 테스트: n=3233, e=17, d=2753
    u32 n = 3233, e = 17, d = 2753;
    MontCtx ctx;
    mont_init(&ctx, n);

    printf("n=%u, R=2^%d=%u, n'=%u, R²=%u\n",
           ctx.n, ctx.k, ctx.R, ctx.n_prime, ctx.R2);

    // 검증
    for (u32 m = 1; m < 100; m++) {
        u32 c = mont_mod_pow(&ctx, m, e);
        u32 dm = mont_mod_pow(&ctx, c, d);
        if (dm != m) {
            printf("FAIL: m=%u, c=%u, dm=%u\n", m, c, dm);
            return 1;
        }
    }
    printf("✓ RSA 검증 (m=1..99) 모두 성공\n");

    // 성능 측정
    u32 iters = 1000000;
    u32 base = 2790, exp_v = 2753;

    struct timespec s, e_t;
    clock_gettime(CLOCK_MONOTONIC, &s);
    volatile u32 r1 = 0;
    for (u32 i = 0; i < iters; i++) r1 += naive_pow_mod(base + (i & 0xFF), exp_v, n);
    clock_gettime(CLOCK_MONOTONIC, &e_t);
    long naive_ns = (e_t.tv_sec - s.tv_sec) * 1000000000L + (e_t.tv_nsec - s.tv_nsec);

    clock_gettime(CLOCK_MONOTONIC, &s);
    volatile u32 r2 = 0;
    for (u32 i = 0; i < iters; i++) r2 += mont_mod_pow(&ctx, base + (i & 0xFF), exp_v);
    clock_gettime(CLOCK_MONOTONIC, &e_t);
    long mont_ns = (e_t.tv_sec - s.tv_sec) * 1000000000L + (e_t.tv_nsec - s.tv_nsec);

    printf("단순 pow_mod: %ld ms\n", naive_ns / 1000000);
    printf("Montgomery:   %ld ms\n", mont_ns / 1000000);
    printf("속도비: %.2fx\n", (double)naive_ns / mont_ns);
    return 0;
}
```

**컴파일:**
```bash
gcc -O2 -o montgomery_demo montgomery_demo.c
./montgomery_demo
```

## Montgomery Multiplication 최적화 기법

### CIOS (Coarsely Integrated Operand Scanning)

다지(multi-limb) 정수를 처리할 때 곱셈과 감산을 한 번에 수행하여 메모리 접근을 최소화:

```c
// 의사 코드: CIOS for 2048-bit Montgomery multiplication
// base = 2^64 (64비트 머신 워드)
// t[0..2m+1] = 0
for (int i = 0; i < m; i++) {
    u64 C = 0;
    for (int j = 0; j < m; j++) {
        // 128비트 곱셈: (u64)a[j] * b[i] + t[j] + C
        __uint128_t x = (__uint128_t)a[j] * b[i] + t[j] + C;
        t[j] = (u64)x;
        C = (u64)(x >> 64);
    }
    // ... (나머지 처리)
    u64 u = (t[0] * n_prime) & UINT64_MAX;
    // ...
}
// x86-64 ADX 명령어로 더욱 최적화 가능 (ADCX, ADOX, MULX)
```

### x86-64 ADX 명령어 활용

Intel Broadwell(2014)+ 에서 도입된 ADX(Multi-Precision Add-Carry):
- `MULX`: 캐리 없이 64비트 × 64비트 → 128비트
- `ADCX`, `ADOX`: 두 개의 독립적인 캐리 체인으로 파이프라인 최적화

OpenSSL의 `crypto/bn/asm/x86_64-mont5.pl`이 이를 활용하여 RSA-2048을 약 50% 추가 가속한다.

### 사이드채널 공격 방지

```c
// 취약: 타이밍 공격에 노출
if (result >= n) result -= n;  // 조건 분기 → 타이밍 차이

// 안전: 상수 시간 (constant-time) 조건부 감산
// mask = 0xFFFF...FF if result >= n, else 0x0000...00
uint64_t mask = -(uint64_t)(result >= n);
result -= n & mask;

// 또는 __builtin_expect 없이:
uint64_t borrow = (result - n) >> 63;  // 언더플로 비트
result -= n & (borrow - 1);            // borrow=0: 감산, borrow=1: 유지
```

**타이밍 공격이 위험한 이유**: 개인키 비트를 분기 타이밍으로 추론할 수 있어 RSA 개인키가 복구된다. OpenSSL, BoringSSL, libsodium 모두 상수 시간 구현을 사용한다.

## 주의사항/팁

**1. 직접 구현하지 말 것**

암호학적 모듈러 지수를 직접 구현하면 타이밍 공격, 오류 주입 공격에 노출된다:
```bash
# 올바른 접근: 검증된 라이브러리 사용
# C/C++: OpenSSL, BoringSSL, libgcrypt
# Java: java.math.BigInteger (자동으로 Montgomery 사용)
# Python: gmpy2 (GMP 기반), cryptography 패키지
# Rust: num-bigint, ring, dalek-cryptography

# Python cryptography 패키지 예시:
pip install cryptography
```

```python
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes

# RSA 키 생성 (내부적으로 Montgomery multiplication 사용)
private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()

# 서명 (내부: m^d mod n with Montgomery)
message = b"Hello, Montgomery!"
signature = private_key.sign(message, padding.PSS(
    mgf=padding.MGF1(hashes.SHA256()),
    salt_length=padding.PSS.MAX_LENGTH), hashes.SHA256())

# 검증 (내부: s^e mod n with Montgomery)
public_key.verify(signature, message, padding.PSS(
    mgf=padding.MGF1(hashes.SHA256()),
    salt_length=padding.PSS.MAX_LENGTH), hashes.SHA256())
print("✓ RSA 서명 검증 성공")
```

**2. Barrett Reduction과의 비교**

Barrett Reduction도 나눗셈을 곱셈으로 대체하지만, 사전 계산된 `m = ⌊R²/n⌋`을 사용한다. 모듈러스 `n`이 자주 바뀌는 경우 Barrett이 유리하고, `n`이 고정된 반복 연산에서는 Montgomery가 유리하다.

**3. 연산 체인에서만 이득**

단 1회의 `a * b mod n`에서는 형태 변환(2회 monpro) 비용 때문에 단순 방법이 오히려 빠르다. 모듈러 지수처럼 많은 연속 곱셈이 있을 때만 Montgomery가 이득이다.

**4. 하드웨어 가속기**

- Intel `PCLMULQDQ`: 비트 반전 곱셈 (GF(2^128) 연산, GCM 모드)
- ARM `VMULL.P64`: ARMv8-A 폴리노미얼 곱셈
- 전용 PKA 코어: STM32, NXP 보안 MCU

## 참고 자료
- [Montgomery modular multiplication - Wikipedia](https://en.wikipedia.org/wiki/Montgomery_modular_multiplication)
- [Montgomery Multiplication - Algorithmica (HPC)](https://en.algorithmica.org/hpc/number-theory/montgomery/)
- [Handbook of Applied Cryptography, Chapter 14](https://cacr.uwaterloo.ca/hac/about/chap14.pdf)
- [Fast Modular Exponentiation - Gueron & Zuk (2005)](https://pluto.huji.ac.il/~orzu/publications/gueron_zuk_mexp_ITCC2005.pdf)
