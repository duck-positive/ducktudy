---
layout: post
title: "Futex 완전 정복: 리눅스가 뮤텍스·세마포어를 어떻게 구현하는가"
date: 2027-01-02
categories: [cs, computer-science]
tags: [futex, linux, synchronization, mutex, concurrency, kernel, userspace]
---

POSIX 뮤텍스(pthread_mutex)를 `lock()` 할 때 내부에서 무슨 일이 일어날까요? 경합이 없는 경우 시스템콜은 단 한 번도 호출되지 않습니다. 이것이 **Futex(Fast Userspace muTEX)**의 핵심입니다. 2002년 Hubertus Franke, Matthew Kirkwood, Rusty Russell이 설계한 Futex는 현재 Linux의 모든 동기화 기본체(mutex, semaphore, condition variable, rwlock)의 토대입니다.

## 1. 개념 설명

### Futex 이전의 세계

Futex 이전에는 동기화가 두 가지 방식으로 구현되었습니다.

1. **순수 커널 기반**: `semop()` 같은 System V 세마포어. 잠금/해제마다 시스템콜 → **경합이 없어도 비쌈**
2. **순수 유저스페이스**: 스핀락으로 구현. 잠금 대기 중 CPU를 계속 소모 → **경합 시 낭비**

Futex는 두 접근의 장점만 취합니다.

### Futex의 핵심 아이디어

> **경합이 없으면 커널을 깨우지 않는다.**

Futex는 공유 메모리의 **32비트 정수** 하나를 원자 연산(atomic CAS)으로 제어합니다.

- **비경합 경로(fast path)**: 원자 연산만으로 잠금/해제 완료. 시스템콜 없음 → **수 나노초**
- **경합 경로(slow path)**: 잠금을 얻지 못하면 `futex(FUTEX_WAIT)` 시스템콜로 커널 대기 큐에 스스로를 넣고 잠듦 → **컨텍스트 스위치 비용, 하지만 CPU 낭비 없음**
- **깨우기**: 잠금 해제 시 `futex(FUTEX_WAKE)` 시스템콜로 대기 중인 스레드 하나를 깨움

### Futex 시스템콜 인터페이스

```c
#include <linux/futex.h>
#include <sys/syscall.h>

long futex(uint32_t *uaddr, int futex_op, uint32_t val,
           const struct timespec *timeout,
           uint32_t *uaddr2, uint32_t val3);
```

주요 `futex_op`:

| 연산 | 설명 |
|------|------|
| `FUTEX_WAIT` | `*uaddr == val`이면 잠듦 |
| `FUTEX_WAKE` | 최대 `val`개의 대기 스레드 깨움 |
| `FUTEX_WAIT_PRIVATE` | 단일 프로세스 내 최적화 버전 |
| `FUTEX_WAKE_PRIVATE` | 단일 프로세스 내 최적화 버전 |
| `FUTEX_REQUEUE` | 대기 스레드를 다른 Futex로 이동 (condition variable 구현) |
| `FUTEX_WAIT_BITSET` | 비트 마스크 기반 선택적 깨우기 |

---

## 2. 왜 필요한가

### 시스템콜 비용이 얼마나 비싼가

현대 x86-64 시스템에서:

- 일반 함수 호출: ~1ns
- 원자 연산(CAS): ~5ns
- 시스템콜(syscall 인스트럭션): ~100~300ns
- 컨텍스트 스위치 포함 차단 + 깨우기: ~수 마이크로초

경합 없는 뮤텍스 잠금이 초당 수백만 번 발생하는 서버 환경에서 매번 300ns씩 낭비한다면 심각한 성능 문제가 됩니다.

### Futex의 성능 이점

고빈도 비경합 잠금에서는 Futex 기반 pthread_mutex가 System V 세마포어 대비 **수십 배** 빠릅니다. 리눅스 `pthread_mutex_lock`의 비경합 경로는 단 하나의 `LOCK CMPXCHG` 인스트럭션입니다.

---

## 3. 실제 구현 예제

### 예제 1: C로 직접 구현하는 Futex Mutex

```c
#include <stdio.h>
#include <stdint.h>
#include <pthread.h>
#include <unistd.h>
#include <linux/futex.h>
#include <sys/syscall.h>
#include <sys/time.h>

typedef struct {
    uint32_t state;  // 0: unlocked, 1: locked no waiters, 2: locked with waiters
} futex_mutex_t;

static inline long futex_syscall(uint32_t *uaddr, int op, uint32_t val,
                                  const struct timespec *ts) {
    return syscall(SYS_futex, uaddr, op, val, ts, NULL, 0);
}

/* CAS: compare-and-swap, 원자 연산 */
static inline uint32_t atomic_cas(uint32_t *ptr, uint32_t expected, uint32_t desired) {
    uint32_t old;
    __asm__ volatile(
        "lock cmpxchgl %2, %1"
        : "=a"(old), "+m"(*ptr)
        : "r"(desired), "0"(expected)
        : "memory"
    );
    return old;
}

static inline uint32_t atomic_exchange(uint32_t *ptr, uint32_t val) {
    return __atomic_exchange_n(ptr, val, __ATOMIC_ACQ_REL);
}

void futex_lock(futex_mutex_t *m) {
    uint32_t c;

    /* Fast path: 잠금 없는 상태(0) → 잠금(1) 원자 교환 */
    c = atomic_cas(&m->state, 0, 1);
    if (c == 0) return;  /* 성공: 시스템콜 없음 */

    /* Slow path: 경합 발생 */
    do {
        /* state를 2(대기자 있음)로 설정하고 커널에 잠듦 요청 */
        if (c == 2 || atomic_cas(&m->state, 1, 2) != 0) {
            futex_syscall(&m->state, FUTEX_WAIT_PRIVATE, 2, NULL);
        }
        /* 깨어난 후 다시 잠금 시도 */
        c = atomic_cas(&m->state, 0, 2);
    } while (c != 0);
}

void futex_unlock(futex_mutex_t *m) {
    /* state 0으로 원자 교환 */
    if (atomic_exchange(&m->state, 0) == 2) {
        /* 대기자가 있었으면 하나를 깨움 */
        futex_syscall(&m->state, FUTEX_WAKE_PRIVATE, 1, NULL);
    }
}

/* ─── 동작 확인 ──────────────────────────────────────────── */
futex_mutex_t g_mutex = {0};
long g_counter = 0;

void *worker(void *arg) {
    for (int i = 0; i < 100000; i++) {
        futex_lock(&g_mutex);
        g_counter++;
        futex_unlock(&g_mutex);
    }
    return NULL;
}

int main(void) {
    pthread_t t1, t2;
    pthread_create(&t1, NULL, worker, NULL);
    pthread_create(&t2, NULL, worker, NULL);
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    printf("counter = %ld (expected 200000)\n", g_counter);
    return 0;
}
```

이 구현은 리눅스 glibc의 `nptl/pthread_mutex_lock.c`와 동일한 알고리즘(Ulrich Drepper의 "세 상태" 알고리즘)을 단순화한 것입니다.

### 예제 2: Python의 threading 모듈 동작 추적

Python `threading.Lock`은 CPython 내부에서 `pthread_mutex`를 사용하고, 이는 다시 Futex를 사용합니다. `strace`로 실제 Futex 호출을 관찰해 봅시다.

```python
# futex_trace.py
import threading
import time

lock = threading.Lock()
results = []

def worker_a():
    print("[A] 잠금 시도...")
    lock.acquire()   # <-- FUTEX_WAIT_PRIVATE 시스템콜 발생 가능
    print("[A] 잠금 획득, 2초 점유")
    time.sleep(2)
    lock.release()   # <-- FUTEX_WAKE_PRIVATE 시스템콜 발생
    print("[A] 잠금 해제")

def worker_b():
    time.sleep(0.1)  # A가 먼저 잠금하게 함
    print("[B] 잠금 시도 (A가 점유 중)...")
    start = time.monotonic()
    lock.acquire()   # 이 시점에 FUTEX_WAIT 발생, 커널이 B를 슬립시킴
    elapsed = time.monotonic() - start
    print(f"[B] 잠금 획득 (대기 시간: {elapsed:.2f}초)")
    lock.release()

t1 = threading.Thread(target=worker_a)
t2 = threading.Thread(target=worker_b)
t1.start()
t2.start()
t1.join()
t2.join()
```

`strace -e trace=futex python futex_trace.py`로 실행하면 다음 패턴이 보입니다:

```
futex(0x..., FUTEX_WAIT_PRIVATE, 2, NULL)   = 0   # B가 잠듦
futex(0x..., FUTEX_WAKE_PRIVATE, 1)         = 1   # A가 B를 깨움
```

### 예제 3: Condition Variable 내부 구현 (FUTEX_REQUEUE)

Python의 `threading.Condition.wait()` / `notify()` 는 내부적으로 `FUTEX_REQUEUE`를 사용합니다.

```python
import threading

shared_data = None
cond = threading.Condition()

def producer():
    global shared_data
    time.sleep(1)
    with cond:
        shared_data = {"value": 42}
        print(f"생산자: 데이터 준비 완료 {shared_data}")
        cond.notify_all()  # FUTEX_WAKE 또는 FUTEX_REQUEUE 발생

def consumer(idx: int):
    with cond:
        while shared_data is None:
            cond.wait()  # FUTEX_WAIT → FUTEX_REQUEUE (mutex 재획득)
        print(f"소비자 {idx}: {shared_data} 수신")

import time
threads = [threading.Thread(target=consumer, args=(i,)) for i in range(3)]
threads.append(threading.Thread(target=producer))
for t in threads: t.start()
for t in threads: t.join()
```

`FUTEX_REQUEUE`는 `cond_wait`에서 깨어난 스레드가 mutex를 재획득하기 위해 자동으로 mutex의 대기 큐로 옮겨지는 핵심 연산입니다. 이 연산 덕분에 커널 왕복 횟수를 줄일 수 있습니다.

---

## 4. 주의사항과 팁

### 1. "허위 깨우기(spurious wakeup)" 주의

`FUTEX_WAIT`는 시그널, 타임아웃, 또는 운영체제의 선택으로 인해 `val == *uaddr` 조건과 무관하게 리턴할 수 있습니다. 따라서 항상 루프 안에서 조건을 재검사해야 합니다.

```c
// 잘못된 예
futex_syscall(&m->state, FUTEX_WAIT, 2, NULL);
// 깨어났으니 잠금 획득! (X — spurious wakeup일 수 있음)

// 올바른 예
while ((c = atomic_cas(&m->state, 0, 2)) != 0) {
    futex_syscall(&m->state, FUTEX_WAIT, 2, NULL);
    // 깨어난 후 다시 CAS 시도
}
```

### 2. 우선순위 역전 → PI Futex

낮은 우선순위 스레드가 잠금을 쥐고 높은 우선순위 스레드가 대기하면 **우선순위 역전(priority inversion)**이 발생합니다. 리눅스는 `FUTEX_LOCK_PI` / `FUTEX_UNLOCK_PI` 로 **우선순위 상속(priority inheritance)**을 구현합니다. 내부적으로 커널의 RT-mutex를 사용합니다.

### 3. 프로세스 간 공유

`mmap`이나 공유 메모리로 Futex 변수를 여러 프로세스 간에 공유할 수 있습니다. 이때는 `FUTEX_WAIT_PRIVATE` 대신 `FUTEX_WAIT`를 사용해야 합니다. Private 버전은 프로세스 내부 최적화를 위해 물리 주소 계산을 생략합니다.

### 4. Robust Futex

잠금을 쥔 프로세스가 갑자기 죽으면 대기 중인 스레드가 영원히 대기할 수 있습니다. `FUTEX_WAIT_REQUEUE_PI`와 `get_robust_list`/`set_robust_list`를 통해 커널이 프로세스 종료 시 자동으로 잠금을 해제하도록 할 수 있습니다.

### 5. perf/strace 로 Futex 병목 디버깅

```bash
# Futex 관련 시스템콜만 추적
strace -e futex -T ./my_program

# perf로 Futex 경합 프로파일링
perf stat -e 'syscalls:sys_enter_futex' ./my_program
```

경합이 심한 뮤텍스는 코드 구조를 바꾸거나 읽기-쓰기 잠금(pthread_rwlock)으로 대체하는 것이 근본적인 해결책입니다.

Futex는 운영체제와 언어 런타임의 경계에서 동작하는 정교한 최적화입니다. 동시성 버그를 디버깅하거나 고성능 동기화 기본체를 설계할 때 Futex의 동작 원리를 이해하는 것은 필수적입니다.

## 참고 자료
- [futex(7) — Linux Manual Page](https://www.man7.org/linux/man-pages/man7/futex.7.html)
- [Fuss, Futexes and Furwocks: Fast Userlevel Locking (OLS 2002)](https://kernel.org/doc/ols/2002/ols2002-pages-479-495.pdf)
- [Futex Are Tricky — Ulrich Drepper](https://dept-info.labri.fr/~denis/Enseignement/2008-IR/Articles/01-futex.pdf)
- [futex(2) — Linux Manual Page (syscall)](https://www.man7.org/linux/man-pages/man2/futex.2.html)
