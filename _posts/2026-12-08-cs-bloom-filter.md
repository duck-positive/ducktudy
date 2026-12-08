---
layout: post
title: "Bloom Filter 완전 정복: 거짓 양성을 허용하는 공간 효율적 확률적 자료구조의 수학"
date: 2026-12-08
categories: [cs, computer-science]
tags: [bloom-filter, probabilistic, data-structure, hashing, false-positive, space-efficiency]
---

"이 URL을 사용자가 방문한 적이 있는가?" 같은 질문에 10억 개의 URL 목록을 해시셋으로 저장한다면 GB 단위의 메모리가 필요하다. 하지만 Bloom Filter를 사용하면 수백 MB 수준으로 줄일 수 있으며, 답이 "없다"라면 100% 확실하고, "있다"라면 아주 작은 확률로 틀릴 수 있다는 트레이드오프를 명시적으로 선택하는 것이다. 이처럼 **거짓 양성(false positive)** 을 허용하는 대신 공간을 대폭 절약하는 확률적 자료구조가 **Bloom Filter**이다.

## Bloom Filter란 무엇인가

Bloom Filter는 1970년 Burton Howard Bloom이 제안한 확률적 멤버십 자료구조이다. 비트 배열(bit array)과 여러 개의 해시 함수를 결합하여 집합(Set)의 멤버십 쿼리를 처리한다.

핵심 특성:
- **거짓 부정(False Negative)이 없다**: "원소가 없다"는 답은 항상 정확하다.
- **거짓 양성(False Positive)이 가능하다**: "원소가 있다"는 답은 틀릴 수 있다.
- **삭제가 불가능하다** (기본 Bloom Filter 기준): 비트를 0으로 되돌리면 다른 원소에 영향을 준다.
- **공간 효율이 뛰어나다**: 10억 개 항목을 1% 거짓 양성률로 저장할 때 약 1.14GB만 필요하다 (해시셋은 수 GB 필요).

## 왜 Bloom Filter가 필요한가

실제 시스템에서 Bloom Filter는 다음과 같은 문제를 해결한다:

**1. 데이터베이스 쿼리 최적화**
Cassandra, HBase, LevelDB 등의 LSM 트리 기반 DB는 각 SSTable에 Bloom Filter를 붙인다. 키 조회 시 먼저 Bloom Filter를 확인하여 "없음"이 확실한 SSTable의 디스크 I/O를 건너뛴다.

**2. 웹 캐시 / CDN**
새로운 URL 요청이 캐시에 있는지 빠르게 확인한다. 캐시 미스의 경우에만 원본 서버에 요청을 보낸다.

**3. 악성 URL 필터링**
Google Chrome의 Safe Browsing은 로컬에 Bloom Filter를 저장하여 의심스러운 URL인지 먼저 로컬에서 확인한다.

**4. 중복 제거**
크롤러가 이미 방문한 URL인지 확인할 때 사용한다.

## Bloom Filter의 수학적 분석

### 기본 구조

- `m`: 비트 배열의 크기
- `k`: 해시 함수의 수
- `n`: 삽입되는 원소의 수

### 거짓 양성률(False Positive Rate)

한 비트가 0으로 남아있을 확률: 원소 하나를 삽입할 때 특정 비트가 1이 될 확률은 `1/m`이다. `k`개의 해시로 `n`개의 원소를 삽입 후 특정 비트가 0일 확률은:

```
P(bit = 0) ≈ (1 - 1/m)^(kn) ≈ e^(-kn/m)
```

거짓 양성이 발생할 확률(모든 k개 비트가 1인 경우):

```
FPR ≈ (1 - e^(-kn/m))^k
```

### 최적 해시 함수 수

FPR을 최소화하는 k값:

```
k_optimal = (m/n) × ln(2) ≈ 0.693 × (m/n)
```

이때 FPR은:

```
FPR_min ≈ (1/2)^k = (0.6185)^(m/n)
```

### 실용적인 파라미터 선택

원소 수 `n`과 목표 FPR `p`가 주어졌을 때:

```
m = -n × ln(p) / (ln 2)²    # 비트 배열 크기
k = (m/n) × ln(2)             # 해시 함수 수
```

예: n=1,000,000, p=0.01 이면 m ≈ 9.585,000 bits (약 1.14 MB), k ≈ 7

## 실제 구현 예제

### 예제 1: 순수 Python 구현

```python
import math
import hashlib
from bitarray import bitarray

class BloomFilter:
    def __init__(self, capacity: int, false_positive_rate: float = 0.01):
        self.capacity = capacity
        self.fpr = false_positive_rate
        # 최적 비트 배열 크기와 해시 함수 수 계산
        self.m = self._optimal_m(capacity, false_positive_rate)
        self.k = self._optimal_k(self.m, capacity)
        self.bits = bitarray(self.m)
        self.bits.setall(0)
        self.count = 0

    @staticmethod
    def _optimal_m(n: int, p: float) -> int:
        return int(-n * math.log(p) / (math.log(2) ** 2))

    @staticmethod
    def _optimal_k(m: int, n: int) -> int:
        return max(1, round((m / n) * math.log(2)))

    def _hash_positions(self, item: str) -> list[int]:
        """k개의 독립적인 해시 위치를 반환 (double hashing 기법 사용)"""
        h1 = int(hashlib.md5(item.encode()).hexdigest(), 16)
        h2 = int(hashlib.sha1(item.encode()).hexdigest(), 16)
        return [(h1 + i * h2) % self.m for i in range(self.k)]

    def add(self, item: str) -> None:
        for pos in self._hash_positions(item):
            self.bits[pos] = 1
        self.count += 1

    def __contains__(self, item: str) -> bool:
        return all(self.bits[pos] for pos in self._hash_positions(item))

    def estimated_fpr(self) -> float:
        """현재 삽입 수 기반으로 실제 FPR 추정"""
        return (1 - math.exp(-self.k * self.count / self.m)) ** self.k

    def __repr__(self) -> str:
        return (
            f"BloomFilter(capacity={self.capacity}, "
            f"m={self.m} bits, k={self.k}, "
            f"count={self.count}, "
            f"estimated_fpr={self.estimated_fpr():.4%})"
        )


# 사용 예시
if __name__ == "__main__":
    bf = BloomFilter(capacity=1_000_000, false_positive_rate=0.01)
    
    urls = [f"https://example.com/page/{i}" for i in range(100_000)]
    for url in urls:
        bf.add(url)
    
    # 거짓 양성률 측정
    test_urls = [f"https://other.com/page/{i}" for i in range(10_000)]
    false_positives = sum(1 for url in test_urls if url in bf)
    print(f"실제 거짓 양성률: {false_positives / len(test_urls):.4%}")
    print(bf)
    
    # 확실한 멤버십 확인
    print(f"'https://example.com/page/0' in bf: {'https://example.com/page/0' in bf}")
    print(f"'https://never-added.com' in bf: {'https://never-added.com' in bf}")
```

### 예제 2: Counting Bloom Filter (삭제 지원)

기본 Bloom Filter는 삭제를 지원하지 않는다. 비트 대신 카운터를 사용하는 **Counting Bloom Filter**를 사용하면 삭제가 가능하지만, 공간을 더 사용한다.

```python
class CountingBloomFilter:
    """각 셀에 카운터를 저장하여 삭제를 지원하는 Bloom Filter"""
    
    def __init__(self, capacity: int, false_positive_rate: float = 0.01,
                 counter_bits: int = 4):
        self.capacity = capacity
        self.fpr = false_positive_rate
        self.m = BloomFilter._optimal_m(capacity, false_positive_rate)
        self.k = BloomFilter._optimal_k(self.m, capacity)
        self.counter_bits = counter_bits
        self.max_count = (1 << counter_bits) - 1  # 4비트: 최대 15
        self.counters = [0] * self.m
        self.count = 0

    def _hash_positions(self, item: str) -> list[int]:
        h1 = int(hashlib.md5(item.encode()).hexdigest(), 16)
        h2 = int(hashlib.sha1(item.encode()).hexdigest(), 16)
        return [(h1 + i * h2) % self.m for i in range(self.k)]

    def add(self, item: str) -> None:
        for pos in self._hash_positions(item):
            if self.counters[pos] < self.max_count:
                self.counters[pos] += 1
        self.count += 1

    def remove(self, item: str) -> bool:
        """원소 삭제. 원소가 없었다면 False 반환 (거짓 양성 위험 주의)"""
        positions = self._hash_positions(item)
        if not all(self.counters[pos] > 0 for pos in positions):
            return False  # Bloom Filter 상 존재하지 않음
        for pos in positions:
            self.counters[pos] -= 1
        self.count -= 1
        return True

    def __contains__(self, item: str) -> bool:
        return all(self.counters[pos] > 0 for pos in self._hash_positions(item))

    def memory_bytes(self) -> int:
        """사용 중인 메모리 크기 (대략)"""
        return self.m * self.counter_bits // 8


# 사용 예시
if __name__ == "__main__":
    cbf = CountingBloomFilter(capacity=100_000, false_positive_rate=0.001)
    
    items = {f"user:{i}" for i in range(10_000)}
    for item in items:
        cbf.add(item)
    
    # 삭제 테스트
    cbf.remove("user:42")
    print(f"'user:42' in cbf after remove: {'user:42' in cbf}")  # False
    print(f"'user:1000' in cbf: {'user:1000' in cbf}")           # True
    
    print(f"메모리 사용량: {cbf.memory_bytes():,} bytes "
          f"({cbf.memory_bytes() / 1024:.1f} KB)")
```

## Bloom Filter의 변형들

**Scalable Bloom Filter**
고정 크기를 미리 정하기 어려울 때 사용한다. 필터가 가득 차면 새 필터를 더 낮은 FPR로 생성하고 체이닝한다. 멤버십 확인 시 모든 필터를 순서대로 조회한다.

**Cuckoo Filter**
Cuckoo Hashing을 기반으로 한 변형으로, 삭제를 지원하면서도 공간 효율이 Bloom Filter보다 뛰어나다. 각 버킷에 작은 지문(fingerprint)을 저장한다.

**XOR Filter**
최근 제안된 변형으로, 고정된 집합에 대해 Bloom Filter보다 약 20% 더 적은 공간을 사용한다. 단, 불변(immutable) 집합에만 사용 가능하다.

## 실제 시스템에서의 사용

**LevelDB / RocksDB**
각 SSTable 파일에 Bloom Filter를 포함한다. 기본 `bits_per_key = 10`이며, 약 1%의 FPR을 가진다. 존재하지 않는 키에 대한 디스크 I/O를 95% 이상 줄인다.

**Apache Cassandra**
read-repair 쿼리 최적화에 사용한다. `bloom_filter_fp_chance` 설정으로 FPR을 조절할 수 있으며, 낮출수록 메모리를 더 많이 사용하지만 읽기 성능이 향상된다.

**Redis**
`RedisBloom` 모듈을 통해 `BF.ADD`, `BF.EXISTS` 등의 명령어로 Bloom Filter를 Redis 데이터 타입으로 사용할 수 있다.

## 주의사항과 팁

**해시 함수 선택**
- MurmurHash3, xxHash, FarmHash 등 비암호화 해시 함수를 사용한다. 암호화 해시(SHA-256 등)는 너무 느리다.
- Double hashing: `h(i) = h1 + i*h2`로 k개의 독립 해시를 시뮬레이션할 수 있다.
- Kirsch-Mitzenmacher 최적화: 실제로 k=2로도 k개 해시를 시뮬레이션할 수 있다.

**용량 계획**
- 삽입될 항목 수 `n`을 최대한 보수적으로 추정한다. 실제 항목이 capacity를 초과하면 FPR이 급격히 증가한다.
- 목표 FPR은 비즈니스 요구사항에 맞게 설정하되, 0.001% 이하로 낮추면 오히려 메모리 낭비일 수 있다.

**Bloom Filter는 보조 필터다**
- Bloom Filter만으로 "있다"를 최종 확정하지 않는다. 항상 원본 저장소에서 최종 확인이 필요하다.
- "없다"는 확정적이므로 불필요한 쿼리를 줄이는 용도로만 사용한다.

## 참고 자료

- [Bloom Filter - Wikipedia](https://en.wikipedia.org/wiki/Bloom_filter)
- [Redis Bloom Filter Documentation](https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/)
- [Network Applications of Bloom Filters (Broder & Mitzenmacher, 2004)](https://www.cs.toronto.edu/~noahfleming/BloomFiltersApplications.pdf)
- [Cuckoo Filter: Practically Better Than Bloom (CMU)](https://www.cs.cmu.edu/~dga/papers/cuckoo-conext2014.pdf)
