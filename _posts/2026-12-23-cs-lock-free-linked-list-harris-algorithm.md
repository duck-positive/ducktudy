---
layout: post
title: "Lock-Free Linked List 완전 정복: Harris 알고리즘과 마킹 포인터로 잠금 없는 연결 리스트 구현하기"
date: 2026-12-23
categories: [cs, computer-science]
tags: [lock-free, concurrent-programming, harris-algorithm, cas, non-blocking, linked-list, java, cpp]
---

락(Lock)을 사용하는 전통적 연결 리스트는 한 스레드가 목록을 수정할 때 다른 모든 스레드가 대기해야 한다. 이는 고도의 동시성이 필요한 시스템에서 심각한 병목이 된다. Timothy Harris가 2001년 DISC(Distributed Computing Symposium)에서 발표한 **Lock-Free Linked List** 알고리즘은 비차단(Non-Blocking) 방식으로 삽입·삭제를 수행하며, 현대 데이터베이스 엔진, 메모리 할당자, 운영체제 커널의 동시성 자료구조에 광범위하게 응용된다.

## 개념 설명

### 마킹된 포인터 (Marked Pointer)

Harris 알고리즘의 핵심 아이디어는 **마킹된 포인터**다. 삭제는 두 단계로 이루어진다.

1. **논리적 삭제(Logical Deletion)**: 노드의 `next` 포인터의 최하위 비트(LSB)를 1로 마킹한다.
2. **물리적 삭제(Physical Deletion)**: 이후 삽입·탐색 시 마킹된 노드를 목록에서 실제로 제거한다.

포인터의 최하위 비트를 플래그로 사용할 수 있는 이유는, 현대 64비트 아키텍처에서 포인터가 최소 2 또는 4바이트 정렬되어 있어 최하위 비트는 항상 0이기 때문이다. 마킹은 `next` 포인터와 삭제 여부를 원자적으로 하나의 워드에 인코딩한다.

### 선형화 가능성 (Linearizability)

Harris 알고리즘의 모든 연산은 단일 CAS(Compare-And-Swap) 명령어가 성공하는 시점에 선형화된다.

- **삽입**: 이전 노드의 `next`를 새 노드로 교체하는 CAS가 성공하는 시점
- **삭제**: 타겟 노드의 `next` 포인터를 마킹하는 CAS가 성공하는 시점
- **검색**: 순수 읽기 연산으로 선형화 가능

이를 통해 외부 관찰자에게 모든 연산이 순간적으로 발생하는 것처럼 보이는 선형화 가능성을 보장한다.

### 발전성 보장 (Progress Guarantee)

Lock-Free 알고리즘은 최소한 **하나의 스레드는 항상 진행(progress)**함을 보장한다. 즉, 전체 시스템이 멈추는 상황(데드락, 라이블락)은 발생하지 않는다. 이는 웨이트 프리(Wait-Free)보다 약한 보장이지만, 실용적인 환경에서 락 기반보다 훨씬 높은 처리량을 달성한다.

## 왜 필요한가

### 1. 락 기반 자료구조의 근본적 문제

락 기반 연결 리스트는 세 가지 근본적 문제를 가진다.

- **데드락(Deadlock)**: 두 스레드가 서로의 락을 기다리는 상황
- **우선순위 역전(Priority Inversion)**: 낮은 우선순위 스레드가 락을 보유하면 높은 우선순위 스레드가 블록됨. Mars Pathfinder 사례로 유명하다.
- **조각 현상(Convoying)**: 락 보유 스레드가 선점되면 나머지 모든 스레드가 대기

### 2. 멀티코어 확장성

현대 서버는 수십~수백 개의 코어를 보유한다. 단일 뮤텍스로 보호된 자료구조는 코어 수가 증가할수록 경합이 심해져 성능이 오히려 저하된다. Lock-Free 자료구조는 CAS 실패 시 재시도하므로, 경합이 낮은 환경에서 선형적 확장성을 제공한다.

### 3. 데이터베이스와 메모리 할당자에서의 활용

현대 메모리 할당자(jemalloc, tcmalloc)는 프리 리스트(free list)를 Lock-Free 연결 리스트로 구현한다. 데이터베이스 버퍼 풀, OS 스케줄러의 런큐(run queue)도 유사한 기법을 사용한다.

## 실제 구현 예제

### 예제 1: Java AtomicMarkableReference를 이용한 Harris 알고리즘

Java의 `AtomicMarkableReference<T>`는 참조와 불리언 마크를 원자적으로 갱신할 수 있어 Harris 알고리즘 구현에 적합하다.

```java
import java.util.concurrent.atomic.AtomicMarkableReference;

public class LockFreeLinkedList<T extends Comparable<T>> {

    private static class Node<T> {
        final T key;
        // marked=true: 논리적으로 삭제된 노드
        final AtomicMarkableReference<Node<T>> next;

        Node(T key, Node<T> next) {
            this.key = key;
            this.next = new AtomicMarkableReference<>(next, false);
        }
    }

    private final Node<T> head;  // 센티넬: -∞
    private final Node<T> tail;  // 센티넬: +∞

    public LockFreeLinkedList() {
        tail = new Node<>(null, null);
        head = new Node<>(null, tail);
    }

    /**
     * find: key 위치의 [pred, curr]를 반환하고,
     * 경로에 있는 논리적 삭제 노드를 물리적으로 제거한다.
     */
    @SuppressWarnings("unchecked")
    private Node<T>[] find(T key) {
        Node<T> pred, curr, succ;
        boolean[] marked = {false};

        retry:
        while (true) {
            pred = head;
            curr = pred.next.getReference();

            while (true) {
                succ = curr.next.get(marked);

                // 현재 노드가 논리 삭제된 경우: 물리적으로 제거
                while (marked[0]) {
                    boolean snip = pred.next.compareAndSet(curr, succ, false, false);
                    if (!snip) continue retry;  // 충돌 → 처음부터 재시도
                    curr = succ;
                    succ = curr.next.get(marked);
                }

                if (curr == tail || curr.key.compareTo(key) >= 0) {
                    return new Node[]{pred, curr};
                }
                pred = curr;
                curr = succ;
            }
        }
    }

    /** 삽입: key가 없으면 삽입하고 true 반환 */
    public boolean add(T key) {
        while (true) {
            Node<T>[] nodes = find(key);
            Node<T> pred = nodes[0], curr = nodes[1];

            if (curr != tail && curr.key.compareTo(key) == 0) {
                return false;  // 이미 존재
            }
            Node<T> node = new Node<>(key, curr);
            if (pred.next.compareAndSet(curr, node, false, false)) {
                return true;
            }
            // CAS 실패: 다른 스레드가 pred를 수정했으므로 재시도
        }
    }

    /** 삭제: key가 있으면 논리적으로 삭제하고 true 반환 */
    public boolean remove(T key) {
        while (true) {
            Node<T>[] nodes = find(key);
            Node<T> pred = nodes[0], curr = nodes[1];

            if (curr == tail || curr.key.compareTo(key) != 0) {
                return false;  // 존재하지 않음
            }

            Node<T> succ = curr.next.getReference();
            // 1단계: curr.next를 마킹 (논리적 삭제)
            boolean snip = curr.next.compareAndSet(succ, succ, false, true);
            if (!snip) continue;  // 경쟁 스레드가 먼저 마킹한 경우 재시도

            // 2단계: 물리적 제거 시도 (실패해도 무방 — 다음 find가 처리)
            pred.next.compareAndSet(curr, succ, false, false);
            return true;
        }
    }

    /** 검색: 마킹되지 않은 노드만 유효 */
    public boolean contains(T key) {
        boolean[] marked = {false};
        Node<T> curr = head.next.getReference();
        while (curr != tail) {
            curr.next.get(marked);
            if (!marked[0] && curr.key.compareTo(key) == 0) {
                return true;
            }
            curr = curr.next.getReference();
        }
        return false;
    }
}
```

**멀티스레드 테스트:**

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class LockFreeListTest {
    public static void main(String[] args) throws InterruptedException {
        LockFreeLinkedList<Integer> list = new LockFreeLinkedList<>();
        int numThreads = 8;
        int opsPerThread = 10_000;
        AtomicInteger successInserts = new AtomicInteger(0);
        AtomicInteger successRemoves = new AtomicInteger(0);
        
        ExecutorService pool = Executors.newFixedThreadPool(numThreads);
        CountDownLatch latch = new CountDownLatch(numThreads);
        
        for (int t = 0; t < numThreads; t++) {
            final int threadId = t;
            pool.submit(() -> {
                for (int i = 0; i < opsPerThread; i++) {
                    int key = (threadId * opsPerThread + i) % 1000;
                    if (i % 2 == 0) {
                        if (list.add(key)) successInserts.incrementAndGet();
                    } else {
                        if (list.remove(key)) successRemoves.incrementAndGet();
                    }
                }
                latch.countDown();
            });
        }
        
        latch.await();
        pool.shutdown();
        System.out.printf("삽입 성공: %d, 삭제 성공: %d%n",
            successInserts.get(), successRemoves.get());
    }
}
```

### 예제 2: C++17 Lock-Free Linked List (std::atomic + Tagged Pointer)

```cpp
#include <atomic>
#include <cstdint>
#include <optional>
#include <cassert>

// 포인터의 최하위 비트를 삭제 마크로 사용
template<typename T>
struct Node {
    T key;
    std::atomic<uintptr_t> next;  // 마킹 포인터 인코딩

    Node(T k, Node* n) : key(k), next(encode(n, false)) {}

    static uintptr_t encode(Node* ptr, bool mark) {
        return reinterpret_cast<uintptr_t>(ptr) | (mark ? 1UL : 0UL);
    }
    static Node* ptr_of(uintptr_t val) {
        return reinterpret_cast<Node*>(val & ~uintptr_t(1));
    }
    static bool is_marked(uintptr_t val) {
        return val & 1UL;
    }
};

template<typename T>
class LockFreeList {
    Node<T>* head_;
    Node<T>* tail_;

public:
    LockFreeList() {
        tail_ = new Node<T>(T{}, nullptr);
        head_ = new Node<T>(T{}, tail_);
    }

    bool insert(T key) {
        while (true) {
            auto [pred, curr] = find(key);
            if (curr != tail_ && curr->key == key) return false;

            auto* node = new Node<T>(key, curr);
            uintptr_t expected = Node<T>::encode(curr, false);
            uintptr_t desired  = Node<T>::encode(node, false);

            if (pred->next.compare_exchange_strong(
                    expected, desired,
                    std::memory_order_release,
                    std::memory_order_relaxed)) {
                return true;
            }
            delete node;  // CAS 실패: 재시도
        }
    }

    bool remove(T key) {
        while (true) {
            auto [pred, curr] = find(key);
            if (curr == tail_ || curr->key != key) return false;

            uintptr_t succ_raw = curr->next.load(std::memory_order_acquire);
            Node<T>* succ = Node<T>::ptr_of(succ_raw);

            // 논리적 삭제: next 포인터 마킹
            uintptr_t expected = Node<T>::encode(succ, false);
            uintptr_t marked   = Node<T>::encode(succ, true);
            if (!curr->next.compare_exchange_strong(
                    expected, marked,
                    std::memory_order_acq_rel,
                    std::memory_order_relaxed)) {
                continue;  // 경합 → 재시도
            }

            // 물리적 삭제 시도
            uintptr_t pred_expected = Node<T>::encode(curr, false);
            pred->next.compare_exchange_strong(
                pred_expected,
                Node<T>::encode(succ, false),
                std::memory_order_release,
                std::memory_order_relaxed);
            return true;
        }
    }

    bool contains(T key) {
        Node<T>* curr = Node<T>::ptr_of(head_->next.load(std::memory_order_acquire));
        while (curr != tail_) {
            uintptr_t raw = curr->next.load(std::memory_order_acquire);
            bool marked = Node<T>::is_marked(raw);
            if (!marked && curr->key == key) return true;
            curr = Node<T>::ptr_of(raw);
        }
        return false;
    }

private:
    std::pair<Node<T>*, Node<T>*> find(T key) {
        while (true) {
            Node<T>* pred = head_;
            Node<T>* curr = Node<T>::ptr_of(
                head_->next.load(std::memory_order_acquire));

            while (true) {
                uintptr_t curr_raw = curr->next.load(std::memory_order_acquire);
                Node<T>* succ = Node<T>::ptr_of(curr_raw);
                bool is_marked = Node<T>::is_marked(curr_raw);

                if (is_marked) {
                    // 물리적 삭제 시도
                    uintptr_t expected = Node<T>::encode(curr, false);
                    if (!pred->next.compare_exchange_strong(
                            expected,
                            Node<T>::encode(succ, false),
                            std::memory_order_acq_rel,
                            std::memory_order_relaxed)) {
                        goto retry;  // 충돌 → 처음부터 재시도
                    }
                    curr = succ;
                } else {
                    if (curr == tail_ || curr->key >= key) {
                        return {pred, curr};
                    }
                    pred = curr;
                    curr = succ;
                }
            }
            retry:;
        }
    }
};
```

## 주의사항/팁

### 1. ABA 문제 (ABA Problem)

Lock-Free 알고리즘의 가장 위험한 함정이다. 스레드 A가 노드 X를 읽고 선점되는 사이, 스레드 B가 X를 삭제했다가 같은 주소에 새 노드를 할당하면, A의 CAS가 의도치 않게 성공한다. 해결책:

- **버전 카운터(태그드 포인터)**: 포인터와 버전 번호를 128비트 원자 타입에 함께 저장
- **해저드 포인터(Hazard Pointer)**: 읽은 포인터를 "위험 목록"에 등록해 회수 방지
- **에포크 기반 메모리 회수(EBR)**: 에포크 번호를 추적해 모든 스레드가 에포크를 넘긴 후에만 메모리 회수

Java의 `AtomicMarkableReference`는 내부적으로 쌍(pair) 객체를 생성하므로 ABA 문제를 사실상 해결한다.

### 2. 메모리 회수 문제

삭제된 노드를 즉시 `delete`할 수 없다. 다른 스레드가 여전히 해당 노드를 참조하고 있을 수 있기 때문이다. Java의 경우 GC가 처리하지만, C++에서는 반드시 Hazard Pointer나 Epoch-Based Reclamation을 구현해야 메모리 안전을 보장할 수 있다.

### 3. 메모리 순서(Memory Order) 선택

`std::atomic`의 `memory_order`를 신중히 선택해야 성능을 최대화할 수 있다. `seq_cst`는 가장 안전하지만 가장 느리다. 삽입·삭제의 CAS에는 `acq_rel`, 단순 로드에는 `acquire`, 단순 스토어에는 `release`를 사용하는 것이 권장된다.

### 4. 성능 프로파일링 필수

Lock-Free라고 해서 항상 빠른 것은 아니다. CAS 실패로 인한 재시도가 많은 고경합 환경에서는 오히려 락보다 느릴 수 있다. `perf stat`으로 `cache-misses`와 `instructions`를 측정해 실제 성능을 검증하는 것이 중요하다.

### 5. 정렬된 연결 리스트의 한계

Harris 알고리즘은 정렬된 연결 리스트를 위해 설계되었다. 비정렬 연결 리스트나 스택/큐에는 Michael-Scott Queue, Treiber Stack 등 더 적합한 Lock-Free 자료구조가 있다.

## 참고 자료

- [Harris, T. L. (2001). A Pragmatic Implementation of Non-Blocking Linked Lists - Cambridge CL](https://www.cl.cam.ac.uk/netos/papers/2001-caslists.pdf)
- [Systems Research Group – NetOS, Lock-free Project](https://www.cl.cam.ac.uk/Research/SRG/netos/lock-free/)
- [Non-blocking linked list - Wikipedia](https://en.wikipedia.org/wiki/Non-blocking_linked_list)
- [The Art of Multiprocessor Programming - Herlihy & Shavit](https://dl.acm.org/doi/book/10.5555/2385452)
