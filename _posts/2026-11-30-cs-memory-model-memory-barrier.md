---
layout: post
title: "메모리 모델과 메모리 배리어 완전 정복: CPU 명령어 재정렬과 멀티스레드 프로그래밍의 함정"
date: 2026-11-30
categories: [cs, computer-science]
tags: [memory-model, memory-barrier, cpu-reordering, multithreading, concurrency, java, cpp, volatile]
---

멀티스레드 프로그램을 작성할 때 `synchronized`나 `volatile` 같은 키워드를 쓰는 이유가 무엇인지 정확히 아는 개발자는 생각보다 많지 않습니다. 단순히 "동시성 문제를 막으려고"라고 답하기 쉽지만, 그 내부에는 **메모리 모델(Memory Model)**과 **메모리 배리어(Memory Barrier)**라는 훨씬 깊은 개념이 숨어 있습니다. 이 개념을 이해하지 못하면 멀티스레드 버그는 간헐적으로 발생하고, 재현조차 되지 않아 디버깅이 거의 불가능합니다.

## 왜 명령어가 재정렬되는가

현대 CPU와 컴파일러는 **단일 스레드에서 동일한 결과를 보장하는 범위 안에서** 명령어를 자유롭게 재정렬합니다. 목적은 성능 최적화입니다.

### 컴파일러 재정렬

컴파일러는 최적화 단계에서 불필요한 메모리 읽기/쓰기를 줄이거나, 레지스터를 더 효율적으로 사용하기 위해 명령어 순서를 바꿉니다.

```c
// 소스 코드
int x = 0, y = 0;
x = 1;
y = 2;
```

컴파일러는 이를 다음과 같이 재정렬할 수 있습니다:
```c
// 컴파일러가 생성한 코드 (순서 변경)
y = 2;
x = 1;
```

단일 스레드에서는 결과가 같지만, 다른 스레드가 `x`와 `y`를 관찰하면 중간 상태가 달라집니다.

### CPU 재정렬 (하드웨어 수준)

CPU도 명령어 파이프라인을 최적화하기 위해 메모리 접근 순서를 바꿉니다. 더 심각한 문제는 **쓰기 버퍼(Store Buffer)**와 **캐시 일관성(Cache Coherence)** 지연입니다. 한 CPU 코어가 메모리에 쓴 값이 다른 코어의 캐시에 즉시 반영되지 않을 수 있습니다.

Intel x86 아키텍처는 비교적 강한(strong) 메모리 모델을 갖고 있어 대부분의 재정렬을 허용하지 않지만, ARM이나 PowerPC 같은 아키텍처는 훨씬 약한(weak) 메모리 모델을 사용해 더 많은 재정렬을 허용합니다.

## 메모리 배리어란 무엇인가

**메모리 배리어(Memory Barrier)** 또는 **메모리 펜스(Memory Fence)**는 배리어 앞의 메모리 연산이 배리어 뒤의 연산보다 먼저 완료되도록 강제하는 하드웨어 또는 컴파일러 명령입니다.

배리어의 종류는 크게 네 가지입니다:

| 배리어 종류 | 설명 |
|------------|------|
| **LoadLoad** | 앞의 Load가 뒤의 Load보다 먼저 완료 |
| **StoreStore** | 앞의 Store가 뒤의 Store보다 먼저 완료 |
| **LoadStore** | 앞의 Load가 뒤의 Store보다 먼저 완료 |
| **StoreLoad** | 앞의 Store가 뒤의 Load보다 먼저 완료 (가장 비쌈) |

**StoreLoad 배리어**는 가장 강력하고 비용이 큰 배리어로, x86에서는 `MFENCE` 명령에 해당합니다.

## 코드 예제 1: Java 메모리 모델과 volatile

Java는 JVM 명세에 **Java Memory Model(JMM)**을 정의해 멀티스레드 프로그램의 가시성을 보장합니다.

```java
public class MemoryVisibilityExample {

    // volatile 없이는 다른 스레드에서 변경사항이 보이지 않을 수 있다
    private static boolean stopRequested = false;

    public static void demonstrateWithoutVolatile() throws InterruptedException {
        Thread backgroundThread = new Thread(() -> {
            int i = 0;
            // JVM은 이 루프를 다음처럼 최적화할 수 있다:
            // if (!stopRequested) { while (true) i++; }
            // 즉, stopRequested를 반복 확인하지 않아 무한루프가 될 수 있다
            while (!stopRequested) {
                i++;
            }
            System.out.println("백그라운드 스레드 종료, i=" + i);
        });

        backgroundThread.start();
        Thread.sleep(1000);
        stopRequested = true; // 이 쓰기가 backgroundThread에 보이지 않을 수 있다
        System.out.println("메인 스레드에서 stopRequested = true 설정");
    }

    // volatile 키워드는 두 가지를 보장한다:
    // 1. 가시성: 쓰기가 즉시 모든 스레드에 보인다
    // 2. 재정렬 금지: volatile 읽기/쓰기 주변 명령이 재정렬되지 않는다
    private static volatile boolean stopRequestedSafe = false;

    public static void demonstrateWithVolatile() throws InterruptedException {
        Thread backgroundThread = new Thread(() -> {
            int i = 0;
            while (!stopRequestedSafe) { // 항상 최신 값을 읽는다
                i++;
            }
            System.out.println("백그라운드 스레드 정상 종료, i=" + i);
        });

        backgroundThread.start();
        Thread.sleep(1000);
        stopRequestedSafe = true;
        System.out.println("메인 스레드에서 stopRequestedSafe = true 설정");
    }

    // Double-Checked Locking 패턴: volatile 없이는 깨진다
    private static volatile Singleton instance;

    static class Singleton {
        // 생성자가 무거운 초기화를 한다고 가정
        private final int value;

        Singleton() {
            this.value = computeHeavyValue();
        }

        private int computeHeavyValue() {
            return 42;
        }
    }

    // volatile이 없으면 instance 참조 할당과 객체 초기화 순서가 바뀔 수 있다
    // 다른 스레드가 초기화되지 않은 객체 참조를 볼 수 있다
    public static Singleton getInstance() {
        if (instance == null) {                    // 첫 번째 검사 (동기화 없음)
            synchronized (MemoryVisibilityExample.class) {
                if (instance == null) {            // 두 번째 검사 (동기화 있음)
                    instance = new Singleton();    // volatile이 필요한 이유
                }
            }
        }
        return instance;
    }

    public static void main(String[] args) throws InterruptedException {
        demonstrateWithVolatile();

        // happens-before 관계 예시
        // synchronized 블록은 모니터 해제(write) 전의 모든 쓰기가
        // 다음 모니터 획득(read) 이후에 가시적임을 보장한다
        final Object lock = new Object();
        int[] sharedData = {0};

        Thread writer = new Thread(() -> {
            synchronized (lock) {
                sharedData[0] = 100;  // 모니터 해제 전에 완료 보장
            }
        });

        Thread reader = new Thread(() -> {
            synchronized (lock) {
                System.out.println("읽은 값: " + sharedData[0]); // 항상 100 출력
            }
        });

        writer.start();
        writer.join();
        reader.start();
    }
}
```

volatile의 핵심은 **happens-before 관계**를 형성한다는 점입니다. `volatile` 변수에 쓰기를 하면, 그 이후의 모든 읽기는 반드시 그 쓰기를 볼 수 있습니다.

## 코드 예제 2: C++의 std::atomic과 메모리 순서(Memory Order)

C++11부터는 `std::atomic`과 명시적 메모리 순서 지정을 지원합니다.

```cpp
#include <atomic>
#include <thread>
#include <iostream>
#include <cassert>

// 메모리 순서의 종류
// memory_order_relaxed: 순서 보장 없음, 가시성만 보장 (가장 빠름)
// memory_order_acquire: 이후의 읽기/쓰기가 앞으로 이동 불가
// memory_order_release: 이전의 읽기/쓰기가 뒤로 이동 불가
// memory_order_seq_cst: 완전한 순서 보장 (가장 느리지만 안전, 기본값)

std::atomic<bool> ready{false};
std::atomic<int> data{0};

void producer() {
    // 1. 데이터 먼저 쓰기
    data.store(42, std::memory_order_relaxed);

    // 2. release 배리어: 위의 쓰기가 아래의 쓰기보다 먼저 완료됨을 보장
    //    consumer에서 acquire로 읽으면 data=42가 보임
    ready.store(true, std::memory_order_release);
}

void consumer() {
    // acquire 배리어: 아래의 읽기가 위의 읽기보다 먼저 실행되지 않음
    while (!ready.load(std::memory_order_acquire)) {
        std::this_thread::yield();
    }
    // ready=true를 acquire로 읽은 후에는
    // producer가 release 전에 쓴 data=42가 반드시 보임
    assert(data.load(std::memory_order_relaxed) == 42);
    std::cout << "데이터: " << data.load() << std::endl;
}

// 잘못된 예: relaxed로만 동기화하면 순서 보장 없음
void wrongProducer() {
    data.store(99, std::memory_order_relaxed);
    ready.store(true, std::memory_order_relaxed); // 순서 보장 없음!
}

// 명시적 fence 사용 예
void producerWithFence() {
    data.store(55, std::memory_order_relaxed);

    // 명시적 release fence: 이 fence 위의 쓰기가 fence 아래 쓰기보다 먼저 완료
    std::atomic_thread_fence(std::memory_order_release);

    ready.store(true, std::memory_order_relaxed);
}

void consumerWithFence() {
    while (!ready.load(std::memory_order_relaxed)) {
        std::this_thread::yield();
    }

    // 명시적 acquire fence
    std::atomic_thread_fence(std::memory_order_acquire);

    assert(data.load(std::memory_order_relaxed) == 55);
}

// seq_cst (기본값): 가장 강한 보장, 모든 스레드에서 동일한 순서로 관찰
std::atomic<int> x_seq{0}, y_seq{0};
std::atomic<int> rx{0}, ry{0};

void threadA() {
    x_seq.store(1);                           // seq_cst
    ry.store(y_seq.load());                   // seq_cst
}

void threadB() {
    y_seq.store(1);                           // seq_cst
    rx.store(x_seq.load());                   // seq_cst
}

// seq_cst 보장: threadA와 threadB가 동시에 실행되어도
// rx=0 && ry=0 (둘 다 상대방의 쓰기를 못 본 경우) 는 불가능
// release/acquire만 써도 이 케이스가 발생할 수 있음

int main() {
    // producer/consumer 예제
    std::thread prod(producer);
    std::thread cons(consumer);
    prod.join();
    cons.join();

    // seq_cst 예제
    std::thread ta(threadA);
    std::thread tb(threadB);
    ta.join();
    tb.join();

    // seq_cst 덕분에 rx.load() + ry.load() >= 1 항상 성립
    std::cout << "rx=" << rx.load() << " ry=" << ry.load() << std::endl;
    return 0;
}
```

## 메모리 모델 별 비교

| 플랫폼 | 메모리 모델 | 허용하는 재정렬 |
|--------|------------|----------------|
| x86/x86-64 | Total Store Order (TSO) | Store-Load만 허용 |
| ARM | Weak | Store-Load, Store-Store, Load-Load, Load-Store 모두 허용 |
| Java JMM | 명시적 happens-before | volatile/synchronized로 제어 |
| C++ | 명시적 memory_order | atomic으로 세밀하게 제어 |

## 주의사항과 실전 팁

**1. volatile ≠ atomic**: Java의 `volatile`은 가시성과 재정렬 방지를 보장하지만, 복합 연산(예: `i++`)의 원자성은 보장하지 않습니다. 카운터에는 `AtomicInteger`를 사용하세요.

**2. CPU 아키텍처 의존성**: x86에서 잘 동작하는 코드가 ARM에서는 버그가 될 수 있습니다. CI/CD에 ARM 환경을 포함시키거나, 항상 명시적 동기화 프리미티브를 사용하세요.

**3. 가장 약한 보장부터 시작**: C++에서 성능이 중요하다면 `relaxed`부터 시작하되, 정확성이 증명될 때만 더 약한 순서를 사용하세요. 의심스러우면 `seq_cst`(기본값)를 쓰세요.

**4. 락 없는 자료구조(Lock-Free)의 함정**: CAS(Compare-And-Swap)를 사용하는 락 없는 자료구조는 ABA 문제, 메모리 재사용 문제 등 메모리 모델과 깊이 연관된 복잡한 버그를 낳을 수 있습니다. 충분한 이해 없이는 사용을 피하세요.

**5. 테스트 도구 활용**: Java의 `jcstress`, C++의 `CDSChecker`, Linux의 `ThreadSanitizer(-fsanitize=thread)` 등 메모리 모델 버그를 탐지하는 도구를 활용하세요.

메모리 모델과 배리어는 하드웨어와 소프트웨어의 경계에 있는 복잡한 주제입니다. 하지만 한 번 이해하면 `synchronized`, `volatile`, `AtomicXxx`, `std::memory_order` 같은 도구의 존재 이유를 명확히 알게 되고, 더 견고한 멀티스레드 코드를 작성할 수 있습니다.

## 참고 자료
- [Linux 커널 메모리 배리어 문서](https://www.kernel.org/doc/Documentation/memory-barriers.txt)
- [Preshing on Programming: 메모리 배리어는 소스 컨트롤 연산과 같다](https://preshing.com/20120710/memory-barriers-are-like-source-control-operations)
- [Preshing on Programming: 컴파일 타임 메모리 순서](https://preshing.com/20120625/memory-ordering-at-compile-time)
- [Wikipedia: 메모리 배리어](https://en.wikipedia.org/wiki/Memory_barrier)
