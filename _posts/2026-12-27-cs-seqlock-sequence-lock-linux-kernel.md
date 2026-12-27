---
layout: post
title: "Seqlock 완전 정복: 리눅스 커널이 선택한 쓰기자-기아 없는 초고속 읽기-쓰기 동기화"
date: 2026-12-27
categories: [cs, computer-science]
tags: [seqlock, sequence-lock, linux-kernel, synchronization, reader-writer, concurrent-programming, c]
---

Linux 커널에는 `jiffies`(현재 시각), 타임스탬프, 클럭 소스처럼 **읽기가 압도적으로 많고 쓰기가 드물지만 쓰기가 절대로 굶어서는 안 되는** 데이터가 있다. 전통적인 `rwlock`은 읽기자가 많으면 쓰기자가 계속 대기해야 하고(`writer starvation`), `mutex`는 읽기자마다 락을 잡아야 해서 느리다. **Seqlock(Sequence Lock)**은 이 양쪽 문제를 모두 해결하는 독창적인 메커니즘이다.

---

## 기본 아이디어: 카운터로 버전을 추적하라

Seqlock의 핵심은 단순하다:

1. **쓰기자**: 임계 구역 진입 시 카운터를 1 증가(홀수), 나올 때 다시 1 증가(짝수). 카운터가 홀수이면 "쓰기 중".
2. **읽기자**: 임계 구역 진입 전 카운터를 읽고(seq_start), 나올 때 다시 읽는다(seq_end). `seq_start == seq_end && 짝수`이면 성공. 아니면 재시도.

읽기자는 락을 전혀 잡지 않으므로 쓰기자를 블록하지 않는다. 쓰기자는 쓰기자 간 직렬화를 위한 스핀락만 잡으면 된다. 읽기자가 아무리 많아도 쓰기자는 굶지 않는다.

```
Writer: seq=0 → [seq=1] → 임계구역 → [seq=2]
Reader: read seq=0 → 임계구역 → read seq=0 → 짝수이고 같음 → 성공
Reader: read seq=1 → 임계구역 → read seq=2 → 다름 → 재시도
```

---

## Linux 커널의 Seqlock 구조

Linux 커널 소스의 `include/linux/seqlock.h`를 간략화하면 다음과 같다:

```c
// 시퀀스 카운터 (기본 카운팅 메커니즘)
typedef struct {
    unsigned sequence;
} seqcount_t;

// seqlock = seqcount + spinlock (다중 쓰기자 직렬화)
typedef struct {
    struct spinlock_t lock;
    seqcount_t seqcount;
} seqlock_t;
```

---

## 구현 예제 1: Seqlock 직접 구현 (C11 원자 연산)

```c
#include <stdatomic.h>
#include <stdbool.h>
#include <pthread.h>
#include <stdio.h>
#include <time.h>

typedef struct {
    atomic_uint sequence;
    pthread_mutex_t write_lock; // 쓰기자 간 직렬화
} Seqlock;

// 초기화
void seqlock_init(Seqlock *sl) {
    atomic_store_explicit(&sl->sequence, 0, memory_order_relaxed);
    pthread_mutex_init(&sl->write_lock, NULL);
}

// 읽기자: 시퀀스 번호 읽기 (짝수이고 쓰기 중이 아닌 것 확인)
unsigned seqlock_read_begin(const Seqlock *sl) {
    unsigned seq;
    do {
        seq = atomic_load_explicit(&sl->sequence, memory_order_acquire);
    } while (seq & 1); // 홀수면 쓰기 중 → 기다림
    return seq;
}

// 읽기자: 중간에 쓰기가 발생했는지 확인
bool seqlock_read_retry(const Seqlock *sl, unsigned seq) {
    // 현재 시퀀스와 시작 시 시퀀스가 다르면 재시도 필요
    return atomic_load_explicit(&sl->sequence, memory_order_acquire) != seq;
}

// 쓰기자: 임계구역 진입 (카운터를 홀수로 만듦)
void seqlock_write_begin(Seqlock *sl) {
    pthread_mutex_lock(&sl->write_lock);
    // 쓰기 시작: 홀수로 증가
    atomic_fetch_add_explicit(&sl->sequence, 1, memory_order_release);
}

// 쓰기자: 임계구역 종료 (카운터를 짝수로 만듦)
void seqlock_write_end(Seqlock *sl) {
    // 쓰기 완료: 짝수로 증가
    atomic_fetch_add_explicit(&sl->sequence, 1, memory_order_release);
    pthread_mutex_unlock(&sl->write_lock);
}
```

---

## 구현 예제 2: Seqlock으로 타임스탬프 보호하기

Linux 커널이 `xtime`(현재 시각)을 보호하는 방식과 유사하다.

```c
#include <stdint.h>
#include <unistd.h>

// 보호할 데이터: 타임스탬프 (64비트 값 2개)
typedef struct {
    uint64_t tv_sec;
    uint64_t tv_nsec;
} Timestamp;

static Seqlock g_ts_lock;
static Timestamp g_ts;

// 쓰기자: 1초마다 타임스탬프 갱신 (실제 커널의 timer interrupt handler)
void *writer_thread(void *arg) {
    for (int i = 0; i < 10; i++) {
        seqlock_write_begin(&g_ts_lock);
        // 임계구역: 여러 필드를 원자적으로 갱신
        g_ts.tv_sec = (uint64_t)time(NULL);
        g_ts.tv_nsec = 0; // 간단화
        seqlock_write_end(&g_ts_lock);
        usleep(100000); // 100ms
    }
    return NULL;
}

// 읽기자: 타임스탬프 읽기 (락 없이)
void *reader_thread(void *arg) {
    int tid = *(int *)arg;
    for (int i = 0; i < 20; i++) {
        Timestamp ts;
        unsigned seq;
        // 재시도 루프: 읽는 동안 쓰기가 없었을 때만 사용
        do {
            seq = seqlock_read_begin(&g_ts_lock);
            // 임계구역: 보호된 데이터 복사
            ts.tv_sec  = g_ts.tv_sec;
            ts.tv_nsec = g_ts.tv_nsec;
        } while (seqlock_read_retry(&g_ts_lock, seq));

        // 여기서 ts는 일관된 스냅샷이 보장됨
        printf("[Reader %d] tv_sec=%lu\n", tid, ts.tv_sec);
        usleep(50000); // 50ms
    }
    return NULL;
}

int main(void) {
    seqlock_init(&g_ts_lock);

    pthread_t writer;
    pthread_t readers[4];
    int tids[4] = {0, 1, 2, 3};

    pthread_create(&writer, NULL, writer_thread, NULL);
    for (int i = 0; i < 4; i++)
        pthread_create(&readers[i], NULL, reader_thread, &tids[i]);

    pthread_join(writer, NULL);
    for (int i = 0; i < 4; i++)
        pthread_join(readers[i], NULL);
    return 0;
}
```

---

## 메모리 장벽이 왜 필수인가

Seqlock의 올바른 동작은 메모리 장벽에 달려 있다.

### 쓰기자 쪽

```
atomic_fetch_add(&seq, 1, memory_order_release);  // ① 카운터 홀수
// ← STORE-STORE 장벽: 아래 쓰기가 ① 이후에 보임
g_ts.tv_sec  = new_sec;
g_ts.tv_nsec = new_nsec;
// ← STORE-STORE 장벽: 위 쓰기가 ② 이전에 보임
atomic_fetch_add(&seq, 1, memory_order_release);  // ② 카운터 짝수
```

### 읽기자 쪽

```
unsigned seq = atomic_load(&sl->sequence, memory_order_acquire); // ①
// ← LOAD-LOAD 장벽: 아래 읽기가 ① 이후 가시성 보장
ts.tv_sec  = g_ts.tv_sec;
ts.tv_nsec = g_ts.tv_nsec;
// ← LOAD-LOAD 장벽: 위 읽기가 ② 이전에 완료 보장
unsigned seq2 = atomic_load(&sl->sequence, memory_order_acquire); // ②
if (seq != seq2 || seq & 1) { /* 재시도 */ }
```

장벽을 빠뜨리면 컴파일러나 CPU가 읽기/쓰기 순서를 재배열(reorder)하여, 카운터 변경 전에 데이터가 보이거나 카운터 변경 후에도 이전 데이터가 보이는 문제가 발생한다.

---

## Seqlock을 사용하면 안 되는 경우

### 1. 보호 데이터에 포인터가 있을 때

읽기자가 포인터를 복사해 역참조하는 중에 쓰기자가 그 포인터가 가리키는 객체를 해제하면, 읽기자가 나중에 "재시도"를 판단하기 전에 이미 use-after-free가 발생한다.

```c
// 절대 하면 안 됨!
struct BadData { char *message; };
static BadData g_data;

// 읽기자
do {
    seq = seqlock_read_begin(&sl);
    char *msg = g_data.message;  // 포인터 복사
    printf("%s\n", msg);         // ← 쓰기자가 free(msg)했을 수 있음
} while (seqlock_read_retry(&sl, seq));
```

### 2. 읽기자에서 부수 효과(I/O 등)가 있을 때

재시도 루프 안에서 파일 쓰기, 네트워크 전송, 메모리 할당 같은 부수 효과 연산을 하면 안 된다. 같은 연산이 여러 번 반복된다.

### 3. 실시간 스케줄러 환경

쓰기자가 선점(preempt)되어 임계구역 중간에 멈추면, 읽기자가 `SCHED_FIFO` 등 실시간 클래스로 계속 스핀하면서 라이브락(livelock)이 발생할 수 있다. Linux 커널은 이를 방지하기 위해 `read_seqlock_excl()`을 제공한다.

---

## Seqlock의 변종들

### Latch Counter (이중 버퍼 버전)

읽기자가 쓰기자를 중단시킬 수 있는 환경(NMI 핸들러, 인터럽트 핸들러)에서는 단순 Seqlock이 불가능하다. Linux는 **latch** 기법을 사용한다: 데이터를 두 벌 유지하고, 카운터의 짝/홀 비트로 어느 쪽이 최신인지 나타낸다.

```c
// 두 복사본 중 최신 버전 선택 (latch 버전)
static inline int latch_read(SeqcountLatch *sl) {
    // seq의 최하위 비트로 어느 복사본이 완전한지 결정
    return (sl->seqcount.sequence >> 1) & 1;
}
```

### Python 수준에서의 Seqlock 패턴 시뮬레이션

```python
import threading
import time

class Seqlock:
    def __init__(self):
        self._seq = 0
        self._lock = threading.Lock()

    def read_begin(self):
        while True:
            seq = self._seq
            if seq % 2 == 0:  # 짝수이면 쓰기 중 아님
                return seq
            time.sleep(0)  # yield

    def read_retry(self, seq):
        return self._seq != seq

    def write_begin(self):
        self._lock.acquire()
        self._seq += 1  # 홀수

    def write_end(self):
        self._seq += 1  # 짝수
        self._lock.release()

# 공유 데이터
data = {"x": 0, "y": 0}
sl = Seqlock()

def writer():
    for i in range(5):
        sl.write_begin()
        data["x"] = i
        data["y"] = i * 2
        sl.write_end()
        time.sleep(0.05)

def reader(tid):
    for _ in range(10):
        while True:
            seq = sl.read_begin()
            x, y = data["x"], data["y"]
            if not sl.read_retry(seq):
                break  # 성공적인 읽기
        # x와 y는 항상 일관된 쌍
        assert y == x * 2, f"불일관성: x={x}, y={y}"
        print(f"Reader {tid}: x={x}, y={y}")
        time.sleep(0.03)

threads = [threading.Thread(target=writer)]
threads += [threading.Thread(target=reader, args=(i,)) for i in range(3)]
for t in threads: t.start()
for t in threads: t.join()
```

---

## rwlock과 seqlock 성능 비교

| 항목 | pthread rwlock | Seqlock |
|------|---------------|---------|
| 쓰기자 기아 | 발생 가능 | 없음 |
| 읽기자 오버헤드 | 락 획득/해제 | 카운터 읽기 2회 + 조건 분기 |
| 쓰기자 오버헤드 | 모든 읽기자 대기 | 카운터 증가 2회 + spinlock |
| 적합한 쓰기 빈도 | 아무 때나 | 드물게 (읽기 : 쓰기 ≫ 1) |
| 메모리 장벽 수 | 많음 | 최소 (읽기자 2개, 쓰기자 2개) |
| 포인터 보호 | 가능 | 불가능 |

쓰기가 드물고 읽기가 압도적으로 많은 경우, Seqlock의 읽기 경로는 뮤텍스 대비 5~10배 빠를 수 있다.

---

## 실제 활용 사례

Linux 커널에서 Seqlock을 사용하는 대표적인 사례:

- `jiffies`: 타이머 인터럽트마다 갱신, 모든 위치에서 읽힘.
- `xtime` / `timekeeper`: 현재 wall clock 시각 관리.
- `vdso_data`: 유저스페이스에 클럭 정보를 공유하는 가상 DSO.
- `task->utime`, `task->stime`: 프로세스 CPU 시간.

이처럼 커널의 핫패스(hot path)에서 Seqlock은 필수적인 도구다.

---

## 참고 자료

- [Sequence counters and sequential locks — Linux Kernel Documentation v6.8](https://www.kernel.org/doc/html/v6.8/locking/seqlock.html)
- [Sequence counters and sequential locks — Linux Kernel Documentation v6.12](https://kernel.org/doc/html/v6.12/locking/seqlock.html)
- [Unreliable Guide to Locking — Rusty Russell](https://www.kernel.org/doc/html/v6.8/kernel-hacking/locking.html)
- [Seqlocks: Putting it All Together — LWN.net](https://lwn.net/Articles/22818/)
