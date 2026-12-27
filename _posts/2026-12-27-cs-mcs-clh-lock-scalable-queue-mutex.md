---
layout: post
title: "MCS Lock과 CLH Lock 완전 정복: 고성능 큐 기반 뮤텍스의 원리와 구현"
date: 2026-12-27
categories: [cs, computer-science]
tags: [concurrent-programming, synchronization, mcs-lock, clh-lock, spinlock, linux-kernel, c]
---

멀티코어 시스템에서 뮤텍스의 경합(contention)이 높아지면 단순한 test-and-set 스핀락은 심각한 성능 저하를 일으킨다. 여러 스레드가 같은 캐시 라인을 반복해서 무효화(invalidate)하면서 **캐시 버스 폭풍(cache bus storm)**이 발생하기 때문이다. **MCS Lock**(Mellor-Crummey & Scott)과 **CLH Lock**(Craig, Landin & Hagersten)은 이 문제를 큐(queue) 기반 설계로 해결한다. Linux 커널의 `qspinlock`은 MCS의 직접적인 후손이다.

---

## 단순 스핀락의 문제: 공유 캐시 라인 경합

```c
// 나쁜 예: test-and-set 스핀락
typedef struct { volatile int locked; } TASLock;

void tas_lock(TASLock *l) {
    while (__sync_lock_test_and_set(&l->locked, 1)) {
        // 모든 스레드가 같은 l->locked 캐시 라인을 반복 접근
        // → 코어 N개가 동시에 캐시 무효화 메시지를 발생시킴
        // → O(N²) 버스 트래픽
    }
}
```

스레드가 N개일 때 이 패턴은 O(N) 캐시 무효화를 각 스레드가 처리해야 하므로 전체 O(N²) 버스 트래픽이 발생한다. 코어 수가 늘어날수록 성능이 오히려 떨어지는 **반-확장성(anti-scalable)** 현상이 나타난다.

**해법:** 각 스레드가 **자신만의 캐시 라인에서 스핀**하면 된다. 이것이 큐 기반 락의 핵심 아이디어다.

---

## MCS Lock: 각 스레드가 자기 큐 노드에서 스핀

MCS Lock은 묵시적 큐(linked list)를 형성하고, 각 스레드는 자신의 노드에서만 스핀한다.

### 구조

```c
typedef struct MCSNode {
    struct MCSNode *next;
    int locked;    // 이 스레드가 아직 기다리는가?
} MCSNode;

// qlock은 큐의 꼬리(tail)를 원자적으로 가리킨다
typedef struct {
    MCSNode *tail;
} MCSLock;
```

### Lock (획득)

```c
void mcs_lock(MCSLock *lock, MCSNode *node) {
    node->next = NULL;
    node->locked = 1;

    // 1. 자신의 노드를 큐 꼬리에 붙인다 (atomic exchange)
    MCSNode *prev = __sync_lock_test_and_set(&lock->tail, node);

    if (prev != NULL) {
        // 2. 이전 꼬리가 있으면 → 큐에 연결
        prev->next = node;
        // 3. 자신의 locked 플래그가 0이 될 때까지 스핀
        //    (오직 자기 캐시 라인만 감시)
        while (node->locked) {
            __asm__ volatile("pause" ::: "memory"); // CPU 힌트
        }
    }
    // prev == NULL이면 락이 비어 있었으므로 즉시 획득
}
```

### Unlock (해제)

```c
void mcs_unlock(MCSLock *lock, MCSNode *node) {
    if (node->next == NULL) {
        // 큐에 후계자가 없을 수 있다 → tail이 여전히 node인지 확인
        MCSNode *expected = node;
        if (__sync_bool_compare_and_swap(&lock->tail, expected, NULL)) {
            return; // 성공적으로 큐를 비움
        }
        // 실패: 다른 스레드가 node->next를 아직 채우지 않은 상태
        while (node->next == NULL); // 짧게 대기
    }
    // 후계자의 locked를 0으로 설정 → 후계자가 스핀에서 깨어남
    node->next->locked = 0;
}
```

### MCS Lock 완전한 사용 예

```c
#include <stdio.h>
#include <pthread.h>

static MCSLock g_lock = {NULL};
static long g_counter = 0;

void *worker(void *arg) {
    for (int i = 0; i < 100000; i++) {
        // 스택에 MCSNode 할당 (각 스레드마다 고유한 노드)
        MCSNode node;
        mcs_lock(&g_lock, &node);
        g_counter++;
        mcs_unlock(&g_lock, &node);
    }
    return NULL;
}

int main(void) {
    pthread_t threads[8];
    for (int i = 0; i < 8; i++)
        pthread_create(&threads[i], NULL, worker, NULL);
    for (int i = 0; i < 8; i++)
        pthread_join(threads[i], NULL);
    printf("counter = %ld (expected %d)\n", g_counter, 8 * 100000);
}
```

---

## CLH Lock: 전임자의 노드에서 스핀

CLH Lock도 큐 기반이지만 스핀 위치가 다르다. 각 스레드는 **자신이 큐에 넣은 노드**가 아니라 **전임자(predecessor)의 노드**에서 스핀한다.

```
MCS: [Thread A's node] → [Thread B's node] → [Thread C's node]
     B spins on B's node.locked
     
CLH: [Thread A's node] ← Thread B spins here (predecessor A의 locked)
                       ← Thread C spins here (predecessor B의 locked)
```

### 구조

```c
typedef struct CLHNode {
    volatile int locked; // 1이면 아직 사용 중
} CLHNode;

typedef struct {
    volatile CLHNode *tail;
} CLHLock;

// 각 스레드는 두 개의 포인터를 유지:
// my_node: 내가 큐에 넣은 노드
// my_pred: 내 전임자의 노드 (여기서 스핀)
thread_local CLHNode *my_node;
thread_local CLHNode *my_pred;
```

### Lock / Unlock

```c
void clh_init(CLHLock *lock) {
    // 더미 노드: 초기 꼬리, locked=0 (락이 없음)
    CLHNode *dummy = malloc(sizeof(CLHNode));
    dummy->locked = 0;
    lock->tail = dummy;
}

void clh_lock(CLHLock *lock) {
    my_node->locked = 1; // "나는 아직 기다리는 중"

    // 자신의 노드를 꼬리에 붙이고 이전 꼬리(전임자)를 받음
    my_pred = (CLHNode *)__sync_lock_test_and_set(
        (long *)&lock->tail, (long)my_node);

    // 전임자의 locked가 0이 될 때까지 스핀 (전임자 캐시 라인)
    while (my_pred->locked) {
        __asm__ volatile("pause" ::: "memory");
    }
}

void clh_unlock(CLHLock *lock) {
    // 나의 노드를 "해제됨"으로 표시
    // → 후계자가 my_node에서 스핀 중이면 깨어남
    my_node->locked = 0;

    // 전임자의 노드를 재사용: 다음 락 획득 시 my_node로 사용
    my_node = my_pred;
    // my_pred는 이제 dangling이므로 사용하지 않음
}
```

CLH의 핵심 트릭은 **노드가 스레드 사이를 이동**한다는 점이다. 락을 해제한 스레드는 전임자의 노드를 "상속"받아 다음 번 `lock()` 때 그것을 `my_node`로 쓴다. 덕분에 노드 할당/해제가 불필요하다.

---

## MCS vs CLH 비교

| 항목 | MCS Lock | CLH Lock |
|------|----------|----------|
| 스핀 위치 | 자신의 노드 | 전임자의 노드 |
| 노드 위치 | 스택에 가능 (lock-unlock 같은 프레임) | 힙 필요 (노드가 스레드 간 이동) |
| NUMA 환경 | ★★★★★ 최적 (로컬 메모리에서 스핀) | ★★★☆☆ (전임자가 원격 코어일 수 있음) |
| Unlock 복잡도 | 약간 복잡 (후계자 대기 가능) | 단순 (locked=0 한 줄) |
| 메모리 사용 | 스레드당 1개 (스택) | 스레드당 2개 (my_node + my_pred) |
| Linux 사용 | `qspinlock` (MCS 기반) | Java `AbstractQueuedSynchronizer` (CLH 기반) |

---

## Linux Kernel의 `qspinlock`

Linux 커널은 MCS를 직접 쓰지 않고 `qspinlock`을 사용한다. `qspinlock`은 경합이 없을 때(단일 스레드 획득)는 단 4바이트 원자 연산으로 처리하고, 경합이 발생할 때만 MCS 큐를 활성화한다. 이를 통해 메모리를 절약하면서도 고부하 시 MCS의 확장성을 얻는다.

```c
// arch/x86/include/asm/qspinlock.h (개념적 발췌)
struct qspinlock {
    union {
        atomic_t val;
        struct {
            u8 locked;    // 현재 보유자
            u8 pending;   // 첫 번째 대기자
            u16 tail;     // MCS 큐 꼬리 (CPU + 카운터)
        };
    };
};
```

---

## 주의사항과 팁

### NUMA 환경에서의 선택

NUMA(Non-Uniform Memory Access) 시스템에서 CLH의 단점이 드러난다. 전임자의 노드가 원격 NUMA 노드에 있으면, 그 캐시 라인을 감시하는 것 자체가 비싼 원격 메모리 접근이다. MCS는 자신의 노드에서 스핀하므로 항상 로컬 메모리에서 스핀할 수 있다.

### 공정성 보장

두 락 모두 **FIFO 순서**를 보장한다. 먼저 큐에 들어간 스레드가 먼저 락을 획득한다. 이는 단순 스핀락이나 `pthread_mutex`(보장 안 함)와 대비된다. 공정성은 실시간 시스템에서 중요하다.

### 재귀적 락 획득 불가

MCS/CLH는 재진입(reentrant) 락이 아니다. 같은 스레드가 락을 보유한 채 다시 `lock()`을 호출하면 데드락이 발생한다. 필요하면 별도의 재진입 카운터를 추가해야 한다.

### 타임아웃 처리의 어려움

표준 MCS/CLH에는 `trylock(timeout)` 개념이 없다. 대기를 취소하려면 큐에서 자신을 안전하게 제거해야 하는데, 이는 상당한 복잡성을 추가한다. Scott의 2001년 PPoPP 논문이 이를 다룬다.

---

## 참고 자료

- [Algorithms for Scalable Synchronization on Shared-Memory Multiprocessors — Mellor-Crummey & Scott, ACM TOCS 1991](https://www.cs.rochester.edu/u/scott/papers/2006_Scherer_thesis.pdf)
- [CLH Lock — Craig 1993, Landin & Hagersten 1994](https://people.csail.mit.edu/shanir/publications/CLH.pdf)
- [Non-blocking Timeout in Scalable Queue-based Spin Locks — Scott & Scherer, PPoPP 2001](https://www.cs.rochester.edu/u/scott/papers/2001_PPoPP_Timeout.pdf)
- [Linux Kernel qspinlock 설명 — LKML](https://www.kernel.org/doc/html/v6.8/locking/locktypes.html)
