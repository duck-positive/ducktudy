---
layout: post
title: "캐시 스탬피드(Cache Stampede) 완전 정복: Thundering Herd를 XFetch 알고리즘으로 해결하는 법"
date: 2026-12-25
categories: [cs, computer-science]
tags: [cache-stampede, thundering-herd, dog-pile, xfetch, redis, cache, distributed-systems, concurrency]
---

트래픽이 높은 서비스를 운영하다 보면 갑자기 데이터베이스에 엄청난 쿼리가 몰리는 현상을 경험할 수 있다. 원인을 추적해보면 인기 있는 캐시 키가 만료된 순간 수백, 수천 개의 요청이 동시에 캐시 갱신을 시도했기 때문이다. 이것이 **캐시 스탬피드(Cache Stampede)** 혹은 **Thundering Herd(우레 떼) 문제**다.

---

## 캐시 스탬피드란 무엇인가?

```
정상 상태:
  요청 → 캐시 HIT → 즉시 응답
           ↑
       TTL 만료 전

스탬피드 발생:
  요청 1 → 캐시 MISS → DB 쿼리 ─────┐
  요청 2 → 캐시 MISS → DB 쿼리 ─────┤  동시에 N개의
  요청 3 → 캐시 MISS → DB 쿼리 ─────┤  백엔드 요청!
  ...    → 캐시 MISS → DB 쿼리 ─────┘
           ↑
       TTL 만료 직후
```

캐시 스탬피드의 조건:
1. **인기 있는 키**: 초당 수백~수천 요청이 몰리는 키
2. **TTL 만료**: 캐시 항목이 동시에 만료
3. **비용이 큰 갱신**: 캐시 갱신에 수십~수백 밀리초 소요

이 세 가지가 동시에 발생하면 평소 1초에 1번이면 충분했던 DB 쿼리가 1초에 1,000번으로 급증할 수 있다.

---

## 왜 이 문제가 위험한가?

### 연쇄 장애(Cascading Failure)

DB 과부하 → 응답 지연 → 타임아웃 증가 → 더 많은 재시도 → DB 완전 마비의 악순환이 발생한다. 단 하나의 인기 캐시 키가 만료되는 순간 전체 서비스가 다운될 수 있다.

### 측정하기 어려운 문제

스탬피드는 짧은 순간(수백 밀리초)에 발생하고 사라지므로 일반 모니터링으로는 포착하기 어렵다. 단발성 DB 스파이크처럼 보이지만 근본 원인은 캐시 만료 시점의 경쟁이다.

---

## 해결 방법 1: 뮤텍스 잠금 (Mutex Lock)

가장 직관적인 해결책은 "첫 번째 요청만 캐시를 갱신하고 나머지는 기다리게 한다"는 것이다.

```python
import redis
import time
import threading

r = redis.Redis()

def get_with_lock(key: str, ttl: int, compute_fn):
    # 1. 캐시 확인
    value = r.get(key)
    if value:
        return value.decode()
    
    lock_key = f"lock:{key}"
    lock_acquired = r.set(lock_key, "1", nx=True, ex=5)  # NX: 없을 때만 SET
    
    if lock_acquired:
        try:
            # 2. 잠금 획득: 실제 계산 수행
            result = compute_fn()
            r.setex(key, ttl, result)
            return result
        finally:
            r.delete(lock_key)
    else:
        # 3. 잠금 실패: 대기 후 재시도 (또는 stale 값 반환)
        time.sleep(0.05)  # 50ms 대기
        value = r.get(key)
        if value:
            return value.decode()
        return get_with_lock(key, ttl, compute_fn)  # 재귀 재시도


# 사용 예시
def expensive_db_query():
    time.sleep(0.1)  # DB 쿼리 시뮬레이션
    return "heavy_result_data"

result = get_with_lock("popular_key", 60, expensive_db_query)
```

**장점**: 구현이 간단하고 DB 쿼리 중복 100% 차단

**단점**:
- 대기 중인 요청들의 지연 시간 증가
- 잠금 보유자가 실패하면 모든 대기 요청이 타임아웃
- Redis 클러스터에서 잠금 구현이 복잡해짐 (Redlock 필요)

---

## 해결 방법 2: TTL 지터 (Jitter)

여러 캐시 키가 동시에 만료되는 문제는 TTL에 무작위 편차를 추가해서 해결할 수 있다.

```python
import random

BASE_TTL = 3600  # 1시간

def set_cache_with_jitter(key: str, value: str):
    # ±10% 범위의 무작위 TTL
    jitter = random.randint(-BASE_TTL // 10, BASE_TTL // 10)
    actual_ttl = BASE_TTL + jitter
    r.setex(key, actual_ttl, value)
```

**한계**: 단일 인기 키에는 효과 없음. 100만 개의 키가 동시에 만료되는 문제를 분산시키는 데만 유효하다.

---

## 해결 방법 3: Logical TTL 분리

물리적 TTL(Redis 실제 만료)보다 짧은 논리적 TTL(애플리케이션 수준 만료)을 별도로 관리한다.

```python
import json
import time

def set_with_logical_ttl(key: str, value: str, logical_ttl: int):
    payload = json.dumps({
        "value": value,
        "expires_at": time.time() + logical_ttl
    })
    # 물리적 TTL은 논리적 TTL의 2배
    r.setex(key, logical_ttl * 2, payload)

def get_with_logical_ttl(key: str, compute_fn, logical_ttl: int):
    raw = r.get(key)
    
    if raw:
        data = json.loads(raw)
        if time.time() < data["expires_at"]:
            return data["value"]  # 아직 유효
        else:
            # 논리적으로는 만료되었지만 stale 값 즉시 반환
            # 백그라운드에서 비동기 갱신 (별도 구현 필요)
            threading.Thread(
                target=lambda: refresh_cache(key, compute_fn, logical_ttl),
                daemon=True
            ).start()
            return data["value"]  # stale이지만 즉시 응답
    
    return refresh_cache(key, compute_fn, logical_ttl)
```

---

## 해결 방법 4: XFetch (확률적 조기 만료)

가장 우아한 해결책은 2015년 Vattani, Rabitti, Perego의 논문 "Optimal Probabilistic Cache Stampede Prevention" (VLDB 2015)에서 제안된 **XFetch 알고리즘**이다.

### 핵심 아이디어

> "만료 시간이 가까워질수록 갱신할 확률을 높이되, 각 요청이 독립적으로 결정하게 한다."

한 번에 모든 요청이 만료를 "발견"하는 대신, 각 요청이 독립적으로 조기 갱신 여부를 결정한다. 만료까지 시간이 많이 남아 있을 때는 갱신 확률이 낮고, 만료가 임박할수록 확률이 높아진다.

### XFetch 공식

```
조기 갱신 여부 = -delta × beta × ln(rand()) >= ttl_remaining
```

- `delta`: 캐시 갱신에 걸린 시간 (초)
- `beta`: 가중치 (보통 1.0, 클수록 더 조기에 갱신)
- `rand()`: [0, 1) 균등 분포 난수
- `ttl_remaining`: 현재 남은 TTL

### Python 구현

```python
import redis
import time
import math
import random
import json

r = redis.Redis()

def xfetch_set(key: str, value: str, ttl: int, delta: float = 0.0):
    """XFetch용 캐시 저장: value, 만료시각, 계산 시간을 함께 저장"""
    payload = json.dumps({
        "value": value,
        "expires_at": time.time() + ttl,
        "delta": delta
    })
    # 물리적 TTL은 약간 더 길게 설정
    r.setex(key, int(ttl * 1.1) + 1, payload)

def xfetch_get(key: str, compute_fn, ttl: int, beta: float = 1.0):
    """
    XFetch 알고리즘으로 캐시에서 값을 가져온다.
    만료가 임박하면 확률적으로 조기 갱신한다.
    """
    raw = r.get(key)
    
    if raw:
        data = json.loads(raw)
        expires_at = data["expires_at"]
        delta = data["delta"]
        
        # XFetch 판단: -delta * beta * ln(rand()) >= ttl_remaining
        ttl_remaining = expires_at - time.time()
        early_recompute = -delta * beta * math.log(random.random())
        
        if ttl_remaining > early_recompute:
            # 아직 갱신 불필요
            return data["value"]
        # else: 조기 갱신 결정 (fall through)
    
    # 캐시 미스 or 조기 갱신: 실제 계산
    start = time.time()
    value = compute_fn()
    delta = time.time() - start
    
    xfetch_set(key, value, ttl, delta)
    return value


# === 테스트 ===
def simulate_db_query():
    """DB 쿼리 시뮬레이션"""
    time.sleep(0.1)  # 100ms 소요
    return f"result_{int(time.time())}"

# 100개의 동시 요청 시뮬레이션
import concurrent.futures

def make_request(i):
    return xfetch_get("hot_key", simulate_db_query, ttl=60, beta=1.0)

with concurrent.futures.ThreadPoolExecutor(max_workers=100) as executor:
    futures = [executor.submit(make_request, i) for i in range(100)]
    results = [f.result() for f in futures]

# 대부분의 요청이 같은 캐시된 값을 반환
unique_results = set(results)
print(f"Unique results: {len(unique_results)}")  # 보통 1~2개
```

### XFetch의 동작 원리 시각화

```
TTL 60초인 캐시 항목의 조기 갱신 확률 (delta=0.1초, beta=1.0):

남은 TTL | 조기 갱신 확률
60초     | ~0.17%   (거의 0)
30초     | ~0.33%
10초     | ~1.0%
5초      | ~2.0%
2초      | ~4.9%
0.5초    | ~18.1%  (높음!)

→ 만료가 가까울수록 여러 요청 중 하나가 조기 갱신을 수행
  나머지는 아직 유효한 캐시 값을 계속 사용
```

---

## 해결 방법 5: Go의 singleflight 패턴

Go 표준 라이브러리의 `golang.org/x/sync/singleflight`는 동일한 키에 대한 중복 호출을 하나로 합친다.

```go
package main

import (
    "fmt"
    "sync"
    "time"
    "golang.org/x/sync/singleflight"
)

var (
    sg    singleflight.Group
    cache sync.Map
)

func getFromCache(key string) (string, error) {
    // singleflight: 동일 키에 대한 동시 요청을 하나로 합침
    result, err, shared := sg.Do(key, func() (interface{}, error) {
        // 이 함수는 동시에 오직 1번만 실행됨
        fmt.Printf("Cache MISS for %s, fetching from DB...\n", key)
        time.Sleep(100 * time.Millisecond)  // DB 쿼리 시뮬레이션
        
        value := fmt.Sprintf("value_for_%s", key)
        cache.Store(key, value)
        return value, nil
    })
    
    if err != nil {
        return "", err
    }
    
    if shared {
        fmt.Printf("Request for %s was deduplicated\n", key)
    }
    return result.(string), nil
}

func main() {
    var wg sync.WaitGroup
    
    // 10개의 동시 요청
    for i := 0; i < 10; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            val, _ := getFromCache("popular_key")
            fmt.Printf("Goroutine %d got: %s\n", id, val)
        }(i)
    }
    
    wg.Wait()
    // "Cache MISS for popular_key, fetching from DB..."는 단 1번만 출력
}
```

`singleflight`는 XFetch와 달리 실행 중인 갱신이 완료될 때까지 대기자들을 모아뒀다가 결과를 한 번에 돌려준다. Redis 잠금 없이도 동일한 효과를 얻을 수 있어 단일 서버 환경에 적합하다.

---

## 전략 비교

| 전략 | 중복 방지 | 지연 | 복잡도 | 적합한 환경 |
|------|-----------|------|--------|-------------|
| 뮤텍스 잠금 | 완벽 | 높음 (대기) | 중간 | 갱신 비용이 큰 경우 |
| TTL 지터 | 부분적 | 없음 | 낮음 | 다수 키 동시 만료 |
| Logical TTL | 중간 | 없음 (stale) | 중간 | 약간의 stale 허용 |
| XFetch | 부분적 | 없음 | 낮음 | 최고 적합 (범용) |
| singleflight | 완벽 | 낮음 | 낮음 | 단일 프로세스 |

---

## 실전 권고사항

1. **기본값으로 XFetch + singleflight 조합** 사용: XFetch가 조기 갱신을 처리하고, singleflight가 순간 중복을 제거한다.
2. **beta 값 튜닝**: 갱신 비용이 클수록 beta를 높여 더 조기에 갱신하도록 설정한다.
3. **Stale-while-revalidate**: 갱신 중에도 이전 값을 계속 서빙해 p99 지연 시간을 안정적으로 유지한다.
4. **캐시 워밍(Cache Warming)**: 배포 직후나 Redis 재시작 시 미리 인기 키를 채운다.

캐시 스탬피드는 "캐시가 있으면 빠르다"는 기본 가정이 무너지는 순간 발생한다. XFetch 같은 확률적 접근법은 잠금 없이도 대부분의 스탬피드를 방지할 수 있어 고성능 캐시 시스템의 핵심 기법으로 자리잡았다.

## 참고 자료

- [Wikipedia - Cache stampede](https://en.wikipedia.org/wiki/Cache_stampede)
- [Redis 공식 블로그 - How to Tame the Thundering Herd Problem](https://redis.io/blog/how-to-tame-the-thundering-herd-problem)
- [Upstash - Thundering Herd Problem](https://upstash.com/kb/thundering-herd-problem-cache-stampede)
- [OneUptime - How to Handle Cache Stampede in Redis](https://oneuptime.com/blog/post/2026-01-21-redis-cache-stampede/)
