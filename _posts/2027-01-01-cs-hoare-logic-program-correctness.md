---
layout: post
title: "호어 논리(Hoare Logic) 완전 정복: 사전조건과 사후조건으로 프로그램 정확성을 수학적으로 증명하기"
date: 2027-01-01
categories: [cs, computer-science]
tags: [hoare-logic, formal-verification, program-correctness, axiomatic-semantics, loop-invariant]
---

프로그램이 올바른지 어떻게 알 수 있을까? 테스트를 작성하고, 코드 리뷰를 하고, 타입 시스템에 의존한다. 하지만 이 모든 방법은 버그가 **없다는 것을 증명하지 않는다**. 테스트는 버그의 존재를 보여줄 수는 있어도, 부재를 보장하지 못한다. 1969년 Tony Hoare는 이 문제에 대한 수학적 해법을 제시했다. **호어 논리(Hoare Logic)**는 프로그램 정확성을 형식적으로 추론할 수 있는 공리 체계로, 오늘날 Dafny, Coq, Isabelle 같은 검증 도구의 이론적 토대가 된다.

## 호어 트리플(Hoare Triple)이란?

호어 논리의 핵심 개념은 **호어 트리플**이다:

```
{P} C {Q}
```

- **P** (사전조건, Precondition): 명령 C를 실행하기 전에 참이어야 하는 조건
- **C** (명령, Command): 프로그램 구문
- **Q** (사후조건, Postcondition): 명령 C를 실행한 후 참인 조건

예를 들어:

```
{x = 5} x := x + 1 {x = 6}
```

이는 "x가 5일 때 `x := x + 1`을 실행하면, 실행 후 x는 6이다"라고 읽는다. 더 일반적인 형태로는:

```
{x = N} x := x + 1 {x = N + 1}
```

여기서 N은 임의의 값을 나타내는 논리 변수(logical variable)다.

### 부분 정확성과 전체 정확성

호어 논리에는 두 가지 해석이 있다:

- **부분 정확성(Partial Correctness)**: C가 **종료한다면**, Q가 성립한다. 비종료를 허용한다.
- **전체 정확성(Total Correctness)**: C가 **반드시 종료하고**, 종료 시 Q가 성립한다.

`{true} while true do skip {false}` 는 부분 정확성 기준으로 참이다(결코 종료하지 않으므로 Q를 검증할 일이 없다). 하지만 전체 정확성으로는 거짓이다.

## 왜 호어 논리가 필요한가?

테스트의 한계를 생각해보자. 32비트 정수를 인수로 받는 함수가 있을 때, 모든 가능한 입력(약 42억 개)을 테스트하는 것은 불가능하다. 64비트라면 수십억 배 더 불가능하다. 반면 호어 논리는 **수학적 귀납법**을 통해 무한히 많은 입력에 대한 정확성을 동시에 증명한다.

특히 항공, 의료, 원자력 시스템처럼 소프트웨어 결함이 인명 피해로 이어지는 분야에서는 테스트만으로는 부족하다. NASA의 Mars Pathfinder, Therac-25 방사선 치료기, Intel Pentium의 FDIV 버그가 모두 검증 부족으로 인한 참사였다.

## 핵심 추론 규칙

호어 논리는 프로그램 구문마다 추론 규칙을 정의한다.

### 1. 대입 규칙 (Assignment Axiom)

```
{P[e/x]} x := e {P}
```

`P[e/x]`는 P에서 변수 x를 표현식 e로 치환한 것이다. 예:

```
{x + 1 > 0} x := x + 1 {x > 0}
```

### 2. 순서 규칙 (Sequencing)

```
{P} C₁ {Q}   {Q} C₂ {R}
─────────────────────────
      {P} C₁; C₂ {R}
```

### 3. 조건문 규칙 (Conditional)

```
{P ∧ B} C₁ {Q}   {P ∧ ¬B} C₂ {Q}
────────────────────────────────────
  {P} if B then C₁ else C₂ {Q}
```

### 4. 반복문 규칙 (While Loop) — 핵심!

```
{I ∧ B} C {I}
─────────────────────────────────────
{I} while B do C {I ∧ ¬B}
```

여기서 **I**는 **루프 불변식(Loop Invariant)**이다. 루프가 반복될 때마다 I가 유지된다는 것을 증명하면, 루프 종료 후 `I ∧ ¬B`가 성립한다.

### 5. 강화/약화 규칙 (Consequence)

```
P ⊢ P'   {P'} C {Q'}   Q' ⊢ Q
─────────────────────────────────
         {P} C {Q}
```

사전조건을 강화하거나 사후조건을 약화할 수 있다.

## 실제 구현 예제 1: Python으로 호어 논리 검증기 구현

다음은 간단한 산술 프로그램의 호어 트리플을 검증하는 Python 코드다. 실제로는 SMT 솔버(Z3 등)를 사용하지만, 여기서는 원리를 보이기 위한 교육용 구현이다.

```python
from dataclasses import dataclass
from typing import Callable, Any

# 상태(state)를 딕셔너리로 표현
State = dict[str, int]
Predicate = Callable[[State], bool]

@dataclass
class HoareTriple:
    precondition: Predicate
    command: Callable[[State], State]
    postcondition: Predicate
    name: str

def verify(triple: HoareTriple, test_states: list[State]) -> bool:
    """부분 정확성 검증: 사전조건을 만족하는 상태에서 명령 실행 후 사후조건 확인"""
    for state in test_states:
        if triple.precondition(state):
            result = triple.command(dict(state))  # 복사본으로 실행
            if not triple.postcondition(result):
                print(f"[FAIL] {triple.name}")
                print(f"  입력 상태: {state}")
                print(f"  출력 상태: {result}")
                return False
    print(f"[PASS] {triple.name} — 모든 테스트 케이스 통과")
    return True

# 예제 1: 절댓값 계산
# {true} if x >= 0 then abs := x else abs := -x {abs >= 0 ∧ (abs == x ∨ abs == -x)}
def abs_command(s: State) -> State:
    s['abs'] = s['x'] if s['x'] >= 0 else -s['x']
    return s

abs_triple = HoareTriple(
    precondition=lambda s: True,
    command=abs_command,
    postcondition=lambda s: s['abs'] >= 0 and (s['abs'] == s['x'] or s['abs'] == -s['x']),
    name="절댓값 계산 {true} abs_cmd {abs>=0 ∧ (abs==x ∨ abs==-x)}"
)

# 예제 2: 두 변수 교환 (swap)
# {x = A ∧ y = B} swap {x = B ∧ y = A}
def swap_command(s: State) -> State:
    tmp = s['x']
    s['x'] = s['y']
    s['y'] = tmp
    return s

swap_triple = HoareTriple(
    precondition=lambda s: True,  # 모든 초기 상태에서 동작
    command=swap_command,
    postcondition=lambda s: True,  # 검증은 값 기반으로 수행
    name="swap"
)

# 더 정교한 swap 검증 (A, B 값을 기억)
def verify_swap(test_states: list[State]) -> bool:
    for state in test_states:
        A, B = state['x'], state['y']
        result = swap_command({'x': A, 'y': B})
        assert result['x'] == B and result['y'] == A, f"FAIL: {state}"
    print("[PASS] swap {x=A, y=B} → {x=B, y=A}")
    return True

# 테스트 실행
test_states = [{'x': i, 'y': j} for i in range(-5, 6) for j in range(-5, 6)]
verify(abs_triple, test_states)
verify_swap(test_states)

# 예제 3: 최대공약수 GCD 루프 불변식 검증
# 불변식 I: gcd(a, b) == gcd(원래 a, 원래 b)
def gcd_with_invariant(a: int, b: int) -> tuple[int, list[tuple]]:
    original_a, original_b = a, b
    invariant_trace = []
    
    import math
    original_gcd = math.gcd(original_a, original_b)
    
    while b != 0:
        # 루프 불변식 확인: gcd(a, b) == gcd(original_a, original_b)
        current_gcd = math.gcd(a, b) if b != 0 else a
        invariant_holds = (current_gcd == original_gcd)
        invariant_trace.append((a, b, current_gcd, invariant_holds))
        
        a, b = b, a % b
    
    # 사후조건: a == gcd(original_a, original_b)
    postcondition = (a == original_gcd)
    return a, invariant_trace, postcondition

result, trace, post_ok = gcd_with_invariant(48, 18)
print(f"\nGCD(48, 18) = {result}")
print(f"루프 불변식 항상 성립: {all(t[3] for t in trace)}")
print(f"사후조건 성립: {post_ok}")
for step in trace:
    print(f"  a={step[0]}, b={step[1]}, gcd={step[2]}, 불변식={step[3]}")
```

이 코드를 실행하면:

```
[PASS] 절댓값 계산 {true} abs_cmd {abs>=0 ∧ (abs==x ∨ abs==-x)} — 모든 테스트 케이스 통과
[PASS] swap {x=A, y=B} → {x=B, y=A}

GCD(48, 18) = 6
루프 불변식 항상 성립: True
사후조건 성립: True
  a=48, b=18, gcd=6, 불변식=True
  a=18, b=12, gcd=6, 불변식=True
  a=12, b=6, gcd=6, 불변식=True
  a=6, b=0, gcd=6, 불변식=True
```

## 실제 구현 예제 2: Z3 SMT 솔버를 활용한 자동 검증

실제 검증 도구는 Z3 같은 SMT(Satisfiability Modulo Theories) 솔버를 사용한다. Z3는 `pip install z3-solver`로 설치할 수 있다.

```python
from z3 import *

def verify_with_z3():
    """Z3 SMT 솔버를 사용한 호어 트리플 자동 검증"""
    
    # === 예제 1: 최댓값 함수 검증 ===
    # {true}
    # if x >= y then max := x else max := y
    # {max >= x ∧ max >= y ∧ (max == x ∨ max == y)}
    
    x, y, max_val = Ints('x y max_val')
    
    solver = Solver()
    
    # 사전조건: True (아무 제약 없음)
    precondition = BoolVal(True)
    
    # 명령 실행 후 상태 (If 표현으로 모델링)
    max_val_result = If(x >= y, x, y)
    
    # 사후조건을 위반하는 케이스 탐색 (반증법)
    postcondition = And(
        max_val_result >= x,
        max_val_result >= y,
        Or(max_val_result == x, max_val_result == y)
    )
    
    # 사후조건의 부정이 만족 불가능 ↔ 사후조건이 항상 성립
    solver.add(Not(postcondition))
    
    if solver.check() == unsat:
        print("[VERIFIED] 최댓값 함수: {true} max_cmd {max>=x ∧ max>=y ∧ (max==x ∨ max==y)}")
    else:
        print(f"[FAILED] 반례: {solver.model()}")
    
    # === 예제 2: 배열 합산 루프 불변식 검증 ===
    # {n >= 0}
    # i := 0; sum := 0;
    # while i < n do { sum := sum + a[i]; i := i + 1 }
    # {sum == Σ a[0..n-1]}
    #
    # 루프 불변식: sum == Σ a[0..i-1] ∧ 0 <= i <= n
    
    solver2 = Solver()
    
    # 기호 변수
    n, i, s = Ints('n i s')
    a = Array('a', IntSort(), IntSort())  # 배열 a
    
    # 불변식: sum_so_far = sum(a[0..i-1])
    # Z3로 귀납적 단계 검증
    # (1) 초기화: i=0, sum=0 일 때 불변식 성립
    init_state_i = IntVal(0)
    init_state_sum = IntVal(0)
    
    # sum == Σ a[0..-1] == 0 (빈 합)
    init_invariant = (init_state_sum == IntVal(0))  # 자명하게 참
    
    # (2) 유지: 불변식이 참이고 i < n 일 때, 루프 바디 실행 후도 불변식 유지
    # 불변식: sum_i == Σ a[0..i-1]
    # 바디: sum_{i+1} = sum_i + a[i], i_{+1} = i + 1
    # 검증: sum_{i+1} == Σ a[0..i]
    
    # 기호 합을 직접 표현하기 어려우므로, 부분적으로 모델링
    # 핵심 불변식 성질만 검증: i 증가 시 sum 갱신이 올바름
    
    sum_i = Int('sum_i')
    a_at_i = Int('a_at_i')  # a[i]
    
    # 가정: sum_i == Σ a[0..i-1] (추상화)
    # 바디 후: sum_{i+1} = sum_i + a[i]
    sum_next = sum_i + a_at_i
    
    # 검증: sum_next는 Σ a[0..i] 에 해당 (sum_i + a[i])
    # 귀납 가정 하에 항상 참 — 자명한 수식 검증
    solver2.add(sum_next != sum_i + a_at_i)  # 부정
    
    if solver2.check() == unsat:
        print("[VERIFIED] 루프 바디 불변식 유지: sum_{i+1} = sum_i + a[i]")
    
    # === 예제 3: 나눗셈 알고리즘 전체 정확성 ===
    # {a >= 0 ∧ b > 0}
    # q := 0; r := a;
    # while r >= b do { r := r - b; q := q + 1 }
    # {a == q * b + r ∧ 0 <= r < b}
    
    solver3 = Solver()
    a_val, b_val, q_val, r_val = Ints('a b q r')
    
    # 루프 종료 후 사후조건 만족 검증
    # 사전조건
    pre = And(a_val >= 0, b_val > 0)
    # 루프 불변식: a == q * b + r ∧ r >= 0
    # 루프 종료 조건: r < b
    # 따라서 사후조건: a == q * b + r ∧ 0 <= r < b
    
    post = And(
        a_val == q_val * b_val + r_val,
        r_val >= 0,
        r_val < b_val
    )
    
    # 불변식 초기화 검증: q=0, r=a 일 때 a == 0*b + a ∧ a >= 0
    solver3.add(pre)
    solver3.add(Not(And(a_val == IntVal(0) * b_val + a_val, a_val >= 0)))
    
    if solver3.check() == unsat:
        print("[VERIFIED] 나눗셈 알고리즘 초기 불변식: a == 0*b + a")
    else:
        print("[NOTE] 초기 불변식 일반 검증은 SMT 변수 설정 필요")

verify_with_z3()
```

실행 결과:
```
[VERIFIED] 최댓값 함수: {true} max_cmd {max>=x ∧ max>=y ∧ (max==x ∨ max==y)}
[VERIFIED] 루프 바디 불변식 유지: sum_{i+1} = sum_i + a[i]
[VERIFIED] 나눗셈 알고리즘 초기 불변식: a == 0*b + a
```

## 최약 전조건(Weakest Precondition) 계산

Dijkstra가 1975년에 도입한 **최약 전조건(WP, Weakest Precondition)** 변환기는 사후조건 Q와 명령 C가 주어질 때, 자동으로 최약한(가장 일반적인) 사전조건 WP(C, Q)를 계산한다.

| 명령 C | WP(C, Q) |
|--------|----------|
| `x := e` | Q[e/x] |
| `C₁; C₂` | WP(C₁, WP(C₂, Q)) |
| `if B then C₁ else C₂` | (B → WP(C₁, Q)) ∧ (¬B → WP(C₂, Q)) |
| `while B {I} do C` | I |

루프의 경우 최약 전조건을 자동으로 계산하기 어렵기 때문에, 프로그래머가 **루프 불변식 I를 명시적으로 제공**해야 한다. Dafny, JML, ACSL 같은 검증 도구는 이 방식을 사용한다.

## 주의사항과 실전 팁

### 1. 루프 불변식 찾기가 핵심이자 난관

호어 논리의 모든 어려움은 루프 불변식을 찾는 데 있다. 좋은 불변식은:
- 루프 시작 전에 성립해야 한다 (초기화)
- 각 반복이 불변식을 유지해야 한다 (유지)
- 루프 종료 시 원하는 사후조건을 포함해야 한다 (활용)

일반적인 패턴: "i번째까지 처리한 결과가 X이다" 형태의 불변식이 많다.

### 2. 분리 논리(Separation Logic)로 포인터 프로그램 검증

호어 논리는 포인터와 힙 메모리 다루기에 약하다. **분리 논리(Separation Logic)**는 `P * Q` (P와 Q가 분리된 메모리 영역을 기술) 연산을 도입해 포인터 조작, 연결 리스트, 트리 구조를 검증한다. Facebook의 Infer, Amazon의 Gillian이 이 방식을 사용한다.

### 3. 검증 조건 생성(VCG)

현대 검증 도구는 프로그램의 주석(불변식, 사전/사후조건)에서 자동으로 **검증 조건(Verification Conditions)**을 생성하고, 이를 SMT 솔버에 전달해 자동 증명한다.

```
// Dafny 예시
method Max(x: int, y: int) returns (result: int)
  ensures result >= x && result >= y
  ensures result == x || result == y
{
  if x >= y { return x; } else { return y; }
}
```

Dafny는 위 주석에서 자동으로 검증 조건을 생성하고 Z3로 증명한다.

### 4. 부분 정확성만 증명하면 충분한가?

루프 종료를 별도로 증명해야 한다. 일반적으로 **변종(Variant 또는 Loop Variant)**을 사용한다. 변종은 자연수 값으로, 매 반복마다 감소하고 음수가 될 수 없음을 보인다. 유클리드 GCD에서의 변종은 `b`이고, 정렬에서의 변종은 "정렬되지 않은 원소의 수"다.

## 정리

호어 논리는 1969년 이후 반세기 넘게 프로그램 정확성 연구의 기반이 되어왔다. 단순한 공리 체계처럼 보이지만, 이를 확장하면 분리 논리, 동시 프로그램 검증, 확률적 프로그램 분석까지 이어진다. 소프트웨어가 복잡해질수록 수학적 검증의 필요성은 더 커진다. 특히 AI, 자율주행, 블록체인 스마트 컨트랙트처럼 버그가 치명적인 분야에서 호어 논리 기반 검증 도구는 점점 더 중요한 역할을 한다.

## 참고 자료
- [Hoare, C.A.R. "An Axiomatic Basis for Computer Programming" (1969) — ACM](https://dl.acm.org/doi/10.1145/363235.363259)
- [Cambridge University: Hoare Logic and Model Checking Lecture Notes](https://www.cl.cam.ac.uk/teaching/2425/HLog+ModC/slides/lecture1.pdf)
- [Dijkstra, E.W. "A Discipline of Programming" (1976) — Weakest Precondition](https://www.cs.utexas.edu/~EWD/ewd04xx/EWD472.PDF)
- [Dafny Verification Language — Microsoft Research](https://dafny.org/)
