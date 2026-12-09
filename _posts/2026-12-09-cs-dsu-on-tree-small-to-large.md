---
layout: post
title: "DSU on Tree 완전 정복: Small-to-Large 병합으로 서브트리 쿼리를 O(N log N)에 해결하기"
date: 2026-12-09
categories: [cs, computer-science]
tags: [dsu-on-tree, small-to-large, tree, algorithm, data-structure, competitive-programming]
---

트리에서 각 서브트리의 통계(최빈값, 고유 색상 수, 최솟값 등)를 효율적으로 구하는 문제는 알고리즘 대회에서 자주 등장합니다. 단순하게 접근하면 각 서브트리마다 DFS를 반복해 O(N²)이 걸리지만, **DSU on Tree(작은 것에서 큰 것으로 병합, Small-to-Large Merging)** 기법을 사용하면 O(N log N)으로 모든 서브트리 쿼리를 한 번의 DFS로 해결할 수 있습니다.

## DSU on Tree란 무엇인가?

**DSU on Tree**(또는 **Sack**, 이란의 경쟁 프로그래머들이 "Guni"라고도 부름)는 트리에서 각 노드의 서브트리에 대한 집합 연산을 효율적으로 수행하는 테크닉입니다. 이름에 "DSU(Disjoint Set Union)"가 포함되어 있지만, 실제로 Union-Find 자료구조를 쓰지 않는 경우가 많습니다. 핵심 아이디어는 **항상 작은 집합을 큰 집합에 병합**하는 것입니다.

이와 별개로, **무거운 경로 분해(Heavy-Light Decomposition)**에 기반한 "DSU on Tree"도 있습니다. 이 버전은 각 노드에서 가장 무거운 자식(서브트리 크기가 가장 큰 자식)의 데이터 구조를 상속받고, 나머지 가벼운 자식들의 원소를 하나씩 추가합니다. 이 글에서는 두 버전 모두 살펴봅니다.

## 왜 O(N log N)인가? — Small-to-Large의 수학적 근거

Small-to-Large 병합의 핵심 관찰은 다음과 같습니다:

> **원소 하나가 작은 집합에서 큰 집합으로 이동할 때마다, 그 원소가 속한 집합의 크기는 적어도 2배가 된다.**

집합의 크기가 최대 N이고, 매번 이동 시 2배 증가하므로, 하나의 원소는 최대 **log₂(N)번** 이동합니다. 원소가 총 N개이므로, 전체 이동 횟수는 **O(N log N)**이 됩니다.

이것은 대단히 강력한 보장입니다. 어떤 트리 구조에서도, 어떤 집합 연산에서도, 병합 전략만 "항상 작은 쪽을 큰 쪽에 병합"으로 유지하면 O(N log N)이 보장됩니다.

## 실제 구현 예제

### 예제 1: 각 서브트리의 고유 색상 수 세기 (Small-to-Large 병합)

가장 고전적인 문제입니다. 각 노드에 색상이 부여되어 있을 때, 모든 노드 v에 대해 v의 서브트리에 포함된 고유 색상의 수를 구합니다.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 200005;
vector<int> adj[MAXN];   // 트리 간선
int color[MAXN];         // 각 노드의 색상
int answer[MAXN];        // 각 노드의 답 (서브트리 내 고유 색상 수)

// 각 노드마다 색상 집합을 관리
// set을 쓰면 삽입 O(log N), 이 예제에서는 단순성을 위해 사용
set<int>* node_set[MAXN];

// DFS: Small-to-Large 병합
void dfs(int v, int parent) {
    // 자신의 색상으로 집합 초기화
    node_set[v] = new set<int>();
    node_set[v]->insert(color[v]);
    
    for (int u : adj[v]) {
        if (u == parent) continue;
        dfs(u, v);
        
        // Small-to-Large: 작은 집합을 큰 집합에 병합
        if (node_set[u]->size() > node_set[v]->size()) {
            swap(node_set[u], node_set[v]);
        }
        // u의 집합(더 작은 쪽)을 v의 집합(더 큰 쪽)에 삽입
        for (int c : *node_set[u]) {
            node_set[v]->insert(c);
        }
        delete node_set[u];
        node_set[u] = nullptr;
    }
    
    answer[v] = node_set[v]->size();
}

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n;
    cin >> n;
    
    for (int i = 1; i <= n; i++) cin >> color[i];
    for (int i = 0; i < n - 1; i++) {
        int u, v;
        cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }
    
    dfs(1, 0);
    
    for (int i = 1; i <= n; i++) {
        cout << answer[i] << " \n"[i == n];
    }
    
    // 메모리 정리
    if (node_set[1]) delete node_set[1];
    return 0;
}
```

**시간 복잡도**: O(N log² N) — set 삽입이 O(log N)이고, 총 이동 횟수가 O(N log N)이므로.  
**공간 복잡도**: O(N log N) — 중간 집합들의 총 크기.

`unordered_set`을 사용하면 O(N log N) 평균으로 줄일 수 있지만, 상수가 커서 실제로는 더 느릴 수 있습니다.

### 예제 2: Heavy-Light 기반 DSU on Tree — 각 서브트리의 최빈값 찾기

이 버전은 각 노드에서 "무거운 자식(heavy child)"의 집합을 O(1)에 상속받고, 나머지 가벼운 자식들의 원소만 추가합니다. 이를 통해 더 빠른 실제 수행 시간을 달성합니다.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 200005;
vector<int> adj[MAXN];
int color[MAXN];
int subtree_size[MAXN];  // 서브트리 크기
int heavy_child[MAXN];   // 무거운 자식 (서브트리 크기가 가장 큰 자식)
int answer[MAXN];        // 각 노드의 서브트리 내 최빈값 (가장 많이 등장하는 색상)
int n;

// 무거운 자식 계산
void calc_size(int v, int p) {
    subtree_size[v] = 1;
    heavy_child[v] = -1;
    int max_child_size = 0;
    for (int u : adj[v]) {
        if (u == p) continue;
        calc_size(u, v);
        subtree_size[v] += subtree_size[u];
        if (subtree_size[u] > max_child_size) {
            max_child_size = subtree_size[u];
            heavy_child[v] = u;
        }
    }
}

// 전역 집계 테이블
unordered_map<int, int> freq;  // color -> 빈도
int max_freq = 0;              // 현재 서브트리 내 최대 빈도

// 서브트리 추가
void add_subtree(int v, int p) {
    int f = ++freq[color[v]];
    max_freq = max(max_freq, f);
    for (int u : adj[v]) {
        if (u == p) continue;
        add_subtree(u, v);
    }
}

// 서브트리 제거
void remove_subtree(int v, int p) {
    if (--freq[color[v]] == 0) freq.erase(color[v]);
    for (int u : adj[v]) {
        if (u == p) continue;
        remove_subtree(u, v);
    }
}

void dfs(int v, int p, bool keep) {
    // 1. 가벼운 자식들을 먼저 처리 (결과 계산 후 제거)
    for (int u : adj[v]) {
        if (u == p || u == heavy_child[v]) continue;
        dfs(u, v, false);  // keep=false: 처리 후 집계 제거
    }
    
    // 2. 무거운 자식 처리 (keep=true: 집계 유지)
    if (heavy_child[v] != -1) {
        dfs(heavy_child[v], v, true);
    }
    
    // 3. 현재 노드와 가벼운 자식들의 원소를 집계에 추가
    int hc = heavy_child[v];
    int f_v = ++freq[color[v]];
    max_freq = max(max_freq, f_v);
    
    for (int u : adj[v]) {
        if (u == p || u == hc) continue;
        // 가벼운 자식의 서브트리를 집계에 추가
        add_subtree(u, v);
    }
    
    // 4. 현재 노드 v의 답 기록
    answer[v] = max_freq;
    
    // 5. keep=false이면 집계 초기화 (다른 형제 노드 처리를 위해)
    if (!keep) {
        remove_subtree(v, p);
        max_freq = 0;
        freq.clear();
    }
}

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);
    
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> color[i];
    for (int i = 0; i < n - 1; i++) {
        int u, v;
        cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }
    
    calc_size(1, 0);
    dfs(1, 0, false);
    
    for (int i = 1; i <= n; i++) {
        cout << answer[i] << " \n"[i == n];
    }
    return 0;
}
```

**시간 복잡도**: O(N log N) — 각 노드는 가벼운 경로를 따라 최대 O(log N)번 "재추가"됩니다.  
**공간 복잡도**: O(N) — 하나의 전역 집계 테이블만 사용.

이 버전이 Small-to-Large보다 실제로 더 빠른 이유는 무거운 자식의 집합을 복사하지 않고 O(1)에 상속받기 때문입니다.

## DSU on Tree로 풀 수 있는 문제 유형

1. **각 서브트리의 고유 원소 수**: `set<T>` 또는 `unordered_set<T>` 사용
2. **각 서브트리의 최빈값/최솟값/최댓값**: 집계 카운터 사용
3. **각 서브트리에서 조건을 만족하는 쌍의 수**: 비트셋 또는 정렬된 배열 병합
4. **서브트리 내 원소 중 K번째 순위**: order statistics tree 사용
5. **서브트리 내 두 원소의 XOR 최댓값**: 트라이(Trie) 병합

## 주의사항과 팁

### 1. `swap` 활용으로 O(1) 이전

Small-to-Large에서 가장 중요한 최적화는 `swap`입니다. 작은 집합 u와 큰 집합 v를 처리할 때, `swap(container[u], container[v])`를 통해 더 큰 컨테이너를 O(1)에 가져올 수 있습니다. 이를 빠뜨리면 항상 O(N²)이 됩니다.

```cpp
// 올바른 구현: swap으로 큰 컨테이너를 v에 올린 후 작은 것을 삽입
if (data[child].size() > data[v].size()) {
    swap(data[child], data[v]);
}
for (auto& x : data[child]) data[v].insert(x);
```

### 2. map 대신 unordered_map 또는 배열 사용

집계에 `std::map`을 쓰면 각 삽입이 O(log N)이지만, 색상 값이 1~N 범위로 압축되어 있다면 배열을 사용해 O(1) 삽입이 가능합니다.

```cpp
int freq[MAXN] = {}; // 배열로 O(1) 삽입/조회
```

### 3. "무거운 자식 미리 계산"을 잊지 마세요

Heavy-Light 기반 DSU on Tree는 반드시 `calc_size`로 각 노드의 무거운 자식을 미리 계산해야 합니다. 이를 DFS 중에 계산하려다 보면 버그가 생기기 쉽습니다.

### 4. 메모리 풀로 `new`/`delete` 오버헤드 줄이기

Small-to-Large에서 `set`을 `new`/`delete`로 동적 할당하면 메모리 할당 오버헤드가 큽니다. 미리 N개의 set을 배열로 만들어두고 인덱스로 관리하면 더 빠릅니다.

## 연습 문제

- **CSES - Distinct Colors**: 각 서브트리의 고유 색상 수를 구하는 가장 기본적인 문제
- **Codeforces 600E - Lomsat gelral**: 각 서브트리의 최빈값을 구하는 문제 (Heavy-Light DSU on Tree 연습)
- **Codeforces 208E - Blood Cousins**: k-번째 조상의 자손 수를 구하는 문제

## 결론

DSU on Tree는 처음 접하면 "왜 이게 빠르지?"라고 느껴지지만, 수학적으로 O(N log N)이 보장된 아름다운 테크닉입니다. 핵심은 단 하나: **항상 작은 집합을 큰 집합에 병합하고, swap을 통해 큰 집합을 O(1)에 상속받는 것**. 이 원칙 하나로 수많은 서브트리 쿼리 문제를 효율적으로 해결할 수 있습니다.

## 참고 자료
- [mtuann/competitive-programming-cpp — DSU on Tree 튜토리얼 및 예제 모음 (GitHub)](https://github.com/mtuann/competitive-programming-cpp)
- [981377660LMT/algorithm-study — DSU on Tree TypeScript 구현 (GitHub)](https://github.com/981377660LMT/algorithm-study/blob/master/22_%E4%B8%93%E9%A2%98/%E5%90%AF%E5%8F%91%E5%BC%8F%E5%90%88%E5%B9%B6/%E6%A0%91%E4%B8%8A%E5%90%AF%E5%8F%91%E5%BC%8F%E5%90%88%E5%B9%B6/dsuOnTree/DsuOnTree.ts)
