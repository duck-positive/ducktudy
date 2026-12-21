---
layout: post
title: "퍼펙트 해싱(Perfect Hashing) 완전 정복: 충돌 없는 최적 해시 테이블 설계"
date: 2026-12-21
categories: [cs, computer-science]
tags: [hashing, perfect-hashing, fks, algorithm, data-structure, static-dictionary]
---

## 퍼펙트 해싱이란?

해시 테이블은 평균 O(1)의 조회 성능을 제공하지만, 충돌(collision)이 발생하면 최악의 경우 O(n)으로 성능이 저하될 수 있습니다. **퍼펙트 해싱(Perfect Hashing)**은 이 문제를 근본적으로 해결하는 기법으로, 주어진 키 집합에 대해 **충돌이 전혀 발생하지 않는** 해시 함수를 미리 구성합니다.

퍼펙트 해시 함수(PHF, Perfect Hash Function)는 다음 조건을 만족합니다:

- **집합 S = {k₁, k₂, ..., kₙ}**가 주어졌을 때
- **h: S → {0, 1, ..., m-1}** 형태의 단사 함수(injective function)
- 즉, **i ≠ j이면 h(kᵢ) ≠ h(kⱼ)** (충돌 없음)

여기서 **m = n**이면 **최소 퍼펙트 해시 함수(MPHF, Minimal Perfect Hash Function)**라고 하며, 테이블 공간 낭비가 전혀 없습니다.

퍼펙트 해싱이 일반 해시와 다른 핵심적인 특징은 **정적(static)** 키 집합에 적용된다는 점입니다. 컴파일러의 예약어, 언어 런타임의 내장 함수 목록, 네트워크 프로토콜의 명령어 집합처럼 변경되지 않는 데이터에 활용하면 O(1) **최악의 경우(worst-case)** 조회를 보장할 수 있습니다.

## 왜 퍼펙트 해싱이 필요한가?

### 일반 해시 테이블의 한계

일반적인 해시 테이블에서 충돌을 처리하는 방법은 체이닝(chaining)이나 오픈 어드레싱(open addressing)이 있습니다. 이들은 평균적으로 O(1)이지만:

- **보안**: 의도적인 해시 충돌 공격(Hash DoS)에 취약합니다.
- **실시간 시스템**: 최악의 경우 O(n)이 되어 응답 시간 보장이 불가합니다.
- **캐시 효율**: 체인 순회는 메모리 접근 패턴이 불규칙합니다.

### 퍼펙트 해싱의 장점

```
조회 연산: O(1) 최악의 경우 보장
공간: O(n) (MPHF의 경우 정확히 n 슬롯)
구성 비용: O(n) 기대 시간
```

이 조합은 프로그래밍 언어 처리, 라우터의 IP 패킷 분류, 데이터베이스 카탈로그 조회처럼 **고성능이 요구되면서 키 집합이 고정된** 상황에서 매우 강력한 도구가 됩니다.

## FKS 두 수준 완전 해싱

1984년 Fredman, Komlós, Szemerédi가 고안한 **FKS 스킴**은 최초로 O(n) 공간에서 O(1) 최악 조회를 달성한 이론적 구성입니다.

### 핵심 아이디어

**1단계(Level 1)**: n개의 버킷을 갖는 1차 해시 테이블을 구성합니다. 첫 번째 해시 함수 h₁으로 키들을 버킷에 분배합니다.

**2단계(Level 2)**: 각 버킷 i에 bᵢ개의 키가 들어왔다면, 그 버킷만을 위한 2차 해시 테이블 크기를 **bᵢ²**으로 설정합니다. 이 크기에서는 충돌 없는 해시 함수를 (기대값 O(bᵢ²) 시도 안에) 쉽게 찾을 수 있습니다.

**전체 공간**: Σ bᵢ² = O(n) (기대값). 생일 역설에 의해 m개의 슬롯에 m개의 키를 넣으면 충돌 확률이 1/2 이하가 됩니다.

```python
import random
from typing import List, Optional

class FKSHashTable:
    """FKS 두 수준 완전 해시 테이블 구현"""
    
    def __init__(self, keys: List[int]):
        self.n = len(keys)
        self.prime = self._next_prime(self.n * 10)
        self._build(keys)
    
    def _build(self, keys: List[int]):
        while True:
            # 1단계: 버킷으로 분배
            a1 = random.randint(1, self.prime - 1)
            b1 = random.randint(0, self.prime - 1)
            buckets = [[] for _ in range(self.n)]
            for k in keys:
                idx = ((a1 * k + b1) % self.prime) % self.n
                buckets[idx].append(k)
            
            # 전체 충돌 체크 (Σ bᵢ² ≤ 4n 조건)
            if sum(len(b) ** 2 for b in buckets) <= 4 * self.n:
                break
        
        self.a1, self.b1 = a1, b1
        self.level2 = []
        
        for bucket in buckets:
            m = len(bucket)
            if m == 0:
                self.level2.append(None)
            elif m == 1:
                # 단일 원소: 그냥 저장
                self.level2.append({'size': 1, 'a': 0, 'b': 0,
                                     'table': {0: bucket[0]}})
            else:
                # 2단계: 버킷 내 충돌 없는 해시 함수 탐색
                size = m * m
                sub = self._find_perfect_hash(bucket, size)
                self.level2.append(sub)
    
    def _find_perfect_hash(self, keys, size):
        """주어진 키들에 대해 완전 해시 함수를 찾을 때까지 시도"""
        while True:
            a = random.randint(1, self.prime - 1)
            b = random.randint(0, self.prime - 1)
            table = {}
            collision = False
            for k in keys:
                idx = ((a * k + b) % self.prime) % size
                if idx in table:
                    collision = True
                    break
                table[idx] = k
            if not collision:
                return {'size': size, 'a': a, 'b': b, 'table': table}
    
    def lookup(self, key: int) -> bool:
        """O(1) 최악 경우 보장 조회"""
        idx1 = ((self.a1 * key + self.b1) % self.prime) % self.n
        sub = self.level2[idx1]
        if sub is None:
            return False
        if sub['size'] == 1:
            return 0 in sub['table'] and sub['table'][0] == key
        idx2 = ((sub['a'] * key + sub['b']) % self.prime) % sub['size']
        return idx2 in sub['table'] and sub['table'][idx2] == key
    
    @staticmethod
    def _next_prime(n: int) -> int:
        def is_prime(x):
            if x < 2: return False
            for i in range(2, int(x**0.5)+1):
                if x % i == 0: return False
            return True
        while not is_prime(n):
            n += 1
        return n

# 사용 예시
keys = [15, 42, 7, 93, 28, 61, 4, 77, 36, 50]
fks = FKSHashTable(keys)
print(fks.lookup(42))   # True
print(fks.lookup(99))   # False
print(fks.lookup(7))    # True
```

## 최소 퍼펙트 해싱(MPHF): CHD 알고리즘

FKS는 O(n) 공간을 쓰지만, 최소 퍼펙트 해싱은 테이블 크기를 정확히 n으로 줄입니다. 정보이론적 하한은 약 **1.44 비트/키**이며, 현대 알고리즘은 이에 근접합니다.

**CHD(Compress, Hash, Displace)** 알고리즘은 다음 세 단계로 동작합니다:

1. **Compress**: n개의 키를 m = n/λ 개의 버킷(λ는 평균 버킷 크기, 보통 4~5)으로 분배
2. **Hash**: 각 버킷에 대해 displacement 값 d를 찾아 충돌 없이 최종 슬롯에 배치
3. **Store**: displacement 테이블만 저장 (약 2.08 비트/키)

```python
class CHDMinimalPerfectHash:
    """
    CHD 알고리즘의 간소화 버전.
    실제 구현은 더 정교한 비트 조작과 압축을 사용하지만,
    핵심 개념 이해를 위한 교육용 구현입니다.
    """
    
    def __init__(self, keys: List[str]):
        self.n = len(keys)
        self.prime = self._next_prime(self.n * 3)
        self._build(keys)
    
    def _hash(self, key: str, seed: int) -> int:
        h = seed
        for c in key:
            h = (h * 31 + ord(c)) % self.prime
        return h % self.n
    
    def _bucket_hash(self, key: str) -> int:
        """1차: 버킷 배분용 해시"""
        h = 5381
        for c in key:
            h = (h * 33 ^ ord(c)) & 0xFFFFFFFF
        m = max(1, self.n // 4)
        return h % m
    
    def _build(self, keys: List[str]):
        m = max(1, self.n // 4)
        buckets = [[] for _ in range(m)]
        for key in keys:
            buckets[self._bucket_hash(key)].append(key)
        
        # 버킷을 크기 내림차순으로 처리 (큰 버킷부터 처리해야 성공 가능성 높음)
        bucket_order = sorted(range(m), key=lambda i: -len(buckets[i]))
        
        self.displacements = [0] * m
        occupied = [False] * self.n
        self.key_store = [None] * self.n
        
        for bi in bucket_order:
            bucket = buckets[bi]
            if not bucket:
                continue
            
            # 이 버킷의 키들이 모두 비어있는 슬롯에 매핑되는 displacement 탐색
            found = False
            for d in range(self.prime):
                slots = [self._hash(k, d) for k in bucket]
                if len(set(slots)) == len(slots) and all(not occupied[s] for s in slots):
                    self.displacements[bi] = d
                    for key, slot in zip(bucket, slots):
                        occupied[slot] = True
                        self.key_store[slot] = key
                    found = True
                    break
            
            if not found:
                raise RuntimeError(f"CHD 구성 실패: 버킷 {bi} 처리 불가")
    
    def lookup(self, key: str) -> Optional[int]:
        """MPHF 조회: 키가 있으면 슬롯 인덱스, 없으면 None"""
        bi = self._bucket_hash(key)
        d = self.displacements[bi]
        slot = self._hash(key, d)
        if self.key_store[slot] == key:
            return slot
        return None
    
    @staticmethod
    def _next_prime(n: int) -> int:
        def is_prime(x):
            if x < 2: return False
            for i in range(2, int(x**0.5)+1):
                if x % i == 0: return False
            return True
        while not is_prime(n):
            n += 1
        return n

# 예약어 조회 시스템 예시
keywords = ["for", "while", "if", "else", "return", "class",
            "def", "import", "from", "try", "except", "with"]
mphf = CHDMinimalPerfectHash(keywords)

for kw in keywords:
    print(f"{kw:10s} → 슬롯 {mphf.lookup(kw)}")

print(mphf.lookup("lambda"))  # None — 없는 키
```

## 주의사항과 실전 팁

### 1. 정적 집합 전용

퍼펙트 해싱은 키 집합이 고정되어 있을 때만 유효합니다. 키 추가/삭제가 발생하면 전체 해시 함수를 재구성해야 합니다. 동적 완전 해싱(Dynamic Perfect Hashing)도 연구됐지만, 재구성 비용 때문에 적용 범위가 제한됩니다.

### 2. 구성 시간

FKS는 O(n) 기대 시간이지만, 운이 나쁘면 재시도가 많아집니다. 실제 라이브러리(예: gperf, cmph)는 더 결정론적인 알고리즘을 사용합니다.

### 3. gperf 도구 활용

GNU gperf는 C/C++ 코드에서 퍼펙트 해시 함수를 자동으로 생성해주는 도구입니다. GCC 소스, Python 인터프리터, MySQL 등에서 예약어 처리에 활용됩니다.

```bash
# gperf 입력 파일 (keywords.gperf)
%{
#include <string.h>
%}
%%
for
while
if
else
return
class
%%
# 생성 명령
$ gperf -t keywords.gperf > keywords_hash.c
```

### 4. 최신 라이브러리

현업에서는 직접 구현보다 라이브러리를 사용하는 것이 좋습니다:

- **cmph**: C 기반 MPHF 라이브러리, CHD/BDZ/BMZ 알고리즘 지원
- **mph-rs**: Rust 구현, 1.5~2 비트/키 수준의 압축
- **pthash**: 현대적 C++ 구현, 실용적 성능 최적화

### 5. 활용 사례

| 분야 | 활용 예 |
|------|---------|
| 컴파일러 | 예약어, 내장 함수 조회 |
| 네트워크 | 패킷 분류, ACL 규칙 매핑 |
| 데이터베이스 | 시스템 카탈로그, 함수명 조회 |
| 임베디드 | ROM에 저장된 명령어 디코딩 |
| DNS | 최상위 도메인(TLD) 목록 조회 |

퍼펙트 해싱은 CS 이론이 현업 소프트웨어 성능에 직결되는 대표 사례입니다. 고정된 키 집합을 반복 조회하는 핫 경로가 있다면 반드시 고려해볼 기법입니다.

## 참고 자료
- [Perfect hash function - Wikipedia](https://en.wikipedia.org/wiki/Perfect_hash_function)
- [Modern Minimal Perfect Hashing: A Survey (arXiv 2506.06536)](https://arxiv.org/pdf/2506.06536)
- [PTHash: Revisiting FCH Minimal Perfect Hashing (arXiv 2104.10402)](https://arxiv.org/pdf/2104.10402)
