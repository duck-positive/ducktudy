---
layout: post
title: "블로섬 알고리즘 완전 정복: 일반 그래프 최대 매칭을 O(V³)에 해결한 Edmonds의 걸작"
date: 2026-12-09
categories: [cs, computer-science]
tags: [blossom-algorithm, graph, matching, algorithm, combinatorics, edmonds]
---

**최대 매칭(Maximum Matching)** 문제는 그래프에서 공통 꼭짓점을 가지지 않는 간선의 집합을 최대로 선택하는 문제입니다. 이분 그래프(Bipartite Graph)에서는 Hopcroft-Karp 알고리즘으로 O(E√V)에 해결됩니다. 하지만 일반 그래프(비이분 그래프 포함)에서는 홀수 길이 사이클이 증강 경로 탐색을 방해합니다. 1961년 Jack Edmonds가 이 문제를 해결한 **블로섬 알고리즘(Blossom Algorithm)**은 최초로 일반 그래프 최대 매칭의 다항 시간 알고리즘을 제시했으며, 이론 컴퓨터 과학의 이정표로 꼽힙니다.

## 최대 매칭의 기본 개념

**매칭(Matching)**이란 그래프 G = (V, E)에서 임의의 두 간선이 공통 꼭짓점을 갖지 않는 간선의 부분 집합입니다.

- **완전 매칭(Perfect Matching)**: 모든 꼭짓점이 매칭에 포함
- **최대 매칭(Maximum Matching)**: 가능한 가장 많은 간선을 포함하는 매칭

**증강 경로(Augmenting Path)**는 매칭에 포함되지 않은 꼭짓점에서 시작해 "매칭 되지 않은 간선 → 매칭 간선 → 매칭 되지 않은 간선 → ..."을 교대로 사용해 역시 매칭 되지 않은 꼭짓점에서 끝나는 경로입니다.

**Berge의 정리**: 매칭 M은 증강 경로가 존재하지 않을 때만 최대 매칭이다.

이분 그래프에서 증강 경로 탐색은 BFS/DFS로 간단합니다. 하지만 일반 그래프에서는 홀수 길이 사이클, 즉 **블로섬(Blossom)**이 BFS를 혼란에 빠뜨립니다.

## 블로섬(Blossom)이란?

**블로섬**은 홀수 길이의 사이클로, 사이클 내에 하나의 "茎(기둥, stem)" 꼭짓점이 사이클 외부의 증강 경로와 연결됩니다. 더 정확히는:

- 현재 매칭 M에 대해, 길이가 홀수인 사이클 C
- C에서 정확히 하나의 꼭짓점(기둥)이 M에 포함되지 않았거나, C 외부의 경로로 접근 가능

이분 그래프에서는 홀수 사이클이 존재할 수 없으므로(이분 그래프의 특성) 블로섬 처리가 필요 없습니다. 일반 그래프에서는 블로섬을 단일 꼭짓점으로 **수축(contraction)**해야 합니다.

### 왜 블로섬이 문제인가?

BFS로 증강 경로를 탐색할 때, 홀수 사이클에 진입하면:
1. 같은 "층(layer)"에서 출발한 두 경로가 사이클 내에서 만납니다.
2. 단순 BFS는 이 상황을 "더 이상 탐색할 필요 없음"으로 처리해 증강 경로를 놓칩니다.
3. 블로섬을 수축하면 사이클이 단일 꼭짓점이 되어 탐색을 계속할 수 있습니다.

## 블로섬 알고리즘의 핵심 아이디어

1. **BFS 탐색**: 매칭되지 않은 꼭짓점에서 BFS를 시작, "짝수 층(free)"과 "홀수 층(matched)"을 교대로 탐색
2. **블로섬 감지**: BFS 중 같은 짝수 층의 두 꼭짓점이 연결되면 블로섬 발견
3. **블로섬 수축**: 발견된 블로섬을 단일 초가상 꼭짓점으로 수축, 수축된 그래프에서 계속 탐색
4. **증강**: 증강 경로 발견 시 경로 위의 매칭을 반전(flip)
5. **복원**: 수축된 블로섬을 원래 경로로 복원

**정확성 보장**: 수축된 그래프에 증강 경로가 존재하면 원본 그래프에도 증강 경로가 존재하고, 그 역도 성립합니다.

## 실제 구현 예제

### 예제 1: 이분 그래프 최대 매칭 (비교용, O(VE))

블로섬 알고리즘을 이해하기 전에, 먼저 이분 그래프에서의 간단한 최대 매칭 구현을 봅니다.

```python
from collections import defaultdict

class BipartiteMatching:
    def __init__(self, n, m):
        self.n = n  # 왼쪽 꼭짓점 수
        self.m = m  # 오른쪽 꼭짓점 수
        self.adj = defaultdict(list)
        self.match_l = [-1] * n   # 왼쪽 -> 오른쪽 매칭
        self.match_r = [-1] * m   # 오른쪽 -> 왼쪽 매칭
    
    def add_edge(self, u, v):
        """u: 왼쪽 꼭짓점 (0-indexed), v: 오른쪽 꼭짓점 (0-indexed)"""
        self.adj[u].append(v)
    
    def _dfs(self, u, visited):
        for v in self.adj[u]:
            if not visited[v]:
                visited[v] = True
                # v가 아직 매칭되지 않았거나, v의 현재 파트너가 다른 경로를 찾을 수 있다면
                if self.match_r[v] == -1 or self._dfs(self.match_r[v], visited):
                    self.match_l[u] = v
                    self.match_r[v] = u
                    return True
        return False
    
    def max_matching(self):
        result = 0
        for u in range(self.n):
            visited = [False] * self.m
            if self._dfs(u, visited):
                result += 1
        return result

# 사용 예시: 과제 배정 문제
# 직원 0, 1, 2가 각각 처리할 수 있는 과제 목록
bm = BipartiteMatching(3, 4)
bm.add_edge(0, 0)  # 직원 0 -> 과제 0
bm.add_edge(0, 1)  # 직원 0 -> 과제 1
bm.add_edge(1, 1)  # 직원 1 -> 과제 1
bm.add_edge(1, 2)  # 직원 1 -> 과제 2
bm.add_edge(2, 2)  # 직원 2 -> 과제 2
bm.add_edge(2, 3)  # 직원 2 -> 과제 3

print("최대 매칭 수:", bm.max_matching())  # 3 (완전 매칭)
print("직원 매칭:", bm.match_l)  # 예: [0, 1, 2] 또는 [1, 2, 3]
```

이 코드는 이분 그래프에서만 동작합니다. 홀수 사이클이 있는 일반 그래프에서는 잘못된 결과를 냅니다.

### 예제 2: 블로섬 알고리즘 — 일반 그래프 최대 매칭 (O(V³))

```python
from collections import deque

class BlossomMatching:
    def __init__(self, n):
        self.n = n
        self.adj = [[] for _ in range(n)]
        self.mate = [-1] * n       # 매칭 파트너
    
    def add_edge(self, u, v):
        self.adj[u].append(v)
        self.adj[v].append(u)
    
    def _lca(self, base, parent, a, b):
        """두 꼭짓점의 최소 공통 조상 (블로섬 경계 찾기)"""
        used = [False] * self.n
        # a에서 루트까지 경로를 마킹
        while True:
            a = base[a]
            used[a] = True
            if self.mate[a] == -1:
                break
            a = parent[self.mate[a]]
        # b에서 루트 방향으로 올라가며 마킹된 꼭짓점 탐색
        while True:
            b = base[b]
            if used[b]:
                return b
            b = parent[self.mate[b]]
    
    def _mark_path(self, base, parent, blossom, v, b, child):
        """블로섬 경로 마킹"""
        while base[v] != b:
            blossom[base[v]] = True
            blossom[base[self.mate[v]]] = True
            parent[v] = child
            child = self.mate[v]
            v = parent[self.mate[v]]
    
    def _find_path(self, root):
        """BFS로 증강 경로 탐색, 블로섬 수축 포함"""
        used = [False] * self.n
        parent = [-1] * self.n
        base = list(range(self.n))  # 각 꼭짓점의 "대표" (블로섬 수축 추적)
        
        used[root] = True
        queue = deque([root])
        
        while queue:
            v = queue.popleft()
            for u in self.adj[v]:
                if base[v] == base[u] or self.mate[v] == u:
                    continue
                
                if u == root or (self.mate[u] != -1 and parent[self.mate[u]] != -1):
                    # 블로섬 감지: 같은 층의 두 꼭짓점이 연결됨
                    curbase = self._lca(base, parent, v, u)
                    blossom = [False] * self.n
                    self._mark_path(base, parent, blossom, v, curbase, u)
                    self._mark_path(base, parent, blossom, u, curbase, v)
                    
                    # 블로섬 수축: 모든 블로섬 꼭짓점의 base를 curbase로 설정
                    for i in range(self.n):
                        if blossom[base[i]]:
                            base[i] = curbase
                            if not used[i]:
                                used[i] = True
                                queue.append(i)
                
                elif parent[u] == -1:
                    # 새로운 꼭짓점 발견
                    parent[u] = v
                    
                    if self.mate[u] == -1:
                        # 증강 경로 발견! 경로를 역추적하며 매칭 반전
                        while u != -1:
                            pv = parent[u]
                            ppv = self.mate[pv]
                            self.mate[u] = pv
                            self.mate[pv] = u
                            u = ppv
                        return True
                    
                    # 매칭된 꼭짓점의 파트너를 BFS 큐에 추가
                    u = self.mate[u]
                    used[u] = True
                    queue.append(u)
        
        return False  # 증강 경로 없음 -> 현재 매칭이 최대 매칭
    
    def max_matching(self):
        """최대 매칭 반환 (매칭 수)"""
        result = 0
        for v in range(self.n):
            if self.mate[v] == -1:
                if self._find_path(v):
                    result += 1
        return result

# 사용 예시: 홀수 사이클이 있는 그래프 (5-사이클)
# 꼭짓점: 0-1-2-3-4-0 (5각형)
bm = BlossomMatching(5)
bm.add_edge(0, 1)
bm.add_edge(1, 2)
bm.add_edge(2, 3)
bm.add_edge(3, 4)
bm.add_edge(4, 0)

print("5-사이클 최대 매칭:", bm.max_matching())  # 2 (5각형에서 최대 2쌍)
print("매칭 상태:", bm.mate)  # 예: [1, 0, 3, 2, -1] (꼭짓점 4는 매칭 없음)

# 더 복잡한 예시: Petersen 그래프의 일부
bm2 = BlossomMatching(6)
bm2.add_edge(0, 1)
bm2.add_edge(1, 2)
bm2.add_edge(2, 3)
bm2.add_edge(3, 4)
bm2.add_edge(4, 5)
bm2.add_edge(5, 0)
bm2.add_edge(0, 3)  # 대각선 추가

print("6-꼭짓점 그래프 최대 매칭:", bm2.max_matching())  # 3 (완전 매칭 가능)
```

## 알고리즘 복잡도 분석

| | 이분 그래프 | 일반 그래프 |
|---|---|---|
| **단순 증강** | O(VE) | 미정의 (무한 루프 가능) |
| **Hopcroft-Karp** | O(E√V) | 적용 불가 |
| **블로섬 (Edmonds)** | 불필요 | O(V³) 또는 O(E√V) |
| **Micali-Vazirani** | 불필요 | O(E√V) (최선) |

기본 블로섬 알고리즘은 O(V³)이지만, Micali와 Vazirani(1980)가 O(E√V)로 개선했습니다. 현재까지 이것이 일반 그래프 최대 매칭의 최선 복잡도입니다.

## 블로섬 알고리즘의 응용

### 1. 최소 꼭짓점 커버 (Minimum Vertex Cover)

König의 정리(이분 그래프에서 최대 매칭 = 최소 꼭짓점 커버)는 일반 그래프에서 성립하지 않습니다. 하지만 블로섬 알고리즘의 최대 매칭을 이용해 일반 그래프의 최소 꼭짓점 커버를 근사할 수 있습니다(2-근사).

### 2. 교대 경로를 통한 최대 독립 집합

일반 그래프에서 최대 독립 집합은 NP-hard이지만, 특수 구조(예: 고정 트리 너비)에서 블로섬의 아이디어가 활용됩니다.

### 3. 최소 가중치 완전 매칭 (Assignment Problem 일반화)

Edmonds는 블로섬 알고리즘을 가중치가 있는 경우로 확장했으며, 이것이 현재 사용되는 가중 일반 그래프 매칭의 토대입니다.

## 주의사항과 팁

### 1. base 배열 관리가 핵심입니다

블로섬 수축 중 `base` 배열이 올바르게 관리되지 않으면 무한 루프나 잘못된 결과가 발생합니다. `base[v] == base[u]`인 간선은 같은 블로섬 내부 간선이므로 반드시 무시해야 합니다.

### 2. 블로섬 복원 단계에서 경로를 역추적합니다

단순 구현에서 블로섬 복원을 명시적으로 하지 않는 경우가 많습니다(대신 `parent` 배열이 올바른 증강 경로를 저장). 하지만 복잡한 블로섬이 중첩된 경우 복원 로직이 필요합니다.

### 3. 경쟁 프로그래밍에서는 검증된 구현을 사용하세요

블로섬 알고리즘은 구현이 까다롭습니다. 대회에서는 미리 테스트된 O(V³) 구현을 준비해두는 것이 좋습니다. 꼭짓점 수 V ≤ 500 정도에서는 V³ 구현으로 충분합니다.

### 4. 가중 매칭(Weighted Matching)이 필요하다면

가중 최대 매칭(최대 가중치 완전 매칭)이 필요하다면 Kolmogorov의 Blossom V 라이브러리가 현재 가장 실용적인 구현입니다. 이를 직접 구현하는 것은 수백 줄의 코드가 필요하므로 라이브러리 활용을 권장합니다.

## Edmonds 알고리즘의 역사적 의의

1961년 Jack Edmonds는 이 알고리즘을 "다항 시간 알고리즘의 존재"를 증명하는 데 사용했습니다. 이는 단순히 "빠른 알고리즘"이 아니라, **문제의 계산 복잡도 분류** 측면에서 획기적이었습니다. 블로섬 알고리즘은 P vs NP 논의가 활발해지기 전부터 "다항 시간 가능성"을 명확히 보인 사례로, 알고리즘 이론의 역사에서 중요한 위치를 차지합니다.

또한 Edmonds는 이 과정에서 **다면체(Polytope) 기법**을 도입해 선형 계획법과 조합론을 연결했으며, 이것이 현대 조합 최적화 이론의 토대가 되었습니다.

## 결론

블로섬 알고리즘은 "홀수 사이클을 수축해 이분 그래프로 환원"한다는 직관적이면서도 강력한 아이디어를 담고 있습니다. 구현은 복잡하지만, 그 핵심 통찰 — 블로섬 수축 후 증강 경로 존재성이 보존된다 — 을 이해하면 이 알고리즘이 왜 작동하는지 명확해집니다. 일반 그래프 최대 매칭이라는 어려운 문제를 다항 시간에 해결한 Edmonds의 혜안은 60년이 지난 지금도 빛나고 있습니다.

## 참고 자료
- [koniiiik/edmonds-blossom — Python 블로섬 알고리즘 구현 (GitHub)](https://github.com/koniiiik/edmonds-blossom)
- [rush86999/rescript-blossom — ReScript/JavaScript 블로섬 알고리즘 구현 (GitHub)](https://github.com/rush86999/rescript-blossom)
