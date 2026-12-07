---
layout: post
title: "HAMT 완전 정복: 함수형 언어의 불변 해시맵을 떠받치는 자료구조"
date: 2026-12-07
categories: [cs, computer-science]
tags: [hamt, hash-array-mapped-trie, persistent-data-structure, functional-programming, clojure, scala, immutable, champ]
---

Clojure의 `PersistentHashMap`, Scala의 `HashMap`, Haskell의 `unordered-containers`—이 모두는 한 자료구조를 공유합니다. **Hash Array Mapped Trie(HAMT)** 입니다. 2001년 Phil Bagwell이 처음 제안한 HAMT는, 해시 테이블의 $O(1)$ 조회 성능에 근접하면서도 함수형 프로그래밍이 요구하는 **불변성(immutability)** 과 **구조적 공유(structural sharing)** 를 동시에 달성한 자료구조입니다. 이 글에서는 HAMT의 내부 구조, 비트 조작 기법, 그리고 그 발전형인 CHAMP까지 깊이 파고듭니다.

## 개념 설명: Trie + 비트맵 압축

HAMT는 이름 그대로 **해시값을 키로 사용하는 Array Mapped Trie** 입니다. 일반 트라이(Trie)와의 차이는 각 노드에서 최대 $2^k$개의 자식을 가질 수 있고, 실제 존재하는 자식만 압축 배열에 저장한다는 점입니다.

### 구조

**해시 분할**: 32비트 해시값을 5비트씩 나눕니다. 각 레벨에서 5비트 → $2^5 = 32$가지 방향, 최대 7레벨로 32비트를 커버합니다.

```
해시값 (32비트): 10110 | 01001 | 11100 | 01010 | ...
                레벨0  레벨1   레벨2   레벨3
```

**노드 구조**:
- **bitmap** (32비트): 어느 인덱스에 자식이 있는지 표시
- **array**: 실제 자식 포인터들 (bitmap에서 1인 비트 개수만큼만)

예를 들어 bitmap = `0b00000000000000000000000000100100`이면 인덱스 2, 5에만 자식이 있고, array의 길이는 2입니다. 인덱스 $i$에서 bitmap 기준의 배열 위치는:

```
array_index = popcount(bitmap & ((1 << i) - 1))
```

이 `popcount` 계산이 HAMT의 핵심 비트 조작입니다.

## 왜 HAMT인가?

**함수형 프로그래밍의 불변 맵 요구사항**:

1. **구조적 공유**: `map.put(key, newValue)`가 전체 복사 없이 O(log N) 노드만 새로 생성
2. **영속성(Persistence)**: 이전 버전의 맵이 계속 유효해야 함 (undo/redo, 버전 관리)
3. **높은 성능**: 실용적으로 O(log₃₂ N) ≈ O(1)에 가까운 성능

단순 불변 BST는 $O(\log N)$이지만, HAMT는 $O(\log_{32} N)$으로 실질적으로 $N = 10억$이어도 최대 7레벨만 거칩니다. 그래서 Clojure에서 `(assoc m :key val)`이 실용적 O(1)로 느껴지는 이유입니다.

## 실제 구현 예제

### 예제 1: HAMT 핵심 구현 (Kotlin)

```kotlin
sealed class HAMTNode<K, V> {
    data class Leaf<K, V>(val hash: Int, val key: K, val value: V) : HAMTNode<K, V>()

    data class Internal<K, V>(
        val bitmap: Int,
        val children: Array<HAMTNode<K, V>>
    ) : HAMTNode<K, V>() {
        // bitmap에서 인덱스 i의 배열 위치 계산
        fun arrayIndex(bitIndex: Int): Int =
            Integer.bitCount(bitmap and ((1 shl bitIndex) - 1))

        fun hasChild(bitIndex: Int): Boolean =
            (bitmap and (1 shl bitIndex)) != 0
    }

    data class Collision<K, V>(
        val hash: Int,
        val entries: List<Pair<K, V>>
    ) : HAMTNode<K, V>()
}

class HAMT<K, V> private constructor(
    private val root: HAMTNode<K, V>?,
    val size: Int
) {
    companion object {
        fun <K, V> empty(): HAMT<K, V> = HAMT(null, 0)

        private const val BITS_PER_LEVEL = 5
        private const val MASK = (1 shl BITS_PER_LEVEL) - 1  // 0b11111

        private fun levelBitIndex(hash: Int, depth: Int): Int =
            (hash ushr (depth * BITS_PER_LEVEL)) and MASK
    }

    // 조회
    fun get(key: K): V? {
        val hash = key.hashCode()
        return getNode(root, hash, key, 0)
    }

    private fun getNode(node: HAMTNode<K, V>?, hash: Int, key: K, depth: Int): V? {
        return when (node) {
            null -> null
            is HAMTNode.Leaf -> if (node.key == key) node.value else null
            is HAMTNode.Collision -> {
                if (node.hash != hash) null
                else node.entries.find { it.first == key }?.second
            }
            is HAMTNode.Internal -> {
                val bitIdx = levelBitIndex(hash, depth)
                if (!node.hasChild(bitIdx)) null
                else getNode(node.children[node.arrayIndex(bitIdx)], hash, key, depth + 1)
            }
        }
    }

    // 삽입 (불변: 새 HAMT 반환)
    fun put(key: K, value: V): HAMT<K, V> {
        val hash = key.hashCode()
        val (newRoot, inserted) = insertNode(root, hash, key, value, 0)
        return HAMT(newRoot, if (inserted) size + 1 else size)
    }

    private fun insertNode(
        node: HAMTNode<K, V>?,
        hash: Int, key: K, value: V, depth: Int
    ): Pair<HAMTNode<K, V>, Boolean> {
        return when (node) {
            null -> Pair(HAMTNode.Leaf(hash, key, value), true)

            is HAMTNode.Leaf -> {
                if (node.key == key) {
                    // 같은 키: 값만 교체 (삽입 아님)
                    Pair(HAMTNode.Leaf(hash, key, value), false)
                } else if (node.hash == hash) {
                    // 해시 충돌: Collision 노드 생성
                    Pair(HAMTNode.Collision(hash, listOf(node.key to node.value, key to value)), true)
                } else {
                    // 해시가 다름: Internal 노드로 확장
                    val newInternal = HAMTNode.Internal<K, V>(0, emptyArray())
                    val (after1, _) = insertNode(newInternal, node.hash, node.key, node.value, depth)
                    val (after2, ins) = insertNode(after1, hash, key, value, depth)
                    Pair(after2, ins)
                }
            }

            is HAMTNode.Collision -> {
                if (node.hash != hash) {
                    // 다른 해시의 노드와 충돌: Internal로 분리
                    val newInternal = HAMTNode.Internal<K, V>(0, emptyArray())
                    val (after1, _) = insertNode(newInternal, node.hash, node.key!!, node.value!!, depth)
                    Pair(after1, false) // simplified
                } else {
                    val existing = node.entries.find { it.first == key }
                    if (existing != null) {
                        val newEntries = node.entries.map { if (it.first == key) key to value else it }
                        Pair(HAMTNode.Collision(hash, newEntries), false)
                    } else {
                        Pair(HAMTNode.Collision(hash, node.entries + (key to value)), true)
                    }
                }
            }

            is HAMTNode.Internal -> {
                val bitIdx = levelBitIndex(hash, depth)
                val arrIdx = node.arrayIndex(bitIdx)

                if (!node.hasChild(bitIdx)) {
                    // 빈 슬롯: 새 리프 추가
                    val newChildren = node.children.toMutableList()
                    newChildren.add(arrIdx, HAMTNode.Leaf(hash, key, value))
                    val newBitmap = node.bitmap or (1 shl bitIdx)
                    Pair(HAMTNode.Internal(newBitmap, newChildren.toTypedArray()), true)
                } else {
                    // 기존 자식 재귀 삽입 (경로 복사)
                    val (newChild, inserted) = insertNode(node.children[arrIdx], hash, key, value, depth + 1)
                    val newChildren = node.children.copyOf()
                    newChildren[arrIdx] = newChild
                    Pair(HAMTNode.Internal(node.bitmap, newChildren), inserted)
                }
            }
        }
    }

    operator fun get(key: K): V? = get(key)
}

// 사용 예시
fun main() {
    var map = HAMT.empty<String, Int>()
    map = map.put("apple", 1)
    map = map.put("banana", 2)
    map = map.put("cherry", 3)

    println(map.get("banana"))  // 2
    println(map.size)           // 3

    // 불변성: 이전 버전 유지
    val map2 = map.put("apple", 99)
    println(map.get("apple"))   // 1 (원본 불변)
    println(map2.get("apple"))  // 99 (새 버전)
}
```

### 예제 2: 구조적 공유 시각화와 popcount 최적화 (C)

HAMT의 핵심은 `popcount`를 이용한 압축 배열 인덱싱입니다. 현대 CPU는 `POPCNT` 명령어를 하드웨어로 지원합니다.

```c
#include <stdint.h>
#include <stdlib.h>
#include <string.h>
#include <stdio.h>

// 하드웨어 popcount 사용
static inline int popcount(uint32_t x) {
    return __builtin_popcount(x);
}

// bitmap에서 bit_index의 압축 배열 위치
static inline int array_index(uint32_t bitmap, int bit_index) {
    return popcount(bitmap & ((1u << bit_index) - 1));
}

#define BITS 5
#define WIDTH (1 << BITS)  // 32
#define MASK (WIDTH - 1)

typedef struct hamt_node {
    uint32_t bitmap;
    void** children;  // HAMTNode* 또는 (key, value) 쌍
    int is_leaf;
    uint64_t key_hash;
    const char* key;
    int value;
} HAMTNode;

HAMTNode* hamt_new_leaf(uint64_t hash, const char* key, int value) {
    HAMTNode* n = calloc(1, sizeof(*n));
    n->is_leaf = 1;
    n->key_hash = hash;
    n->key = key;
    n->value = value;
    return n;
}

HAMTNode* hamt_new_internal(uint32_t bitmap, void** children, int child_count) {
    HAMTNode* n = calloc(1, sizeof(*n));
    n->bitmap = bitmap;
    n->children = malloc(child_count * sizeof(void*));
    memcpy(n->children, children, child_count * sizeof(void*));
    return n;
}

int hamt_get(HAMTNode* node, uint64_t hash, const char* key, int depth) {
    if (!node) return -1;
    if (node->is_leaf) {
        return (strcmp(node->key, key) == 0) ? node->value : -1;
    }

    int bit_idx = (hash >> (depth * BITS)) & MASK;
    if (!(node->bitmap & (1u << bit_idx))) return -1;

    int arr_idx = array_index(node->bitmap, bit_idx);
    return hamt_get((HAMTNode*)node->children[arr_idx], hash, key, depth + 1);
}

// 간단한 FNV-1a 해시
uint64_t fnv1a(const char* s) {
    uint64_t h = 14695981039346656037ULL;
    while (*s) {
        h ^= (unsigned char)*s++;
        h *= 1099511628211ULL;
    }
    return h;
}

// 삽입 (경로 복사로 불변성 유지)
HAMTNode* hamt_put(HAMTNode* node, uint64_t hash, const char* key, int value, int depth) {
    if (!node) {
        return hamt_new_leaf(hash, key, value);
    }

    if (node->is_leaf) {
        if (strcmp(node->key, key) == 0) {
            return hamt_new_leaf(hash, key, value);  // 값 교체
        }
        // 새 Internal 노드로 두 Leaf 분리
        HAMTNode* new_internal = calloc(1, sizeof(*new_internal));
        new_internal = hamt_put(new_internal, node->key_hash, node->key, node->value, depth);
        new_internal = hamt_put(new_internal, hash, key, value, depth);
        return new_internal;
    }

    // Internal 노드: 경로 복사
    int bit_idx = (hash >> (depth * BITS)) & MASK;
    int child_count = popcount(node->bitmap);
    int arr_idx = array_index(node->bitmap, bit_idx);

    void** new_children;
    uint32_t new_bitmap;

    if (node->bitmap & (1u << bit_idx)) {
        // 기존 자식 업데이트
        new_children = malloc(child_count * sizeof(void*));
        memcpy(new_children, node->children, child_count * sizeof(void*));
        new_children[arr_idx] = hamt_put((HAMTNode*)node->children[arr_idx], hash, key, value, depth + 1);
        new_bitmap = node->bitmap;
    } else {
        // 새 자식 삽입
        new_children = malloc((child_count + 1) * sizeof(void*));
        memcpy(new_children, node->children, arr_idx * sizeof(void*));
        new_children[arr_idx] = hamt_new_leaf(hash, key, value);
        memcpy(new_children + arr_idx + 1, node->children + arr_idx,
               (child_count - arr_idx) * sizeof(void*));
        new_bitmap = node->bitmap | (1u << bit_idx);
    }

    return hamt_new_internal(new_bitmap, new_children, popcount(new_bitmap));
}

int main() {
    HAMTNode* root = NULL;

    // 삽입
    root = hamt_put(root, fnv1a("hello"), "hello", 100, 0);
    root = hamt_put(root, fnv1a("world"), "world", 200, 0);
    root = hamt_put(root, fnv1a("foo"),   "foo",   300, 0);

    // 조회
    printf("hello = %d\n", hamt_get(root, fnv1a("hello"), "hello", 0)); // 100
    printf("world = %d\n", hamt_get(root, fnv1a("world"), "world", 0)); // 200
    printf("bar   = %d\n", hamt_get(root, fnv1a("bar"),   "bar",   0)); // -1 (없음)

    // 불변 업데이트 (이전 root는 그대로)
    HAMTNode* root2 = hamt_put(root, fnv1a("hello"), "hello", 999, 0);
    printf("old root hello = %d\n", hamt_get(root,  fnv1a("hello"), "hello", 0)); // 100
    printf("new root hello = %d\n", hamt_get(root2, fnv1a("hello"), "hello", 0)); // 999

    return 0;
}
```

## 구조적 공유의 이점

HAMT의 `put` 연산은 변경된 경로 상의 노드만 새로 생성하고, 나머지는 기존 노드를 참조합니다:

```
삽입 전: root → A → B → C (Leaf: "hello"=100)
                 ↘ D → E (Leaf: "world"=200)

삽입 후: root' → A' → B' → C' (Leaf: "hello"=999)  ← 새 노드
                      ↘ D → E                         ← 공유됨!
         root  → A  → B  → C (Leaf: "hello"=100)     ← 여전히 유효
```

메모리 사용량은 $O(\log_{32} N)$개 노드만 추가로 필요합니다.

## CHAMP: HAMT의 개선형

2015년 Steindorfer와 Vinju가 제안한 **CHAMP(Compressed Hash-Array Mapped Prefix-tree)** 는 HAMT의 두 가지 약점을 개선합니다:

1. **이중 bitmap**: `datamap`(리프가 있는 비트)과 `nodemap`(내부 노드가 있는 비트)을 분리해, 한 노드에서 리프와 자식 노드를 혼합 저장. 캐시 지역성 향상.

2. **Path 압축 개선**: 단일 자식만 가진 Internal 노드를 제거해 트리를 더 얕게 유지.

Clojure 1.9+ 및 Kotlin의 `kotlinx.collections.immutable`이 CHAMP 기반으로 전환했으며, 반복(iteration) 성능이 기존 HAMT 대비 2~3배 개선됩니다.

## 성능 특성 비교

| 연산 | Java HashMap | HAMT | 균형 BST |
|------|-------------|------|---------|
| `get` | O(1) avg | O(log₃₂ N) ≈ O(1) | O(log N) |
| `put` | O(1) amortized | O(log₃₂ N) | O(log N) |
| 메모리 | 1× | 1.1~1.5× | 2× |
| 불변성 지원 | ✗ | ✓ | ✓ |
| GC 압력 | 낮음 | 낮음 | 높음 |

## 주의사항과 팁

**1. 해시 충돌 처리**  
동일한 해시값(32비트 충돌)이 발생하면 `Collision` 노드에 선형 리스트로 저장됩니다. 좋은 해시 함수 사용이 필수이며, 보안 맥락에서는 해시 도스(Hash DoS) 방어를 위해 SipHash처럼 무작위화된 해시를 사용해야 합니다.

**2. 트랜지언트(Transient) 최적화**  
Clojure의 `transient`처럼, 임시적으로 가변 버전을 만들어 대량 삽입 후 불변으로 전환하는 패턴이 유용합니다. 이 경우 각 삽입마다 경로 복사를 하지 않아도 됩니다.

**3. 32 vs 64비트 분기**  
64비트 해시를 사용하면 레벨당 6비트씩 나누어(64가지 방향) 최대 10~11레벨이 됩니다. 충돌 확률은 훨씬 낮아지지만 노드 크기가 커집니다. 용도에 맞게 선택하세요.

**4. Java/JVM에서의 활용**  
`kotlinx.collections.immutable`, Vavr, Eclipse Collections, Paguro 등이 HAMT 기반 불변 컬렉션을 제공합니다. 이미 검증된 라이브러리를 직접 구현하는 것보다 활용하는 것이 실용적입니다.

## 참고 자료
- [Hash array mapped trie - Wikipedia](https://en.wikipedia.org/wiki/Hash_array_mapped_trie)
- [Phil Bagwell, "Ideal Hash Trees" (2001)](https://lampwww.epfl.ch/papers/idealhashtrees.pdf)
- [CHAMP: Steindorfer & Vinju (2015 OOPSLA)](https://arxiv.org/pdf/1608.01036)
- [kotlinx.collections.immutable GitHub](https://github.com/Kotlin/kotlinx.collections.immutable)
