---
layout: post
title: "Hazard Pointers 완전 정복: 락-프리 자료구조에서 안전하게 메모리를 해제하는 법"
date: 2026-12-27
categories: [cs, computer-science]
tags: [lock-free, concurrent-programming, memory-reclamation, hazard-pointer, c++, systems]
---

락-프리(lock-free) 프로그래밍은 뮤텍스 없이 여러 스레드가 공유 자료구조에 동시에 접근할 수 있게 해 준다. 그런데 여기에는 함정이 있다. 한 스레드가 노드를 제거했을 때 다른 스레드가 아직 그 노드에 접근 중이라면, 메모리를 `delete`하는 순간 **use-after-free** 버그가 발생한다. **Hazard Pointers**(위험 포인터)는 Maged M. Michael이 2004년에 발표한 기법으로, 추가적인 뮤텍스 없이 이 문제를 해결한다.

---

## 왜 락-프리 자료구조에서 메모리 해제가 위험한가

전통적인 연결 리스트에서 노드를 제거할 때는 뮤텍스를 잡고 있으므로, 제거와 해제가 원자적으로 일어난다. 하지만 락-프리 연결 리스트의 경우를 생각해 보자.

```
스레드 A: head -> N1 -> N2 -> N3
          N1을 제거하기로 결정, CAS로 head를 N2로 교체
          
스레드 B: N1을 읽어 포인터를 보유 중 (아직 N1->next를 읽지 않음)

스레드 A: delete N1; // ← 위험! 스레드 B가 N1을 아직 사용 중
스레드 B: N1->next 접근 → 해제된 메모리 참조 → 크래시
```

이 문제를 **안전한 메모리 재사용(safe memory reclamation, SMR)** 문제라고 한다. 락이 없으면 어떤 스레드가 어떤 포인터를 "현재 사용 중"인지 알 방법이 없다.

---

## Hazard Pointers의 핵심 아이디어

각 스레드는 자신이 현재 접근 중인 포인터를 **전역적으로 공개(publish)** 한다. 메모리를 해제하려는 스레드는 해제하려는 주소가 어떤 스레드의 위험 포인터에도 등록되어 있지 않을 때만 해제한다.

구체적인 프로토콜은 다음과 같다:

1. 스레드 T가 포인터 P를 역참조하기 **전에**, `hazard[T] = P`로 등록한다.
2. 등록 후 P가 여전히 유효한지(자료구조에서 제거되지 않았는지) 재확인한다.
3. P를 다 쓴 뒤에 `hazard[T] = nullptr`로 해제한다.
4. 삭제된 노드는 즉시 `delete`하지 않고 **보류 목록(retired list)**에 넣는다.
5. 보류 목록이 임계값(예: 2H개, H는 위험 포인터 총 개수)에 달하면 **스캔(Scan)**을 수행한다.
6. 스캔: 현재 모든 위험 포인터 집합 S를 수집한 뒤, 보류 목록 중 S에 없는 것만 실제로 `delete`한다.

---

## 구현 예제 1: 기본 Hazard Pointer 프레임워크 (C++17)

```cpp
#include <atomic>
#include <array>
#include <vector>
#include <algorithm>
#include <cassert>
#include <thread>

// 최대 스레드 수와 스레드당 위험 포인터 개수
static constexpr int MAX_THREADS = 64;
static constexpr int HAZARD_PER_THREAD = 2;

// 전역 위험 포인터 테이블 (lock-free 접근)
struct HazardTable {
    std::atomic<void*> slot[MAX_THREADS][HAZARD_PER_THREAD] = {};
} g_hazard;

// 스레드 로컬 보류 목록
thread_local std::vector<void*> g_retired;
thread_local int g_tid = -1;

// 스레드 ID 할당 (실제 구현에서는 더 견고하게 처리)
static std::atomic<int> g_tid_counter{0};
int get_tid() {
    if (g_tid == -1) g_tid = g_tid_counter.fetch_add(1);
    assert(g_tid < MAX_THREADS);
    return g_tid;
}

// 위험 포인터 등록: 접근하려는 포인터를 먼저 공개
template<typename T>
T* protect(std::atomic<T*>& ptr, int slot_idx = 0) {
    T* p;
    do {
        p = ptr.load(std::memory_order_relaxed);
        // 위험 포인터 공개 (store-load fence 발생)
        g_hazard.slot[get_tid()][slot_idx].store(p, std::memory_order_seq_cst);
        // 재확인: p가 아직 ptr에 있는지 검증
    } while (ptr.load(std::memory_order_acquire) != p);
    return p;
}

// 위험 포인터 해제
void unprotect(int slot_idx = 0) {
    g_hazard.slot[get_tid()][slot_idx].store(nullptr, std::memory_order_release);
}

// 보류 목록에 추가
void retire(void* p) {
    g_retired.push_back(p);
    
    // 임계값 초과 시 스캔
    static const int THRESHOLD = 2 * MAX_THREADS * HAZARD_PER_THREAD;
    if ((int)g_retired.size() >= THRESHOLD) {
        // 모든 위험 포인터 수집
        std::vector<void*> hazards;
        for (int t = 0; t < MAX_THREADS; t++)
            for (int s = 0; s < HAZARD_PER_THREAD; s++) {
                void* hp = g_hazard.slot[t][s].load(std::memory_order_acquire);
                if (hp) hazards.push_back(hp);
            }
        std::sort(hazards.begin(), hazards.end());
        
        // 위험하지 않은 것만 해제
        g_retired.erase(
            std::remove_if(g_retired.begin(), g_retired.end(),
                [&](void* x) {
                    if (!std::binary_search(hazards.begin(), hazards.end(), x)) {
                        ::operator delete(x);
                        return true;
                    }
                    return false;
                }),
            g_retired.end()
        );
    }
}
```

---

## 구현 예제 2: Hazard Pointer를 활용한 락-프리 스택

```cpp
#include <atomic>
#include <optional>

template<typename T>
class LockFreeStack {
    struct Node {
        T value;
        Node* next;
        explicit Node(T v) : value(std::move(v)), next(nullptr) {}
    };

    std::atomic<Node*> head_{nullptr};

public:
    void push(T val) {
        Node* node = new Node(std::move(val));
        node->next = head_.load(std::memory_order_relaxed);
        while (!head_.compare_exchange_weak(
            node->next, node,
            std::memory_order_release,
            std::memory_order_relaxed));
    }

    std::optional<T> pop() {
        while (true) {
            // 1. head를 위험 포인터로 보호
            Node* old_head = protect(head_, 0);
            if (!old_head) {
                unprotect(0);
                return std::nullopt;
            }

            // 2. head를 next로 교체 시도
            Node* new_head = old_head->next;
            if (head_.compare_exchange_strong(
                old_head, new_head,
                std::memory_order_acquire,
                std::memory_order_relaxed))
            {
                // 3. 교체 성공: 위험 포인터 해제 후 보류 목록에 추가
                unprotect(0);
                T val = std::move(old_head->value);
                retire(old_head);  // delete 대신 retire
                return val;
            }
            // 4. 실패: 다시 시도 (루프)
        }
    }

    ~LockFreeStack() {
        // 소멸자에서는 단일 스레드이므로 직접 해제 가능
        Node* cur = head_.load();
        while (cur) {
            Node* next = cur->next;
            delete cur;
            cur = next;
        }
    }
};
```

---

## ABA 문제와 Hazard Pointers의 관계

Hazard Pointers는 ABA 문제도 부분적으로 완화한다. 위험 포인터에 등록된 주소는 해제될 수 없으므로, 같은 주소가 다른 객체에 재사용되는 ABA 현상이 일어날 수 없다. 그러나 메모리 할당기가 위험 포인터를 우회하여 메모리를 재사용할 가능성이 있기 때문에(실제론 잘 없지만), 완전한 ABA 보호는 태그드 포인터(tagged pointer)와 조합해야 한다.

---

## 주의사항과 팁

### 메모리 장벽 비용

`protect()`에서 `memory_order_seq_cst` 스토어가 필수다. 이를 완화하면 다음 시나리오에서 위험하다:
- 스레드 A가 위험 포인터를 쓴다 (relaxed store).
- 스레드 B가 모든 위험 포인터를 읽는다 (acquire load).
- 스레드 B가 A의 위험 포인터를 보지 못하고 메모리를 해제한다.
- 스레드 A가 해제된 메모리에 접근한다.

순차 일관성 스토어는 비싸다. 이것이 Hazard Pointers의 가장 큰 비용이다.

### 얼마나 많은 위험 포인터가 필요한가

자료구조를 순회할 때 동시에 보호해야 하는 포인터의 최대 개수가 `HAZARD_PER_THREAD`여야 한다. 연결 리스트를 순회할 때는 현재 노드와 다음 노드 2개가 필요하고, 이진 트리 순회에는 3개 이상이 필요할 수 있다.

### 보류 목록 메모리 사용

삭제된 노드는 보류 목록에 쌓인다. 최악의 경우 `O(N × H)`개의 노드가 해제를 기다린다(N: 스레드 수, H: 스레드당 위험 포인터 수). 이를 **bounded memory overhead**라 한다.

### 대안 비교

| 기법 | 메모리 오버헤드 | 처리량 | 주요 비용 |
|------|----------------|--------|-----------|
| Hazard Pointers | O(N × H) | 높음 | 메모리 장벽 |
| Epoch-Based Reclamation | 무제한(grace period 중) | 매우 높음 | 에폭 갱신 |
| Quiescent-State-Based (QSBR) | 무제한 | 최고 | 명시적 체크포인트 |
| Reference Counting | O(1) | 낮음 | 원자적 카운터 증감 |

실제 프로덕션에서는 C++26에 `std::hazard_pointer`가 표준으로 채택될 예정이며, folly(Facebook의 C++ 라이브러리)의 `folly::hazptr`가 가장 널리 사용되는 구현이다.

---

## 참고 자료

- [Hazard Pointers: Safe Memory Reclamation for Lock-Free Objects — Maged M. Michael (IEEE TPDS 2004)](https://www.cs.otago.ac.nz/cosc440/readings/hazard-pointers.pdf)
- [Lock-Free Data Structures with Hazard Pointers — Alexandrescu & Michael (CUJ 2004)](https://courses.cs.washington.edu/homes/andrei/publications/cuj-2004-12.pdf)
- [Making Non-Blocking Data Structures Lock-Free — Hart et al. (2006)](https://www.read.seas.harvard.edu/~kohler/class/aosref/hart06making.pdf)
- [P0233R0: Hazard Pointers — C++ ISO Proposal](https://isocpp.org/files/papers/p0233r0.pdf)
