---
layout: post
title: "스킵 리스트(Skip List) 완전 정복: Redis와 LevelDB를 떠받치는 확률적 자료구조의 원리와 구현"
date: 2026-12-28
categories: [cs, computer-science]
tags: [skip-list, data-structure, algorithm, probabilistic, redis, leveldb, concurrent]
---

## 개요

스킵 리스트(Skip List)는 1990년 William Pugh가 Communications of the ACM에 발표한 확률적(randomized) 자료구조다. 연결 리스트의 단순함을 유지하면서도, 평균 O(log n)의 탐색·삽입·삭제를 달성한다. 균형 이진 탐색 트리(AVL, Red-Black Tree)가 복잡한 회전 연산으로 균형을 유지하는 것과 달리, 스킵 리스트는 무작위성(randomness)에 의존해 균형에 가까운 구조를 자동으로 만들어 낸다.

오늘날 Redis의 Sorted Set(`ZSET`), LevelDB·RocksDB의 MemTable, Apache Cassandra의 인메모리 테이블, Java의 `ConcurrentSkipListMap` 등이 스킵 리스트를 채택한다. 이 글에서는 스킵 리스트의 수학적 원리, 구현, 동시성 확장까지 완전히 해부한다.

---

## 왜 스킵 리스트가 필요한가

### 연결 리스트의 한계

단순 연결 리스트는 탐색에 O(n)이 걸린다. 정렬된 배열은 이진 탐색으로 O(log n) 탐색이 가능하지만, 삽입·삭제는 O(n)이다.

균형 BST(AVL, Red-Black Tree)는 모든 연산을 O(log n)으로 처리하지만, 구현이 복잡하고 회전 연산에 따른 포인터 갱신 비용이 크다. 특히 **동시성 환경**에서 트리 회전은 넓은 범위의 잠금을 요구한다.

### 스킵 리스트의 아이디어

스킵 리스트는 여러 레벨의 연결 리스트를 겹쳐 쌓은 구조다. 최하단 레벨 0은 모든 노드를 포함한다. 레벨 1은 약 절반의 노드를, 레벨 2는 약 1/4의 노드를 갖는다. 각 레벨은 "고속도로" 역할을 한다. 탐색 시 높은 레벨부터 빠르게 건너뛰고(skip), 목표 근처에서 하위 레벨로 내려온다.

노드가 레벨 k에 올라갈 확률은 p^k (보통 p = 0.5 또는 0.25)로, 기댓값이 1/(1-p)개 레벨을 갖는다. 전체 최대 레벨은 log_{1/p}(n)으로 제한한다.

---

## 수학적 분석

**탐색 비용 기댓값**: 레벨 k에서 오른쪽으로 이동하는 횟수의 기댓값은 1/p이다. 최대 레벨이 L = log_{1/p}(n)이므로 전체 탐색 비용 기댓값은 O((log n) / p) = O(log n)이다.

**공간 복잡도**: 각 노드가 갖는 포인터 수의 기댓값은 1/(1-p)이므로, 전체 공간은 O(n / (1-p)) = O(n)이다. p=0.5이면 평균 2개의 포인터를 가진다.

---

## 구현 예제 1: Python 기본 스킵 리스트

```python
import random
import math

class SkipNode:
    def __init__(self, key, value, level):
        self.key = key
        self.value = value
        # forward[i] = 레벨 i에서의 다음 노드
        self.forward = [None] * (level + 1)

class SkipList:
    MAX_LEVEL = 16
    P = 0.5

    def __init__(self):
        self.head = SkipNode(float('-inf'), None, self.MAX_LEVEL)
        self.level = 0  # 현재 최대 레벨

    def _random_level(self):
        level = 0
        while random.random() < self.P and level < self.MAX_LEVEL:
            level += 1
        return level

    def search(self, key):
        cur = self.head
        for i in range(self.level, -1, -1):
            while cur.forward[i] and cur.forward[i].key < key:
                cur = cur.forward[i]
        cur = cur.forward[0]
        if cur and cur.key == key:
            return cur.value
        return None

    def insert(self, key, value):
        # update[i]: 레벨 i에서 새 노드의 직전 노드
        update = [None] * (self.MAX_LEVEL + 1)
        cur = self.head
        for i in range(self.level, -1, -1):
            while cur.forward[i] and cur.forward[i].key < key:
                cur = cur.forward[i]
            update[i] = cur

        cur = cur.forward[0]
        if cur and cur.key == key:
            cur.value = value  # 중복 키: 값 갱신
            return

        new_level = self._random_level()
        if new_level > self.level:
            for i in range(self.level + 1, new_level + 1):
                update[i] = self.head
            self.level = new_level

        new_node = SkipNode(key, value, new_level)
        for i in range(new_level + 1):
            new_node.forward[i] = update[i].forward[i]
            update[i].forward[i] = new_node

    def delete(self, key):
        update = [None] * (self.MAX_LEVEL + 1)
        cur = self.head
        for i in range(self.level, -1, -1):
            while cur.forward[i] and cur.forward[i].key < key:
                cur = cur.forward[i]
            update[i] = cur

        cur = cur.forward[0]
        if not cur or cur.key != key:
            return False

        for i in range(self.level + 1):
            if update[i].forward[i] != cur:
                break
            update[i].forward[i] = cur.forward[i]

        while self.level > 0 and self.head.forward[self.level] is None:
            self.level -= 1
        return True

    def range_query(self, lo, hi):
        """[lo, hi] 범위의 (key, value) 쌍을 순서대로 반환"""
        result = []
        cur = self.head
        for i in range(self.level, -1, -1):
            while cur.forward[i] and cur.forward[i].key < lo:
                cur = cur.forward[i]
        cur = cur.forward[0]
        while cur and cur.key <= hi:
            result.append((cur.key, cur.value))
            cur = cur.forward[0]
        return result

# 사용 예
sl = SkipList()
for i in [5, 1, 3, 9, 7, 2, 8, 4, 6]:
    sl.insert(i, f"val_{i}")

print(sl.search(7))          # 'val_7'
print(sl.range_query(3, 7))  # [(3,'val_3'),(4,'val_4'),(5,'val_5'),(6,'val_6'),(7,'val_7')]
sl.delete(5)
print(sl.search(5))          # None
```

이 구현의 핵심은 `update[]` 배열이다. 삽입/삭제 시 각 레벨에서 직전 노드를 미리 기록해 두어, 새 노드 연결 또는 기존 노드 제거를 O(log n)에 완료한다.

---

## 구현 예제 2: C언어 — Lock-Free 스킵 리스트 (Harris 스타일 마킹)

동시성 환경에서 스킵 리스트는 트리보다 훨씬 유리하다. 삽입·삭제가 영향을 주는 포인터 범위가 좁기 때문에 CAS(Compare-And-Swap) 연산으로 락-프리 구현이 가능하다.

```c
#include <stdint.h>
#include <stdatomic.h>
#include <stdlib.h>
#include <stdio.h>

#define MAX_LEVEL 16
#define MARKED_BIT 1UL

typedef struct SkipNode {
    int key;
    int value;
    int top_level;
    _Atomic(struct SkipNode *) next[MAX_LEVEL + 1];
} SkipNode;

/* 포인터의 최하위 비트를 삭제 마크로 사용 */
static inline SkipNode *get_ptr(SkipNode *p) {
    return (SkipNode *)((uintptr_t)p & ~MARKED_BIT);
}
static inline int is_marked(SkipNode *p) {
    return (uintptr_t)p & MARKED_BIT;
}
static inline SkipNode *marked(SkipNode *p) {
    return (SkipNode *)((uintptr_t)p | MARKED_BIT);
}

SkipNode *new_node(int key, int value, int level) {
    SkipNode *n = calloc(1, sizeof(SkipNode));
    n->key = key; n->value = value; n->top_level = level;
    return n;
}

typedef struct {
    SkipNode *head, *tail;
    int level;
} SkipList;

SkipList *sl_create(void) {
    SkipList *sl = malloc(sizeof(SkipList));
    sl->head = new_node(INT32_MIN, 0, MAX_LEVEL);
    sl->tail = new_node(INT32_MAX, 0, MAX_LEVEL);
    for (int i = 0; i <= MAX_LEVEL; i++)
        atomic_store(&sl->head->next[i], sl->tail);
    sl->level = 0;
    return sl;
}

/*
 * find: 레벨별로 pred/succ를 채우며 삭제 마킹된 노드를 물리적으로 제거한다.
 * 반환값: key를 가진 노드가 있으면 1, 없으면 0
 */
int sl_find(SkipList *sl, int key,
            SkipNode *preds[], SkipNode *succs[])
{
    int found = 0;
    SkipNode *pred = sl->head;
    for (int level = MAX_LEVEL; level >= 0; level--) {
        SkipNode *cur = get_ptr(atomic_load(&pred->next[level]));
        while (1) {
            SkipNode *raw = atomic_load(&cur->next[level]);
            while (is_marked(raw)) {
                /* 논리적으로 삭제된 노드를 물리적으로 제거 시도 */
                SkipNode *unm = get_ptr(raw);
                if (!atomic_compare_exchange_strong(
                        &pred->next[level], &cur, unm))
                    goto retry;
                cur = get_ptr(atomic_load(&pred->next[level]));
                raw = atomic_load(&cur->next[level]);
            }
            if (cur->key < key) { pred = cur; cur = get_ptr(raw); }
            else break;
        }
        preds[level] = pred;
        succs[level] = cur;
        if (!found && cur->key == key) found = 1;
        continue;
        retry:
        level = MAX_LEVEL; pred = sl->head; found = 0;
    }
    return found;
}

/*
 * insert: 2단계 프로토콜
 *   1) 레벨 0에서 CAS로 연결
 *   2) 위 레벨을 차례로 연결 (실패 시 재시도)
 */
int sl_insert(SkipList *sl, int key, int value) {
    int top = 0;
    while (top < MAX_LEVEL && (rand() & 1)) top++;

    SkipNode *preds[MAX_LEVEL+1], *succs[MAX_LEVEL+1];
    while (1) {
        if (sl_find(sl, key, preds, succs)) {
            /* 이미 존재: 값만 갱신 */
            succs[0]->value = value;
            return 0;
        }
        SkipNode *n = new_node(key, value, top);
        for (int i = 0; i <= top; i++)
            atomic_store(&n->next[i], succs[i]);
        /* 레벨 0 CAS */
        if (!atomic_compare_exchange_strong(
                &preds[0]->next[0], &succs[0], n)) {
            free(n); continue;
        }
        /* 나머지 레벨 연결 */
        for (int i = 1; i <= top; i++) {
            while (!atomic_compare_exchange_strong(
                       &preds[i]->next[i], &succs[i], n)) {
                sl_find(sl, key, preds, succs);
            }
        }
        return 1;
    }
}

/*
 * delete: 위 레벨부터 마킹 → 레벨 0 마킹 → 물리 제거
 */
int sl_delete(SkipList *sl, int key) {
    SkipNode *preds[MAX_LEVEL+1], *succs[MAX_LEVEL+1];
    if (!sl_find(sl, key, preds, succs)) return 0;
    SkipNode *victim = succs[0];
    for (int i = victim->top_level; i >= 1; i--) {
        SkipNode *raw = atomic_load(&victim->next[i]);
        while (!is_marked(raw))
            atomic_compare_exchange_strong(
                &victim->next[i], &raw, marked(raw));
    }
    /* 레벨 0 마킹 */
    SkipNode *raw = atomic_load(&victim->next[0]);
    while (1) {
        if (atomic_compare_exchange_strong(
                &victim->next[0], &raw, marked(raw)))
            break;
        if (is_marked(raw)) return 0; /* 다른 스레드가 먼저 삭제 */
    }
    sl_find(sl, key, preds, succs); /* 물리 제거 트리거 */
    return 1;
}
```

이 구현에서 핵심은 **마킹 포인터(marked pointer)** 기법이다. 포인터의 최하위 비트를 "논리 삭제" 플래그로 사용한다. 삭제는 먼저 논리적 마킹만 수행하고(CAS 1회), 이후 `sl_find`가 물리 제거를 담당하므로, 삽입과 삭제가 충돌 없이 병렬 실행된다.

---

## Redis ZSET에서의 스킵 리스트

Redis의 Sorted Set은 스킵 리스트와 해시 테이블을 함께 사용한다.

- **해시 테이블**: `member → score` O(1) 조회
- **스킵 리스트**: score 기반 정렬 순서 유지, `ZRANGE`, `ZRANGEBYSCORE`, `ZRANK` 연산

Redis의 스킵 리스트 구현(`t_zset.c`)은 p=0.25를 사용해 메모리를 절약하고, 각 노드에 `backward` 포인터를 추가해 역방향 조회(`ZREVRANGE`)도 O(log n + k)에 지원한다.

```
레벨 3: head ---------> [score:50] ---------> tail
레벨 2: head ---------> [score:50] ---------> [score:90] -> tail
레벨 1: head -> [20] -> [score:50] -> [70] -> [score:90] -> tail
레벨 0: head -> [10] -> [20] -> [30] -> [50] -> [70] -> [80] -> [90] -> tail
```

`ZRANGEBYSCORE 25 75` 명령은 레벨 3에서 시작해 50까지 건너뛴 후, 하위 레벨로 내려가 [30, 50, 70]을 O(log n + 3)에 반환한다.

---

## 주의사항과 팁

### 1. 최대 레벨 선정
최대 레벨 L은 log_{1/p}(n_max)로 설정한다. n=1억, p=0.5이면 L = log₂(1억) ≈ 27이다. L을 너무 크게 잡으면 헤드 노드가 과도한 포인터를 갖는다.

### 2. 메모리 단편화
매 삽입마다 무작위 레벨의 노드를 동적 할당하면 메모리 단편화가 발생한다. 성능이 중요한 시스템에서는 **Arena Allocator**나 **Slab Allocator**와 결합한다. LevelDB는 `Arena` 클래스로 연속 메모리를 블록 단위로 할당한다.

### 3. 캐시 미스
연결 리스트 기반이므로 순차 접근 시 캐시 미스가 많이 발생한다. 노드를 메모리에서 인접하게 배치(locality 최적화)하거나, 레벨 0 포인터를 배열로 묶는 **Unrolled Skip List** 변형을 고려한다.

### 4. 결정론적 테스트
스킵 리스트는 무작위적이므로 테스트 재현성이 떨어진다. 테스트 시 PRNG 시드를 고정하거나, **deterministic skip list**(레벨을 key의 최하위 비트 패턴으로 결정)를 사용한다.

### 5. 동시성 구현 주의점
Lock-Free 구현에서 ABA 문제를 방지하려면 위험 포인터(Hazard Pointers)나 세대 기반 메모리 회수(Epoch-Based Reclamation)가 필요하다. 단순히 `free()`를 호출하면 다른 스레드가 이미 접근 중인 노드를 해제할 수 있다.

---

## 스킵 리스트 vs 균형 BST 비교

| 항목 | 스킵 리스트 | Red-Black Tree |
|------|------------|----------------|
| 탐색 | O(log n) 평균 | O(log n) 최악 |
| 삽입/삭제 | O(log n) 평균 | O(log n) 최악 |
| 구현 복잡도 | 낮음 | 높음 |
| Lock-Free 구현 | 용이 | 어려움 |
| 범위 쿼리 | 연결 리스트 순회, 간단 | 중위 순회 필요 |
| 메모리 | 포인터 오버헤드 있음 | 포인터 오버헤드 있음 |
| 캐시 효율 | 낮음 | 낮음 |

---

## 결론

스킵 리스트는 "단순함"과 "효율"을 절충한 걸작 자료구조다. 복잡한 균형 조건 없이 확률적 균형을 달성하고, 범위 쿼리와 동시성 환경에서 균형 BST 대비 구현 난이도가 현저히 낮다. Redis, LevelDB, Cassandra가 채택한 이유는 명확하다. 복잡한 Lock-Free BST 대신, 마킹 포인터 하나로 안전한 Lock-Free 동시 삽입·삭제가 가능하기 때문이다.

---

## 참고 자료

- [Skip Lists: A Probabilistic Alternative to Balanced Trees — William Pugh (ACM 1990)](https://dl.acm.org/doi/10.1145/78973.78977)
- [Redis Sorted Set 소스 코드 (t_zset.c)](https://github.com/redis/redis/blob/unstable/src/t_zset.c)
- [LevelDB MemTable 구현 (skiplist.h)](https://github.com/google/leveldb/blob/main/db/skiplist.h)
- [A Practical Guide to Skip Lists — John Shipman, New Mexico Tech](https://nmt.edu/~shipman/ds/skip.html)
