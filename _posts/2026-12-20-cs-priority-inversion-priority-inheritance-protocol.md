---
layout: post
title: "우선순위 역전 완전 정복: Mars Pathfinder 버그에서 배우는 실시간 시스템의 함정"
date: 2026-12-20
categories: [cs, computer-science]
tags: [real-time, concurrency, operating-system, scheduling, embedded, mutex]
---

## 개념 설명: 우선순위 역전이란 무엇인가

1997년 7월, 화성 표면을 탐사하던 NASA의 **Mars Pathfinder** 로버가 갑자기 재설정(reset)을 반복하기 시작했다. 지구에서의 세밀한 분석 끝에 원인을 파악했다: **우선순위 역전(Priority Inversion)** 현상이었다.

이 단 한 줄의 버그가 수억 달러짜리 화성 탐사선을 멈출 뻔했다. 현재도 실시간 시스템, 임베디드 소프트웨어, 고성능 서버에서 여전히 발생하는 문제다.

### 우선순위 역전의 메커니즘

다음 세 가지 조건이 동시에 만족될 때 우선순위 역전이 발생한다:

1. **세 가지 우선순위 태스크 존재**: 높음(H), 중간(M), 낮음(L)
2. **공유 자원(뮤텍스)**: H와 L이 같은 뮤텍스를 사용
3. **스케줄링 선점**: M은 L을 선점 가능, 그러나 뮤텍스와 무관

```
시간 →

L 태스크:  [뮤텍스 획득]━━━━━━━━━━━━━━━━━━━━━[뮤텍스 해제]
H 태스크:  [대기: 뮤텍스 필요]━━━━━━━━━━━━━━━━━━━━[실행]
M 태스크:                    [선점!]━━━━━━━━━━[완료]

문제: H가 L을 기다리는데, M이 L을 선점해서 L이 뮤텍스를 해제 못 함
     → 사실상 M이 H보다 먼저 실행됨 = 우선순위 역전!
```

Mars Pathfinder 사례:
- **H (높음)**: 버스 관리 태스크 — 센서 데이터 버스를 주기적으로 처리
- **M (중간)**: 통신 태스크 — 지구와 데이터 통신
- **L (낮음)**: 기상 측정 태스크 — 기상 데이터 수집 (공유 버스 뮤텍스 사용)

L이 뮤텍스를 잡고 있는 동안 H가 대기하는데, M이 L을 계속 선점하면서 L이 뮤텍스를 해제하지 못했다. 결국 워치독 타이머(watchdog timer)가 H의 응답 없음을 탐지하고 시스템을 재설정했다.

---

## 왜 중요한가: 실시간 시스템에서의 파급 효과

우선순위 역전이 단순한 성능 저하를 넘어 시스템 오류로 이어지는 이유:

**1. 결정론적 타이밍 보장 파괴**
실시간 시스템(항공기 제어, 자동차 ECU, 의료 장비)은 태스크가 정해진 데드라인 내에 반드시 완료되어야 한다. 우선순위 역전은 이 타이밍을 예측 불가능하게 만든다.

**2. 무한 블록킹 가능성**
중간 우선순위 태스크가 계속 도착하면, 낮은 우선순위 태스크는 영원히 선점되어 뮤텍스를 해제하지 못할 수 있다.

**3. 디버깅의 어려움**
우선순위 역전은 특정 타이밍 조건에서만 발생하므로, 테스트 환경에서 재현하기 어렵다. Mars Pathfinder 팀도 실제 비행 소프트웨어와 동일한 환경을 지구에서 재현하는 데 18시간이 걸렸다.

---

## 해결책: 우선순위 상속과 우선순위 천장 프로토콜

두 가지 주요 해결책이 있다.

### 해결책 1: 우선순위 상속 프로토콜 (PIP, Priority Inheritance Protocol)

낮은 우선순위 태스크가 뮤텍스를 보유하고 있을 때, 더 높은 우선순위 태스크가 그 뮤텍스를 기다리면 **낮은 우선순위 태스크는 일시적으로 가장 높은 대기자의 우선순위를 상속**받는다.

```
L 태스크 (기본 우선순위: 1):
  [뮤텍스 획득, 우선순위 1]→[H가 대기, 우선순위 10으로 승격!]━━━[뮤텍스 해제, 우선순위 1 복원]

H 태스크:  [대기]━━━━━━[즉시 실행]

M 태스크:  [승격된 L에 의해 선점 불가]━[나중에 실행]
```

Mars Pathfinder 수정: `semaphoreCreate()` 호출 시 `SEM_INVERSION_SAFE` 플래그 활성화.

### 해결책 2: 우선순위 천장 프로토콜 (PCP, Priority Ceiling Protocol)

PIP의 한계(체인 블로킹, 데드락)를 해결하는 더 강력한 방법이다.

각 뮤텍스에 **우선순위 천장(ceiling)**을 미리 할당한다. 천장은 그 뮤텍스를 사용할 수 있는 모든 태스크 중 가장 높은 우선순위로 설정한다.

규칙: 태스크가 뮤텍스를 획득하면, 해당 태스크의 우선순위는 `max(현재 우선순위, 뮤텍스 천장)`으로 즉시 올라간다.

---

## 실제 구현 예제

### 예제 1: POSIX 스레드에서의 우선순위 천장 구현 (C)

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sched.h>
#include <time.h>

/*
 * POSIX Priority Ceiling Protocol 데모
 * Linux SCHED_FIFO + PTHREAD_PRIO_PROTECT로 구현
 */

#define PRIORITY_LOW     10
#define PRIORITY_MEDIUM  20
#define PRIORITY_HIGH    30

typedef struct {
    pthread_mutex_t mutex;
    pthread_mutexattr_t attr;
    char *name;
    volatile long shared_data;
} ProtectedResource;

ProtectedResource resource;

void log_time(const char *task, const char *action) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    printf("[%ld.%06ld] [%s] %s\n",
           ts.tv_sec, ts.tv_nsec / 1000, task, action);
    fflush(stdout);
}

int set_realtime_priority(int priority) {
    struct sched_param param;
    param.sched_priority = priority;
    return sched_setscheduler(0, SCHED_FIFO, &param);
}

void *low_priority_task(void *arg) {
    set_realtime_priority(PRIORITY_LOW);
    sleep(0);  // H, M보다 늦게 시작

    log_time("LOW", "trying to acquire mutex");
    pthread_mutex_lock(&resource.mutex);
    log_time("LOW", "acquired mutex — doing long work");

    /* 뮤텍스를 보유한 채 오래 걸리는 작업 시뮬레이션 */
    for (volatile long i = 0; i < 100000000L; i++) {
        resource.shared_data++;
    }

    log_time("LOW", "releasing mutex");
    pthread_mutex_unlock(&resource.mutex);
    log_time("LOW", "done");
    return NULL;
}

void *medium_priority_task(void *arg) {
    set_realtime_priority(PRIORITY_MEDIUM);
    usleep(50000);  // L이 뮤텍스를 잡은 후 시작

    log_time("MEDIUM", "starting — will preempt LOW if no PCP");
    /* 뮤텍스 없이 CPU 집약 작업 — PCP 없으면 L을 선점 */
    for (volatile long i = 0; i < 50000000L; i++);
    log_time("MEDIUM", "done");
    return NULL;
}

void *high_priority_task(void *arg) {
    set_realtime_priority(PRIORITY_HIGH);
    usleep(100000);  // L이 뮤텍스를 잡은 후 시작

    log_time("HIGH", "trying to acquire mutex");
    pthread_mutex_lock(&resource.mutex);
    log_time("HIGH", "acquired mutex — critical section");
    resource.shared_data = -1;  // 중요 작업
    pthread_mutex_unlock(&resource.mutex);
    log_time("HIGH", "done");
    return NULL;
}

int main() {
    /* Priority Ceiling Protocol 설정 */
    pthread_mutexattr_init(&resource.attr);
    pthread_mutexattr_setprotocol(&resource.attr, PTHREAD_PRIO_PROTECT);
    /* 천장 = 이 뮤텍스를 사용하는 가장 높은 우선순위 (HIGH=30) */
    pthread_mutexattr_setprioceiling(&resource.attr, PRIORITY_HIGH);

    pthread_mutex_init(&resource.mutex, &resource.attr);
    resource.shared_data = 0;
    resource.name = "shared_bus";

    pthread_t t_low, t_medium, t_high;
    pthread_attr_t thread_attr;
    pthread_attr_init(&thread_attr);
    pthread_attr_setinheritsched(&thread_attr, PTHREAD_EXPLICIT_SCHED);
    pthread_attr_setschedpolicy(&thread_attr, SCHED_FIFO);

    printf("=== Priority Ceiling Protocol Demo ===\n");
    printf("LOW=%d, MEDIUM=%d, HIGH=%d, Mutex Ceiling=%d\n\n",
           PRIORITY_LOW, PRIORITY_MEDIUM, PRIORITY_HIGH, PRIORITY_HIGH);

    pthread_create(&t_high, &thread_attr, high_priority_task, NULL);
    pthread_create(&t_medium, &thread_attr, medium_priority_task, NULL);
    pthread_create(&t_low, &thread_attr, low_priority_task, NULL);

    pthread_join(t_low, NULL);
    pthread_join(t_medium, NULL);
    pthread_join(t_high, NULL);

    printf("\nFinal shared_data = %ld\n", resource.shared_data);
    pthread_mutex_destroy(&resource.mutex);
    pthread_mutexattr_destroy(&resource.attr);
    return 0;
}
/*
PCP 활성화 시 기대 출력:
  LOW가 뮤텍스 획득 → 우선순위 30으로 즉시 승격
  MEDIUM(우선순위 20)이 LOW를 선점하지 못함
  LOW가 뮤텍스 해제 → HIGH가 즉시 실행
  예측 가능한 순서: LOW(작업 완료) → HIGH → MEDIUM
*/
```

### 예제 2: Python 시뮬레이션과 우선순위 역전 탐지

```python
import threading
import time
import heapq
from dataclasses import dataclass, field
from typing import Optional
from enum import IntEnum

class Priority(IntEnum):
    LOW = 1
    MEDIUM = 2
    HIGH = 3

@dataclass
class Task:
    name: str
    priority: Priority
    base_priority: Priority  # 원래 우선순위 보관
    mutex_held: Optional['InheritanceMutex'] = field(default=None, compare=False)

    def __lt__(self, other):
        return self.priority > other.priority  # 높은 우선순위가 먼저


class InheritanceMutex:
    """우선순위 상속을 구현한 뮤텍스 시뮬레이터"""

    def __init__(self, name: str):
        self.name = name
        self._lock = threading.Lock()
        self.owner: Optional[Task] = None
        self.waiters: list = []  # heap of (priority, task)
        self._log = []

    def acquire(self, task: Task) -> None:
        with self._lock:
            if self.owner is None:
                self.owner = task
                task.mutex_held = self
                self._log_event(f"[{task.name}] acquired {self.name}")
                return

            # 뮤텍스가 점유됨 — 우선순위 상속 적용
            self._log_event(f"[{task.name}] waiting for {self.name} held by [{self.owner.name}]")
            heapq.heappush(self.waiters, (task.priority, id(task), task))

            # 우선순위 상속: owner의 우선순위를 waiter 중 최고로 올림
            if task.priority > self.owner.priority:
                old = self.owner.priority
                self.owner.priority = task.priority
                self._log_event(
                    f"[Priority Inheritance] [{self.owner.name}] priority: "
                    f"{old.name} → {task.priority.name}"
                )

    def release(self, task: Task) -> Optional[Task]:
        with self._lock:
            if self.owner is not task:
                raise RuntimeError(f"{task.name} doesn't own {self.name}")

            self._log_event(f"[{task.name}] released {self.name}")
            # 원래 우선순위 복원
            task.priority = task.base_priority
            self._log_event(f"[Priority Restore] [{task.name}] back to {task.priority.name}")
            task.mutex_held = None
            self.owner = None

            # 다음 대기자에게 양도
            if self.waiters:
                _, _, next_task = heapq.heappop(self.waiters)
                self.owner = next_task
                next_task.mutex_held = self
                self._log_event(f"[{next_task.name}] acquired {self.name} (was waiting)")
                return next_task
            return None

    def _log_event(self, message: str):
        t = time.monotonic()
        entry = f"{t:.4f} {message}"
        self._log.append(entry)
        print(entry)

    def print_log(self):
        print("\n=== Mutex Event Log ===")
        for entry in self._log:
            print(f"  {entry}")


def simulate_priority_inversion():
    """우선순위 역전 시나리오 시뮬레이션"""
    shared_mutex = InheritanceMutex("shared_resource")

    task_low = Task("LOW", Priority.LOW, Priority.LOW)
    task_mid = Task("MID", Priority.MEDIUM, Priority.MEDIUM)
    task_high = Task("HIGH", Priority.HIGH, Priority.HIGH)

    results = []

    def run_low():
        time.sleep(0)
        shared_mutex.acquire(task_low)
        time.sleep(0.3)  # 긴 임계 구역
        shared_mutex.release(task_low)
        results.append(("LOW", time.monotonic()))

    def run_medium():
        time.sleep(0.05)
        # 뮤텍스 없이 CPU 작업
        time.sleep(0.2)
        results.append(("MID", time.monotonic()))

    def run_high():
        time.sleep(0.1)
        shared_mutex.acquire(task_high)
        # 임계 구역
        time.sleep(0.05)
        shared_mutex.release(task_high)
        results.append(("HIGH", time.monotonic()))

    threads = [
        threading.Thread(target=run_low, name="LOW"),
        threading.Thread(target=run_medium, name="MID"),
        threading.Thread(target=run_high, name="HIGH"),
    ]

    start = time.monotonic()
    for t in threads:
        t.start()
    for t in threads:
        t.join()

    print("\n=== 완료 순서 ===")
    results.sort(key=lambda x: x[1])
    for name, t in results:
        print(f"  {name}: +{t - start:.3f}s")

    # 우선순위 역전 감지
    order = [r[0] for r in results]
    expected = ["LOW", "HIGH", "MID"]
    if order != expected:
        print(f"\n⚠️  우선순위 역전 감지! 완료 순서: {order}, 기대: {expected}")
    else:
        print("\n✅ 우선순위 상속이 올바르게 동작함")


if __name__ == "__main__":
    print("=== Mars Pathfinder 버그 시뮬레이션 ===\n")
    simulate_priority_inversion()
```

---

## PIP vs PCP 비교와 선택 기준

| 특성 | 우선순위 상속 (PIP) | 우선순위 천장 (PCP) |
|------|-------------------|-------------------|
| **데드락 방지** | 불가 | 완전 보장 |
| **체인 블로킹** | 가능 | 최대 1회 블로킹 |
| **구현 복잡도** | 낮음 | 중간 |
| **런타임 오버헤드** | 낮음 | 약간 높음 |
| **천장 사전 계산** | 불필요 | 필요 |
| **POSIX 지원** | `PTHREAD_PRIO_INHERIT` | `PTHREAD_PRIO_PROTECT` |
| **적합한 환경** | 일반 RTOS | 항공·의료·자동차 (DO-178C, ISO 26262) |

---

## 주의사항 및 팁

**1. 임계 구역을 최대한 짧게 유지하라**
우선순위 역전의 근본 원인은 뮤텍스 보유 시간이다. 뮤텍스 안에서는 최소한의 작업만 하고, I/O나 긴 계산은 뮤텍스 밖으로 꺼내야 한다.

**2. 중간 우선순위 태스크 수를 제한하라**
PIP에서 중간 우선순위 태스크가 많을수록 체인 블로킹이 길어진다. PCP는 이 문제를 해결하지만 천장 계산이 필요하다.

**3. 뮤텍스 대신 메시지 큐 활용 고려**
공유 메모리 대신 메시지 패싱 방식을 사용하면 우선순위 역전 자체를 피할 수 있다. RTOS(FreeRTOS, VxWorks)의 큐 메커니즘은 이를 위해 설계되었다.

**4. Linux의 `SCHED_DEADLINE` 활용**
Linux 3.14+에서 `SCHED_DEADLINE` 스케줄러는 EDF(Earliest Deadline First)를 구현하며, `PTHREAD_PRIO_PROTECT`와 함께 사용하면 고성능 실시간 보장이 가능하다.

```bash
# chrt 명령으로 실시간 스케줄링 설정
sudo chrt --fifo 50 ./realtime_app

# /proc에서 현재 스케줄링 정책 확인
cat /proc/<PID>/sched
```

**5. Mars Pathfinder 수정 방법은 단 한 줄**
```c
// 수정 전: semaphoreCreate(SEM_BINARY)
// 수정 후: semaphoreCreate(SEM_BINARY | SEM_INVERSION_SAFE)
// → 우선순위 상속 활성화
```
이 플래그 하나로 수억 달러 미션의 위기를 해결했다.

---

## 참고 자료

- [Ubuntu Real-Time Docs: Priority Inversion and Inheritance](https://ubuntu.com/real-time/docs/explanation/priority-inversion-inheritance/)
- [What Really Happened on Mars (Mike Jones, NASA)](https://www.cs.cmu.edu/~rajkumar/mars.html)
- [Priority Inversion (Wikipedia)](https://en.wikipedia.org/wiki/Priority_inversion)
- [Sha, Rajkumar, Lehoczky — Priority Inheritance Protocols (1990)](https://ieeexplore.ieee.org/document/51106)
