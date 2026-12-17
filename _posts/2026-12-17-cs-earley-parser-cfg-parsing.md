---
layout: post
title: "Earley 파서 완전 정복: 모든 문맥 자유 문법을 처리하는 범용 파싱 알고리즘"
date: 2026-12-17
categories: [cs, computer-science]
tags: [parser, earley, cfg, context-free-grammar, parsing, algorithm, compiler, nlp]
---

## 개요

파싱(Parsing)은 컴파일러, 인터프리터, 자연어 처리, 데이터 직렬화 등 CS의 거의 모든 분야에서 필수적인 기술이다. 대부분의 실용적인 파서는 LL(k), LR(k), LALR(1) 등 특정 문법 클래스만 처리할 수 있다는 제약이 있다. 그러나 1970년 Jay Earley가 고안한 **Earley 알고리즘**은 임의의 문맥 자유 문법(Context-Free Grammar, CFG)을 처리할 수 있으며, 모호한 문법과 좌-재귀 문법도 올바르게 파싱한다.

---

## 1. 왜 범용 CFG 파서가 필요한가?

### 기존 파서의 한계

| 파서 종류 | 처리 가능한 문법 | 한계 |
|-----------|----------------|------|
| LL(1) | LL(1) 문법만 | 좌-재귀 불가, 역추적 불가 |
| LR(1)/LALR(1) | 대부분의 프로그래밍 언어 | 모호한 문법 처리 불가 |
| CYK | 임의 CFG (CNF 필요) | O(n³) 고정, CNF 변환 필요 |
| **Earley** | **임의 CFG** | **좌재귀·모호성 지원** |

Earley 파서는 다음과 같은 경우에 특히 유용하다.

- **자연어 처리(NLP)**: 자연어는 본질적으로 모호하므로 LL/LR 파서로는 처리 불가
- **질의 언어 파싱**: 사용자 정의 쿼리 언어처럼 문법이 자주 변경되는 경우
- **빠른 프로토타이핑**: 문법을 LR/LL에 맞게 변환하는 비용 없이 직접 테스트
- **교육 목적**: 파싱 이론의 핵심 아이디어를 가장 명확하게 구현

---

## 2. Earley 알고리즘의 핵심 개념

### 2.1 Earley Item (얼리 아이템)

Earley 알고리즘의 기본 단위는 **Earley Item**이다:

```
[A → α • β, i]
```

- `A → α β`: 생산 규칙 (production rule)
- `•`: 현재까지 파싱된 위치를 나타내는 마커 (dot)
- `i`: 이 아이템이 시작된 입력 문자열의 위치 (origin)

예를 들어 문법이 `S → NP VP` 이고 입력을 위치 2부터 파싱하면서 `NP`를 이미 인식했다면:

```
[S → NP • VP, 2]
```

이는 "위치 2에서 시작한 `S → NP VP` 규칙을 파싱 중이며, `NP`는 인식했고 `VP`를 기다리고 있다"는 의미다.

### 2.2 차트 파싱 (Chart Parsing)

Earley 파서는 `n+1`개의 **차트(chart)** 집합을 유지한다. `chart[k]`는 입력의 위치 `k`에서 완성되거나 진행 중인 모든 Earley Item들의 집합이다.

```
입력: "John loves Mary"
  0    1      2     3
 John loves Mary   EOF

chart[0]: { [S → • NP VP, 0], [NP → • 'John', 0], ... }
chart[1]: { [NP → 'John' •, 0], [S → NP • VP, 0], ... }
chart[2]: { [VP → 'loves' • NP, 1], ... }
chart[3]: { [NP → 'Mary' •, 2], [VP → 'loves' NP •, 1], [S → NP VP •, 0] }
```

### 2.3 세 가지 연산

Earley 알고리즘은 세 가지 연산을 반복 적용하여 차트를 채워나간다.

#### Predict (예측)

```
[B → α • A β, j]가 chart[k]에 있고
문법에 A → γ 가 있으면:
  chart[k]에 [A → • γ, k] 를 추가
```

dot 다음에 비단말 기호(nonterminal) `A`가 오면, `A`를 파싱하기 위한 모든 규칙을 현재 차트에 추가한다.

#### Scan (스캔)

```
[B → α • a β, j]가 chart[k]에 있고
입력[k] == a 이면:
  chart[k+1]에 [B → α a • β, j] 를 추가
```

dot 다음에 단말 기호(terminal) `a`가 오고, 현재 입력이 `a`와 일치하면 dot을 한 칸 오른쪽으로 이동시켜 다음 차트에 추가한다.

#### Complete (완성)

```
[A → γ •, j]가 chart[k]에 있으면 (dot이 맨 오른쪽),
chart[j]에 있는 [B → α • A β, i]에 대해:
  chart[k]에 [B → α A • β, i] 를 추가
```

규칙이 완성되면, 그 규칙을 기다리던 다른 아이템들을 진행시킨다.

---

## 3. 구현 예제

### 예제 1: Python으로 구현하는 간단한 Earley 파서

```python
from dataclasses import dataclass, field
from typing import List, Tuple, Dict, Set

@dataclass(frozen=True)
class EarleyItem:
    rule: Tuple[str, Tuple[str, ...]]   # (lhs, rhs)
    dot: int                             # dot 위치
    origin: int                          # 시작 위치
    
    @property
    def lhs(self) -> str:
        return self.rule[0]
    
    @property
    def rhs(self) -> Tuple[str, ...]:
        return self.rule[1]
    
    @property
    def next_symbol(self):
        """dot 다음에 오는 기호 (없으면 None)"""
        if self.dot < len(self.rhs):
            return self.rhs[self.dot]
        return None
    
    @property
    def is_complete(self) -> bool:
        return self.dot >= len(self.rhs)
    
    def advance(self) -> 'EarleyItem':
        return EarleyItem(self.rule, self.dot + 1, self.origin)
    
    def __repr__(self):
        rhs = list(self.rhs)
        rhs.insert(self.dot, '•')
        return f"[{self.lhs} → {' '.join(rhs)}, {self.origin}]"


class EarleyParser:
    def __init__(self, grammar: Dict[str, List[Tuple[str, ...]]]):
        """
        grammar: { 'S': [('NP', 'VP'), ('NP',)], 'NP': [('det', 'noun'), ...], ... }
        """
        self.grammar = grammar
    
    def parse(self, tokens: List[str], start_symbol: str = 'S') -> bool:
        n = len(tokens)
        # chart[i]는 위치 i에서의 Earley Item 집합
        charts: List[List[EarleyItem]] = [[] for _ in range(n + 1)]
        
        # 초기화: 시작 기호의 모든 규칙을 chart[0]에 추가
        for rhs in self.grammar.get(start_symbol, []):
            item = EarleyItem((start_symbol, rhs), 0, 0)
            if item not in charts[0]:
                charts[0].append(item)
        
        for k in range(n + 1):
            i = 0
            while i < len(charts[k]):
                item = charts[k][i]
                
                if item.is_complete:
                    # Complete 연산
                    self._complete(charts, k, item)
                elif item.next_symbol in self.grammar:
                    # Predict 연산
                    self._predict(charts, k, item)
                else:
                    # Scan 연산 (단말 기호)
                    if k < n:
                        self._scan(charts, k, item, tokens[k])
                i += 1
        
        # 시작 기호가 완성된 아이템이 chart[n]에 있으면 성공
        for item in charts[n]:
            if (item.lhs == start_symbol and 
                item.origin == 0 and 
                item.is_complete):
                return True
        return False
    
    def _predict(self, charts, k, item):
        A = item.next_symbol
        for rhs in self.grammar.get(A, []):
            new_item = EarleyItem((A, rhs), 0, k)
            if new_item not in charts[k]:
                charts[k].append(new_item)
    
    def _scan(self, charts, k, item, token):
        if item.next_symbol == token:
            new_item = item.advance()
            if new_item not in charts[k + 1]:
                charts[k + 1].append(new_item)
    
    def _complete(self, charts, k, completed_item):
        for item in charts[completed_item.origin]:
            if (not item.is_complete and 
                item.next_symbol == completed_item.lhs):
                new_item = item.advance()
                if new_item not in charts[k]:
                    charts[k].append(new_item)


# 사용 예시: 간단한 영어 문장 문법
grammar = {
    'S':    [('NP', 'VP')],
    'NP':   [('det', 'noun'), ('noun',), ('NP', 'PP')],
    'VP':   [('verb', 'NP'), ('verb',), ('VP', 'PP')],
    'PP':   [('prep', 'NP')],
    'det':  [('the',), ('a',)],
    'noun': [('dog',), ('cat',), ('park',), ('bone',)],
    'verb': [('chased',), ('saw',), ('ate',)],
    'prep': [('in',), ('with',)],
}

parser = EarleyParser(grammar)

# 단말 기호를 직접 비교할 수 있도록 단일 토큰 규칙 추가
# (실용적 구현에서는 어휘부를 별도로 관리)
grammar2 = {
    'S':    [('NP', 'VP')],
    'NP':   [('the', 'dog'), ('a', 'cat'), ('the', 'park')],
    'VP':   [('chased', 'NP'), ('chased', 'the', 'dog')],
}

# 더 간단한 테스트
simple_grammar = {
    'S': [('a', 'b', 'c'), ('a', 'S', 'c')],
}
p2 = EarleyParser(simple_grammar)
print(p2.parse(['a', 'b', 'c']))          # True: a¹b¹c¹
print(p2.parse(['a', 'a', 'b', 'c', 'c'])) # True: a²b¹c²
print(p2.parse(['a', 'b', 'b', 'c']))      # False: 불일치
```

### 예제 2: 산술 표현식 파싱 (좌-재귀 처리)

Earley 파서는 좌-재귀 문법도 처리할 수 있다는 점이 LL(k) 파서와의 핵심 차이점이다.

```python
# 좌-재귀 문법 예시 (LL 파서는 처리 불가)
# E  → E '+' T | T
# T  → T '*' F | F  
# F  → '(' E ')' | num

def tokenize(expr: str):
    """간단한 토크나이저"""
    tokens = []
    i = 0
    while i < len(expr):
        if expr[i].isdigit():
            j = i
            while j < len(expr) and expr[j].isdigit():
                j += 1
            tokens.append('num')
            i = j
        elif expr[i] in '+-*/()':
            tokens.append(expr[i])
            i += 1
        elif expr[i] == ' ':
            i += 1
        else:
            raise ValueError(f"Unknown char: {expr[i]}")
    return tokens

# 좌-재귀를 포함한 산술 표현식 문법
arithmetic_grammar = {
    'E': [('E', '+', 'T'), ('E', '-', 'T'), ('T',)],
    'T': [('T', '*', 'F'), ('T', '/', 'F'), ('F',)],
    'F': [('(', 'E', ')'), ('num',)],
}

arith_parser = EarleyParser(arithmetic_grammar)

test_cases = [
    '1 + 2 * 3',
    '( 1 + 2 ) * 3',
    '1 + 2 + 3 + 4',
]

for expr in test_cases:
    tokens = tokenize(expr)
    result = arith_parser.parse(tokens, start_symbol='E')
    print(f"'{expr}' => {result}")
# 출력:
# '1 + 2 * 3' => True
# '( 1 + 2 ) * 3' => True
# '1 + 2 + 3 + 4' => True


# 파스 트리 복원을 위한 확장 버전
# (실제 구현에서는 backpointer를 EarleyItem에 추가)
@dataclass
class EarleyItemWithPtr:
    rule: Tuple[str, Tuple[str, ...]]
    dot: int
    origin: int
    # 완성 아이템의 역추적 포인터
    completed_by: list = field(default_factory=list)
    
    # ... (파스 트리 복원 로직은 생략, 위 완성 연산에서
    #       completed_item을 backpointer로 저장하면 됨)
```

---

## 4. 복잡도 분석

Earley 파서의 시간 복잡도는 입력 길이 `n`에 따라 다르다:

| 문법 종류 | 시간 복잡도 | 비고 |
|-----------|------------|------|
| 모호한(Ambiguous) CFG | O(n³) | 최악의 경우 |
| 명확한(Unambiguous) CFG | O(n²) | 평균 케이스 |
| LR(k) 문법 | **O(n)** | 선형 시간 가능 |

공간 복잡도는 O(n²)이다 (각 차트마다 O(n) 아이템).

---

## 5. 최적화와 실전 팁

### 5.1 Leo 최적화 (Leo 1991)

단순한 오른쪽 재귀 규칙(예: `A → α A`)은 Earley 파서에서 O(n²) 아이템을 생성한다. Leo의 알고리즘은 이를 O(n)으로 줄이는 memoization 기법을 사용한다.

```
Leo Transitive Item:
  만약 chart[k]에서 [A → α •, j] 가 완성되었을 때
  chart[j]에 [B → γ A • δ, i] 형태의 아이템이 단 하나이고
  δ가 비어 있으면 (즉, A가 B의 가장 오른쪽 기호이면):
    Leo Item [A ⇒ B, j, k]를 추가 (transitive item)
```

### 5.2 Earley vs. 다른 파서 선택 가이드

```
문법 선택 흐름도:

입력 문법이 있는가?
  ├─ LL(1)로 변환 가능? → 재귀 하강 파서 (가장 빠름)
  ├─ LR(1)/LALR(1)로 변환 가능? → yacc/bison 계열 (빠름)
  ├─ PEG로 표현 가능? → Packrat 파서 (O(n), 메모리 더 큼)
  └─ 임의 CFG (모호성, 좌재귀 포함)? → Earley 파서
```

### 5.3 주의사항

1. **ε-생산 규칙 처리**: `A → ε` 형태의 규칙이 있을 때 Predict가 무한 루프에 빠질 수 있다. 체크 조건 `origin != k || dot != 0`으로 중복 추가를 방지해야 한다.
2. **중복 아이템**: 집합(Set) 자료구조로 관리해야 한다. Python의 `list`에 `in` 연산자를 사용하면 O(n²)이 된다.
3. **파스 트리 복원**: 단순 파싱만으로는 파스 트리를 얻을 수 없다. 완성 연산에서 backpointer를 함께 저장해야 한다.

---

## 6. 실제 사용처

Earley 알고리즘 기반의 오픈소스 라이브러리들이 활발히 사용되고 있다.

- **[Lark (Python)](https://github.com/lark-parser/lark)**: Python에서 가장 널리 쓰이는 파싱 라이브러리. Earley와 LALR(1) 모두 지원하며 자동으로 최적 파서를 선택한다.
- **[Earley (Haskell)](https://github.com/ollef/Earley)**: Haskell 생태계의 타입 안전한 Earley 구현. 조합자(combinator) 스타일 API를 제공한다.

---

## 참고 자료

- [lark-parser/lark: Python Parsing Toolkit](https://github.com/lark-parser/lark)
- [ollef/Earley: Haskell Earley Parser](https://github.com/ollef/Earley)
- [pymc-devs/pymc: Bayesian Modeling](https://github.com/pymc-devs/pymc)
- Earley, J. (1970). An efficient context-free parsing algorithm. *Communications of the ACM*, 13(2), 94–102.
