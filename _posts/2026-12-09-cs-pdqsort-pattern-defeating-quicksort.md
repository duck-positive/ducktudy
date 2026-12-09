---
layout: post
title: "PDQsort 완전 정복: Rust와 C++ 표준 라이브러리가 선택한 Pattern-Defeating Quicksort의 내부 구조"
date: 2026-12-09
categories: [cs, computer-science]
tags: [sorting, algorithm, quicksort, pdqsort, rust, cpp, performance]
---

정렬 알고리즘은 거의 모든 프로그래밍 언어 표준 라이브러리의 핵심입니다. 오늘은 Rust의 `sort_unstable`과 Boost.Sort에 채택된 **PDQsort(Pattern-Defeating Quicksort)**를 깊이 파헤쳐 봅니다. 단순한 퀵소트 변형이 아니라, 현실 세계의 데이터 패턴을 이용해 최악의 경우를 O(N log N)으로 보장하면서도 평균적으로 기존 정렬보다 빠르게 동작하는 알고리즘입니다.

## PDQsort란 무엇인가?

PDQsort는 2016년 Orson Peters가 고안한 하이브리드 정렬 알고리즘입니다. 이름에서 알 수 있듯이 "패턴을 무력화하는(Pattern-Defeating)" 퀵소트입니다. 순수 퀵소트는 평균 O(N log N)이지만, 특정 입력(예: 이미 정렬된 배열, 역정렬된 배열, 중복값이 많은 배열)에서 O(N²)으로 급격히 느려지는 단점이 있습니다. PDQsort는 이런 패턴을 실시간으로 감지하고 전략을 바꾸어 항상 O(N log N)을 보장합니다.

**세 가지 정렬 알고리즘의 하이브리드:**

- **퀵소트**: 평균 O(N log N), 캐시 친화적이며 실용적으로 가장 빠름
- **삽입 정렬(Insertion Sort)**: 소규모 배열(보통 N < 24)에서 상수 오버헤드가 작아 빠름
- **힙 정렬(Heap Sort)**: 최악 O(N log N) 보장, 재귀 깊이가 너무 깊어지면 폴백

이 세 가지를 적절히 조합하고, 추가로 "패턴 감지" 단계를 넣어 현실적인 데이터에서 압도적인 성능을 냅니다.

## 왜 PDQsort가 필요한가?

기존 하이브리드 정렬인 **Introsort**(STL std::sort의 기반)는 이미 위의 세 가지 알고리즘을 조합합니다. 그런데 왜 PDQsort가 더 나은가요?

### 1. 패턴 감지와 최적화

Introsort는 패턴을 감지하지 않습니다. PDQsort는 다음 패턴을 감지합니다:

- **이미 정렬된 배열**: 파티션 단계에서 왼쪽 포인터가 오른쪽 끝까지 이동하면 "정렬됨" 감지 → O(N)
- **역정렬된 배열**: 파티션 단계에서 오른쪽 포인터가 왼쪽 끝까지 이동하면 "역정렬" 감지 → 뒤집기 후 O(N)
- **등가 원소가 많은 배열**: 같은 값이 너무 많으면 3-way partition으로 전환 → O(N)

### 2. 균형 잡힌 피벗 선택

PDQsort는 배열 크기에 따라 다른 피벗 선택 전략을 씁니다:

- **소규모(< 8)**: 첫 원소
- **중규모**: 첫, 중간, 마지막 중 중앙값(median-of-3)
- **대규모**: 9개의 원소 중 세 그룹의 중앙값의 중앙값(ninther)

### 3. 블록 파티션(Block Partition)

기존 Lomuto 파티션은 조건 분기가 많아 CPU 분기 예측기를 괴롭힙니다. PDQsort는 블록 단위로 파티션하여 조건 분기 없이 연산합니다. 이를 통해 현대 CPU의 분기 예측 실패(branch misprediction)를 크게 줄입니다.

### 4. 무작위 셔플(Shuffle)

패턴 감지 중 "나쁜 피벗" 상황이 연속으로 발생하면, PDQsort는 배열의 일부를 무작위로 섞어 패턴을 깨트립니다. 이 덕분에 적대적 입력(adversarial input)에 강합니다.

## 실제 구현 예제

### 예제 1: 핵심 구조 — C++로 PDQsort 핵심 아이디어 구현

```cpp
#include <algorithm>
#include <cstddef>
#include <iterator>
#include <utility>
#include <cmath>

// 작은 배열은 삽입 정렬로 처리
template<typename Iter>
void insertion_sort(Iter begin, Iter end) {
    for (Iter i = begin + 1; i < end; ++i) {
        auto key = std::move(*i);
        Iter j = i;
        while (j > begin && *(j - 1) > key) {
            *j = std::move(*(j - 1));
            --j;
        }
        *j = std::move(key);
    }
}

// median-of-3 피벗 선택
template<typename Iter>
Iter median_of_three(Iter a, Iter b, Iter c) {
    if (*a < *b) {
        if (*b < *c) return b;
        if (*a < *c) return c;
        return a;
    } else {
        if (*a < *c) return a;
        if (*b < *c) return c;
        return b;
    }
}

// Lomuto 파티션 (간략화)
template<typename Iter>
Iter partition(Iter begin, Iter end) {
    // 피벗을 중앙값으로 선택
    Iter mid = begin + (end - begin) / 2;
    Iter pivot_iter = median_of_three(begin, mid, end - 1);
    std::iter_swap(pivot_iter, end - 1);
    
    auto pivot = *(end - 1);
    Iter store = begin;
    for (Iter i = begin; i < end - 1; ++i) {
        if (*i <= pivot) {
            std::iter_swap(i, store++);
        }
    }
    std::iter_swap(store, end - 1);
    return store;
}

// PDQsort 핵심: 재귀 깊이 제한으로 힙소트 폴백
template<typename Iter>
void pdqsort_impl(Iter begin, Iter end, int depth_limit) {
    constexpr int INSERTION_SORT_THRESHOLD = 24;
    
    while (end - begin > 1) {
        // 1. 소규모 배열: 삽입 정렬
        if (end - begin <= INSERTION_SORT_THRESHOLD) {
            insertion_sort(begin, end);
            return;
        }
        
        // 2. 재귀 깊이 초과: 힙 정렬 (최악 케이스 방지)
        if (depth_limit == 0) {
            std::make_heap(begin, end);
            std::sort_heap(begin, end);
            return;
        }
        --depth_limit;
        
        // 3. 퀵소트 파티션
        Iter pivot = partition(begin, end);
        
        // 4. 작은 쪽을 재귀, 큰 쪽은 루프로 (tail call 최적화)
        if (pivot - begin < end - pivot) {
            pdqsort_impl(begin, pivot, depth_limit);
            begin = pivot + 1;
        } else {
            pdqsort_impl(pivot + 1, end, depth_limit);
            end = pivot;
        }
    }
}

template<typename Iter>
void pdqsort(Iter begin, Iter end) {
    if (begin == end) return;
    // 재귀 깊이 제한: 2 * log2(N)
    int n = end - begin;
    int depth_limit = 2 * static_cast<int>(std::log2(n + 1));
    pdqsort_impl(begin, end, depth_limit);
}

// 사용 예시
#include <iostream>
#include <vector>
int main() {
    std::vector<int> v = {3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5};
    pdqsort(v.begin(), v.end());
    for (int x : v) std::cout << x << " ";
    // 출력: 1 1 2 3 3 4 5 5 5 6 9
}
```

### 예제 2: Rust에서 PDQsort 비교 — sort vs sort_unstable

Rust는 두 가지 정렬을 제공합니다. `sort`는 안정 정렬(TimSort 기반), `sort_unstable`은 PDQsort 기반 불안정 정렬입니다.

```rust
fn main() {
    // 1. 기본 사용법
    let mut v = vec![3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5];
    v.sort_unstable(); // PDQsort 사용
    println!("{:?}", v); // [1, 1, 2, 3, 3, 4, 5, 5, 5, 6, 9]

    // 2. 커스텀 비교자 — 역순 정렬
    let mut data = vec!["banana", "apple", "cherry", "date"];
    data.sort_unstable_by(|a, b| b.cmp(a));
    println!("{:?}", data); // ["date", "cherry", "banana", "apple"]

    // 3. 키 추출을 이용한 정렬 — 구조체 정렬
    #[derive(Debug)]
    struct Person { name: String, age: u32 }
    
    let mut people = vec![
        Person { name: "Alice".to_string(), age: 30 },
        Person { name: "Bob".to_string(), age: 25 },
        Person { name: "Charlie".to_string(), age: 35 },
    ];
    people.sort_unstable_by_key(|p| p.age);
    for p in &people {
        println!("{}: {}", p.name, p.age);
    }
    // Bob: 25
    // Alice: 30
    // Charlie: 35

    // 4. 패턴 케이스: 이미 정렬된 배열 — PDQsort는 O(N)에 처리
    let mut sorted = (0..1_000_000).collect::<Vec<i32>>();
    // sort_unstable은 이미 정렬되어 있음을 감지해 매우 빠르게 처리
    sorted.sort_unstable();
    println!("정렬 완료, 첫 원소: {}", sorted[0]);
}
```

**안정 정렬이 필요한 경우 `sort()`를 사용하세요.** 같은 값의 원소 순서를 유지해야 한다면(예: 기존에 다른 기준으로 정렬된 데이터에 추가 정렬 적용) 안정 정렬이 필수입니다.

## 성능 비교: PDQsort vs 기존 알고리즘

| 알고리즘 | 평균 | 최악 | 패턴 처리 | 추가 메모리 |
|----------|------|------|-----------|------------|
| 순수 퀵소트 | O(N log N) | O(N²) | 없음 | O(log N) |
| Introsort | O(N log N) | O(N log N) | 없음 | O(log N) |
| **PDQsort** | **O(N log N)** | **O(N log N)** | **감지 후 O(N)** | **O(log N)** |
| TimSort | O(N log N) | O(N log N) | 런(run) 감지 | O(N) |

PDQsort의 차별점은 **추가 메모리 없이** 이미 정렬된 데이터나 역정렬된 데이터를 O(N)에 처리한다는 점입니다. TimSort도 패턴 처리를 하지만 O(N)의 추가 메모리가 필요하고 안정 정렬이라 오버헤드가 있습니다.

## 주의사항과 팁

### 1. 불안정 정렬임을 인지하세요

PDQsort는 **불안정(unstable)** 정렬입니다. 같은 값의 원소 간 상대 순서가 바뀔 수 있습니다. 이미 날짜순으로 정렬된 로그를 이름순으로 PDQsort하면, 같은 이름의 로그들이 날짜 순서를 잃을 수 있습니다.

### 2. 비교 함수는 엄격한 약순서(strict weak ordering)여야 합니다

비교 함수가 `a < a`를 `true`로 반환하거나, `a < b`와 `b < a`가 모두 `true`이면 미정의 동작(UB)이 발생합니다. 특히 `NaN`을 포함한 부동소수점 정렬에서 주의하세요.

```rust
// 위험: NaN 때문에 total ordering이 아님
let mut floats = vec![1.0f64, f64::NAN, 2.0, f64::NAN, 0.5];
// floats.sort_unstable(); // 패닉 가능

// 안전: total_cmp 사용 (Rust 1.62+)
floats.sort_unstable_by(|a, b| a.total_cmp(b));
println!("{:?}", floats); // NaN은 양 끝에 위치
```

### 3. 비교 비용이 비싼 경우 "Schwartzian Transform"을 활용하세요

비교 함수가 무겁다면(예: 긴 문자열 해시, 복잡한 계산), 먼저 키를 추출하고 키로 정렬한 후 원본 순서를 재구성하는 방식이 효율적입니다.

```rust
// 비교 비용이 비싼 경우: 키를 먼저 계산
let data: Vec<String> = vec!["banana".to_string(), "apple".to_string()];
let mut indexed: Vec<(usize, u64)> = data.iter()
    .enumerate()
    .map(|(i, s)| (i, expensive_hash(s)))
    .collect();
indexed.sort_unstable_by_key(|&(_, h)| h);
let sorted: Vec<&String> = indexed.iter().map(|&(i, _)| &data[i]).collect();

fn expensive_hash(s: &str) -> u64 {
    // 실제로는 복잡한 계산
    s.bytes().map(|b| b as u64).sum()
}
```

### 4. `sort_unstable_by_key`는 키를 한 번만 계산합니다

`sort_by`에 클로저를 넘기면 비교마다 클로저가 호출됩니다. `sort_by_key`를 사용하면 각 원소당 한 번만 키를 계산합니다. 성능에 차이가 날 수 있으니 비교 함수가 무거울 때는 반드시 `sort_by_key`를 사용하세요.

## PDQsort의 미래: ipnsort

2022년, Orson Peters와 Lukas Bergdoll은 PDQsort의 후속으로 **ipnsort(Instruction Parallel Narrow Sort)**를 연구했습니다. ipnsort는 명령어 수준 병렬성(ILP)을 더 적극적으로 활용해 현대 슈퍼스칼라 CPU에서 PDQsort보다 약 15-30% 빠른 성능을 보입니다. Rust의 `sort_unstable`은 향후 ipnsort로 교체될 가능성이 있습니다.

## 결론

PDQsort는 "현실 세계의 데이터는 패턴이 있다"는 통찰에서 출발합니다. 완전히 무작위인 데이터는 드물고, 대부분은 이미 부분적으로 정렬되어 있거나 반복값이 많습니다. PDQsort는 이런 패턴을 감지해 최적의 전략을 선택하면서, 적대적 입력에도 O(N log N) 최악을 보장합니다. 차세대 시스템 프로그래밍 언어들이 PDQsort를 선택한 이유가 바로 여기에 있습니다.

## 참고 자료
- [orlp/pdqsort — 원본 C++ 구현 (GitHub)](https://github.com/orlp/pdqsort)
- [notriddle/pdqsort — Rust 포팅 구현 (GitHub)](https://github.com/notriddle/pdqsort)
- [Voultapher/sort-research-rs — ipnsort 소개 및 PDQsort 비교 분석 (GitHub)](https://github.com/Voultapher/sort-research-rs/blob/main/writeup/ipnsort_introduction/text.md)
