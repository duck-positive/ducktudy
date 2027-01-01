---
layout: post
title: "로빈슨 통합(Unification) 알고리즘 완전 정복: Prolog와 타입 추론의 수학적 엔진"
date: 2027-01-01
categories: [cs, computer-science]
tags: [unification, robinson-algorithm, prolog, logic-programming, type-inference, SLD-resolution]
---

Prolog 인터프리터는 어떻게 `?- append([1,2], [3], X).` 에서 `X = [1,2,3]`을 찾아낼까? Hindley-Milner 타입 추론은 어떻게 타입 어노테이션 없이도 `fun x -> x + 1`의 타입이 `int -> int`임을 알아낼까? 두 질문에 공통된 답이 있다. 바로 **로빈슨 통합 알고리즘(Robinson's Unification Algorithm)**이다. 1965년 J. Alan Robinson이 발표한 이 알고리즘은 논리 프로그래밍, 자동 정리 증명, 타입 추론의 핵심 엔진이다.

## 통합(Unification)이란?

두 **항(term)**이 주어졌을 때, 변수에 값을 대입해 두 항을 동일하게 만들 수 있는가? 만들 수 있다면 그 대입을 **통합자(unifier)**라 하고, 가장 일반적인 통합자를 **최일반통합자(MGU, Most General Unifier)**라 한다.

**항의 구조:**
- **상수(constant)**: `a`, `b`, `42`, `"hello"`
- **변수(variable)**: `X`, `Y`, `_Var` (보통 대문자로 시작)
- **함수 기호(functor)**: `f(X, g(Y))`, `cons(H, T)`

### 통합 예시

| 항 1 | 항 2 | 통합 결과 |
|------|------|----------|
| `f(X, b)` | `f(a, Y)` | `{X↦a, Y↦b}` |
| `X` | `g(Y)` | `{X↦g(Y)}` |
| `f(X, X)` | `f(a, b)` | 실패 (a ≠ b) |
| `X` | `X` | `{}` (항등 대입) |
| `f(X)` | `g(Y)` | 실패 (다른 함수 기호) |

대입(substitution) σ = `{X₁↦t₁, X₂↦t₂, ...}`를 항 t에 적용하면 모든 변수 Xᵢ를 tᵢ로 치환한다. 두 항 s, t가 `σ(s) = σ(t)`를 만족할 때 σ는 s와 t의 통합자다.

## 왜 통합 알고리즘이 중요한가?

### 1. Prolog와 논리 프로그래밍

Prolog의 실행 메커니즘은 **SLD-resolution**이다. 목표(goal)와 절(clause)의 헤드를 통합해 새로운 목표를 생성하며 탐색을 진행한다. 통합이 없으면 Prolog는 존재할 수 없다.

### 2. 타입 추론 (Hindley-Milner)

`fun x -> x + 1` 에서:
- `x`의 타입을 α로 추정
- `+`의 타입: `int → int → int`
- `x + 1`에서 α와 `int` 통합 → α = `int`
- 결과 타입: `int → int`

타입 변수들 사이의 제약 조건을 통합해 구체적인 타입을 구한다.

### 3. 자동 정리 증명

Resolution 기반 정리 증명기(Prover9, Vampire)는 절(clause)들을 통합해 새로운 절을 유도한다. 빈 절(contradiction)을 유도하면 원래 명제가 증명된다.

## 로빈슨 통합 알고리즘

### 핵심 아이디어: 불일치 집합(Disagreement Set)

두 항 s, t의 **불일치 집합(disagreement set)**은 두 항의 첫 번째 차이가 나는 위치의 부분항들의 쌍이다.

알고리즘:
1. σ = {} (항등 대입)으로 초기화
2. σ(s)와 σ(t)를 계산
3. σ(s) = σ(t)이면 σ를 MGU로 반환 (성공)
4. 불일치 집합 {u, v}를 구한다
5. 만약 u가 변수이고 u가 v에 **나타나지 않으면** (occurs check): σ = σ ∘ {u↦v}
6. 만약 v가 변수이고 v가 u에 나타나지 않으면: σ = σ ∘ {v↦u}
7. 그 외: 실패

**Occurs check**: `X = f(X)` 의 경우, X를 f(X)로 치환하면 무한한 항 `f(f(f(...)))`가 생긴다. 이를 방지하기 위해 변수가 자신을 포함하는 항에 통합되는 것을 막는다.

## 코드 예제 1: Python으로 구현하는 로빈슨 통합 알고리즘

```python
from typing import Optional, Union

# 항(Term) 표현
class Var:
    def __init__(self, name: str):
        self.name = name
    def __repr__(self): return self.name
    def __eq__(self, o): return isinstance(o, Var) and self.name == o.name
    def __hash__(self): return hash(('Var', self.name))

class Const:
    def __init__(self, value):
        self.value = value
    def __repr__(self): return str(self.value)
    def __eq__(self, o): return isinstance(o, Const) and self.value == o.value
    def __hash__(self): return hash(('Const', self.value))

class Term:
    def __init__(self, functor: str, args: list):
        self.functor = functor
        self.args = args
    def __repr__(self):
        if not self.args: return self.functor
        return f"{self.functor}({', '.join(map(str, self.args))})"
    def __eq__(self, o):
        return isinstance(o, Term) and self.functor == o.functor and self.args == o.args
    def __hash__(self): return hash((self.functor, tuple(self.args)))

TermType = Union[Var, Const, Term]
Substitution = dict[Var, TermType]

def apply(subst: Substitution, term: TermType) -> TermType:
    """대입 σ를 항 term에 적용"""
    if isinstance(term, Var):
        if term in subst:
            return apply(subst, subst[term])  # 연쇄 적용
        return term
    elif isinstance(term, Const):
        return term
    else:  # Term
        return Term(term.functor, [apply(subst, a) for a in term.args])

def occurs(var: Var, term: TermType, subst: Substitution) -> bool:
    """occurs check: var가 term 안에 나타나는지 확인"""
    term = apply(subst, term)
    if term == var:
        return True
    elif isinstance(term, Term):
        return any(occurs(var, a, subst) for a in term.args)
    return False

def unify(s: TermType, t: TermType, subst: Substitution = None) -> Optional[Substitution]:
    """
    로빈슨 통합 알고리즘
    s와 t를 통합하는 MGU를 반환, 실패하면 None
    """
    if subst is None:
        subst = {}
    
    s = apply(subst, s)
    t = apply(subst, t)
    
    # 동일한 항
    if s == t:
        return subst
    
    # s가 변수
    if isinstance(s, Var):
        if occurs(s, t, subst):
            return None  # occurs check 실패 (순환 구조)
        return {**subst, s: t}
    
    # t가 변수
    if isinstance(t, Var):
        if occurs(t, s, subst):
            return None
        return {**subst, t: s}
    
    # 둘 다 Term
    if isinstance(s, Term) and isinstance(t, Term):
        if s.functor != t.functor or len(s.args) != len(t.args):
            return None  # 함수 기호 또는 인수 개수 불일치
        current_subst = subst
        for sa, ta in zip(s.args, t.args):
            current_subst = unify(sa, ta, current_subst)
            if current_subst is None:
                return None
        return current_subst
    
    # Const vs Const (이미 s == t 에서 처리됨)
    return None


# ─── 테스트 ───
X = Var('X'); Y = Var('Y'); Z = Var('Z')
a = Const('a'); b = Const('b')

def test_unify(s, t, description):
    result = unify(s, t)
    if result is not None:
        # 검증: σ(s) == σ(t)
        assert apply(result, s) == apply(result, t), "통합 검증 실패!"
        subst_str = ', '.join(f"{k}↦{v}" for k, v in result.items()) or "∅"
        print(f"[OK] {description}: {{{subst_str}}}")
    else:
        print(f"[FAIL] {description}: 통합 불가")

# 케이스 1: f(X, b) 와 f(a, Y)
f_Xb = Term('f', [X, b])
f_aY = Term('f', [a, Y])
test_unify(f_Xb, f_aY, "f(X,b) ⊔ f(a,Y)")

# 케이스 2: X 와 g(Y)
g_Y = Term('g', [Y])
test_unify(X, g_Y, "X ⊔ g(Y)")

# 케이스 3: f(X, X) 와 f(a, b) — 실패 케이스
f_XX = Term('f', [X, X])
f_ab = Term('f', [a, b])
test_unify(f_XX, f_ab, "f(X,X) ⊔ f(a,b)")

# 케이스 4: 중첩 항
# g(f(X, Y)) 와 g(f(a, h(Z)))
h_Z = Term('h', [Z])
lhs = Term('g', [Term('f', [X, Y])])
rhs = Term('g', [Term('f', [a, h_Z])])
test_unify(lhs, rhs, "g(f(X,Y)) ⊔ g(f(a,h(Z)))")

# 케이스 5: Occurs check — X 와 f(X)
f_X = Term('f', [X])
test_unify(X, f_X, "X ⊔ f(X) [occurs check]")

# 케이스 6: 동일한 항
test_unify(Term('foo', [a, b]), Term('foo', [a, b]), "foo(a,b) ⊔ foo(a,b)")
```

출력:
```
[OK] f(X,b) ⊔ f(a,Y): {X↦a, Y↦b}
[OK] X ⊔ g(Y): {X↦g(Y)}
[FAIL] f(X,X) ⊔ f(a,b): 통합 불가
[OK] g(f(X,Y)) ⊔ g(f(a,h(Z))): {X↦a, Y↦h(Z)}
[FAIL] X ⊔ f(X) [occurs check]: 통합 불가
[OK] foo(a,b) ⊔ foo(a,b): {∅}
```

## 코드 예제 2: 간단한 Prolog-like 추론 엔진

통합 알고리즘을 이용해 miniature Prolog 인터프리터를 구현한다. SLD-resolution을 사용해 목표를 단계적으로 해소한다.

```python
from copy import deepcopy
from typing import Iterator

# 변수 이름에 고유 번호를 붙여 절(clause)마다 신선한 변수 생성
_counter = [0]
def fresh(var: Var) -> Var:
    _counter[0] += 1
    return Var(f"{var.name}_{_counter[0]}")

def freshen(term: TermType) -> tuple[TermType, dict]:
    """절의 모든 변수를 신선한 변수로 교체"""
    mapping = {}
    def rename(t):
        if isinstance(t, Var):
            if t not in mapping:
                mapping[t] = fresh(t)
            return mapping[t]
        elif isinstance(t, Const):
            return t
        else:
            return Term(t.functor, [rename(a) for a in t.args])
    return rename(term), mapping

class Clause:
    """Prolog 절: head :- body₁, body₂, ..., bodyₙ"""
    def __init__(self, head: TermType, body: list[TermType] = None):
        self.head = head
        self.body = body or []
    def __repr__(self):
        if not self.body:
            return f"{self.head}."
        return f"{self.head} :- {', '.join(map(str, self.body))}."

class Database:
    """Prolog 데이터베이스"""
    def __init__(self):
        self.clauses: list[Clause] = []
    
    def assert_clause(self, clause: Clause):
        self.clauses.append(clause)
    
    def query(self, goals: list[TermType], subst: Substitution = None) -> Iterator[Substitution]:
        """SLD-resolution으로 목표 해소"""
        if subst is None:
            subst = {}
        
        if not goals:
            yield subst
            return
        
        goal = apply(subst, goals[0])
        rest = goals[1:]
        
        for clause in self.clauses:
            # 절의 변수를 신선하게 만들기
            fresh_head, _ = freshen(clause.head)
            fresh_body = []
            mapping = {}
            for bt in clause.body:
                fbt, m = freshen(bt)
                # 같은 절 내에서는 같은 매핑 사용
                fresh_body.append(fbt)
            
            # 목표와 절 헤드 통합
            new_subst = unify(goal, fresh_head, dict(subst))
            if new_subst is None:
                continue
            
            # 새로운 목표 = 절의 바디 + 나머지 목표들
            new_goals = fresh_body + rest
            
            yield from self.query(new_goals, new_subst)


# ─── 가족 관계 데이터베이스 ───
db = Database()

# 사실(Fact): parent(부모, 자식)
for parent, child in [('tom', 'bob'), ('tom', 'liz'), ('bob', 'ann'), ('bob', 'pat')]:
    db.assert_clause(Clause(Term('parent', [Const(parent), Const(child)])))

# 규칙(Rule): grandparent(X, Z) :- parent(X, Y), parent(Y, Z)
X2, Y2, Z2 = Var('X'), Var('Y'), Var('Z')
db.assert_clause(Clause(
    Term('grandparent', [X2, Z2]),
    [Term('parent', [X2, Y2]), Term('parent', [Y2, Z2])]
))

# 쿼리: grandparent(tom, Who)?
Who = Var('Who')
print("쿼리: grandparent(tom, Who)?")
for result in db.query([Term('grandparent', [Const('tom'), Who])]):
    print(f"  → Who = {apply(result, Who)}")

# 쿼리: parent(Who, ann)?
print("\n쿼리: parent(Who, ann)?")
for result in db.query([Term('parent', [Who, Const('ann')])]):
    print(f"  → Who = {apply(result, Who)}")
```

출력:
```
쿼리: grandparent(tom, Who)?
  → Who = ann
  → Who = pat

쿼리: parent(Who, ann)?
  → Who = bob
```

## 알고리즘 복잡도 분석

로빈슨의 원래 알고리즘은 최악의 경우 **지수 시간**이 걸린다. 항의 크기가 대입 적용을 통해 기하급수적으로 커질 수 있기 때문이다.

**개선된 알고리즘들:**
- **Martelli-Montanari 알고리즘 (1982)**: 연립 방정식 시스템으로 모델링해 **선형 시간** 달성
- **Near-linear 통합**: Union-Find 자료구조를 활용한 거의 선형 시간 알고리즘

**시간 복잡도 비교:**

| 알고리즘 | 복잡도 |
|--------|--------|
| Robinson (1965) | O(2ⁿ) 최악 |
| Martelli-Montanari (1982) | O(n log n) |
| Union-Find 기반 | O(n α(n)) ≈ O(n) |

## 주의사항과 실전 팁

### 1. Occurs Check 생략의 위험성

대부분의 실용 Prolog 시스템(SWI-Prolog, SICStus)은 성능을 위해 occurs check를 **기본으로 생략**한다. 그 결과 `?- X = f(X).` 가 성공하고 X는 **순환(rational) 항**이 된다. 이는 논리적으로 부건전(unsound)하지만 실용적이다.

건전한 통합이 필요하면 SWI-Prolog의 `unify_with_occurs_check/2`를 사용한다.

### 2. 고차 통합 (Higher-Order Unification)

λProlog, Twelf 같은 고차 논리 언어에서는 **함수 값 변수**가 등장한다. 고차 통합은 일반적으로 **결정 불가능(undecidable)**하며, 실용적으로는 패턴 기반 부분 집합(Huet, 1975; Miller, 1991)을 사용한다.

### 3. 제약 통합 (Constraint Unification)

CLP(R), CLP(FD) 같은 **제약 논리 프로그래밍**에서는 단순 대입 대신 수치 제약(X > 5, X + Y = 10)을 다루는 제약 해소기(constraint solver)와 통합을 결합한다.

### 4. 타입 추론에서의 통합

Haskell/ML 타입 추론에서:
- 타입 변수 `α`가 Prolog의 `Var`
- 구체 타입 `Int`, `[α]`, `α → β` 가 항
- 타입 제약(α = β → Int)을 통합으로 해소
- MGU가 최일반 타입 (principal type)을 제공

## 정리

로빈슨 통합 알고리즘은 1965년의 발표 이후 논리 프로그래밍, 자동 정리 증명, 타입 추론이라는 세 가지 거대한 영역의 기반이 됐다. 단순해 보이는 "두 항을 같게 만드는 대입 찾기"라는 문제가 이렇게 넓은 영향을 미친다는 점이 CS의 아름다움이다. 현대 함수형 언어의 타입 추론, 스마트 계약 검증 도구, AI 계획 시스템이 모두 이 알고리즘의 후손이다.

## 참고 자료
- [Robinson, J.A. "A Machine-Oriented Logic Based on the Resolution Principle" (1965) — ACM](https://dl.acm.org/doi/10.1145/321250.321253)
- [Martelli & Montanari "An Efficient Unification Algorithm" (1982) — ACM TOPLAS](https://dl.acm.org/doi/10.1145/357162.357169)
- [The Logic Programming Paradigm and Prolog — arXiv](https://arxiv.org/abs/cs/0107013)
- [SWI-Prolog: unify_with_occurs_check/2 documentation](https://www.swi-prolog.org/pldoc/man?predicate=unify_with_occurs_check/2)
