---
layout: post
title: "자가 안정화(Self-Stabilizing) 알고리즘 완전 정복: 임의의 오류 상태에서 올바른 상태로 자동 수렴하는 분산 시스템 설계"
date: 2026-12-02
categories: [cs, computer-science]
tags: [self-stabilization, distributed-systems, fault-tolerance, Dijkstra, token-ring, consensus]
---

## 개념 설명

자가 안정화(Self-Stabilization)는 1974년 에츠허르 다익스트라(Edsger W. Dijkstra)가 제안한 분산 시스템의 장애 허용(fault-tolerance) 패러다임입니다. 핵심 아이디어는 간단합니다: **시스템이 어떤 임의의(corrupted) 초기 상태에서 시작하더라도, 유한한 시간 내에 반드시 올바른 동작 상태로 수렴한다.**

기존 분산 알고리즘은 올바른 초기 상태를 가정합니다. 메모리 오류, 패킷 손실, 프로세스 재시작 등으로 시스템이 잘못된 상태에 빠지면 영구히 비정상 동작할 수 있습니다. 자가 안정화는 이를 근본적으로 해결합니다.

### 형식적 정의

분산 시스템을 `(P, →, L)`로 정의합니다:
- `P`: 프로세스 집합
- `→`: 상태 전이 관계 (합법적 실행 규칙)
- `L ⊆ States`: 적법한 상태(legitimate state) 집합

알고리즘이 **자가 안정화**라면 다음 두 성질을 만족합니다:

1. **폐쇄성(Closure)**: 적법한 상태에서 실행을 시작하면, 모든 후속 상태도 적법합니다.
   `∀s ∈ L, s → s' ⟹ s' ∈ L`

2. **수렴성(Convergence)**: 임의의 초기 상태에서 시작해도, 유한한 단계 후 반드시 적법한 상태에 도달합니다.
   `∀s ∈ States, ∃n, ∃s' ∈ L: s →ⁿ s'`

### 토큰 링(Token Ring) 뮤텍스 문제

다익스트라의 원본 논문은 N+1개의 프로세스가 링으로 연결된 **토큰 링 뮤텍스** 문제를 다룹니다. 임계 구역(critical section)에 진입할 수 있는 권한(토큰)이 정확히 하나만 존재해야 합니다. 그러나 초기 오류로 토큰이 여러 개이거나 하나도 없는 상황에서도 자가 안정화해야 합니다.

```
링 구조: P0 → P1 → P2 → ... → PN → (P0으로 돌아옴)
규칙:
  - P0 (보텀): 상태 s[0] == s[N]이면 권한 보유 → s[0] = (s[0] + 1) % K
  - Pi (i > 0): 상태 s[i] != s[i-1]이면 권한 보유 → s[i] = s[i-1]

적법한 상태: 정확히 하나의 프로세스만 권한 보유
```

---

## 왜 필요한가

### 비잔틴 장애와의 차이

| 특성 | 비잔틴 장애 허용(BFT) | 자가 안정화 |
|------|----------------------|------------|
| 대상 오류 | 지속적인 악의적 행동 | 일시적 상태 오염 |
| 오류 원인 | 제거 불가 | 제거된 이후 복구 |
| 초기화 필요 여부 | 필요 | 불필요 |
| 복구 보장 | 일부 프로세스 오류 허용 | 전체 상태 복구 |

### 실제 적용 사례

**IoT/센서 네트워크**: 간헐적 장애, 배터리 방전 후 재시작이 잦은 환경에서 별도 초기화 없이 네트워크가 자동 복구됩니다.

**클라우드 오케스트레이션**: 쿠버네티스의 레플리카셋 컨트롤러는 자가 안정화의 아이디어를 활용합니다. Pod가 삭제되거나 노드가 재시작되어도 목표 상태(desired state)로 자동 수렴합니다.

**무선 메시 네트워크**: 경로 단절 후 자동 토폴로지 재구성이 필요한 드론 군집, 군사 통신 네트워크 등에서 사용됩니다.

**블록체인 P2P 네트워크**: 노드 이탈/합류가 빈번한 환경에서 라우팅 테이블을 자동으로 수렴시킵니다.

---

## 실제 구현 예제

### 예제 1: 다익스트라 3-상태 토큰 링 시뮬레이션 (Python)

다익스트라의 K-state 머신을 시뮬레이션합니다. 각 프로세스는 `{0, 1, ..., K-1}` 중 하나의 상태를 가집니다.

```python
import random
from typing import List

class TokenRingSelfStabilizing:
    """
    다익스트라의 K-상태 자가 안정화 토큰 링.

    규칙:
      P0 (보텀): s[0] == s[N-1] 이면 권한 보유 → s[0] = (s[0] + 1) % K
      Pi (i>0):  s[i] != s[i-1] 이면 권한 보유 → s[i] = s[i-1]

    적법한 상태: 정확히 하나의 프로세스만 권한 보유
    """

    def __init__(self, n: int, k: int = 3):
        self.n = n
        self.k = k
        # 임의의 초기 상태 주입 (오류 시뮬레이션)
        self.states: List[int] = [random.randint(0, k - 1) for _ in range(n)]

    def has_privilege(self, i: int) -> bool:
        if i == 0:
            return self.states[0] == self.states[self.n - 1]
        return self.states[i] != self.states[i - 1]

    def privileged_processes(self) -> List[int]:
        return [i for i in range(self.n) if self.has_privilege(i)]

    def is_legitimate(self) -> bool:
        return len(self.privileged_processes()) == 1

    def step(self) -> int:
        """랜덤하게 하나의 권한 보유 프로세스를 선택해 실행"""
        privileged = self.privileged_processes()
        if not privileged:
            return -1
        i = random.choice(privileged)
        if i == 0:
            self.states[0] = (self.states[self.n - 1] + 1) % self.k
        else:
            self.states[i] = self.states[i - 1]
        return i

    def simulate(self, max_steps: int = 10000) -> int:
        """합법적 상태에 도달할 때까지 시뮬레이션"""
        steps = 0
        print(f"초기 상태: {self.states}")
        print(f"초기 권한 보유 프로세스 수: {len(self.privileged_processes())}개")
        print()

        while not self.is_legitimate() and steps < max_steps:
            executed = self.step()
            steps += 1
            if steps <= 10 or steps % 50 == 0:
                priv = self.privileged_processes()
                print(f"  스텝 {steps:4d}: P{executed} 실행 → "
                      f"상태={self.states}, 권한={len(priv)}개")

        if self.is_legitimate():
            print(f"\n✓ {steps}스텝 후 자가 안정화 완료!")
            print(f"  최종 상태: {self.states}")
            print(f"  토큰 보유자: P{self.privileged_processes()[0]}")
        else:
            print("수렴 실패 (최대 스텝 초과)")
        return steps


# 실행
random.seed(42)
ring = TokenRingSelfStabilizing(n=6, k=3)
ring.simulate()
```

### 예제 2: 자가 안정화 BFS 스패닝 트리 (Go)

루트 노드로부터의 BFS 스패닝 트리를 자가 안정화 방식으로 구성합니다. 각 노드는 `parent`와 `dist` 필드를 유지하며, 이웃 중 최소 dist를 가진 노드를 부모로 선택합니다. 초기에 임의의 오류 상태를 주입해도 유한 라운드 내에 올바른 BFS 트리가 형성됩니다.

```go
package main

import (
    "fmt"
    "math"
    "math/rand"
    "time"
)

const INF = math.MaxInt32

type Node struct {
    id        int
    parent    int
    dist      int
    neighbors []int
}

type SpanningTreeSS struct {
    nodes []*Node
    root  int
}

func NewSpanningTreeSS(adj [][]int, root int) *SpanningTreeSS {
    rng := rand.New(rand.NewSource(time.Now().UnixNano()))
    n := len(adj)
    nodes := make([]*Node, n)
    for i := range nodes {
        nodes[i] = &Node{
            id:        i,
            parent:    -1,
            dist:      INF,
            neighbors: adj[i],
        }
    }
    // 임의의 오류 초기 상태 주입
    for _, node := range nodes {
        node.dist = rng.Intn(100) // 잘못된 거리
        if len(node.neighbors) > 0 {
            node.parent = node.neighbors[rng.Intn(len(node.neighbors))]
        }
    }
    return &SpanningTreeSS{nodes: nodes, root: root}
}

// 한 라운드: 모든 노드가 로컬 규칙 적용
func (ss *SpanningTreeSS) round() bool {
    changed := false
    for _, node := range ss.nodes {
        if node.id == ss.root {
            if node.dist != 0 || node.parent != ss.root {
                node.dist = 0
                node.parent = ss.root
                changed = true
            }
            continue
        }
        // 최소 dist 이웃 찾기
        bestDist, bestParent := INF, -1
        for _, nbr := range node.neighbors {
            if ss.nodes[nbr].dist != INF && ss.nodes[nbr].dist+1 < bestDist {
                bestDist = ss.nodes[nbr].dist + 1
                bestParent = nbr
            }
        }
        if bestParent != -1 &&
            (node.dist != bestDist || node.parent != bestParent) {
            node.dist = bestDist
            node.parent = bestParent
            changed = true
        }
    }
    return changed
}

// 적법한 상태 검사: 모든 노드가 올바른 BFS 거리와 부모를 가졌는지
func (ss *SpanningTreeSS) isLegitimate() bool {
    if ss.nodes[ss.root].dist != 0 {
        return false
    }
    for _, node := range ss.nodes {
        if node.id == ss.root {
            continue
        }
        if node.parent < 0 || node.dist == INF {
            return false
        }
        if ss.nodes[node.parent].dist == INF ||
            node.dist != ss.nodes[node.parent].dist+1 {
            return false
        }
    }
    return true
}

func (ss *SpanningTreeSS) Simulate() {
    fmt.Println("=== 초기 상태 (오류 주입됨) ===")
    for _, n := range ss.nodes {
        fmt.Printf("  노드 %d: parent=%d, dist=%d\n", n.id, n.parent, n.dist)
    }
    fmt.Println()

    for round := 1; round <= 50; round++ {
        ss.round()
        if ss.isLegitimate() {
            fmt.Printf("✓ %d 라운드 후 합법적 BFS 스패닝 트리 완성!\n\n", round)
            fmt.Println("=== 최종 상태 ===")
            for _, n := range ss.nodes {
                parent := fmt.Sprintf("P%d", n.parent)
                if n.id == ss.root {
                    parent = "ROOT"
                }
                fmt.Printf("  노드 %d: parent=%s, dist=%d\n",
                    n.id, parent, n.dist)
            }
            return
        }
    }
    fmt.Println("수렴 실패 (50라운드 초과)")
}

func main() {
    // 그래프: 0-1-2-3-4 (선형), 추가 엣지: 0-2, 1-3
    adj := [][]int{
        {1, 2},    // 노드 0 (루트)
        {0, 2, 3}, // 노드 1
        {0, 1, 3}, // 노드 2
        {1, 2, 4}, // 노드 3
        {3},       // 노드 4
    }
    ss := NewSpanningTreeSS(adj, 0)
    ss.Simulate()
}
```

---

## 자가 안정화 알고리즘의 변형과 발전

### 스냅 안정화(Snap-Stabilization)

자가 안정화는 수렴 중 출력이 의미 없을 수 있습니다. 스냅 안정화는 "현재 실행 중인 요청은 항상 올바르게 처리"하면서 동시에 안정화되는 더 강한 개념입니다. 실시간 시스템에서 중요합니다.

### 슈퍼 안정화(Super-Stabilization)

토폴로지 변화(노드/엣지 추가/삭제) 발생 시 현재의 올바른 동작을 가능한 한 보존하면서 새로운 올바른 상태로 수렴합니다.

### 비잔틴 자가 안정화

악의적 프로세스가 존재하면서 동시에 일시적 오류에도 대응합니다. 구현이 매우 복잡하며, 최소 `4f+1`개의 프로세스가 필요합니다 (f: 비잔틴 프로세스 수).

### 안정화 시간 분석

다익스트라 K-상태 토큰 링의 경우 최악 안정화 시간은 O(N³) 스텝입니다. 이는 모든 가능한 초기 상태 조합을 고려한 상한입니다. 실제로는 훨씬 빠르게 수렴하는 경우가 많습니다.

---

## 주의사항과 팁

**1. 자가 안정화는 보안 목적으로 사용하지 마세요**

자가 안정화는 비밀 채널을 차단하지 않습니다. 악의적 공격자가 의도적으로 반복해서 상태를 오염시키면 시스템이 항상 수렴 중 상태에 머물 수 있습니다.

**2. 통신 모델에 주의하세요**

메시지 손실이 있는 환경에서는 별도의 처리가 필요합니다. 다익스트라의 원본 알고리즘은 중앙 데몬 모델(central daemon model)을 가정합니다. 비동기 메시지 전달 모델에서는 추가적인 복잡성이 있습니다.

**3. 단조로운(monotone) 알고리즘을 선호하세요**

단조로운 상태 변화(항상 dist를 감소시키는 방향)를 사용하면 수렴 증명이 쉬워지고, 수렴 시간도 예측 가능해집니다.

**4. 시뮬레이터로 먼저 검증하세요**

실제 배포 전 반드시 시뮬레이터로 최악의 초기 상태를 테스트하세요. 특히 모든 프로세스가 같은 상태를 가지는 극단적 경우, 완전히 역방향인 경우 등을 테스트합니다.

**5. 로컬 체커(Local Checker) 패턴**

자가 안정화 알고리즘에 "지금 적법한 상태인가?"를 감지하는 로컬 체커를 붙이면, 수렴 완료 시점을 감지하여 상위 레이어에 알릴 수 있습니다.

---

## 참고 자료

- [Dijkstra, E.W. (1974). Self-stabilizing systems in spite of distributed control. CACM](https://courses.csail.mit.edu/6.895/fall02/papers/Dijkstra/p643-Dijkstra.pdf)
- [Wikipedia: Self-stabilization](https://en.wikipedia.org/wiki/Self-stabilization)
- [Microsoft Research: On Self-stabilizing Systems](https://www.microsoft.com/en-us/research/publication/self-stabilizing-systems/)
- [UT Austin EWD Archive: EWD426](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD426.html)
