---
layout: post
title: "이진 결정 다이어그램(BDD) 완전 정복: 조합 논리 최소화와 형식 검증의 핵심 자료구조"
date: 2026-11-29
categories: [cs, computer-science]
tags: [bdd, formal-verification, model-checking, boolean-function, dag, robdd, compiler, logic]
---

# 이진 결정 다이어그램(BDD) 완전 정복: 조합 논리 최소화와 형식 검증의 핵심 자료구조

## 개념 설명

BDD(Binary Decision Diagram)는 불리언 함수(Boolean Function)를 **방향 비순환 그래프(DAG)** 로 표현하는 자료구조입니다. 1986년 Randal E. Bryant가 IEEE Transactions on Computers에 발표한 "Graph-Based Algorithms for Boolean Function Manipulation" 논문에서 현대적인 형태가 확립되었으며, 이후 형식 검증(Formal Verification)과 하드웨어 설계 분야를 혁신했습니다.

### 불리언 함수의 기본 표현 방식

불리언 함수 `f(x1, x2) = x1 ∧ x2` (AND)를 표현하는 방법은 여러 가지입니다.

| 표현 방식 | 크기 | 특징 |
|---------|-----|------|
| 진리표(Truth Table) | 2^n 행 | 지수적으로 증가, 완전하지만 비실용적 |
| 논리식(SOP/POS) | 가변 | 간결하나 최소화 필요 |
| BDD | 가변 (보통 O(n) ~ 지수) | 정준 형식, 연산 효율적 |

### Shannon 전개(Shannon Expansion)

BDD의 핵심은 Shannon 전개입니다.

```
f(x1, x2, ..., xn) = (¬x1 ∧ f|x1=0) ∨ (x1 ∧ f|x1=1)
```

즉, 변수 `xi`에 대해:
- **low 엣지**: xi = 0 일 때의 코팩터(cofactor)
- **high 엣지**: xi = 1 일 때의 코팩터

이 과정을 재귀적으로 적용하면 결정 트리(Decision Tree)가 됩니다. 여기서 두 가지 축약 규칙을 적용하면 **ROBDD(Reduced Ordered BDD)** 가 됩니다.

```
축약 규칙 1 (제거 규칙): 노드의 low 엣지와 high 엣지가 같은 노드를 가리키면
                        해당 노드를 삭제하고 직접 그 노드를 참조.

축약 규칙 2 (공유 규칙): 같은 변수, 같은 low 자식, 같은 high 자식을 가진
                        두 노드는 하나로 합침 (유일 테이블, Unique Table).
```

이 두 규칙이 적용된 ROBDD는 **정준 형식(Canonical Form)** 을 가집니다. 즉, 같은 불리언 함수는 반드시 동일한 그래프 구조를 가집니다. 이 덕분에 **등가성 확인(Equivalence Checking)이 O(1)**에 가능합니다.

### 변수 순서의 중요성

ROBDD의 크기는 변수 순서에 **극적으로** 의존합니다.

함수 `f = (a1 ∧ a2) ∨ (b1 ∧ b2) ∨ (c1 ∧ c2)` 에서:
- 좋은 순서 `a1, a2, b1, b2, c1, c2` → 노드 약 7개
- 나쁜 순서 `a1, b1, c1, a2, b2, c2` → 노드 지수적으로 증가

최적 변수 순서 탐색은 NP-hard 문제이므로, 실제로는 휴리스틱(변수 간 의존도 분석, sifting 알고리즘 등)을 사용합니다.

---

## 왜 필요한가

### 1. 형식 검증(Formal Verification)

CPU나 메모리 컨트롤러 같은 하드웨어를 시뮬레이션으로만 검증하면 모든 입력 조합(수십억 가지)을 테스트하는 것이 불가능합니다. BDD는 불리언 함수 전체를 한 번에 조작할 수 있으므로, 두 회로의 **기능적 동등성을 완전히(exhaustively) 검증**할 수 있습니다.

Intel의 Pentium FDIV 버그(1994년)처럼 시뮬레이션이 놓친 오류를 BDD 기반 형식 검증이 잡아냅니다.

### 2. 모델 체킹(Model Checking)

소프트웨어/하드웨어 시스템의 상태 공간을 BDD로 상징적으로(symbolically) 표현하면, 상태를 하나씩 열거하지 않고 BDD 연산으로 **전체 상태 공간을 탐색**할 수 있습니다. 이를 **Symbolic Model Checking**이라 하며, SPIN, NuSMV, SMV 등의 도구가 BDD를 사용합니다.

### 3. 디지털 논리 최소화

Karnaugh 맵이나 Quine-McCluskey 알고리즘의 현대적 대안입니다. VLSI CAD 도구들이 조합 회로 최소화에 BDD를 광범위하게 활용합니다.

### 4. 조합 최적화

배낭 문제, 집합 커버 문제 등의 솔루션 공간을 BDD로 인코딩하여 모든 솔루션을 콤팩트하게 열거할 수 있습니다.

---

## 실제 구현 예제

### 예제 1: BDD 노드 표현 및 Shannon 전개를 이용한 불리언 함수 평가 (Python)

```python
from functools import lru_cache
from typing import NamedTuple, Dict, Tuple

# BDD 노드 (불변 객체로 해싱 가능)
class BDDNode(NamedTuple):
    var: int      # 변수 인덱스 (0이면 단말 노드, var=0은 const)
    low: int      # xi=0일 때 자식 노드 ID
    high: int     # xi=1일 때 자식 노드 ID

class BDDManager:
    """
    간단한 ROBDD 관리자.
    - unique_table: (var, low, high) → node_id 로 중복 노드 공유
    - 단말 노드: id=0 (False), id=1 (True)
    """
    FALSE_ID = 0
    TRUE_ID  = 1

    def __init__(self):
        # id → BDDNode
        self.nodes: Dict[int, BDDNode] = {
            0: BDDNode(var=-1, low=-1, high=-1),  # False
            1: BDDNode(var=-1, low=-1, high=-1),  # True
        }
        # (var, low, high) → id  (유일 테이블)
        self.unique: Dict[Tuple, int] = {}
        self._next_id = 2
        # apply 연산 캐시
        self._apply_cache: Dict[Tuple, int] = {}

    def _make_node(self, var: int, low: int, high: int) -> int:
        """노드를 생성하거나 기존 노드를 반환."""
        # 축약 규칙 1: low == high이면 노드 불필요
        if low == high:
            return low
        key = (var, low, high)
        if key in self.unique:
            return self.unique[key]
        nid = self._next_id
        self._next_id += 1
        self.nodes[nid] = BDDNode(var, low, high)
        self.unique[key] = nid
        return nid

    def var(self, x: int) -> int:
        """변수 xi에 해당하는 BDD 노드 ID 반환."""
        return self._make_node(x, self.FALSE_ID, self.TRUE_ID)

    def apply(self, op: str, f: int, g: int) -> int:
        """
        두 BDD에 불리언 연산 적용.
        op: 'and', 'or', 'xor', 'not' (not은 g 무시)
        """
        cache_key = (op, f, g)
        if cache_key in self._apply_cache:
            return self._apply_cache[cache_key]

        result = self._apply_inner(op, f, g)
        self._apply_cache[cache_key] = result
        return result

    def _apply_inner(self, op, f, g):
        # 단말 노드에서의 직접 계산
        if f <= 1 and g <= 1:
            if op == 'and':  return self.TRUE_ID if (f and g) else self.FALSE_ID
            if op == 'or':   return self.TRUE_ID if (f or g) else self.FALSE_ID
            if op == 'xor':  return self.TRUE_ID if (f ^ g) else self.FALSE_ID
            if op == 'not':  return self.TRUE_ID if not f else self.FALSE_ID

        fn = self.nodes[f]
        gn = self.nodes[g]

        # 최상위 변수 선택 (작은 번호가 더 위에 있음)
        if f <= 1:
            top_var = gn.var
        elif g <= 1:
            top_var = fn.var
        else:
            top_var = min(fn.var, gn.var)

        # Shannon 전개: 각 자식에 재귀적으로 apply
        f_low  = fn.low  if (f > 1 and fn.var == top_var) else f
        f_high = fn.high if (f > 1 and fn.var == top_var) else f
        g_low  = gn.low  if (g > 1 and gn.var == top_var) else g
        g_high = gn.high if (g > 1 and gn.var == top_var) else g

        new_low  = self.apply(op, f_low, g_low)
        new_high = self.apply(op, f_high, g_high)
        return self._make_node(top_var, new_low, new_high)

    def evaluate(self, node_id: int, assignment: Dict[int, bool]) -> bool:
        """주어진 변수 할당으로 BDD를 평가."""
        nid = node_id
        while nid > 1:
            node = self.nodes[nid]
            nid = node.high if assignment.get(node.var, False) else node.low
        return bool(nid)

    def count_nodes(self, node_id: int) -> int:
        """BDD의 노드 수 (단말 포함)."""
        visited = set()
        def dfs(nid):
            if nid in visited: return
            visited.add(nid)
            if nid > 1:
                node = self.nodes[nid]
                dfs(node.low)
                dfs(node.high)
        dfs(node_id)
        return len(visited)


# 사용 예시: f = (x1 AND x2) OR (x3 AND x4)
mgr = BDDManager()
x1 = mgr.var(1)
x2 = mgr.var(2)
x3 = mgr.var(3)
x4 = mgr.var(4)

a1 = mgr.apply('and', x1, x2)
a2 = mgr.apply('and', x3, x4)
f  = mgr.apply('or', a1, a2)

print(f"BDD 노드 수: {mgr.count_nodes(f)}")  # 압축된 표현

# 진리값 평가
for vals in [(0,0,0,0), (1,1,0,0), (0,0,1,1), (1,1,1,1)]:
    asgn = {1: bool(vals[0]), 2: bool(vals[1]),
            3: bool(vals[2]), 4: bool(vals[3])}
    result = mgr.evaluate(f, asgn)
    print(f"x1={vals[0]} x2={vals[1]} x3={vals[2]} x4={vals[3]} → {result}")
```

### 예제 2: BDD를 이용한 등가성 검증 (Python)

```python
# 드 모르간 법칙 검증: NOT(A AND B) == (NOT A) OR (NOT B)
mgr2 = BDDManager()
a = mgr2.var(1)
b = mgr2.var(2)

# 좌변: NOT(A AND B)
ab      = mgr2.apply('and', a, b)
lhs     = mgr2.apply('not', ab, 0)   # NOT은 g 무시

# 우변: (NOT A) OR (NOT B)
not_a   = mgr2.apply('not', a, 0)
not_b   = mgr2.apply('not', b, 0)
rhs     = mgr2.apply('or', not_a, not_b)

# ROBDD에서 같은 함수 → 같은 ID
print(f"lhs ID = {lhs}, rhs ID = {rhs}")
print(f"드 모르간 법칙 검증: {'성공' if lhs == rhs else '실패'}")

# 항진식(tautology) 검증: A OR (NOT A) == True
taut = mgr2.apply('or', a, not_a)
print(f"A OR NOT A == True? {taut == mgr2.TRUE_ID}")

# 모순식(contradiction) 검증: A AND (NOT A) == False
contr = mgr2.apply('and', a, not_a)
print(f"A AND NOT A == False? {contr == mgr2.FALSE_ID}")
```

---

## 주의사항과 팁

### 1. 변수 순서가 성능의 핵심

BDD 사용 전 가장 중요한 결정은 변수 순서입니다. 잘못된 순서는 BDD를 지수적으로 크게 만들어 메모리를 모두 소진시킵니다. 실용적 도구들은 **동적 변수 재순서화(Dynamic Variable Reordering)** 를 지원합니다. 대표적 기법인 **Sifting 알고리즘**은 각 변수를 순서 내에서 이동시켜 보며 BDD 크기가 최소화되는 위치를 찾습니다.

### 2. 메모리 폭발(Memory Explosion)

BDD는 최악의 경우 여전히 지수적으로 증가합니다. 예를 들어 `x1*2^0 + x2*2^1 + ... + xn*2^(n-1) == C` 같은 정수 덧셈 제약 조건은 BDD로 표현하기 매우 어렵습니다. 이런 경우 SAT 솔버나 BDD의 확장인 **ADD(Algebraic Decision Diagram)**, **ZDD(Zero-suppressed BDD)** 가 더 적합합니다.

### 3. ZDD(Zero-Suppressed BDD)

ZDD는 Shin-ichi Minato가 1993년 제안한 BDD 변형으로, 집합족(family of sets)을 압축적으로 표현합니다. `high` 자식이 FALSE인 노드를 제거하는 축약 규칙을 사용하여, 희소한(sparse) 집합 연산에 특히 효율적입니다. Python 라이브러리 **dd**, **pyeda** 등이 BDD/ZDD를 지원합니다.

### 4. 실용 도구
- **CUDD (Colorado University Decision Diagram Package)**: C로 작성된 가장 널리 쓰이는 BDD 라이브러리
- **BuDDy**: 경량 C++ BDD 라이브러리
- **Sylvan**: 멀티코어 BDD 라이브러리 (병렬 처리 지원)
- **dd (Python)**: CUDD 바인딩을 포함한 Python BDD/ZDD 패키지

---

## 참고 자료

- [Graph-Based Algorithms for Boolean Function Manipulation — Randal E. Bryant, IEEE Trans. Computers 1986 (CMU)](https://explorer.cs.umn.edu/subgraph/p293-bryant.pdf)
- [Symbolic Boolean Manipulation with Ordered Binary-Decision Diagrams — Bryant, ACM Computing Surveys 1992 (UBC)](https://www.cs.ubc.ca/~ajh/courses/cpsc513/bryant-bdd-acmcs92.pdf)
- [An Introduction to Binary Decision Diagrams — Henrik Reif Andersen (Edinburgh)](https://www.inf.ed.ac.uk/teaching/courses/fv/files/andersen-bdd.pdf)
- [Binary decision diagram — Wikipedia](https://en.wikipedia.org/wiki/Binary_decision_diagram)
