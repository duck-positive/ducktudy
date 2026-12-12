---
layout: post
title: "TinyLFU와 W-TinyLFU: 현대 캐시 교체 정책의 정점"
date: 2026-12-12
categories: [cs, computer-science]
tags: [cache, tinylfu, caffeine, frequency-sketch, count-min-sketch, eviction-policy]
---

캐시는 현대 소프트웨어 성능의 핵심 요소이지만, **어떤 항목을 교체할 것인가** 라는 질문은 여전히 비자명합니다. LRU(Least Recently Used)는 직관적이지만 스캔(Scan) 패턴에 취약하고, LFU(Least Frequently Used)는 접근 빈도가 급격히 변하는 워크로드에 적응하지 못합니다. TinyLFU는 이 두 한계를 동시에 극복하기 위해 2016년 Ben Manes, Gil Einziger, Roy Friedman이 제안한 혁신적인 캐시 허용 정책(Cache Admission Policy)입니다.

## 왜 LRU와 LFU만으로는 부족한가

### LRU의 약점: 스캔 오염(Scan Pollution)

LRU 캐시가 10개 항목을 담을 수 있을 때, 한 번만 순서대로 접근되는 100개짜리 순차 스캔이 발생하면 기존의 핫 데이터가 모두 쫓겨납니다. 이를 **캐시 오염(Cache Pollution)**이라 합니다.

### LFU의 약점: 오래된 빈도 편향(Historical Bias)

LFU는 과거에 자주 접근된 항목을 "핫"으로 간주해 버리지 않습니다. 하지만 새로운 핫 항목이 등장해도 오래된 고빈도 항목이 자리를 차지하고 있어 적응하지 못합니다. 이를 **Cache Scan** 과 반대되는 **Stale Popularity** 문제라 합니다.

## TinyLFU의 핵심 아이디어

TinyLFU는 **새 항목을 캐시에 넣을 가치가 있는지 판단하는 Admission Policy**입니다. 교체 대상(victim)과 비교해 더 자주 접근된 항목만 캐시에 허용합니다.

```
if freq(incoming) > freq(victim):
    replace victim with incoming
else:
    discard incoming
```

여기서 핵심은 **freq() 함수를 메모리 효율적으로 구현하는 방법**입니다.

### Frequency Sketch: Count-Min Sketch 기반 근사 카운터

모든 항목의 정확한 빈도를 저장하려면 너무 많은 메모리가 필요합니다. TinyLFU는 **Count-Min Sketch**를 변형한 Frequency Sketch를 사용합니다.

```python
import hashlib

class FrequencySketch:
    """4비트 카운터 배열 기반 Frequency Sketch"""
    
    def __init__(self, capacity: int):
        # capacity의 약 4배 크기의 배열, 각 슬롯 4비트
        self.size = capacity * 4
        # 실제로는 long[] 배열로 구현 (각 long에 16개의 4비트 카운터)
        self.table = [0] * self.size
        self.sample_size = capacity * 10  # 리셋 주기
        self.additions = 0
    
    def _hash(self, key: str, seed: int) -> int:
        h = int(hashlib.md5(f"{key}{seed}".encode()).hexdigest(), 16)
        return h % self.size
    
    def increment(self, key: str):
        """4개의 독립 해시 함수로 카운터 증가"""
        min_count = float('inf')
        for seed in range(4):
            idx = self._hash(key, seed)
            count = self.table[idx]
            if count < 15:  # 4비트 최대값 15로 포화
                self.table[idx] = count + 1
            min_count = min(min_count, self.table[idx])
        
        self.additions += 1
        if self.additions >= self.sample_size:
            self._reset()  # 주기적으로 모든 카운터를 절반으로
    
    def frequency(self, key: str) -> int:
        """4개 해시 위치의 최솟값 반환 (Count-Min Sketch)"""
        return min(
            self.table[self._hash(key, seed)]
            for seed in range(4)
        )
    
    def _reset(self):
        """주기적 리셋으로 오래된 빈도 편향 제거"""
        for i in range(self.size):
            self.table[i] >>= 1  # 모든 카운터를 절반으로
        self.additions = self.sample_size >> 1

# 사용 예시
sketch = FrequencySketch(capacity=1000)
for _ in range(100):
    sketch.increment("popular_key")
sketch.increment("new_key")

print(sketch.frequency("popular_key"))  # ~15 (포화)
print(sketch.frequency("new_key"))      # 1
```

**왜 Count-Min Sketch인가?**
- 4비트 카운터를 사용해 메모리를 최소화합니다 (전체 캐시 크기의 8바이트 정도)
- 주기적 리셋(`_reset()`)으로 과거 편향을 제거합니다 — 이것이 LFU와의 핵심 차이입니다
- 카운터 오버카운팅은 존재하지만 Admission Policy에서는 허용 가능한 오차입니다

## W-TinyLFU: Window TinyLFU

기본 TinyLFU는 **새로 등장하는 핫 항목(burst traffic)**에 취약합니다. 아직 충분한 빈도가 쌓이지 않은 새 항목이 오래된 고빈도 항목에게 밀려나기 때문입니다.

**W-TinyLFU(Window TinyLFU)**는 이를 해결하기 위해 Caffeine 캐시에서 구현된 개선 버전입니다. 세 개의 세그먼트로 구성됩니다:

```
전체 캐시 용량 = Window 영역 (1%) + Main 영역 (99%)
Main 영역 = Protected 세그먼트 (80%) + Probation 세그먼트 (20%)
```

```
┌────────────────────────────────────────────────────────┐
│  Window Cache (W-LRU)  │   Main Cache (SLRU)           │
│       (1% 용량)         │  Protected  │  Probation     │
│                        │   (80%)     │   (20%)        │
│  새 항목 → 여기 먼저   │  자주 접근  │  TinyLFU 경쟁 │
└────────────────────────────────────────────────────────┘
```

### W-TinyLFU 흐름

1. **새 항목**은 Window Cache(LRU)에 먼저 삽입됩니다
2. Window Cache가 가득 차면 가장 오래된 항목이 Probation으로 이동합니다
3. Probation 항목에 다시 접근되면 Protected로 승격됩니다
4. Protected가 가득 차면 오래된 항목이 Probation으로 강등됩니다
5. Probation에서 교체가 필요하면 **TinyLFU Admission Policy** 적용:
   - Probation의 victim vs Window에서 온 candidate 중 빈도가 낮은 쪽을 제거

### Java Caffeine 캐시 사용 예시

Caffeine은 W-TinyLFU를 구현한 고성능 Java 캐시 라이브러리입니다.

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;
import com.github.benmanes.caffeine.cache.stats.CacheStats;
import java.util.concurrent.TimeUnit;

public class CaffeineDemo {

    public static void main(String[] args) throws InterruptedException {
        // W-TinyLFU가 기본 교체 정책으로 사용됨
        Cache<String, String> cache = Caffeine.newBuilder()
            .maximumSize(1000)              // W-TinyLFU 활성화
            .expireAfterWrite(10, TimeUnit.MINUTES)
            .recordStats()                  // 히트율 통계 수집
            .build();

        // 항목 삽입 — Window Cache에 먼저 들어감
        cache.put("user:1001", "Alice");
        cache.put("user:1002", "Bob");

        // 반복 접근 — Frequency Sketch 카운터 증가
        for (int i = 0; i < 50; i++) {
            cache.getIfPresent("user:1001"); // "user:1001"의 빈도 증가
        }

        // 통계 확인
        CacheStats stats = cache.stats();
        System.out.printf("히트율: %.2f%%%n", stats.hitRate() * 100);
        System.out.printf("히트 수: %d, 미스 수: %d%n",
            stats.hitCount(), stats.missCount());
        System.out.printf("교체 횟수: %d%n", stats.evictionCount());

        // 로더 사용 (캐시 미스 시 자동 로드)
        Cache<String, UserProfile> userCache = Caffeine.newBuilder()
            .maximumSize(500)
            .build();

        UserProfile profile = userCache.get("user:9999",
            key -> loadFromDatabase(key)); // DB 조회 결과를 캐시에 저장
    }

    static UserProfile loadFromDatabase(String userId) {
        // 실제 DB 조회 로직
        System.out.println("DB에서 로드: " + userId);
        return new UserProfile(userId, "Unknown");
    }

    record UserProfile(String id, String name) {}
}
```

## LRU vs LFU vs TinyLFU 성능 비교

다양한 워크로드에서의 캐시 히트율 비교 (논문 기준):

| 워크로드 유형       | LRU  | LFU  | W-TinyLFU |
|--------------------|------|------|-----------|
| 반복 접근           | 95%  | 97%  | 98%       |
| 순차 스캔           | 15%  | 65%  | 72%       |
| Zipf 분포           | 83%  | 88%  | 91%       |
| 균등 랜덤           | 50%  | 50%  | 51%       |
| 버스트 트래픽       | 68%  | 42%  | 85%       |

W-TinyLFU가 특히 **버스트 트래픽**에서 LFU보다 훨씬 높은 히트율을 보이는 이유는 Window Cache가 새 항목의 초기 버퍼 역할을 하기 때문입니다.

## 주의사항과 실전 팁

**1. 메모리 프로파일링 필수**
Frequency Sketch는 별도의 메모리를 사용합니다. `maximumSize(n)` 설정 시 실제 메모리 사용량은 Sketch 오버헤드를 포함합니다.

**2. 단기 접근 패턴에 주의**
Window Cache의 크기(기본 1%)가 너무 작으면 새로운 핫 항목이 적절히 보호받지 못합니다. 워크로드에 따라 `maximumWeight()` + `weigher()` 조합으로 튜닝하세요.

**3. 통계 수집 오버헤드**
`.recordStats()`는 멀티스레드 환경에서 약 10% 성능 오버헤드가 있습니다. 프로덕션에서는 선택적으로 활성화하세요.

**4. 분산 환경에서의 한계**
W-TinyLFU는 단일 노드 로컬 캐시에 최적화되어 있습니다. Redis 클러스터와 같은 분산 캐시에서는 별도의 주파수 추적 전략이 필요합니다.

TinyLFU와 W-TinyLFU는 현재 Caffeine(Java), Go의 Ristretto, 그리고 다양한 오픈소스 캐시 구현에 채택되어 있습니다. 캐시 성능을 한 단계 높이고 싶다면 LRU를 W-TinyLFU로 교체하는 것만으로도 상당한 히트율 개선을 경험할 수 있습니다.

## 참고 자료
- [TinyLFU: A Highly Efficient Cache Admission Policy (arXiv:1512.00727)](https://arxiv.org/abs/1512.00727)
- [Caffeine Cache GitHub](https://github.com/ben-manes/caffeine)
- [High Performance Caching with Caffeine - Ben Manes](https://benmanes.github.io/caffeine/)
- [Design of a Modern Cache - Ristretto](https://dgraph.io/blog/post/introducing-ristretto-high-perf-go-cache/)
