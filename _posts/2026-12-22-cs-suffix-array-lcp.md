---
layout: post
title: "접미사 배열(Suffix Array)과 LCP 배열 완전 정복: 선형 시간 문자열 인덱싱의 핵심"
date: 2026-12-22
categories: [cs, computer-science]
tags: [suffix-array, lcp-array, string-algorithm, sa-is, kasai, pattern-matching]
---

대용량 텍스트 검색, DNA 서열 분석, 데이터 압축(BWT/bzip2)의 핵심에는 **접미사 배열(Suffix Array, SA)**이 있다. 1990년 Manber & Myers가 접미사 트리의 공간 효율적 대안으로 제안한 이후, 2003년 선형 시간 SA 생성 알고리즘(DC3/Skew)이 등장했고, 2009년에는 더 실용적인 **SA-IS(Suffix Array — Induced Sorting)** 알고리즘이 발표되었다. 이 글에서는 SA와 LCP 배열의 원리, 구현, 그리고 실전 활용법을 깊이 살펴본다.

## 접미사 배열이란

문자열 `S = "banana$"` (길이 7, `$`는 사전 순 최소 문자)의 모든 접미사를 나열하면:

```
index  suffix
0      banana$
1      anana$
2      nana$
3      ana$
4      na$
5      a$
6      $
```

이를 사전 순으로 정렬하면:

```
rank  SA[rank]  suffix
0     6         $
1     5         a$
2     3         ana$
3     1         anana$
4     0         banana$
5     4         na$
6     2         nana$
```

**접미사 배열 SA[i]**는 `i`번째로 사전 순이 작은 접미사의 시작 인덱스를 담은 정수 배열이다. 즉 `SA = [6, 5, 3, 1, 0, 4, 2]`.

### LCP 배열

**LCP(Longest Common Prefix) 배열** `LCP[i]`는 `SA[i-1]`과 `SA[i]`로 시작하는 접미사 사이의 가장 긴 공통 접두사 길이를 의미한다. `LCP[0]`은 정의하지 않거나 0으로 둔다.

```
rank  SA  suffix       LCP
0     6   $            -
1     5   a$           0
2     3   ana$         1  (a vs ana → 공통 접두사 "a", 길이 1)
3     1   anana$       3  (ana vs anana → "ana", 길이 3)
4     0   banana$      0
5     4   na$          0
6     2   nana$        2  (na vs nana → "na", 길이 2)
```

## 왜 접미사 배열인가

| 자료구조 | 공간 | 패턴 검색 | 구축 시간 |
|---------|------|---------|---------|
| 접미사 트리 | O(n) (상수 큼, ~20n 바이트) | O(m) | O(n) |
| 접미사 배열 | O(n) (상수 작음, ~4n 바이트) | O(m + log n) | O(n) |
| SA + LCP | O(n) | O(m + log n) | O(n) |

접미사 트리 대비 접미사 배열은 캐시 효율이 훨씬 뛰어나고 구현이 단순하다. DNA 서열(길이 수 Gbp)처럼 대용량 텍스트에서는 메모리 차이가 결정적이다.

## 코드 예제 1: O(n log²n) 접미사 배열 구축 (Prefix Doubling)

가장 이해하기 쉬운 Prefix Doubling(배증법) 알고리즘이다. 길이 1, 2, 4, 8, ...의 접미사를 단계적으로 정렬한다.

```python
def build_suffix_array(s: str) -> list[int]:
    """
    Prefix Doubling (Manber-Myers 변형)
    시간복잡도: O(n log^2 n)
    """
    n = len(s)
    # 초기 순위: 문자 코드값
    sa = list(range(n))
    rank = [ord(c) for c in s]
    tmp = [0] * n

    gap = 1
    while gap < n:
        # (rank[i], rank[i+gap]) 쌍으로 정렬
        def sort_key(i):
            r2 = rank[i + gap] if i + gap < n else -1
            return (rank[i], r2)

        sa.sort(key=sort_key)

        # 새 순위 계산
        tmp[sa[0]] = 0
        for j in range(1, n):
            tmp[sa[j]] = tmp[sa[j - 1]]
            if sort_key(sa[j]) != sort_key(sa[j - 1]):
                tmp[sa[j]] += 1

        rank = tmp[:]
        if rank[sa[n - 1]] == n - 1:
            break  # 모든 순위가 고유 → 조기 종료
        gap *= 2

    return sa


def build_lcp_kasai(s: str, sa: list[int]) -> list[int]:
    """
    Kasai 알고리즘: SA로부터 LCP 배열을 O(n) 시간에 구축
    핵심 불변식: lcp(SA[rank[i]], SA[rank[i]-1]) >= lcp(SA[rank[i-1]], SA[rank[i-1]-1]) - 1
    """
    n = len(s)
    rank = [0] * n
    for i, v in enumerate(sa):
        rank[v] = i

    lcp = [0] * n
    h = 0
    for i in range(n):
        if rank[i] > 0:
            j = sa[rank[i] - 1]
            while i + h < n and j + h < n and s[i + h] == s[j + h]:
                h += 1
            lcp[rank[i]] = h
            if h > 0:
                h -= 1

    return lcp


if __name__ == "__main__":
    text = "banana$"
    sa = build_suffix_array(text)
    lcp = build_lcp_kasai(text, sa)

    print("SA :", sa)
    print("LCP:", lcp)
    print("\nrank  SA  suffix")
    for i, idx in enumerate(sa):
        print(f"{i:4}  {idx:2}  {text[idx:]}")
```

**출력:**
```
SA : [6, 5, 3, 1, 0, 4, 2]
LCP: [0, 0, 1, 3, 0, 0, 2]
```

## SA-IS 알고리즘: O(n) 선형 시간 구축

Nong, Zhang & Chan (2009)이 제안한 SA-IS는 접미사를 S-type/L-type으로 분류하고, 이른바 **LMS(Leftmost S-type)** 접미사를 귀납적으로 정렬한다.

### S-type / L-type 분류

```
문자열 S = "b a n a n a $ "
                            (index 0..6)
S[i] < S[i+1]  → S-type (Smaller)
S[i] > S[i+1]  → L-type (Larger)
마지막 문자    → S-type (sentinel)

b a n a n a $
L L S L S S S   (←개략, 실제 계산 필요)
```

LMS 접미사는 `S-type`이면서 바로 왼쪽이 `L-type`인 접미사다. SA-IS는 LMS를 먼저 버킷 정렬한 뒤, **Induced Sorting**으로 나머지 접미사를 채워넣는다. 재귀적으로 LMS 문자열을 압축해 하위 문제를 풀기 때문에 T(n) = T(n/2) + O(n) → O(n)이 된다.

## 코드 예제 2: 접미사 배열로 패턴 검색 (이진 탐색)

```python
import bisect

def pattern_search(text: str, pattern: str, sa: list[int]) -> list[int]:
    """
    SA + 이진 탐색으로 패턴의 모든 출현 위치를 O((m + k) log n) 에 찾기
    m = 패턴 길이, k = 출현 횟수, n = 텍스트 길이
    """
    n, m = len(text), len(pattern)

    # pattern <= text[sa[mid]:sa[mid]+m] 를 만족하는 최좌측 위치
    lo, hi = 0, n
    while lo < hi:
        mid = (lo + hi) // 2
        if text[sa[mid]:sa[mid] + m] < pattern:
            lo = mid + 1
        else:
            hi = mid

    left = lo

    # text[sa[mid]:sa[mid]+m] < pattern 이 되는 최우측 위치
    lo, hi = left, n
    while lo < hi:
        mid = (lo + hi) // 2
        if text[sa[mid]:sa[mid] + m] <= pattern:
            lo = mid + 1
        else:
            hi = mid

    right = lo

    # SA[left:right] 가 모든 출현 위치
    return sorted(sa[left:right])


def longest_repeated_substring(s: str) -> str:
    """LCP 배열에서 최댓값 위치로 가장 긴 반복 부분 문자열 O(n) 탐색"""
    sa = build_suffix_array(s)
    lcp = build_lcp_kasai(s, sa)
    max_len = max(lcp)
    if max_len == 0:
        return ""
    idx = lcp.index(max_len)
    return s[sa[idx]: sa[idx] + max_len]


if __name__ == "__main__":
    text = "abracadabra$"
    sa = build_suffix_array(text)
    lcp = build_lcp_kasai(text, sa)

    # 패턴 검색
    for pat in ["abr", "bra", "xyz"]:
        positions = pattern_search(text, pat, sa)
        print(f"'{pat}' 출현 위치: {positions}")

    # 최장 반복 부분 문자열
    lrs = longest_repeated_substring(text)
    print(f"\n최장 반복 부분 문자열: '{lrs}'")
```

**출력:**
```
'abr' 출현 위치: [0, 7]
'bra' 출현 위치: [1, 8]
'xyz' 출현 위치: []

최장 반복 부분 문자열: 'abra'
```

## LCP 배열 활용: 문자열 처리 문제들

### 1. 고유한 부분 문자열 개수

전체 부분 문자열 개수는 `n*(n+1)/2`이고, 중복을 LCP 합으로 뺀다:

```python
def count_distinct_substrings(s: str) -> int:
    n = len(s)
    sa = build_suffix_array(s)
    lcp = build_lcp_kasai(s, sa)
    total = n * (n + 1) // 2
    duplicates = sum(lcp)
    return total - duplicates
```

### 2. 두 문자열 LCS (Longest Common Substring)

두 문자열 `A`, `B`를 `A + "#" + B + "$"` (유일 구분자)로 합친 뒤 SA + LCP를 구축한다. 서로 다른 문자열에서 온 인접 접미사 쌍의 LCP 최댓값이 LCS 길이다.

## 주의사항과 팁

### Sentinel 문자

SA 구축 알고리즘 대부분은 텍스트 끝에 어휘의 가장 작은 문자(`$`, `\0` 등)를 추가해 경계 처리를 단순화한다. 없으면 범위 초과 버그가 생길 수 있다.

### SA-IS vs DC3 vs Skew

| 알고리즘 | 시간 | 공간 | 실용성 |
|---------|------|------|------|
| DC3 / Skew | O(n) | O(n) | 이론적, 상수 큼 |
| SA-IS | O(n) | O(n) | 실용적, bzip2 채택 |
| DivSufSort | O(n log n) 평균 | O(n) | 실제 최속 (상수 최소) |

실제 프로젝트에서는 SA-IS보다 `libdivsufsort`(C) 또는 언어별 SA 라이브러리를 쓰는 것이 현명하다. 경쟁 프로그래밍에서는 O(n log²n) Prefix Doubling으로도 대부분 충분하다.

### 메모리 레이아웃

SA는 `int32` 배열로 충분한 경우(n < 2³¹)가 많다. LCP도 보통 길이가 짧으므로 `uint16`으로 압축 가능하다. 큰 텍스트(≥ 1 GB)에서는 이 차이가 수 GB를 아낄 수 있다.

## 참고 자료
- [Suffix array — Wikipedia](https://en.wikipedia.org/wiki/Suffix_array)
- [SA-IS: Linear Suffix Array Construction by Almost Pure Induced-Sorting (Nong et al., 2009)](https://arxiv.org/abs/0609081)
- [Suffix Arrays — Stanford CS166 Lecture](https://web.stanford.edu/class/archive/cs/cs166/cs166.1226/lectures/13/Small13.pdf)
- [Optimal Time and Space Construction of Suffix Arrays and LCP Arrays (arXiv)](https://arxiv.org/pdf/1703.01009)
