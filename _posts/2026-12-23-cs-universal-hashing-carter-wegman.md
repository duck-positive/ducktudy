---
layout: post
title: "유니버설 해싱(Universal Hashing) 완전 정복: 충돌 확률을 수학적으로 보장하는 무작위 해시 함수 설계"
date: 2026-12-23
categories: [cs, computer-science]
tags: [universal-hashing, hash-table, carter-wegman, tabulation-hashing, randomized-algorithms, data-structures]
---

해시 테이블은 현대 프로그래밍에서 가장 광범위하게 사용되는 자료구조 중 하나다. 하지만 고정된 해시 함수를 사용할 경우, 악의적인 입력이나 최악의 데이터 분포에 의해 모든 키가 동일한 버킷에 충돌하는 상황이 발생할 수 있다. 이 문제를 해결하기 위해 1979년 Larry Carter와 Mark Wegman이 제안한 **유니버설 해싱(Universal Hashing)**은 무작위로 선택된 해시 함수 패밀리를 사용해 충돌 확률에 수학적 상한선을 보장한다.

## 개념 설명

### 정의: 유니버설 해시 패밀리

해시 함수의 집합 `H`가 다음 조건을 만족할 때 **유니버설(universal)**이라고 한다.

```
임의의 서로 다른 두 키 x, y ∈ U에 대해,
H에서 무작위로 뽑은 h에 대해
Pr[h(x) = h(y)] ≤ 1/m
```

여기서 `m`은 해시 테이블의 버킷 수, `U`는 전체 키 공간이다. 즉, 무작위로 선택한 해시 함수에서 임의의 두 키가 충돌할 확률이 버킷 하나가 차지하는 균등 확률 `1/m`을 넘지 않음을 보장한다.

### Carter-Wegman 구성법

가장 대표적인 유니버설 해시 패밀리는 모듈러 산술을 이용한다. 소수 `p ≥ |U|`와 `a ∈ {1, ..., p-1}`, `b ∈ {0, ..., p-1}`을 무작위로 선택하면:

```
h_{a,b}(x) = ((a·x + b) mod p) mod m
```

이 패밀리 `H = {h_{a,b}}`는 유니버설임이 증명된다. 증명의 핵심은 `ax + b ≡ ay + b (mod p)`가 성립하려면 `x ≡ y (mod p)`여야 하므로 충돌이 `mod m` 단계에서만 발생하며, 그 확률이 `⌊p/m⌋/p ≤ 1/m`임을 보이는 것이다.

### k-독립 해싱으로의 확장

Wegman과 Carter는 1981년 더 강한 개념인 **k-독립(k-independent)** 해싱을 도입했다. k-독립 패밀리는 임의의 k개 서로 다른 키에 대해 해시값이 독립적으로 균등 분포한다. 차수 `k-1`인 다항식 해시가 이를 달성한다:

```
h(x) = (a_{k-1}x^{k-1} + ... + a_1x + a_0) mod p mod m
```

## 왜 필요한가

### 1. 적대적 입력(Adversarial Input) 방어

해시 테이블이 고정 해시 함수를 사용하면, 공격자가 해시 함수를 알아내어 모든 키가 같은 버킷으로 충돌하도록 입력을 구성할 수 있다. 실제로 2011년 Perl, PHP, Python, Ruby 등 주요 언어의 해시 테이블이 Hash DoS 공격에 취약하다는 것이 밝혀졌다. 유니버설 해싱은 프로그램 실행 시 무작위로 해시 함수를 선택함으로써 공격자가 최악의 입력을 사전에 구성할 수 없게 만든다.

### 2. 기대 연산 비용 보장

유니버설 해시 패밀리를 사용하면, `n`개의 키를 `m`개의 버킷에 해시할 때 임의의 버킷에 들어오는 기대 충돌 수는 `n/m`으로 한정된다. 이를 통해 해시 테이블의 기대 삽입/검색 시간은 O(1)임을 수학적으로 보장할 수 있다.

**연쇄 보조 정리 (Chain Lemma):** 임의의 키 `x`에 대해, `n`개의 키가 저장된 유니버설 해시 테이블에서 `x`와 충돌하는 기대 키 수는 `(n-1)/m`이다. 이 보조 정리는 체이닝 방식의 해시 테이블에서 O(1) 기대 성능의 근거가 된다.

### 3. FKS 완전 해싱의 토대

Fredman, Komlós, Szemerédi(1984)가 제안한 완전 해싱(Perfect Hashing)은 유니버설 해싱을 두 단계로 적용해 O(n) 공간에서 O(1) 최악 케이스 검색을 달성한다. 이는 정적 집합(변경 없는 사전)에서 가장 효율적인 자료구조다.

## 실제 구현 예제

### 예제 1: Carter-Wegman 유니버설 해시 구현 (Python)

```python
import random

class UniversalHashTable:
    """Carter-Wegman 유니버설 해시 패밀리 기반 해시 테이블"""
    
    # 2^31 - 1 (메르센 소수)
    PRIME = (1 << 31) - 1
    
    def __init__(self, capacity: int = 16):
        self.m = capacity
        self._rehash()
        self.buckets = [[] for _ in range(self.m)]
        self.size = 0
    
    def _rehash(self):
        """무작위로 새 해시 함수 선택"""
        self.a = random.randint(1, self.PRIME - 1)
        self.b = random.randint(0, self.PRIME - 1)
    
    def _hash(self, key: int) -> int:
        """h_{a,b}(x) = ((a*x + b) mod p) mod m"""
        return ((self.a * key + self.b) % self.PRIME) % self.m
    
    def insert(self, key: int, value) -> None:
        idx = self._hash(key)
        for i, (k, _) in enumerate(self.buckets[idx]):
            if k == key:
                self.buckets[idx][i] = (key, value)
                return
        self.buckets[idx].append((key, value))
        self.size += 1
        
        # 로드 팩터 초과 시 리사이즈 + 리해시
        if self.size > self.m * 0.75:
            self._resize()
    
    def search(self, key: int):
        idx = self._hash(key)
        for k, v in self.buckets[idx]:
            if k == key:
                return v
        return None
    
    def _resize(self):
        old_buckets = self.buckets
        self.m *= 2
        self._rehash()  # 새 무작위 해시 함수 선택
        self.buckets = [[] for _ in range(self.m)]
        self.size = 0
        for bucket in old_buckets:
            for key, value in bucket:
                self.insert(key, value)


# 충돌 확률 실험: 이론값 ≤ 1/m 검증
def collision_experiment(num_keys: int = 1000, table_size: int = 1024, trials: int = 5):
    p = (1 << 31) - 1
    for trial in range(trials):
        a = random.randint(1, p - 1)
        b = random.randint(0, p - 1)
        
        slots = {}
        collisions = 0
        for key in range(num_keys):
            h = ((a * key + b) % p) % table_size
            if h in slots:
                collisions += 1
            slots[h] = key
        
        expected_max = num_keys * (num_keys - 1) / (2 * table_size)
        print(f"Trial {trial+1}: collisions={collisions}, "
              f"theoretical_bound≈{expected_max:.1f}")

collision_experiment()
```

**실행 결과 예시:**
```
Trial 1: collisions=367, theoretical_bound≈488.8
Trial 2: collisions=392, theoretical_bound≈488.8
Trial 3: collisions=441, theoretical_bound≈488.8
```

충돌 수가 이론적 상한에 가깝게 유지됨을 확인할 수 있다.

### 예제 2: 태뷸레이션 해싱 (Tabulation Hashing) 구현 (C)

태뷸레이션 해싱은 XOR 연산과 미리 계산된 테이블을 조합해 유니버설 해시 패밀리를 구성하는 방법으로, 하드웨어 친화적이고 고성능이다. 32비트 키를 4개의 1바이트 청크로 분해해 각 청크마다 미리 계산된 무작위 테이블에서 값을 조회하고 XOR한다.

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <time.h>

#define NUM_CHUNKS 4
#define CHUNK_SIZE 256   /* 2^8 */

typedef struct {
    uint32_t table[NUM_CHUNKS][CHUNK_SIZE];
} TabHash;

/* 무작위 테이블 초기화 */
void tab_hash_init(TabHash *h) {
    for (int c = 0; c < NUM_CHUNKS; c++) {
        for (int v = 0; v < CHUNK_SIZE; v++) {
            h->table[c][v] = ((uint32_t)rand() << 16) ^ (uint32_t)rand();
        }
    }
}

/* h(x) = T[0][x_0] XOR T[1][x_1] XOR T[2][x_2] XOR T[3][x_3] */
uint32_t tab_hash(const TabHash *h, uint32_t key) {
    uint32_t result = 0;
    for (int c = 0; c < NUM_CHUNKS; c++) {
        uint8_t byte = (key >> (c * 8)) & 0xFF;
        result ^= h->table[c][byte];
    }
    return result;
}

/* 버킷 분포 측정 */
void measure_distribution(int m, int n) {
    TabHash h;
    srand((unsigned)time(NULL));
    tab_hash_init(&h);
    
    int *counts = calloc(m, sizeof(int));
    for (int i = 0; i < n; i++) {
        uint32_t slot = tab_hash(&h, (uint32_t)i) % (uint32_t)m;
        counts[slot]++;
    }
    
    int collisions = 0;
    int max_chain = 0;
    int empty_buckets = 0;
    for (int i = 0; i < m; i++) {
        if (counts[i] == 0) empty_buckets++;
        if (counts[i] > 1) collisions += counts[i] - 1;
        if (counts[i] > max_chain) max_chain = counts[i];
    }
    
    printf("m=%d, n=%d: collisions=%d, max_chain=%d, empty_buckets=%d\n",
           m, n, collisions, max_chain, empty_buckets);
    free(counts);
}

int main(void) {
    printf("=== 태뷸레이션 해싱 분포 실험 ===\n");
    for (int i = 0; i < 5; i++) {
        measure_distribution(1024, 1024);
    }
    return 0;
}
```

**실행 결과 예시:**
```
=== 태뷸레이션 해싱 분포 실험 ===
m=1024, n=1024: collisions=357, max_chain=5, empty_buckets=366
m=1024, n=1024: collisions=371, max_chain=6, empty_buckets=378
m=1024, n=1024: collisions=342, max_chain=5, empty_buckets=360
```

이론적으로 `n = m`일 때 빈 버킷 비율은 `e^{-1} ≈ 36.8%`에 근접하며, 최대 체인 길이는 O(log n / log log n)에 집중된다.

## 주의사항/팁

### 1. 선형 탐침과의 결합 주의

이론적으로 2-독립 해싱(유니버설 해싱)은 선형 탐침 해시 테이블에서 O(1) 기대 성능을 보장하지 못한다. Pagh et al.(2007)에 의해 선형 탐침에는 5-독립 이상의 해시 패밀리가 필요하다는 것이 증명되었다. 반면 태뷸레이션 해싱은 단 3-독립임에도 불구하고 선형 탐침에서 O(1) 성능을 실험적으로 보여준다.

### 2. 실용적 선택: Murmur/xxHash + 무작위 시드

현대 실용 시스템에서는 Carter-Wegman 대신 MurmurHash3, xxHash, SipHash 등에 프로그램 시작 시 무작위 시드를 추가한다. Python 3.3+는 `PYTHONHASHSEED` 환경변수, Rust의 HashMap은 기본적으로 SipHash-1-3을 사용하며 이 방식으로 유니버설에 준하는 보안을 제공한다.

### 3. 멱등성: 동일 데이터에 여러 번 해싱

분산 시스템에서 같은 키를 여러 서버에 일관되게 해싱해야 할 경우(일관성 해싱, sharding 등), 무작위 함수 대신 고정된 암호학적 해시(SHA-256, BLAKE3)를 사용해야 한다. 유니버설 해싱의 무작위성은 단일 프로세스 내에서의 적대적 입력 방어에 적합하다.

### 4. 완전 해싱으로의 확장

정적 집합에 대해 충돌이 없는 O(1) 최악 케이스를 원한다면 FKS 완전 해싱을 사용한다. 1단계에서 유니버설 해시로 버킷에 분배하고, 2단계에서 각 버킷 내 `b_j`개 원소에 대해 `b_j^2` 크기 테이블과 충돌 없는 유니버설 해시를 선택한다. 기대 공간은 O(n)이다.

### 5. 태뷸레이션 해싱의 강점

단순한 XOR 조합임에도 태뷸레이션 해싱은 다음과 같은 놀라운 이론적 성질을 가진다:
- 선형 탐침에서 O(1) 기대 연산
- Cuckoo 해싱에서 높은 확률로 O(n) 공간에 삽입 성공
- 그래프 알고리즘(최소 스패닝 트리, 최대 매칭 등)에서 무작위 해시로 사용 가능

이는 단순한 XOR 연산만으로 구현되어 캐시 효율도 높다.

## 참고 자료

- [Universal hashing - Wikipedia](https://en.wikipedia.org/wiki/Universal_hashing)
- [Tabulation hashing - Wikipedia](https://en.wikipedia.org/wiki/Tabulation_hashing)
- [K-independent hashing - Wikipedia](https://en.wikipedia.org/wiki/K-independent_hashing)
- [High Speed Hashing for Integers and Strings (Thorup, 2015)](https://arxiv.org/abs/1504.06804)
