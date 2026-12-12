---
layout: post
title: "Power of Two Choices: 두 번의 선택이 만드는 지수적 차이"
date: 2026-12-12
categories: [cs, computer-science]
tags: [hashing, load-balancing, power-of-two-choices, distributed-systems, probabilistic]
---

"무작위로 하나를 고르는 것"과 "두 개를 골라서 더 나은 쪽을 선택하는 것"의 차이가 얼마나 클까요? 직관적으로는 큰 차이가 없을 것 같지만, 실제로는 **지수적인 성능 차이**가 발생합니다. 이 놀라운 현상이 "Power of Two Choices (두 선택의 힘)" 알고리즘입니다. 1994년 Azar, Broder, Karlin, Upfal에 의해 이론이 정립된 이 기법은 오늘날 로드 밸런서, 분산 해시 테이블, 캐시 시스템에 광범위하게 사용됩니다.

## 공이 담긴 통 (Balls-into-Bins) 모델

알고리즘을 이해하기 위한 고전적인 모델입니다:

- **n개의 통(bin)**이 있습니다
- **n개의 공(ball)**을 하나씩 넣어야 합니다
- 각 공이 들어갈 통을 어떻게 선택하느냐에 따라 최종 최대 부하(max load)가 달라집니다

### 단일 선택 (Single Choice)

각 공을 완전히 무작위로 하나의 통에 넣으면:

- **기댓값 최대 부하**: Θ(log n / log log n) 개의 공이 가장 많이 쌓인 통에 들어감
- n = 1,000,000일 때 약 20개 공이 한 통에 집중됨

### 두 선택 (Power of Two Choices)

각 공에 대해 **두 개의 통을 무작위로 고르고, 더 적게 채워진 통에 넣으면**:

- **기댓값 최대 부하**: Θ(log log n) 개로 급감
- n = 1,000,000일 때 약 4개 공만 한 통에 집중됨

**단 하나의 추가 선택**으로 최대 부하가 `log n`에서 `log log n`으로 감소합니다. 이는 단순한 상수 배 개선이 아니라 **이중 로그(double logarithm)** 수준의 지수적 개선입니다.

```
n = 1,000,000 일 때:
  log₂(n)      ≈ 20   (단일 선택)
  log₂(log₂n)  ≈ 4.3  (두 선택)
  → 약 5배 차이
  
n = 10^12 일 때:
  log₂(n)      ≈ 40
  log₂(log₂n)  ≈ 5.3
  → 약 7.5배 차이 (n이 커질수록 격차 확대)
```

## 직접 시뮬레이션으로 확인하기

```python
import random
import math

def simulate(n: int, trials: int = 5) -> dict:
    results = {"single": [], "two_choice": [], "three_choice": []}

    for _ in range(trials):
        # --- 단일 선택 ---
        bins_1 = [0] * n
        for _ in range(n):
            bins_1[random.randint(0, n - 1)] += 1
        results["single"].append(max(bins_1))

        # --- 두 선택 ---
        bins_2 = [0] * n
        for _ in range(n):
            a, b = random.sample(range(n), 2)
            # 덜 채워진 쪽에 삽입
            if bins_2[a] <= bins_2[b]:
                bins_2[a] += 1
            else:
                bins_2[b] += 1
        results["two_choice"].append(max(bins_2))

        # --- 세 선택 (추가 비교) ---
        bins_3 = [0] * n
        for _ in range(n):
            a, b, c = random.sample(range(n), 3)
            idx = min([(bins_3[a], a), (bins_3[b], b), (bins_3[c], c)])[1]
            bins_3[idx] += 1
        results["three_choice"].append(max(bins_3))

    return {k: sum(v) / len(v) for k, v in results.items()}

n = 10000
stats = simulate(n, trials=5)
log_n = math.log2(n)
log_log_n = math.log2(math.log2(n))

print(f"n = {n}")
print(f"이론적 단일 선택 최대 부하: log n / log log n ≈ {log_n / log_log_n:.2f}")
print(f"이론적 두 선택 최대 부하:   log log n ≈ {log_log_n:.2f}")
print(f"\n실험 결과:")
print(f"  단일 선택 평균 최대 부하: {stats['single']:.1f}")
print(f"  두  선택 평균 최대 부하: {stats['two_choice']:.1f}")
print(f"  세  선택 평균 최대 부하: {stats['three_choice']:.1f}")
print(f"\n※ 세 선택 → 두 선택 대비 개선: 약 {(stats['two_choice']-stats['three_choice'])/stats['two_choice']*100:.0f}%")
print(f"※ 두 선택 → 단일 선택 대비 개선: 약 {(stats['single']-stats['two_choice'])/stats['single']*100:.0f}%")
```

**왜 세 선택은 두 선택 대비 작은 개선만 주는가?**
두 선택에서 세 선택으로 가면 최대 부하가 `log log n`에서 `log log log n`으로 줄지만, `log log n` 자체가 이미 매우 작은 수이기 때문에 실질적 차이가 미미합니다. **두 선택이 "최선의 절충점"**입니다.

## 실제 적용: 분산 로드 밸런서

Power of Two Choices는 Nginx, HAProxy, AWS ALB 등의 로드 밸런서에서 "최소 연결(Least Connections)" 알고리즘의 확장으로 사용됩니다.

```go
package main

import (
    "fmt"
    "math/rand"
    "sync"
    "sync/atomic"
)

type Server struct {
    ID          int
    Connections int64 // 원자적 연산을 위해 int64
}

type LoadBalancer struct {
    servers []*Server
    mu      sync.RWMutex
}

func NewLoadBalancer(count int) *LoadBalancer {
    servers := make([]*Server, count)
    for i := range servers {
        servers[i] = &Server{ID: i}
    }
    return &LoadBalancer{servers: servers}
}

// 단순 라운드 로빈 — O(1) but 불균등
func (lb *LoadBalancer) RoundRobin(reqNum int) *Server {
    return lb.servers[reqNum%len(lb.servers)]
}

// 완전 최소 연결 — O(n) 스캔 필요
func (lb *LoadBalancer) LeastConnections() *Server {
    lb.mu.RLock()
    defer lb.mu.RUnlock()

    var best *Server
    for _, s := range lb.servers {
        if best == nil || atomic.LoadInt64(&s.Connections) < atomic.LoadInt64(&best.Connections) {
            best = s
        }
    }
    return best
}

// Power of Two Choices — O(1), 균등 분산에 근접
func (lb *LoadBalancer) PowerOfTwoChoices() *Server {
    lb.mu.RLock()
    n := len(lb.servers)
    
    // 무작위로 두 서버 선택 (서로 다른 인덱스)
    idx1 := rand.Intn(n)
    idx2 := rand.Intn(n - 1)
    if idx2 >= idx1 {
        idx2++ // 중복 방지
    }
    
    s1 := lb.servers[idx1]
    s2 := lb.servers[idx2]
    lb.mu.RUnlock()

    // 연결 수가 적은 서버 선택
    if atomic.LoadInt64(&s1.Connections) <= atomic.LoadInt64(&s2.Connections) {
        return s1
    }
    return s2
}

func (lb *LoadBalancer) Connect(s *Server) {
    atomic.AddInt64(&s.Connections, 1)
}

func (lb *LoadBalancer) Disconnect(s *Server) {
    atomic.AddInt64(&s.Connections, -1)
}

func main() {
    lb := NewLoadBalancer(10)
    totalRequests := 100000

    for i := 0; i < totalRequests; i++ {
        s := lb.PowerOfTwoChoices()
        lb.Connect(s)
        // 실제로는 처리 후 Disconnect 호출
    }

    // 분산 결과 확인
    var maxConn, minConn int64 = 0, int64(^uint64(0) >> 1)
    for _, s := range lb.servers {
        c := atomic.LoadInt64(&s.Connections)
        if c > maxConn { maxConn = c }
        if c < minConn { minConn = c }
        fmt.Printf("Server %2d: %d connections\n", s.ID, c)
    }
    fmt.Printf("\n최대: %d, 최소: %d, 편차: %d\n",
        maxConn, minConn, maxConn-minConn)
}
```

## Two-Choice 해싱: 충돌 최소화

해시 테이블에서도 Power of Two Choices는 강력합니다. 각 키에 대해 두 개의 버킷 후보를 계산하고, 더 비어있는 버킷에 배치합니다.

```
h1(key) → bucket A
h2(key) → bucket B
배치: min(|A|, |B|) 쪽

검색: A와 B 모두 확인 (O(1) 보장)
```

이 방식은 Cuckoo Hashing과는 다릅니다. Cuckoo는 충돌 시 기존 항목을 쫓아내는 반면, Two-Choice는 삽입 시점에 더 나은 버킷을 선택합니다.

## 실전 응용 사례

| 시스템 | 적용 방식 |
|--------|-----------|
| Nginx upstream | `least_conn` + 2개 서버 비교 |
| AWS ALB | Least Outstanding Requests (Two-Choice 변형) |
| Memcached 클라이언트 | Two-Choice Ketama 해싱 |
| Go runtime | goroutine 스케줄러의 작업 큐 선택 |
| Envoy Proxy | Least Request 로드 밸런싱 |

## 주의사항

**1. 완전 무작위성이 필요합니다**
두 선택이 독립적이지 않거나 편향된 난수를 사용하면 이론적 보장이 무너집니다. 고품질 의사난수 생성기를 사용하세요.

**2. 연결 수의 원자적 읽기**
선택 시점과 연결 시점 사이에 다른 스레드가 같은 서버를 선택할 수 있습니다. 이 레이스 컨디션은 허용 오차 내에 있으나, 완전한 정확성이 필요하다면 락이 필요합니다.

**3. 서버 가중치가 다를 때**
모든 서버의 처리 능력이 동일하지 않다면 연결 수 대신 **가중 부하(weighted load)**를 비교해야 합니다. `load = connections / weight`로 비교하세요.

**4. 선택지가 세 개 이상은 불필요**
실험적으로도 이론적으로도 두 선택이 최고의 비용 대비 효과를 제공합니다. 세 선택 이상은 추가 오버헤드 대비 개선이 미미합니다.

Power of Two Choices는 "최선이 아닌 충분히 나은 선택"을 빠르게 하는 것이 얼마나 강력한지 보여줍니다. 단 하나의 추가 비교로 얻는 지수적 개선은 분산 시스템 설계에서 반드시 알아야 할 개념입니다.

## 참고 자료
- [Mitzenmacher - Power of Two Choices in Randomized Load Balancing](https://www.eecs.harvard.edu/~michaelm/postscripts/tpds2001.pdf)
- [Azar, Broder, Karlin, Upfal - Balanced Allocations (1994)](https://dl.acm.org/doi/10.1145/195058.195412)
- [Michael Mitzenmacher - Survey on Power of Two Choices](https://www.eecs.harvard.edu/~michaelm/postscripts/handbook2001.pdf)
