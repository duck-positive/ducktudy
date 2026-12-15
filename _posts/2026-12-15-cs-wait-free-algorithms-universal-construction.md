---
layout: post
title: "Wait-Free 알고리즘 완전 정복: 모든 스레드가 유한 시간 안에 완료되는 동시성의 성배"
date: 2026-12-15
categories: [cs, computer-science]
tags: [concurrency, wait-free, lock-free, consensus, algorithms, distributed-systems]
---

## Wait-Free 알고리즘이란 무엇인가?

현대 멀티코어 시스템에서 동시성 프로그래밍은 성능을 극대화하는 핵심이다. 그런데 우리가 흔히 사용하는 뮤텍스(mutex)나 세마포어 기반 동기화는 근본적인 문제를 안고 있다. 하나의 스레드가 락을 보유한 채 선점(preempt)되거나 느려지면, 다른 모든 스레드가 무한정 대기할 수 있다.

이 문제를 해결하기 위해 동시성 연구는 **진행 보장(progress guarantee)** 개념을 체계화했다. 약한 것부터 강한 것 순서로 나열하면 다음과 같다.

| 수준 | 정의 | 대표 사례 |
|---|---|---|
| Obstruction-Free | 혼자 실행되면 유한 시간 내에 완료 | Software Transactional Memory |
| Lock-Free | 전체 시스템이 항상 진전됨 (일부 스레드는 굶을 수 있음) | Michael-Scott Queue, Harris List |
| Wait-Free | **모든** 스레드가 유한 단계 내에 반드시 완료 | Herlihy Universal Construction |
| Wait-Free Bounded | 모든 스레드가 최대 B단계 내에 완료 | 실용적 Wait-free 알고리즘 |

**Wait-free**는 가장 강한 보장이다. 어떤 스레드도 다른 스레드에 의해 무한정 지연될 수 없다. 실시간 시스템, 금융 거래, 의료 장비 소프트웨어처럼 최악 응답 시간을 보장해야 하는 환경에서 필수적이다.

## 왜 Wait-Free가 필요한가?

### Lock-Free의 한계

Lock-free 알고리즘은 전체 시스템의 진전을 보장하지만, 개별 스레드는 기아 상태(starvation)에 빠질 수 있다. 예를 들어 CAS(Compare-And-Swap) 기반 카운터에서 경쟁이 심할 때 특정 스레드만 계속 CAS에 실패할 수 있다.

```cpp
// Lock-Free 카운터: 개별 스레드 기아 가능
#include <atomic>
#include <thread>
#include <vector>
#include <iostream>

std::atomic<int> counter{0};

// Lock-free: 전체 진전은 보장되나 특정 스레드가 계속 실패할 수 있음
void lock_free_increment(int iterations) {
    for (int i = 0; i < iterations; ++i) {
        int expected = counter.load(std::memory_order_relaxed);
        // CAS 실패 시 무한 재시도 → 이론적으로 기아 가능
        while (!counter.compare_exchange_weak(
            expected, expected + 1,
            std::memory_order_release,
            std::memory_order_relaxed)) {
            // expected는 compare_exchange_weak에 의해 자동 갱신됨
        }
    }
}

// Wait-Free 카운터: fetch_add는 하드웨어 수준 원자적 연산
// 단일 명령으로 완료 → 모든 스레드 유한 시간 보장
void wait_free_increment(int iterations) {
    for (int i = 0; i < iterations; ++i) {
        // x86의 LOCK XADD 명령: 무조건 성공, 재시도 없음
        counter.fetch_add(1, std::memory_order_relaxed);
    }
}

int main() {
    const int N_THREADS = 8;
    const int ITERS = 1000000;

    counter.store(0);
    std::vector<std::thread> threads;
    for (int i = 0; i < N_THREADS; ++i)
        threads.emplace_back(wait_free_increment, ITERS);
    for (auto& t : threads) t.join();

    std::cout << "Expected: " << N_THREADS * ITERS
              << ", Got: " << counter.load() << "\n";
    return 0;
}
```

`fetch_add`는 x86에서 `LOCK XADD` 단일 명령으로 구현되어 진정한 wait-free다. 반면 CAS 루프는 경쟁이 없어야만 wait-free에 가까워진다.

## 합의 번호(Consensus Number) — Herlihy의 불가능성 계층

Maurice Herlihy는 1991년 획기적인 논문 ["Wait-Free Synchronization"](https://cs.brown.edu/~mph/Herlihy91/p124-herlihy.pdf)에서 **합의 번호(consensus number)** 개념을 도입했다. 임의의 동기화 객체에 대해, 그 객체가 wait-free로 n-스레드 합의(consensus) 문제를 풀 수 있는 최대 n을 합의 번호라 한다.

| 객체 | 합의 번호 |
|---|---|
| 원자적 레지스터(read/write) | 1 |
| Test-And-Set, Fetch-And-Add, Swap | 2 |
| Queue (enqueue/dequeue) | 2 |
| Compare-And-Swap (CAS) | ∞ |
| Load-Linked/Store-Conditional (LL/SC) | ∞ |

**핵심 정리**: 합의 번호 ≥ n인 객체는 n개 스레드에 대해 임의의 wait-free 자료구조를 구현하는 **Universal Construction**의 기반이 된다.

### n-스레드 합의 문제

각 스레드가 초기값을 가지고 모두 같은 하나의 값에 동의해야 한다:
- **합의(Agreement)**: 모든 스레드가 같은 값을 결정
- **유효성(Validity)**: 결정된 값은 어떤 스레드의 초기값
- **종료(Termination)**: 모든 비고장 스레드는 유한 시간 내에 결정

## 실제 구현: Herlihy의 Universal Construction

Universal Construction은 모든 순차적 자료구조를 wait-free 동시성 버전으로 변환하는 범용 메서드다. 핵심 아이디어는 **help(도움)** 메커니즘이다: 느린 스레드의 작업을 빠른 스레드가 대신 수행해 준다.

```python
"""
Wait-Free Universal Construction (Python 개념 구현)
실제 환경에서는 CAS를 하드웨어 원자적 연산으로 대체해야 함
"""
import threading
from dataclasses import dataclass, field
from typing import Any, Optional, Callable
from copy import deepcopy

# 불변(immutable) 상태 스냅샷 — 함수형 접근
@dataclass
class SeqObject:
    """순차적으로 정확한 임의의 객체를 모델링"""
    state: Any

    def apply(self, operation: Callable) -> tuple:
        """연산 적용 후 (새 상태, 반환값) 반환"""
        new_state = deepcopy(self.state)
        result = operation(new_state)
        return SeqObject(new_state), result


@dataclass
class Invocation:
    """대기 중인 연산 디스크립터"""
    thread_id: int
    operation: Callable
    result: Optional[Any] = None
    done: bool = False


class WaitFreeObject:
    """
    Universal Construction 기반 Wait-Free 래퍼
    
    - announce[]: 각 스레드의 대기 중인 연산 공표 배열
    - head: 현재 커밋된 상태 체인의 헤드 (CAS로 업데이트)
    - 각 스레드는 자신의 연산을 announce에 등록한 뒤
      head를 경쟁적으로 갱신 — 단, 다른 스레드의 announce도 먼저 처리 (help)
    """
    def __init__(self, initial_state: Any, n_threads: int):
        self._obj = SeqObject(initial_state)
        self._n = n_threads
        self._announce: list[Optional[Invocation]] = [None] * n_threads
        self._lock = threading.Lock()  # 개념 설명용 — 실제론 CAS로 대체
        self._seq = 0  # 순서 보장용 시퀀스 번호

    def invoke(self, thread_id: int, operation: Callable) -> Any:
        """
        Wait-Free 연산 수행
        1. announce에 등록 (공표)
        2. 다른 스레드의 announce를 순서대로 처리 (help)
        3. 자신의 announce가 처리됐으면 결과 반환
        """
        inv = Invocation(thread_id=thread_id, operation=operation)
        self._announce[thread_id] = inv

        # Help phase: 모든 대기 중인 연산 처리
        with self._lock:
            # 실제 구현에서는 CAS 기반 로그 체인으로 구현
            for i in range(self._n):
                pending = self._announce[i]
                if pending is not None and not pending.done:
                    self._obj, result = self._obj.apply(pending.operation)
                    pending.result = result
                    pending.done = True

        # 자신의 결과 회수
        result = inv.result
        self._announce[thread_id] = None
        return result


# --- 사용 예시: Wait-Free Stack ---

def demo():
    stack_state = []

    def push(val):
        def _push(state):
            state.append(val)
            return True
        return _push

    def pop():
        def _pop(state):
            if not state:
                return None
            return state.pop()
        return _pop

    obj = WaitFreeObject(stack_state, n_threads=4)
    results = []
    lock = threading.Lock()

    def worker(tid, ops):
        for op in ops:
            r = obj.invoke(tid, op)
            with lock:
                results.append((tid, r))

    threads = [
        threading.Thread(target=worker, args=(0, [push(10), push(20), pop()])),
        threading.Thread(target=worker, args=(1, [push(30), pop(), pop()])),
        threading.Thread(target=worker, args=(2, [push(40), push(50)])),
        threading.Thread(target=worker, args=(3, [pop(), push(60)])),
    ]
    for t in threads: t.start()
    for t in threads: t.join()
    print("All operations completed:", results)

if __name__ == "__main__":
    demo()
```

이 구현의 핵심은 `announce` 배열이다. 각 스레드는 자신의 연산을 공개적으로 등록하고, 다른 스레드들이 그것을 대신 실행해 줄 수 있다. 이로써 어떤 스레드가 느려지거나 선점되어도, 나머지 스레드 중 하나가 그 작업을 완료해 준다.

## Wait-Free의 실용적 비용

### 성능 트레이드오프

Wait-free는 이론적으로 완벽하지만 실용적 비용이 있다:

1. **Help Overhead**: 모든 스레드가 서로의 작업을 도와야 하므로 연산당 O(n) 추가 작업 발생
2. **복잡도**: 구현이 lock-free에 비해 훨씬 복잡
3. **메모리 사용량**: announce 배열 등 추가 메모리 필요

### 실용적 Wait-Free 자료구조

현대 연구에서는 **실용적 wait-free** 접근법이 선호된다:

- **Wait-Free Bounded Queue (Kogan-Petrank 2011)**: 각 연산이 O(n) 단계 내에 완료되는 큐
- **Wait-Free Resizable Hash Table**: CAS와 helping을 결합한 해시 테이블
- **Java의 `java.util.concurrent`**: 대부분 lock-free지만 `LongAdder`는 셀 분할로 wait-free에 가까운 성능 달성

### 하드웨어 지원

현대 아키텍처에서 wait-free를 직접 지원하는 명령어들:
- `FETCH_AND_ADD` (x86: `LOCK XADD`) — 합의 번호 2
- `CAS` / `CMPXCHG` (x86) — 합의 번호 ∞
- `LL/SC` (ARM: `LDXR/STXR`) — 합의 번호 ∞

## 주의사항과 실전 팁

### 1. Wait-Free가 항상 Lock-Free보다 빠르지 않다
스레드 수가 적을 때 helping 오버헤드가 오히려 성능을 저하시킨다. 경쟁이 낮은 환경에서는 lock-free로도 충분하다.

### 2. ABA 문제 주의
CAS 기반 구현에서는 ABA 문제가 발생할 수 있다. 128비트 CAS (x86의 `CMPXCHG16B`)나 Hazard Pointer, 버전 카운터를 활용해야 한다.

### 3. 메모리 순서(Memory Order) 엄격히 관리
Wait-free 알고리즘에서 잘못된 메모리 순서는 정확성을 깨뜨린다. `std::memory_order_seq_cst`를 기본으로 사용하고, 성능 최적화 시 신중하게 완화된 순서를 적용하라.

### 4. 선형화 가능성(Linearizability) 증명 필수
Wait-free 자료구조를 구현했다면 각 연산이 원자적으로 실행되는 선형화 포인트(linearization point)를 명시적으로 증명해야 한다.

### 5. 현실적 선택
- 실시간 시스템, 항공/의료 소프트웨어: Wait-free 필수
- 고성능 서버, 게임 엔진: Lock-free로 대부분 충분
- 일반 비즈니스 로직: 뮤텍스로도 충분

Wait-free 알고리즘은 동시성 이론의 정점이다. Herlihy의 불가능성 계층 정리는 "무엇이 가능하고 무엇이 불가능한가"를 엄밀하게 정의함으로써, 오늘날 우리가 사용하는 모든 동시성 기초 연산—CAS, fetch-add, LL/SC—의 이론적 토대를 마련했다.

## 참고 자료

- [Wait-Free Synchronization (Herlihy, 1991)](https://cs.brown.edu/~mph/Herlihy91/p124-herlihy.pdf)
- [MIT 6.852: Distributed Algorithms - Lecture 21](https://ocw.mit.edu/courses/6-852j-distributed-algorithms-fall-2009/)
- [A Simple Object that Spans the Whole Consensus Hierarchy (arXiv)](https://arxiv.org/abs/1802.00678)
- [Wikipedia: Non-blocking algorithm](https://en.wikipedia.org/wiki/Non-blocking_algorithm)
