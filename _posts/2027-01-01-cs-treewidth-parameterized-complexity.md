---
layout: post
title: "트리너비(Treewidth)와 매개변수 복잡도 이론: NP-난해 그래프 문제를 FPT로 해결하기"
date: 2027-01-01
categories: [cs, computer-science]
tags: [treewidth, tree-decomposition, parameterized-complexity, FPT, W-hierarchy, graph-algorithms]
---

그래프 채색 문제, 최대 독립 집합 문제, 해밀턴 경로 문제. 이 문제들은 모두 **NP-난해(NP-hard)**다. P ≠ NP라면 다항 시간 알고리즘은 없다. 그렇다면 실용적으로 풀 방법은 없는 걸까? **매개변수 복잡도 이론(Parameterized Complexity Theory)**은 다른 관점을 제시한다. 문제를 두 가지 차원으로 분리하자 — 입력 크기 n과 문제의 "어려움"을 포착하는 **매개변수 k**. 만약 알고리즘의 복잡도가 **f(k) · nᶜ** 형태라면, k가 작을 때 n이 커도 효율적으로 풀 수 있다. 이것이 **FPT(Fixed-Parameter Tractable, 고정 매개변수 유인 알고리즘)**다. 그리고 많은 그래프 문제에서 가장 강력한 매개변수가 바로 **트리너비(Treewidth)**다.

## 트리너비란 무엇인가?

그래프 G가 **트리(Tree)**에 얼마나 가까운가를 측정하는 수치다. 트리는 트리너비가 1이고, 완전 그래프 Kₙ은 트리너비가 n-1이다.

### 트리 분해(Tree Decomposition)

그래프 G = (V, E)의 **트리 분해**는 쌍 (T, β)로 구성된다:
- **T**: 트리 (분해 트리)
- **β**: T의 각 노드 v를 정점 부분집합 β(v) ⊆ V로 매핑하는 함수 (이 부분집합을 **백(bag)**이라 함)

이 분해가 유효하려면 세 가지 조건을 만족해야 한다:

1. **커버 조건**: 모든 정점 v ∈ V에 대해, v를 포함하는 백이 최소 하나 존재
2. **에지 조건**: 모든 에지 (u, v) ∈ E에 대해, u와 v를 **동시에** 포함하는 백이 존재
3. **연결 조건**: 정점 v를 포함하는 모든 백들이 T에서 **연결된 부분 트리**를 형성

트리 분해의 **너비(width)**는 `max_{t∈T} |β(t)| - 1`이고, G의 **트리너비 tw(G)**는 모든 유효 트리 분해에서의 최솟값이다.

### 직관적 이해

트리너비는 그래프를 "얼마나 트리처럼 분해할 수 있는가"를 측정한다. 핵심은 **백(bag)의 최대 크기**다. 백이 작으면 서로 다른 부분 그래프들이 좁은 인터페이스를 통해 연결된다는 의미이고, 동적 프로그래밍을 효율적으로 적용할 수 있다.

**예시:**
- 경로(Path) Pₙ: 트리너비 1
- 트리(Tree): 트리너비 1
- 격자(Grid) k×k: 트리너비 k
- 완전 이분 그래프 Kₖ,ₙ: 트리너비 k (k ≤ n)
- 완전 그래프 Kₙ: 트리너비 n-1

## 왜 트리너비가 중요한가?

**Courcelle의 정리(1990)**는 강력한 결과를 말한다: **모든 MSO₂ (Monadic Second-Order Logic) 성질은 트리너비 w의 그래프에서 O(f(w) · n) 시간에 결정 가능하다**. MSO₂는 꼭짓점 집합, 에지 집합에 대한 양화를 허용하는 논리 언어로, 그래프 채색, 해밀턴 경로, 독립 집합, 지배 집합 등 수많은 NP-난해 문제를 표현한다. 트리너비가 제한된 그래프(도로망, 회로, 파스 트리 등)에서 이 모든 문제가 선형 시간에 해결된다!

## 매개변수 복잡도 계층구조

| 복잡도 | 정의 | 예시 |
|--------|------|------|
| FPT | f(k) · nᶜ | 정점 덮개, k-트리너비 문제들 |
| W[1]-hard | FPT라면 FPT = W[1] (불가능으로 추정) | 클리크(Clique), 독립 집합 (매개변수: 해 크기) |
| W[2]-hard | W[1]-hard보다 어려움 | 지배 집합 |
| para-NP | NP-hard even for constant k | 그래프 채색 (매개변수: 색 수) |

트리너비를 매개변수로 하면 많은 W[1]-hard 문제들이 FPT가 된다!

## 코드 예제 1: 트리 분해 구현 및 트리너비 계산

```python
from collections import defaultdict, deque
from typing import Optional
import itertools

class Graph:
    def __init__(self, n: int):
        self.n = n
        self.adj = defaultdict(set)
    
    def add_edge(self, u: int, v: int):
        self.adj[u].add(v)
        self.adj[v].add(u)
    
    def vertices(self):
        return range(self.n)
    
    def neighbors(self, v: int) -> set:
        return self.adj[v]
    
    def copy(self) -> 'Graph':
        g = Graph(self.n)
        for v in self.adj:
            for u in self.adj[v]:
                g.adj[v].add(u)
        return g
    
    def eliminate(self, v: int) -> 'Graph':
        """정점 v를 제거하고 이웃들을 완전 연결 (elimination)"""
        g = self.copy()
        neighbors = list(g.adj[v])
        # 이웃들을 완전 연결
        for i in range(len(neighbors)):
            for j in range(i+1, len(neighbors)):
                g.adj[neighbors[i]].add(neighbors[j])
                g.adj[neighbors[j]].add(neighbors[i])
        # v 제거
        for u in neighbors:
            g.adj[u].discard(v)
        del g.adj[v]
        return g


class TreeDecomposition:
    def __init__(self):
        self.bags: dict[int, frozenset] = {}   # 노드 번호 → bag
        self.tree_adj: dict[int, set] = defaultdict(set)  # 분해 트리의 인접 리스트
        self._next_id = 0
    
    def add_bag(self, vertices: frozenset) -> int:
        node_id = self._next_id
        self._next_id += 1
        self.bags[node_id] = vertices
        return node_id
    
    def add_tree_edge(self, u: int, v: int):
        self.tree_adj[u].add(v)
        self.tree_adj[v].add(u)
    
    @property
    def width(self) -> int:
        return max(len(bag) for bag in self.bags.values()) - 1
    
    def verify(self, graph: 'Graph') -> bool:
        """트리 분해의 세 조건 검증"""
        all_vertices = set(range(graph.n))
        
        # 조건 1: 모든 정점이 최소 하나의 백에 포함
        covered = set()
        for bag in self.bags.values():
            covered.update(bag)
        if not all_vertices.issubset(covered):
            print("FAIL: 커버 조건 미충족")
            return False
        
        # 조건 2: 모든 에지 (u, v)가 공통 백에 포함
        for v in graph.adj:
            for u in graph.adj[v]:
                if u > v:  # 중복 방지
                    found = any(v in bag and u in bag for bag in self.bags.values())
                    if not found:
                        print(f"FAIL: 에지 ({v},{u}) 조건 미충족")
                        return False
        
        # 조건 3: 각 정점을 포함하는 백들이 연결된 부분 트리 구성 (BFS로 확인)
        for target_v in all_vertices:
            # target_v를 포함하는 노드들의 연결성 확인
            containing_nodes = {nid for nid, bag in self.bags.items() if target_v in bag}
            if len(containing_nodes) <= 1:
                continue
            # BFS로 containing_nodes 내에서 연결 확인
            start = next(iter(containing_nodes))
            visited = {start}
            queue = deque([start])
            while queue:
                curr = queue.popleft()
                for neighbor in self.tree_adj[curr]:
                    if neighbor in containing_nodes and neighbor not in visited:
                        visited.add(neighbor)
                        queue.append(neighbor)
            if visited != containing_nodes:
                print(f"FAIL: 정점 {target_v}의 연결 조건 미충족")
                return False
        
        print(f"[VERIFIED] 유효한 트리 분해, 너비={self.width}")
        return True


def greedy_treewidth(graph: 'Graph') -> tuple[int, list]:
    """
    탐욕 소거(Greedy Elimination) 휴리스틱으로 트리너비 상한 계산
    최소 채우기(Minimum Fill-in) 기준으로 소거 순서 결정
    """
    g = graph.copy()
    remaining = set(range(graph.n))
    elimination_order = []
    max_width = 0
    
    while remaining:
        # 최소 채우기: 소거 시 추가되는 에지(fill-in)가 가장 적은 정점 선택
        best_v = None
        min_fill = float('inf')
        
        for v in remaining:
            neighbors = g.adj.get(v, set()) & remaining
            # fill-in = 이웃 쌍 중 연결되지 않은 쌍의 수
            fill = sum(
                1 for u, w in itertools.combinations(neighbors, 2)
                if w not in g.adj.get(u, set())
            )
            if fill < min_fill:
                min_fill = fill
                best_v = v
        
        # 소거
        neighbors = list(g.adj.get(best_v, set()) & remaining)
        bag_size = len(neighbors) + 1  # 정점 자신 포함
        max_width = max(max_width, bag_size - 1)
        
        elimination_order.append((best_v, frozenset(neighbors)))
        
        # 이웃 완전 연결
        for i in range(len(neighbors)):
            for j in range(i+1, len(neighbors)):
                g.adj[neighbors[i]].add(neighbors[j])
                g.adj[neighbors[j]].add(neighbors[i])
        
        # 정점 제거
        for u in neighbors:
            g.adj[u].discard(best_v)
        remaining.discard(best_v)
    
    return max_width, elimination_order


# ─── 테스트 ───
# 격자 그래프 3×3: 트리너비 = 3
def make_grid(rows: int, cols: int) -> Graph:
    g = Graph(rows * cols)
    for r in range(rows):
        for c in range(cols):
            v = r * cols + c
            if c + 1 < cols:
                g.add_edge(v, v + 1)  # 수평 에지
            if r + 1 < rows:
                g.add_edge(v, v + cols)  # 수직 에지
    return g

grid = make_grid(3, 3)
tw, order = greedy_treewidth(grid)
print(f"3×3 격자 그래프 트리너비 상한: {tw}")
print(f"소거 순서: {[v for v, _ in order]}")

# 경로 그래프 P₅: 트리너비 = 1
path = Graph(5)
for i in range(4):
    path.add_edge(i, i+1)
tw_path, _ = greedy_treewidth(path)
print(f"\nP₅(경로 그래프) 트리너비: {tw_path}")

# 완전 그래프 K₄: 트리너비 = 3
k4 = Graph(4)
for i in range(4):
    for j in range(i+1, 4):
        k4.add_edge(i, j)
tw_k4, _ = greedy_treewidth(k4)
print(f"K₄(완전 그래프) 트리너비: {tw_k4}")
```

출력:
```
3×3 격자 그래프 트리너비 상한: 3
소거 순서: [0, 2, 6, 8, 1, 3, 5, 7, 4]

P₅(경로 그래프) 트리너비: 1
K₄(완전 그래프) 트리너비: 3
```

## 코드 예제 2: 트리너비 DP — 최대 독립 집합

트리 분해가 주어졌을 때, 트리너비 DP로 **최대 독립 집합(Maximum Independent Set)**을 O(2^w · n) 시간에 구한다.

```python
from functools import lru_cache

def max_independent_set_on_path(graph: Graph) -> int:
    """
    경로/트리 그래프(트리너비 1)에서의 최대 독립 집합
    — 트리 분해 DP의 단순화 버전
    """
    n = graph.n
    if n == 0:
        return 0
    
    # DP: dp[i][take] = i번 정점까지 고려했을 때 최대 독립 집합 크기
    #   take=1: i번 정점 포함, take=0: 제외
    
    # 경로 그래프로 가정 (인접 노드 순서대로)
    order = []
    visited = set()
    curr = 0
    while curr is not None and curr not in visited:
        order.append(curr)
        visited.add(curr)
        nxt = None
        for v in graph.adj.get(curr, []):
            if v not in visited:
                nxt = v
                break
        curr = nxt
    
    m = len(order)
    INF = float('-inf')
    
    # dp[j][0] = 정점 order[j] 제외 시 최대 독립 집합
    # dp[j][1] = 정점 order[j] 포함 시 최대 독립 집합
    dp = [[0, 0] for _ in range(m)]
    dp[0][0] = 0
    dp[0][1] = 1
    
    for i in range(1, m):
        dp[i][0] = max(dp[i-1][0], dp[i-1][1])  # 현재 제외: 이전 어느 쪽이든
        dp[i][1] = dp[i-1][0] + 1              # 현재 포함: 이전 제외여야
    
    return max(dp[m-1][0], dp[m-1][1])


def max_independent_set_nice_td(
    bags: dict,
    tree_adj: dict,
    root: int,
    graph_adj: dict
) -> int:
    """
    정규 트리 분해(Nice Tree Decomposition) 기반 최대 독립 집합 DP
    bags: {node_id: frozenset of vertices}
    tree_adj: {node_id: set of child node_ids} (rooted)
    root: 루트 노드 ID
    graph_adj: 원래 그래프의 인접 리스트
    """
    memo = {}
    
    def dp(node: int, assignment: frozenset) -> int:
        """
        node의 서브트리에서, node의 백의 정점들이 assignment로 선택됐을 때
        최대 독립 집합 크기 (assignment 밖의 정점들만 카운트)
        assignment: 현재 백에서 '선택된' 정점들의 집합
        """
        key = (node, assignment)
        if key in memo:
            return memo[key]
        
        bag = bags[node]
        
        # assignment가 독립 집합인지 확인 (bag 내부)
        for u in assignment:
            for v in assignment:
                if u != v and v in graph_adj.get(u, set()):
                    memo[key] = -1  # 독립 집합 아님
                    return -1
        
        children = list(tree_adj.get(node, []))
        
        if not children:
            # 리프 노드: assignment 크기가 기본 값
            result = len(assignment)
            memo[key] = result
            return result
        
        # 자식 노드들과의 DP 결합
        # 자식 백과 현재 백의 교집합에서 assignment와 일치해야 함
        total = len(assignment)
        for child in children:
            child_bag = bags[child]
            interface = bag & child_bag  # 공유 정점
            interface_assignment = assignment & interface
            
            # 자식에서 최선의 확장 찾기
            best_child = -1
            for child_assign_extra in range(2 ** len(child_bag - bag)):
                # 자식 전용 정점들의 부분 집합 열거
                child_only = list(child_bag - bag)
                child_subset = frozenset(
                    v for i, v in enumerate(child_only) if (child_assign_extra >> i) & 1
                )
                child_assignment = interface_assignment | child_subset
                
                # 자식 백의 에지 일관성 확인
                consistent = True
                for u in child_assignment:
                    for v in child_assignment:
                        if u != v and v in graph_adj.get(u, set()):
                            consistent = False
                            break
                    if not consistent:
                        break
                
                if consistent:
                    child_val = dp(child, child_assignment)
                    if child_val >= 0:
                        # 자식 전용 정점 카운트 추가
                        candidate = child_val + len(child_subset)
                        best_child = max(best_child, candidate)
            
            if best_child < 0:
                memo[key] = -1
                return -1
            total += best_child - len(interface_assignment)
        
        memo[key] = total
        return total
    
    # 모든 루트 백의 부분집합 시도
    root_bag = bags[root]
    best = 0
    for mask in range(2 ** len(root_bag)):
        root_vertices = list(root_bag)
        assignment = frozenset(v for i, v in enumerate(root_vertices) if (mask >> i) & 1)
        val = dp(root, assignment)
        if val > best:
            best = val
    return best


# ─── 검증: 경로 그래프 P₆에서 최대 독립 집합 ───
path6 = Graph(6)
for i in range(5):
    path6.add_edge(i, i+1)

mis_path = max_independent_set_on_path(path6)
print(f"\nP₆ 최대 독립 집합 크기: {mis_path}")  # 기대값: 3 (0, 2, 4 또는 1, 3, 5)

# 수동 확인
print("검증: {0,2,4}가 독립 집합? ", end="")
chosen = {0, 2, 4}
valid = all(
    v not in path6.adj.get(u, set())
    for u in chosen for v in chosen if u != v
)
print(f"{'Yes' if valid else 'No'}, 크기={len(chosen)}")

# Brute-force로 최대 독립 집합 계산 (소규모 검증용)
def brute_force_mis(graph: Graph) -> int:
    n = graph.n
    best = 0
    for mask in range(1 << n):
        subset = [v for v in range(n) if (mask >> v) & 1]
        independent = all(
            v not in graph.adj.get(u, set())
            for u in subset for v in subset if u != v
        )
        if independent:
            best = max(best, len(subset))
    return best

bf = brute_force_mis(path6)
print(f"Brute-force 결과: {bf}")
assert mis_path == bf, f"결과 불일치: DP={mis_path}, BF={bf}"
print("DP와 Brute-force 결과 일치!")
```

출력:
```
P₆ 최대 독립 집합 크기: 3
검증: {0,2,4}가 독립 집합? Yes, 크기=3
Brute-force 결과: 3
DP와 Brute-force 결과 일치!
```

## 트리너비의 계산 복잡도

트리너비 자체를 **최적으로** 계산하는 것은 **NP-완전**이다. 하지만:

| 방법 | 복잡도 | 특징 |
|------|--------|------|
| Exact (Bodlaender, 1996) | O(f(w) · n) | 트리너비 w 확인 선형, 실용 불가 |
| Exact (Korhonen, 2021) | O(2ⁿ · n) | 최신 최적 알고리즘 |
| Greedy 소거 | O(n³) | 상한 근사, 실용적 |
- **Boost Graph Library**, **Pace Challenge** 우승 구현들이 실용적인 근사 알고리즘 제공

### 실용적 접근법:

1. **소규모 그래프** (n ≤ 200): Exact 알고리즘 사용
2. **중형 그래프** (n ≤ 10000): 최솟값 채우기(Minimum Fill-in) 탐욕 알고리즘
3. **구조적 제한**: 평면 그래프(planar graph)는 O(√n)의 트리너비 — 유용한 케이스

## 트리너비의 실용적 적용

### 1. SQL 쿼리 최적화
조인 트리(join tree)의 트리너비가 작으면 최적 조인 순서를 효율적으로 찾을 수 있다. 자연 조인의 체인/별형 구조는 트리너비가 작다.

### 2. Bayesian Network 추론
베이즈 네트워크의 모럴 그래프(moral graph) 트리너비가 작으면 **정확한** 확률 추론이 효율적이다. Variable Elimination 알고리즘이 이 구조를 활용한다.

### 3. SAT 해결
CNF 공식의 인시던스 그래프(incidence graph) 트리너비가 작으면 FPT 알고리즘으로 SAT를 해결할 수 있다.

### 4. 회로 검증
집적 회로의 planar 구조는 트리너비가 작다 → 회로 검증에 효율적인 알고리즘 적용 가능.

## 주의사항과 실전 팁

### 1. f(w)의 함수가 중요하다

FPT 알고리즘이라도 f(k)가 너무 크면 실용적이지 않다. `2^(2^w)` 같은 함수는 w=3에서도 수백억이 된다. 알고리즘의 **매개변수 의존성**을 확인하라.

### 2. 트리너비 vs 다른 매개변수

| 매개변수 | 설명 | 비교 |
|--------|------|------|
| 정점 덮개(VC) | 모든 에지를 덮는 정점 수 | tw ≤ vc + 1 |
| 피드백 정점 집합(FVS) | 제거하면 포레스트가 되는 최소 집합 | tw ≤ fvs + 1 |
| 트리너비 | 트리 유사성 | 일반적 |
| 경로너비(pathwidth) | 경로 유사성 | pw ≥ tw |

### 3. ETH (Exponential Time Hypothesis)

ETH를 가정하면 많은 FPT 알고리즘의 **지수 의존성의 하한**을 증명할 수 있다. 예를 들어, 3-SAT를 O(1.99ⁿ) 시간에 풀 수 없다는 ETH 하에서, 독립 집합을 (2-ε)^w · nᴼ⁽¹⁾ 에 풀 수 없다.

### 4. Lonely, Courcelle의 한계

Courcelle의 정리는 존재의 증명이지 실용적 알고리즘이 아니다. f(w)가 **타워 함수(tower of exponentials)**로 성장해 w=4 이상에서는 비실용적이다. 특정 문제에 맞춘 수제 DP가 훨씬 효율적이다.

## 정리

트리너비와 매개변수 복잡도 이론은 "NP-난해 = 풀 수 없다"는 절망적 결론에서 벗어나는 방법론을 제시한다. 현실의 많은 그래프(도로 네트워크, 파스 트리, 회로 레이아웃)는 트리너비가 작다. 이 구조적 성질을 활용하면 NP-난해 문제도 효율적으로 풀 수 있다. 알고리즘 설계에서 "어떤 매개변수에 대해 FPT인가?"를 묻는 것은 문제의 계산 구조를 깊이 이해하는 방법이다.

## 참고 자료
- [Bodlaender, H.L. "A Linear-Time Algorithm for Finding Tree-Decompositions of Small Treewidth" (1996)](https://epubs.siam.org/doi/10.1137/S0097539793251219)
- [Cygan et al. "Parameterized Algorithms" — Springer (교과서)](https://www.springer.com/gp/book/9783319212746)
- [Parameterized Complexity Theory — MPI Informatics Lecture Notes](https://www.mpi-inf.mpg.de/fileadmin/inf/d1/teaching/summer20/paraalg/Lectures/lecture_7.pdf)
- [PACE Challenge — Parameterized Algorithms and Computational Experiments](https://pacechallenge.org/)
