---
layout: post
title: "CPU 캐시 거짓 공유(False Sharing) 완전 정복: 멀티코어 프로그래밍의 숨겨진 성능 함정"
date: 2026-12-05
categories: [cs, computer-science]
tags: [cache, false-sharing, multicore, performance, concurrency, cpu, cache-coherence, MESI]
---

멀티코어 시스템에서 스레드를 추가할수록 성능이 오히려 나빠지는 경험을 한 적이 있는가? 락(lock)도 없고, 같은 변수를 공유하지도 않는데 두 스레드가 서로를 느리게 만드는 이상한 현상이 있다. 바로 **거짓 공유(False Sharing)**이다. 이 글에서는 CPU 캐시 아키텍처부터 출발해, 거짓 공유가 발생하는 근본 원인과 이를 탐지·제거하는 실전 기법까지 완전히 해부한다.

---

## 1. CPU 캐시 계층 구조와 캐시 라인

현대 CPU는 메인 메모리(DRAM)에 직접 접근하는 대신, 여러 계층의 캐시를 사용한다. 일반적인 구성은 다음과 같다.

| 캐시 레벨 | 용량 | 접근 지연 | 공유 범위 |
|----------|------|----------|----------|
| L1 캐시  | 32~64 KB | ~4 사이클 | 코어 전용 |
| L2 캐시  | 256 KB~1 MB | ~12 사이클 | 코어 전용 |
| L3 캐시  | 8~64 MB | ~40 사이클 | 모든 코어 공유 |
| DRAM     | GBs  | ~200 사이클 | 모든 코어 공유 |

CPU는 메모리를 바이트 단위가 아니라 **캐시 라인(Cache Line)** 단위로 읽고 쓴다. x86-64 계열에서 캐시 라인 크기는 **64바이트**이다. 단 하나의 int 변수(4바이트)를 읽어도 CPU는 그 주변 60바이트를 함께 캐시로 가져온다.

```
주소: 0x00  0x04  0x08  ...  0x3C  (총 64바이트 = 1 캐시 라인)
       [varA][varB][varC] ... [varP]
```

이 사실이 거짓 공유의 씨앗이다.

---

## 2. MESI 프로토콜: 캐시 일관성의 근간

멀티코어 환경에서 각 코어가 독립적인 L1 캐시를 가지면 같은 메모리 주소에 대해 서로 다른 값을 가질 위험이 있다. 이를 해결하기 위해 **캐시 일관성 프로토콜(Cache Coherence Protocol)**이 존재한다. 가장 널리 쓰이는 것이 MESI 프로토콜이다.

MESI는 각 캐시 라인에 4가지 상태를 부여한다.

- **M (Modified)**: 이 코어만 수정한 최신 데이터. 메인 메모리에는 아직 반영되지 않음.
- **E (Exclusive)**: 이 코어만 보유. 메인 메모리와 동일.
- **S (Shared)**: 여러 코어가 동일한 값을 보유 중. 읽기 전용.
- **I (Invalid)**: 무효. 다른 코어가 수정했으므로 사용 불가.

### 쓰기 시 발생하는 사건

코어 A가 캐시 라인에 쓰기를 시도하면:

1. 코어 A는 버스를 통해 **Invalidate** 메시지를 브로드캐스트한다.
2. 다른 모든 코어(B, C, D...)는 해당 캐시 라인을 **I(Invalid)** 상태로 변경한다.
3. 코어 A의 라인은 **M(Modified)** 상태가 된다.
4. 이후 코어 B가 그 라인을 읽으려 하면 캐시 미스 → L3 캐시 또는 메인 메모리에서 최신값을 다시 가져온다.

이것이 올바른 동작이다. 하지만 **같은 캐시 라인에 무관한 두 변수가 함께 존재할 때** 비극이 시작된다.

---

## 3. 거짓 공유: 같은 캐시 라인, 다른 변수

다음 상황을 상상해보자.

```
캐시 라인 (64바이트)
┌──────────────────────────────────────────────────┐
│ counterA (8바이트) │ counterB (8바이트) │ padding │
└──────────────────────────────────────────────────┘
```

- 스레드 1은 `counterA`만 계속 증가시킨다.
- 스레드 2는 `counterB`만 계속 증가시킨다.
- 두 변수는 논리적으로 완전히 독립적이다.

그러나 CPU 관점에서는 두 변수가 **같은 캐시 라인**에 위치한다. 스레드 1이 `counterA`를 수정하는 순간, MESI 프로토콜은 스레드 2가 보유한 캐시 라인 전체를 **무효화**한다. 스레드 2가 `counterB`를 쓰려 하면 캐시 미스가 발생하고, 메모리에서 라인을 다시 로드해야 한다. 같은 일이 반대 방향으로도 계속 일어난다.

이것이 **거짓 공유**다. 실제로 데이터를 공유하지 않는데, 같은 캐시 라인에 있다는 이유만으로 두 코어가 끊임없이 서로의 캐시를 무효화한다.

---

## 4. 실제 성능 영향 측정

### 코드 예제 1: 거짓 공유가 발생하는 경우 (C++)

```cpp
#include <iostream>
#include <thread>
#include <chrono>
#include <atomic>

// 거짓 공유 발생: 두 카운터가 같은 캐시 라인에 위치
struct BadCounters {
    long counterA = 0;  // 오프셋 0
    long counterB = 0;  // 오프셋 8 (같은 64바이트 캐시 라인!)
};

// 거짓 공유 없음: 각 카운터를 별도 캐시 라인에 위치
struct GoodCounters {
    alignas(64) long counterA = 0;  // 오프셋 0, 캐시 라인 경계 정렬
    alignas(64) long counterB = 0;  // 오프셋 64, 별도 캐시 라인
};

template<typename T>
long benchmark(T& counters, int iterations) {
    auto start = std::chrono::high_resolution_clock::now();

    std::thread t1([&]() {
        for (int i = 0; i < iterations; ++i)
            ++counters.counterA;
    });
    std::thread t2([&]() {
        for (int i = 0; i < iterations; ++i)
            ++counters.counterB;
    });

    t1.join();
    t2.join();

    auto end = std::chrono::high_resolution_clock::now();
    return std::chrono::duration_cast<std::chrono::milliseconds>(end - start).count();
}

int main() {
    const int N = 100'000'000;

    BadCounters bad;
    GoodCounters good;

    long badTime = benchmark(bad, N);
    long goodTime = benchmark(good, N);

    std::cout << "거짓 공유 있음: " << badTime << " ms\n";
    std::cout << "거짓 공유 없음: " << goodTime << " ms\n";
    std::cout << "속도 향상: " << (double)badTime / goodTime << "x\n";

    return 0;
}
// 전형적인 결과:
// 거짓 공유 있음: 1850 ms
// 거짓 공유 없음: 320 ms
// 속도 향상: ~5.8x
```

이 예제에서 `alignas(64)` 지시자는 각 변수를 64바이트 경계에 정렬하여 별도의 캐시 라인에 위치하도록 강제한다. 같은 로직인데 성능이 최대 10배까지 차이가 날 수 있다.

---

## 5. 거짓 공유가 자주 발생하는 패턴

### 5.1 스레드별 카운터 배열

```cpp
// 나쁜 예: 모든 스레드 카운터가 연속 메모리에 위치
int thread_counters[NUM_THREADS];  // 거짓 공유 발생!

// 좋은 예: 각 카운터를 캐시 라인 크기로 패딩
struct alignas(64) PaddedCounter {
    int value;
    // 나머지 60바이트는 패딩 (컴파일러가 자동 삽입)
};
PaddedCounter thread_counters[NUM_THREADS];  // 거짓 공유 없음
```

### 5.2 Java의 @Contended 어노테이션

```java
import sun.misc.Contended;

// 나쁜 예: HotSpot JVM이 같은 객체 필드들을 연속 배치
public class BadCounter {
    public volatile long counterA = 0;
    public volatile long counterB = 0;  // counterA와 같은 캐시 라인!
}

// 좋은 예: @Contended로 거짓 공유 방지 (JVM -XX:-RestrictContended 옵션 필요)
public class GoodCounter {
    @Contended
    public volatile long counterA = 0;

    @Contended
    public volatile long counterB = 0;
}

// 직접 패딩하는 방법 (portable)
public class ManualPaddedCounter {
    public volatile long counterA = 0;
    // 7개의 long으로 64바이트 채우기 (long 1개 = 8바이트)
    public long p1, p2, p3, p4, p5, p6, p7;

    public volatile long counterB = 0;
    public long q1, q2, q3, q4, q5, q6, q7;
}
```

JDK 8 이후 `java.util.concurrent.atomic.LongAdder`가 내부적으로 이 기법을 사용한다. 멀티스레드 카운터가 필요하다면 `AtomicLong` 대신 `LongAdder`를 쓰는 것이 좋다.

---

## 6. 거짓 공유 탐지 도구

### 6.1 Linux perf c2c

`perf c2c`(cache-to-cache)는 캐시 라인 경합을 직접 분석해주는 강력한 도구다.

```bash
# 프로그램 실행하며 캐시 충돌 데이터 수집
sudo perf c2c record -a ./my_program

# 결과 분석: 경합이 많은 캐시 라인 순으로 출력
sudo perf c2c report

# 출력 예시:
# =================================================
#       Shared Cache Line Distribution Pareto
# -------------------------------------------------
#       0 0x7f3a2b00  2048  1024   512  ...
# =================================================
# Hot Cache Lines:
# - Address: 0x601040  (my_bad_struct.counterA)
#   HITM (Hit in Modified): 98.3%  <-- 거짓 공유 지표
```

**HITM(Hit In Modified)** 비율이 높으면 거짓 공유를 강하게 의심해야 한다.

### 6.2 Intel VTune Profiler

VTune의 "Memory Access" 분석을 사용하면 캐시 라인 단위의 경합 정보를 시각적으로 확인할 수 있다. "False Sharing" 항목을 직접 보여주므로 직관적이다.

### 6.3 Valgrind cachegrind

```bash
valgrind --tool=cachegrind ./my_program
cg_annotate cachegrind.out.<pid>
```

캐시 미스율을 함수 단위로 분석할 수 있지만, 거짓 공유를 직접 구분해주지는 않는다.

---

## 7. 고급 최적화 기법

### 7.1 스레드 로컬 스토리지(TLS)

여러 스레드가 같은 전역 변수를 자주 읽고 쓴다면, 각 스레드가 로컬 복사본을 사용하고 주기적으로 집계하는 방법이 효과적이다.

```cpp
#include <thread>
#include <vector>

thread_local long local_counter = 0;  // 각 스레드만의 로컬 복사본
std::atomic<long> global_counter{0};

void worker(int iterations) {
    for (int i = 0; i < iterations; ++i)
        ++local_counter;  // 캐시 경합 없음

    // 작업 완료 후 한 번만 전역 집계
    global_counter.fetch_add(local_counter, std::memory_order_relaxed);
}
```

### 7.2 데이터 구조 재설계: AoS → SoA

멀티스레드 처리에서 AoS(Array of Structures)보다 SoA(Structure of Arrays)가 캐시 효율이 높은 경우가 많다.

```cpp
// AoS: 각 스레드가 서로 다른 필드를 건드릴 때 거짓 공유 발생
struct Particle {
    float x, y, z;    // 위치 (스레드 1이 업데이트)
    float vx, vy, vz; // 속도 (스레드 2가 업데이트)
};
Particle particles[N];  // 거짓 공유!

// SoA: 필드별로 메모리 분리
struct ParticleSystem {
    float x[N], y[N], z[N];    // 위치 배열 (스레드 1 전담)
    float vx[N], vy[N], vz[N]; // 속도 배열 (스레드 2 전담)
};  // 거짓 공유 없음, 추가로 SIMD 벡터화도 쉬워짐
```

### 7.3 Linux 커널의 __cacheline_aligned

리눅스 커널은 거짓 공유를 방지하기 위한 매크로를 제공한다.

```c
/* <linux/cache.h> */
#define __cacheline_aligned __attribute__((__aligned__(SMP_CACHE_BYTES)))

struct per_cpu_data {
    int writes;
    int reads;
} __cacheline_aligned;  // 각 CPU별 데이터가 별도 캐시 라인 사용
```

---

## 8. 주의사항과 트레이드오프

### 패딩의 비용

캐시 라인 패딩은 메모리 사용량을 늘린다. `PaddedCounter` 구조체가 `int` 하나를 위해 64바이트를 사용하면, 1,000개의 카운터 배열은 64KB를 차지한다. 많은 수의 객체에 무분별하게 패딩을 추가하면 오히려 캐시 압력이 증가할 수 있다.

### 과도한 최적화 경계

거짓 공유는 **여러 스레드가 같은 캐시 라인에 자주 쓸 때만** 성능 문제를 일으킨다. 읽기 전용 데이터는 MESI의 Shared 상태로 여러 코어가 공유하므로 문제없다. 프로파일링 없이 구조체 패딩을 남발하는 것은 금물이다.

### C++17 하드웨어 힌트

C++17은 플랫폼에 독립적인 방법을 제공한다.

```cpp
#include <new>  // std::hardware_destructive_interference_size

struct alignas(std::hardware_destructive_interference_size) AlignedCounter {
    int value = 0;
};
// MSVC, GCC, Clang 모두에서 올바른 정렬값을 자동 사용
```

---

## 9. 정리

거짓 공유는 코드만 보아서는 발견하기 극히 어렵다. 올바른 프로그램이 멀티코어에서 싱글코어보다 느릴 때 반드시 의심해야 할 항목이다.

| 단계 | 방법 |
|------|------|
| 탐지 | `perf c2c`로 HITM 비율이 높은 캐시 라인 확인 |
| 수정 | `alignas(64)`, `__cacheline_aligned`, 패딩으로 변수 분리 |
| 검증 | 벤치마크로 개선 효과 측정 |
| 고급 | TLS, SoA 패턴, `LongAdder` 활용 |

멀티코어 성능의 진정한 적은 락(lock) 경합만이 아니다. 보이지 않는 캐시 라인 경합이 더 큰 병목일 수 있다. `perf c2c`를 주기적으로 돌려보는 습관이 고성능 시스템을 만든다.

---

## 참고 자료
- [False Sharing - Wikipedia](https://en.wikipedia.org/wiki/False_sharing)
- [False Sharing - Linux Kernel Documentation](https://docs.kernel.org/6.7/kernel-hacking/false-sharing.html)
- [packet(7) Linux Manual Page](https://man7.org/linux/man-pages/man7/packet.7.html)
- [MESI Protocol - Computer Architecture Reference](https://www.kernel.org/doc/html/v6.5/kernel-hacking/false-sharing.html)
