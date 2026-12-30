---
layout: post
title: "Treiber Stack과 Elimination-Backoff Stack 완전 정복: 락-프리 스택의 원리와 구현"
date: 2026-12-30
categories: [cs, computer-science]
tags: [lock-free, concurrent, stack, ABA, elimination-backoff, CAS, atomic, wait-free]
---

락-프리(lock-free) 스택은 뮤텍스 없이 원자적 연산(CAS, Compare-And-Swap)만으로 동시성을 처리하는 자료구조다. 1986년 R. Kent Treiber가 IBM 기술 보고서에서 처음 제안한 **Treiber 스택**이 가장 단순한 락-프리 스택 구현이며, 2004년 Hendler, Shavit, Yerushalmi가 제안한 **Elimination-Backoff 스택**은 고부하 환경에서 더 뛰어난 확장성을 제공한다.

## 개념 설명

락-기반 스택(mutex stack)의 근본적인 문제는 뮤텍스를 보유한 스레드가 선점(preempt)되면 모든 대기 스레드가 블록된다는 것이다. 멀티코어 환경에서 이는 심각한 성능 저하로 이어진다.

**락-프리 알고리즘의 핵심 보장:**
- **블로킹 없음**: 스레드 하나가 멈춰도 다른 스레드는 계속 진행
- **락-프리(lock-free)**: 항상 적어도 하나의 스레드가 유한 시간 내 완료 보장
- **웨이트-프리(wait-free)**: 모든 스레드가 유한 시간 내 완료 보장 (더 강한 보장)

Treiber 스택은 `Compare-And-Swap(CAS)` 단일 원자 연산으로 push/pop을 구현한다. CAS의 의미:

```
CAS(addr, expected, new_val):
    if *addr == expected:
        *addr = new_val
        return true  // 성공
    return false     // 실패 (다른 스레드가 먼저 변경함)
```

이 연산이 원자적으로 수행되므로, 여러 스레드가 동시에 head를 갱신하려 해도 하나만 성공하고 나머지는 재시도한다.

## 왜 필요한가

멀티코어 환경에서 동시 push/pop 연산이 빈번한 경우(스레드 풀, 작업 큐, 연산자 스택 등) 뮤텍스의 경합 비용이 병목이 된다.

**Treiber 스택의 장점:**
- 스레드 안전성을 O(1) 오버헤드로 달성
- 단일 CAS 연산으로 push/pop 완료
- 뮤텍스와 달리 우선순위 역전(priority inversion) 없음

**한계:** 순수 Treiber 스택은 다수의 스레드가 동시에 같은 head를 경쟁할 때 CAS 실패율이 O(n)으로 증가한다. 스레드 수가 늘수록 성능이 오히려 저하되는 현상이 발생한다. Elimination-Backoff 스택은 이 확장성 문제를 해결한다.

## ABA 문제

Treiber 스택의 가장 중요한 함정은 **ABA 문제**다:

1. 스레드 T1이 `head = A` (A.next = B)를 읽음
2. T2가 A를 pop → B를 pop → A를 다시 push (A.next는 이제 null)
3. T1의 CAS: `expected=A, new=A.next(=null)` → 성공! 하지만 B가 스택에서 사라짐

이 문제를 해결하는 방법:

| 방법 | 설명 | 환경 |
|------|------|------|
| 버전 태그드 포인터 | 포인터 + 단조 증가 카운터를 원자적 갱신 | C/C++ |
| 해저드 포인터 | 사용 중인 포인터를 전역에 등록 | C/C++ |
| Epoch 기반 회수 | 주기적으로 안전한 메모리 해제 | C/C++, Rust |
| GC 환경 | 언어 런타임이 ABA 자동 해결 | Java, Go, Kotlin |

## 실제 구현 예제

### 예제 1: C++ Treiber 스택 (버전 태그드 포인터로 ABA 방지)

```cpp
#include <atomic>
#include <optional>
#include <memory>

template<typename T>
class TreiberStack {
private:
    struct Node {
        T value;
        Node* next;
        explicit Node(T v) : value(std::move(v)), next(nullptr) {}
    };

    // 버전 태그드 포인터: ABA 방지
    struct TaggedPtr {
        Node* ptr;
        uintptr_t tag;  // 단조 증가 카운터

        bool operator==(const TaggedPtr& o) const noexcept {
            return ptr == o.ptr && tag == o.tag;
        }
    };

    std::atomic<TaggedPtr> head_{TaggedPtr{nullptr, 0}};

public:
    void push(T value) {
        Node* newNode = new Node(std::move(value));
        TaggedPtr oldHead = head_.load(std::memory_order_relaxed);
        TaggedPtr newHead;
        do {
            newNode->next = oldHead.ptr;
            newHead = {newNode, oldHead.tag + 1};
        } while (!head_.compare_exchange_weak(
            oldHead, newHead,
            std::memory_order_release,   // 쓰기 완료 전파
            std::memory_order_relaxed));
    }

    std::optional<T> pop() {
        TaggedPtr oldHead = head_.load(std::memory_order_acquire);
        TaggedPtr newHead;
        do {
            if (oldHead.ptr == nullptr) return std::nullopt;
            newHead = {oldHead.ptr->next, oldHead.tag + 1};
        } while (!head_.compare_exchange_weak(
            oldHead, newHead,
            std::memory_order_acquire,   // 읽기 순서 보장
            std::memory_order_relaxed));

        T value = std::move(oldHead.ptr->value);
        // 주의: 여기서 직접 delete는 ABA 위험. 실제로는 해저드 포인터 필요.
        // 간단한 테스트 코드에서만 사용.
        delete oldHead.ptr;
        return value;
    }

    bool empty() const noexcept {
        return head_.load(std::memory_order_relaxed).ptr == nullptr;
    }
};

// 사용 예시
int main() {
    TreiberStack<int> stack;

    // 여러 스레드에서 동시에 호출 가능
    stack.push(1);
    stack.push(2);
    stack.push(3);

    while (auto val = stack.pop()) {
        // 3, 2, 1 순으로 출력 (LIFO)
        printf("%d\n", *val);
    }
}
```

**메모리 순서 선택 가이드:**
- `memory_order_release`: write 직전에 모든 이전 write가 완료됨을 보장
- `memory_order_acquire`: read 이후의 모든 read/write가 이후에 실행됨을 보장
- `memory_order_seq_cst`: 가장 강하지만 성능 비용이 큼 (TSO 아키텍처에서만 의미 있음)

### 예제 2: Java Elimination-Backoff Stack (고부하 확장성)

```java
import java.util.concurrent.atomic.*;
import java.util.Random;

/**
 * Elimination-Backoff Stack: 고부하 시 push/pop 스레드가 직접 교환
 * 참고: Hendler, Shavit, Yerushalmi (SPAA 2004)
 */
public class EliminationBackoffStack<T> {
    private static final int ELIMINATION_SIZE = 8;
    private static final long TIMEOUT_NS = 5_000L; // 5마이크로초 대기

    private final AtomicReference<Node<T>> top = new AtomicReference<>(null);

    // 소거 배열: push-pop 짝 교환용 슬롯 배열
    @SuppressWarnings("unchecked")
    private final AtomicReference<T>[] eliminationArray =
        new AtomicReference[ELIMINATION_SIZE];

    private final ThreadLocal<Random> rng =
        ThreadLocal.withInitial(Random::new);

    private static class Node<T> {
        final T value;
        Node<T> next;
        Node(T v) { this.value = v; }
    }

    public EliminationBackoffStack() {
        for (int i = 0; i < ELIMINATION_SIZE; i++) {
            eliminationArray[i] = new AtomicReference<>(null);
        }
    }

    public void push(T value) {
        Node<T> node = new Node<>(value);
        while (true) {
            // 1단계: 직접 Treiber 스택 CAS 시도
            Node<T> oldTop = top.get();
            node.next = oldTop;
            if (top.compareAndSet(oldTop, node)) return; // 성공

            // 2단계: CAS 실패 → 소거 배열에서 대응하는 pop 스레드 탐색
            int idx = rng.get().nextInt(ELIMINATION_SIZE);
            AtomicReference<T> slot = eliminationArray[idx];
            if (slot.compareAndSet(null, value)) {
                // 슬롯 등록 성공: pop 스레드가 소거해주길 기다림
                long deadline = System.nanoTime() + TIMEOUT_NS;
                while (System.nanoTime() < deadline) {
                    if (slot.get() == null) return; // 소거 성공 (pop이 가져감)
                    Thread.onSpinWait();
                }
                // 타임아웃: 소거 취소, 다시 Treiber 스택 시도
                slot.compareAndSet(value, null);
            }
        }
    }

    public T pop() {
        while (true) {
            // 1단계: 직접 Treiber 스택 CAS 시도
            Node<T> oldTop = top.get();
            if (oldTop != null) {
                if (top.compareAndSet(oldTop, oldTop.next)) {
                    return oldTop.value; // 성공
                }
            }

            // 2단계: CAS 실패 → 소거 배열에서 대응하는 push 스레드 탐색
            int idx = rng.get().nextInt(ELIMINATION_SIZE);
            AtomicReference<T> slot = eliminationArray[idx];
            T value = slot.get();
            if (value != null && slot.compareAndSet(value, null)) {
                return value; // 소거 성공: push 스레드와 직접 교환
            }
        }
    }

    // 간단한 멀티스레드 테스트
    public static void main(String[] args) throws Exception {
        EliminationBackoffStack<Integer> stack = new EliminationBackoffStack<>();
        int numThreads = 8;
        int opsPerThread = 100_000;
        Thread[] threads = new Thread[numThreads];

        for (int t = 0; t < numThreads; t++) {
            final int tid = t;
            threads[t] = new Thread(() -> {
                for (int i = 0; i < opsPerThread; i++) {
                    if (tid % 2 == 0) stack.push(tid * opsPerThread + i);
                    else stack.pop();
                }
            });
        }

        long start = System.nanoTime();
        for (Thread th : threads) th.start();
        for (Thread th : threads) th.join();
        long elapsed = System.nanoTime() - start;
        System.out.printf("완료: %d 스레드, %d 연산, %.1f ms%n",
            numThreads, numThreads * opsPerThread, elapsed / 1e6);
    }
}
```

**Elimination-Backoff 원리 요약:**
1. push 스레드가 소거 배열의 임의 슬롯에 값을 등록
2. pop 스레드가 같은 슬롯에서 값을 가져가면 → 직접 교환 (스택 head 불필요)
3. 고부하 환경에서 스택 head의 경합을 소거 배열로 분산 → 선형 확장성

## 성능 비교

| 알고리즘 | 낮은 경합 | 높은 경합 | 메모리 | 복잡도 |
|---------|---------|---------|-------|-------|
| Lock 기반 | 빠름 | 느림 | 적음 | 낮음 |
| Treiber Stack | 빠름 | 중간 | 적음 | 중간 |
| Elimination-Backoff | 중간 | 매우 빠름 | 약간 많음 | 높음 |

## 주의사항/팁

**1. GC 없는 환경에서의 안전한 메모리 회수**

```cpp
// 간단한 해저드 포인터 아이디어 (실제로는 folly/hazptr 사용 권장)
// 각 스레드가 현재 접근 중인 포인터를 전역 레지스트리에 등록
// 회수 전에 모든 스레드의 해저드 포인터를 확인

// C++17 이상 환경: folly::hazptr 활용
#include <folly/synchronization/Hazptr.h>
// folly::hazptr_obj_base 상속받아 안전한 회수 구현
```

**2. Java에서의 ABA 미발생 이유**

GC가 있는 Java에서는 pop으로 제거된 노드의 메모리가 즉시 재사용되지 않는다. 따라서 `compareAndSet`이 성공할 때 해당 노드가 아직 같은 메모리 주소에 살아있음을 보장할 수 없다. 그러나 `AtomicReference`는 객체 참조(identity)로 비교하므로, GC가 같은 주소를 재활용할 가능성이 없어 ABA가 발생하지 않는다.

**3. 언제 어떤 구현을 선택할 것인가**

- **스레드 수 ≤ 4, 경합 낮음**: Treiber 스택으로 충분
- **스레드 수 많음, push/pop 비율 ≈ 1:1**: Elimination-Backoff
- **GC 환경 (JVM, Go)**: `java.util.concurrent.ConcurrentLinkedDeque` 등 표준 라이브러리 활용
- **GC 없는 C++ 프로덕션**: folly, libcds 등 검증된 락-프리 라이브러리 사용

**4. `compare_exchange_weak` vs `compare_exchange_strong`**

`weak`는 가짜 실패(spurious failure)가 발생할 수 있지만, x86에서는 차이가 없다. ARM 등 LL/SC 기반 아키텍처에서는 `weak`가 더 효율적이다. 루프 안에서는 항상 `weak`를 사용하라.

## 참고 자료
- [Treiber stack - Wikipedia](https://en.wikipedia.org/wiki/Treiber_stack)
- [A Dynamic Elimination-Combining Stack Algorithm (arXiv)](https://arxiv.org/pdf/1106.6304)
- [A Scalable Lock-Free Stack Algorithm - Hendler et al.](https://www.academia.edu/18011822/A_scalable_lock_free_stack_algorithm)
- [Rely/Guarantee, Refinement and the ABA Problem (arXiv)](https://arxiv.org/pdf/2311.15250)
