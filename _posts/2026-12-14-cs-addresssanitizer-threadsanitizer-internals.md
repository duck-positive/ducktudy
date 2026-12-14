---
layout: post
title: "AddressSanitizer & ThreadSanitizer 내부 구조: 메모리·경쟁 버그 탐지의 원리"
date: 2026-12-14
categories: [cs, computer-science]
tags: [sanitizer, asan, tsan, debugging, memory-safety, concurrency, llvm, gcc]
---

## Sanitizer란?

**Sanitizer**는 컴파일러 계측(instrumentation)을 통해 프로그램 실행 중 메모리 오류, 데이터 경쟁(data race), 정의되지 않은 동작 등의 버그를 실시간으로 탐지하는 동적 분석 도구입니다. LLVM/Clang과 GCC 모두 지원하며, `-fsanitize=address`, `-fsanitize=thread` 플래그로 활성화합니다.

대표적인 Sanitizer 종류:
- **ASan (AddressSanitizer)**: 힙/스택/글로벌 메모리 오류 탐지
- **TSan (ThreadSanitizer)**: 데이터 경쟁 탐지
- **MSan (MemorySanitizer)**: 초기화되지 않은 메모리 읽기 탐지
- **UBSan (UndefinedBehaviorSanitizer)**: 정수 오버플로, null 역참조 등 UB 탐지
- **LSan (LeakSanitizer)**: 메모리 누수 탐지

---

## AddressSanitizer (ASan) 내부 구조

### 왜 필요한가?

버퍼 오버플로(Buffer Overflow), 힙 사용 후 해제(Use-After-Free), 스택 메모리 반환 후 접근(Stack Use-After-Return) 등의 메모리 오류는 프로그램이 즉시 충돌하지 않을 수 있어 발견이 매우 어렵습니다. Valgrind의 Memcheck도 비슷한 역할을 하지만 ASan은 **5-10배** 빠른 성능 오버헤드(실행 속도 2배 감소, 메모리 사용량 2배 증가)를 제공합니다.

### 섀도 메모리(Shadow Memory)

ASan의 핵심 아이디어는 **섀도 메모리**입니다. 애플리케이션 메모리의 모든 8바이트를 1바이트의 섀도 값으로 추적합니다.

```
애플리케이션 주소 공간:
  0x000000000000 ~ 0x7FFFFFFFFFFF  (64TB, 사용자 공간)

ASan 섀도 메모리 매핑:
  Shadow = (AppAddr >> 3) + ShadowOffset

  ShadowOffset은 플랫폼별로 다름:
    Linux x86_64:  0x7FFF8000
    macOS:         0x100000000
```

#### 섀도 바이트 의미

| 섀도 값 | 의미 |
|---------|------|
| 0x00 | 8바이트 모두 접근 가능 |
| 0x01-0x07 | 하위 N바이트만 접근 가능 |
| 0xFA | 힙 레드존(redzone) — 접근 금지 |
| 0xFB | 힙 사용 후 해제 영역 |
| 0xF1 | 스택 레드존 |
| 0xF2 | 스택 하위 레드존 |
| 0xF3 | 스택 상위 레드존 |
| 0xF8 | 글로벌 레드존 |

### 컴파일러 계측

ASan은 컴파일 시 모든 메모리 접근 명령어 앞에 섀도 메모리 검사 코드를 삽입합니다.

```c
// 원본 코드
*ptr = 42;

// ASan 계측 후 (의사코드)
shadow = (ptr >> 3) + shadow_offset;
if (*shadow != 0) {
    // 접근 크기(여기서는 1바이트)에 따라 추가 검사
    if (*shadow < 0 || (ptr & 7) >= *shadow) {
        __asan_report_error(ptr, is_write, size);
    }
}
*ptr = 42;
```

8바이트 접근은 단일 로드와 비교로 처리되어 오버헤드가 최소화됩니다.

### 레드존(Redzone)

ASan 런타임은 힙 할당 시 실제 요청 크기 양쪽에 **레드존**을 추가합니다.

```
malloc(100) 호출 시 실제 메모리 레이아웃:
  [레드존 32B] [사용자 데이터 100B] [패딩+레드존 28+32B]
       ↑              ↑                      ↑
   섀도=0xFA      섀도=0x00/0x04          섀도=0xFA

free(ptr) 이후:
  전체 영역의 섀도 → 0xFD (use-after-free 탐지)
```

---

## 실제 구현 예제 1: ASan으로 메모리 버그 탐지 (C)

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// === 버그 1: 힙 버퍼 오버플로 ===
void heap_overflow_demo(void) {
    char *buf = malloc(10);
    buf[10] = 'X';  // 1바이트 오버플로 — ASan이 탐지
    free(buf);
}

// === 버그 2: Use-After-Free ===
void use_after_free_demo(void) {
    int *p = malloc(sizeof(int));
    *p = 42;
    free(p);
    printf("%d\n", *p);  // UAF — ASan이 탐지
}

// === 버그 3: 스택 오버플로 ===
void stack_overflow_demo(void) {
    char arr[10];
    arr[20] = 'X';  // 스택 오버플로 — ASan이 탐지
}

// === 올바른 메모리 사용 ===
void correct_usage(void) {
    char *buf = malloc(16);
    if (!buf) return;
    memset(buf, 0, 16);
    buf[15] = '\0';
    strncpy(buf, "hello", 15);
    printf("결과: %s\n", buf);
    free(buf);
}

int main(int argc, char **argv) {
    if (argc < 2) {
        printf("사용법: %s [1|2|3|ok]\n", argv[0]);
        printf("  1: 힙 오버플로\n  2: UAF\n  3: 스택 오버플로\n  ok: 정상\n");
        return 1;
    }

    switch (argv[1][0]) {
        case '1': heap_overflow_demo();   break;
        case '2': use_after_free_demo();  break;
        case '3': stack_overflow_demo();  break;
        default:  correct_usage();        break;
    }
    return 0;
}
```

**빌드 및 실행:**
```bash
# ASan 활성화 빌드 (GCC 또는 Clang)
gcc -fsanitize=address -fno-omit-frame-pointer -g -O1 \
    -o asan_demo asan_demo.c

# 힙 오버플로 탐지
./asan_demo 1
# ==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x...
# WRITE of size 1 at 0x... thread T0
# #0 heap_overflow_demo asan_demo.c:9

# UAF 탐지
./asan_demo 2
# ==ERROR: AddressSanitizer: heap-use-after-free on address 0x...
# READ of size 4 at 0x... thread T0

# 환경변수로 옵션 제어
ASAN_OPTIONS=detect_leaks=1:verbosity=1 ./asan_demo ok
```

**ASan 주요 환경 변수:**
```bash
ASAN_OPTIONS=\
  detect_leaks=1:\          # 메모리 누수 감지 (LSan 통합)
  quarantine_size_mb=64:\   # UAF 감지용 격리 풀 크기
  redzone=64:\              # 레드존 크기 (바이트)
  print_stats=1:\           # 종료 시 통계 출력
  abort_on_error=1          # 오류 시 즉시 abort
```

---

## ThreadSanitizer (TSan) 내부 구조

### 왜 필요한가?

데이터 경쟁(Data Race)은 두 스레드가 동기화 없이 같은 메모리 위치에 접근하고 그 중 하나 이상이 쓰기일 때 발생합니다. 멀티코어 환경에서 타이밍에 따라 재현이 불가능하여 가장 디버깅이 어려운 버그 유형 중 하나입니다.

### 섀도 메모리 구조

TSan은 각 메모리 위치에 대해 여러 개의 **접근 레코드(Access Record)**를 섀도 메모리에 저장합니다.

```
애플리케이션 메모리 1바이트당 TSan 섀도 (64바이트):
  ┌─────────────────────────────────────────────────────────────────┐
  │  접근 레코드 1 (16B) │ 접근 레코드 2 (16B) │ ... │ 레코드 4   │
  └─────────────────────────────────────────────────────────────────┘

각 접근 레코드 (16바이트):
  - Thread ID (10 bits)
  - Is Write (1 bit)
  - Size (3 bits: 1/2/4/8바이트)
  - Epoch / 논리적 시간 (40 bits) ← 벡터 클록 대신 사용
  - PC (Program Counter, 나머지 bits)
```

### Epoch와 Happens-Before

TSan은 완전한 벡터 클록 대신 **Epoch** 최적화를 사용합니다.

```
스레드별 클록: thread_clock[tid] = epoch

Acquire/Release 시맨틱:
  - mutex_lock():   현재 스레드가 mutex의 클록 Acquire
  - mutex_unlock(): mutex에 현재 스레드 클록 Release
  - thread_join():  부모 스레드가 자식 스레드 클록 Acquire

데이터 경쟁 감지:
  메모리 위치 M의 이전 쓰기 접근 레코드: (tid=T1, epoch=E1)
  현재 읽기/쓰기 접근: (tid=T2, epoch=E2)

  두 접근 간 happens-before 관계가 없으면 → 데이터 경쟁!
  happens-before 조건: thread_clock[T2][T1] >= E1
```

### 컴파일러 계측

TSan은 모든 메모리 읽기/쓰기에 함수 호출을 삽입합니다. ASan보다 오버헤드가 더 큽니다(5-20배 느림, 5-10배 메모리 증가).

```c
// 원본 코드
x = 42;

// TSan 계측 후
__tsan_write4(&x);  // 4바이트 쓰기 기록
x = 42;

// 원본 코드
int v = x;

// TSan 계측 후
__tsan_read4(&x);   // 4바이트 읽기 기록
int v = x;
```

---

## 실제 구현 예제 2: TSan으로 데이터 경쟁 탐지 (C++)

```cpp
#include <iostream>
#include <thread>
#include <vector>
#include <mutex>
#include <atomic>

// === 버그: 뮤텍스 없는 카운터 증가 ===
static int unsafe_counter = 0;

void unsafe_increment(int iterations) {
    for (int i = 0; i < iterations; i++) {
        unsafe_counter++;  // 데이터 경쟁! TSan이 탐지
    }
}

// === 올바른 방법 1: mutex ===
static int mutex_counter = 0;
static std::mutex mtx;

void mutex_increment(int iterations) {
    for (int i = 0; i < iterations; i++) {
        std::lock_guard<std::mutex> lock(mtx);
        mutex_counter++;
    }
}

// === 올바른 방법 2: atomic ===
static std::atomic<int> atomic_counter{0};

void atomic_increment(int iterations) {
    for (int i = 0; i < iterations; i++) {
        atomic_counter.fetch_add(1, std::memory_order_relaxed);
    }
}

// === 더 미묘한 경쟁: Double-Checked Locking 안티패턴 ===
static bool initialized = false;
static int resource = 0;
static std::mutex init_mtx;

// 잘못된 구현 (TSan이 경쟁 탐지)
int get_resource_bad() {
    if (!initialized) {              // <-- 경쟁 (read without lock)
        std::lock_guard<std::mutex> lock(init_mtx);
        if (!initialized) {
            resource = 42;
            initialized = true;      // <-- 경쟁 (write without outer lock)
        }
    }
    return resource;
}

// 올바른 구현 (atomic + acquire/release)
static std::atomic<bool> init_flag{false};
static int safe_resource = 0;
static std::once_flag once;

int get_resource_good() {
    std::call_once(once, []() {
        safe_resource = 42;
    });
    return safe_resource;
}

template<typename Fn>
void run_threads(int num_threads, int iters, Fn fn) {
    std::vector<std::thread> threads;
    for (int i = 0; i < num_threads; i++) {
        threads.emplace_back(fn, iters);
    }
    for (auto& t : threads) t.join();
}

int main() {
    const int NUM_THREADS = 4;
    const int ITERS = 10000;

    std::cout << "=== ThreadSanitizer 데이터 경쟁 탐지 데모 ===\n\n";

    // 1. 경쟁 있는 카운터 (TSan이 경쟁 보고)
    std::cout << "[테스트 1] 경쟁 있는 카운터\n";
    // 경고: TSan 없이 실행하면 결과가 비결정적
    // TSan 활성화 시: WARNING: ThreadSanitizer: data race

    // 2. mutex 보호
    std::cout << "[테스트 2] mutex 보호된 카운터\n";
    run_threads(NUM_THREADS, ITERS, mutex_increment);
    std::cout << "  예상: " << (NUM_THREADS * ITERS)
              << ", 실제: " << mutex_counter << "\n";

    // 3. atomic
    std::cout << "[테스트 3] atomic 카운터\n";
    run_threads(NUM_THREADS, ITERS, atomic_increment);
    std::cout << "  예상: " << (NUM_THREADS * ITERS)
              << ", 실제: " << atomic_counter.load() << "\n";

    // 4. call_once
    std::cout << "[테스트 4] call_once 초기화\n";
    std::vector<std::thread> init_threads;
    for (int i = 0; i < NUM_THREADS; i++) {
        init_threads.emplace_back([]() {
            std::cout << "  리소스: " << get_resource_good() << "\n";
        });
    }
    for (auto& t : init_threads) t.join();

    return 0;
}
```

**빌드 및 실행:**
```bash
# TSan 활성화 빌드
g++ -fsanitize=thread -fno-omit-frame-pointer -g -O1 \
    -std=c++17 -o tsan_demo tsan_demo.cpp

# 실행 시 경쟁 탐지
./tsan_demo
# WARNING: ThreadSanitizer: data race (pid=12345)
#   Write of size 4 at 0x... by thread T2:
#     #0 unsafe_increment tsan_demo.cpp:12
#   Previous write of size 4 at 0x... by thread T1:
#     #0 unsafe_increment tsan_demo.cpp:12
#   SUMMARY: ThreadSanitizer: data race

# TSan 옵션 제어
TSAN_OPTIONS=\
  history_size=7:\          # 경쟁 추적 히스토리 깊이 (0-7)
  report_atomic_races=1:\   # atomic 연산 간 경쟁도 보고
  second_deadlock_stack=1   # 데드락 두 번째 스택 출력
```

---

## ASan/TSan 성능 오버헤드 비교

| Sanitizer | CPU 오버헤드 | 메모리 오버헤드 | 주요 탐지 대상 |
|-----------|------------|--------------|--------------|
| ASan | 1.5-2x | 2-3x | 힙/스택 오버플로, UAF, UAR |
| TSan | 5-20x | 5-10x | 데이터 경쟁, 데드락 |
| MSan | 2-3x | 2x | 초기화되지 않은 읽기 |
| UBSan | 1.1-1.5x | 1.1x | 정수 오버플로, UB |
| LSan | ~1.1x | 1.5x | 메모리 누수 |

ASan과 UBSan은 조합하여 사용할 수 있습니다:
```bash
clang -fsanitize=address,undefined -g -O1 program.c
```

단, **ASan + TSan 동시 사용은 불가**합니다 (섀도 메모리 충돌).

---

## CI/CD 파이프라인 통합

```yaml
# GitHub Actions 예시
- name: ASan 테스트
  run: |
    cmake -DCMAKE_CXX_FLAGS="-fsanitize=address -fno-omit-frame-pointer" \
          -DCMAKE_BUILD_TYPE=RelWithDebInfo ..
    make -j$(nproc)
    ASAN_OPTIONS=detect_leaks=1:abort_on_error=1 ctest --output-on-failure

- name: TSan 테스트
  run: |
    cmake -DCMAKE_CXX_FLAGS="-fsanitize=thread" \
          -DCMAKE_BUILD_TYPE=RelWithDebInfo ..
    make -j$(nproc)
    TSAN_OPTIONS=history_size=7 ctest --output-on-failure
```

---

## 주의사항 및 팁

### ASan 주의사항
- **공유 라이브러리**: 모든 의존 라이브러리도 ASan으로 빌드해야 false negative 방지
- **코루틴/파이버**: 스택 스위칭 시 `__sanitizer_start_switch_fiber` API 사용 필요
- `-O0` 보다 `-O1` 권장: 최적화 없으면 불필요한 계측 코드가 많아 오버헤드 증가
- **컨테이너**: Docker에서 ASan 사용 시 `--cap-add SYS_PTRACE` 필요

### TSan 주의사항
- **False positive**: POSIX 뮤텍스의 일부 고급 사용 패턴에서 발생 가능 → `__tsan_mutex_*` annotation 사용
- **동적 라이브러리 주입**: `LD_PRELOAD` 방식의 라이브러리와 충돌 가능
- **메모리 소비**: 대형 프로그램에서 TSan 메모리 사용량이 수십 GB에 달할 수 있음
- **fork() 주의**: fork 이후 멀티스레드 사용 시 TSan이 혼동할 수 있음

### 실무 권장 전략
1. **개발 단계**: 단위 테스트에 ASan + UBSan 항상 활성화
2. **통합 테스트**: 멀티스레드 테스트에 TSan 별도 빌드 추가
3. **CI 분리**: ASan 빌드와 TSan 빌드를 별도 CI job으로 운영
4. **퍼징(Fuzzing)**: libFuzzer + ASan 조합으로 미탐지 경로 커버리지 확장

---

## 참고 자료

- [Clang ThreadSanitizer 공식 문서](https://clang.llvm.org/docs/ThreadSanitizer.html)
- [AddressSanitizer: USENIX ATC 2012 논문](https://usenix.org/system/files/conference/atc12/atc12-final39.pdf)
- [LLVM 개발자 컨퍼런스: TSan & MSan (PDF)](https://llvm.org/devmtg/2012-11/Serebryany_TSan-MSan.pdf)
- [Microsoft Learn: ASan Shadow Bytes](https://learn.microsoft.com/en-us/cpp/sanitizers/asan-shadow-bytes)
