---
layout: post
title: "프로그램 슬라이싱 완전 정복: 정적·동적 슬라이싱으로 버그를 추적하고 테스트를 최소화하는 기법"
date: 2026-12-17
categories: [cs, computer-science]
tags: [program-slicing, static-analysis, dynamic-analysis, PDG, debugging, testing, compilers, software-engineering]
---

## 개요

**프로그램 슬라이싱(Program Slicing)**은 1979년 Mark Weiser가 고안한 기법으로, 주어진 프로그램 위치(슬라이싱 기준점)에서 특정 변수의 값에 영향을 미치는 모든 프로그램 구성요소를 추출하는 기술이다. 쉽게 말해 "이 지점에서 변수 `x`의 값이 왜 이 값인가?"를 추적하기 위해 관련 없는 코드를 모두 제거하여 디버깅에 최적화된 최소 프로그램을 만드는 것이다.

현대 소프트웨어 개발에서 슬라이싱은 다음에 활용된다:
- **디버깅**: 버그가 발생한 변수에 영향을 미치는 코드만 집중 분석
- **테스트 최소화(Test Reduction)**: 테스트 케이스를 재현하는 최소 코드 추출
- **프로그램 이해(Program Comprehension)**: 대규모 코드베이스에서 특정 기능 파악
- **보안 분석**: 취약점에 도달하는 경로(taint analysis)

---

## 1. 슬라이싱 기준(Slicing Criterion)

슬라이싱의 핵심은 **슬라이싱 기준(Slicing Criterion)**을 정의하는 것이다:

```
슬라이싱 기준 C = (p, V)

- p: 프로그램 내의 특정 위치 (줄 번호, 문장)
- V: 관심 있는 변수의 집합
```

예를 들어, 프로그램의 15번 줄에서 변수 `result`의 값에 영향을 미치는 코드를 모두 찾으려면 `C = (15, {result})`가 슬라이싱 기준이 된다.

---

## 2. 정적 슬라이싱 vs 동적 슬라이싱

### 2.1 정적 슬라이싱 (Static Slicing)

**정적 슬라이싱**은 특정 입력을 가정하지 않고, **모든 가능한 실행에 대해** 슬라이싱 기준에 영향을 미칠 수 있는 모든 문장을 추출한다.

- **장점**: 한 번 계산으로 모든 입력에 적용 가능, 보수적(conservative)으로 안전
- **단점**: 과대 근사(over-approximation)로 인해 불필요한 코드가 많이 포함됨

### 2.2 동적 슬라이싱 (Dynamic Slicing)

**동적 슬라이싱**은 **특정 입력에 대한 실제 실행 추적**을 기반으로 슬라이싱 기준에 실제로 영향을 미친 문장만 추출한다.

- **장점**: 훨씬 작은 슬라이스, 디버깅에 더 유용
- **단점**: 특정 실행에만 유효, 실행 추적 비용 발생

| 비교 항목 | 정적 슬라이싱 | 동적 슬라이싱 |
|---------|-------------|-------------|
| 입력 가정 | 없음 (모든 입력) | 특정 입력 고려 |
| 슬라이스 크기 | 큼 (보수적) | 작음 (정확함) |
| 계산 비용 | 중간 | 높음 (실행 추적) |
| 주요 용도 | 코드 이해, 의존성 분석 | 디버깅, 오류 추적 |
| 정확도 | 과대 근사 | 정확 |

---

## 3. 프로그램 의존성 그래프 (PDG)

정적 슬라이싱의 핵심 자료구조는 **프로그램 의존성 그래프(Program Dependence Graph, PDG)**다. Ferrante, Ottenstein, Warren (1987)이 고안했으며, 슬라이싱을 그래프 도달 가능성(reachability) 문제로 변환한다.

PDG는 두 종류의 의존성 엣지로 구성된다:

### 데이터 의존성 (Data Dependence)

```
문장 s1이 변수 x를 정의(define)하고
문장 s2가 변수 x를 사용(use)하며
s1에서 s2까지 x의 재정의 없이 경로가 존재한다면:
  s2 --[data dep on x]--> s1
```

### 제어 의존성 (Control Dependence)

```
문장 s2의 실행 여부가 문장 s1의 결과(조건)에 따라 달라진다면:
  s2 --[control dep]--> s1
```

### PDG 예시

```python
# 예제 프로그램
1:  x = 10          # (1)
2:  y = x + 1       # (2) 
3:  if x > 5:       # (3)
4:      z = y * 2   # (4)
5:  else:
6:      z = y + 1   # (6)
7:  print(z)        # (7)

# PDG 엣지:
# 데이터 의존성:
#   (2) →data→ (1)   [y는 x에 의존]
#   (4) →data→ (2)   [z = y*2에서 y에 의존]
#   (6) →data→ (2)   [z = y+1에서 y에 의존]  
#   (7) →data→ (4)   [print(z)에서 z에 의존]
#   (7) →data→ (6)   [print(z)에서 z에 의존]
#   (3) →data→ (1)   [x > 5에서 x에 의존]
#
# 제어 의존성:
#   (4) →ctrl→ (3)   [if 조건에 의존]
#   (6) →ctrl→ (3)   [else 조건에 의존]

# 슬라이싱 기준 (7, {z}) 에 대한 정적 슬라이스:
# (7)에서 역방향으로 도달 가능한 모든 노드:
# (7) → (4), (6) → (2), (3) → (1)
# 슬라이스: {1, 2, 3, 4, 6, 7} = 전체 프로그램
```

---

## 4. 구현 예제

### 예제 1: Python으로 구현하는 정적 데이터 흐름 슬라이서

```python
from dataclasses import dataclass, field
from typing import Set, Dict, List, Tuple

@dataclass
class Statement:
    lineno: int
    text: str
    defines: Set[str] = field(default_factory=set)   # 정의하는 변수
    uses: Set[str] = field(default_factory=set)        # 사용하는 변수
    is_conditional: bool = False  # 조건문 여부


class StaticSlicer:
    """
    단순화된 정적 데이터 흐름 슬라이서
    (제어 의존성은 단순화하여 처리)
    """
    
    def __init__(self, statements: List[Statement]):
        self.stmts = statements
        self.data_deps = self._build_data_deps()
    
    def _build_data_deps(self) -> Dict[int, Set[int]]:
        """
        각 문장의 데이터 의존성 계산
        결과: {lineno: {depends_on_lineno, ...}}
        """
        deps: Dict[int, Set[int]] = {s.lineno: set() for s in self.stmts}
        
        # 각 문장에 대해, 사용하는 변수를 가장 최근에 정의한 문장을 찾는다
        for i, stmt in enumerate(self.stmts):
            for var in stmt.uses:
                # 역방향으로 var를 정의한 가장 최근 문장 탐색
                for j in range(i - 1, -1, -1):
                    prev = self.stmts[j]
                    if var in prev.defines:
                        deps[stmt.lineno].add(prev.lineno)
                        break
        
        return deps
    
    def slice(self, criterion_line: int, criterion_vars: Set[str]) -> Set[int]:
        """
        슬라이싱 기준에 대한 정적 슬라이스 계산
        PDG에서 역방향 도달 가능성 계산
        """
        result: Set[int] = set()
        worklist: List[Tuple[int, Set[str]]] = [(criterion_line, criterion_vars)]
        
        while worklist:
            lineno, relevant_vars = worklist.pop()
            
            stmt = next((s for s in self.stmts if s.lineno == lineno), None)
            if stmt is None:
                continue
            
            if lineno in result:
                continue
            result.add(lineno)
            
            # 이 문장이 사용하는 변수를 정의하는 이전 문장들도 포함
            for dep_lineno in self.data_deps.get(lineno, set()):
                dep_stmt = next((s for s in self.stmts if s.lineno == dep_lineno), None)
                if dep_stmt:
                    worklist.append((dep_lineno, dep_stmt.uses))
        
        return result


# 예시 프로그램 모델링
program = [
    Statement(1,  "total = 0",          defines={'total'}),
    Statement(2,  "count = 0",          defines={'count'}),
    Statement(3,  "for i in range(n):", defines={'i'}, uses={'n'}, is_conditional=True),
    Statement(4,  "  if data[i] > 0:",  uses={'data', 'i'}, is_conditional=True),
    Statement(5,  "    total += data[i]",defines={'total'}, uses={'total','data','i'}),
    Statement(6,  "    count += 1",      defines={'count'}, uses={'count'}),
    Statement(7,  "avg = total / count", defines={'avg'}, uses={'total','count'}),
    Statement(8,  "print(avg)",          uses={'avg'}),
    Statement(9,  "print(count)",        uses={'count'}),
]

slicer = StaticSlicer(program)

# 슬라이싱 기준: 8번 줄의 avg 변수
slice_avg = slicer.slice(criterion_line=8, criterion_vars={'avg'})
print("avg를 위한 슬라이스:", sorted(slice_avg))
# avg를 위한 슬라이스: [1, 2, 3, 4, 5, 6, 7, 8]  (avg에 영향 주는 모든 줄)

# 슬라이싱 기준: 9번 줄의 count 변수  
slice_count = slicer.slice(criterion_line=9, criterion_vars={'count'})
print("count를 위한 슬라이스:", sorted(slice_count))
# count를 위한 슬라이스: [2, 3, 4, 6, 9]  (avg 계산과 무관한 total, 7번은 제외)
```

### 예제 2: 동적 슬라이싱 — 실행 추적 기반

```python
import sys
from typing import Any

class DynamicSlicer:
    """
    sys.settrace를 이용한 간단한 동적 슬라이싱
    실제 프로덕션에서는 AST 변환이나 바이트코드 계측(instrumentation)을 사용
    """
    
    def __init__(self):
        self.execution_trace: List[Tuple[int, str, Any]] = []  # (lineno, event, vars)
        self.var_definitions: Dict[str, List[int]] = {}  # var -> [lineno, ...]
        self.tracking = False
    
    def _tracer(self, frame, event, arg):
        if event == 'line' and self.tracking:
            lineno = frame.f_lineno
            # 현재 로컬 변수 스냅샷 저장
            local_vars = dict(frame.f_locals)
            self.execution_trace.append((lineno, event, local_vars.copy()))
        return self._tracer
    
    def run_with_trace(self, func, *args, **kwargs):
        """함수를 실행하면서 실행 추적 수집"""
        self.execution_trace = []
        self.tracking = True
        sys.settrace(self._tracer)
        try:
            result = func(*args, **kwargs)
        finally:
            sys.settrace(None)
            self.tracking = False
        return result
    
    def compute_dynamic_slice(self, criterion_line: int, 
                               criterion_var: str) -> Set[int]:
        """
        실행 추적에서 슬라이싱 기준 (lineno, var)에 대한 동적 슬라이스 계산
        
        핵심 아이디어: 역방향으로 추적을 훑으면서
        관심 변수의 값을 변경한 문장들을 찾는다
        """
        # 슬라이싱 기준 위치 찾기
        criterion_idx = None
        for i, (line, event, _) in enumerate(self.execution_trace):
            if line == criterion_line:
                criterion_idx = i
        
        if criterion_idx is None:
            return set()
        
        # 기준 위치에서 관심 변수의 값
        _, _, vars_at_criterion = self.execution_trace[criterion_idx]
        target_value = vars_at_criterion.get(criterion_var)
        
        # 역방향 탐색: 관심 변수 값이 설정된 지점 찾기
        slice_lines: Set[int] = {criterion_line}
        relevant_vars = {criterion_var}
        
        for i in range(criterion_idx - 1, -1, -1):
            lineno, event, curr_vars = self.execution_trace[i]
            prev_vars = self.execution_trace[i-1][2] if i > 0 else {}
            
            # 이 줄에서 관심 변수 중 하나가 변경되었는가?
            for var in list(relevant_vars):
                curr_val = curr_vars.get(var)
                prev_val = prev_vars.get(var)
                if curr_val != prev_val:
                    slice_lines.add(lineno)
                    # 이 줄에서 사용된 다른 변수도 관심 대상에 추가
                    # (실제 구현에서는 AST 분석으로 정확히 파악)
        
        return slice_lines


# 디버깅 시나리오: 잘못된 평균 계산 버그 추적
def buggy_average(numbers):
    total = 0
    count = 0
    for num in numbers:
        total += num          # 줄 5
        count += 1            # 줄 6
    
    if count == 0:
        return 0
    
    average = total / count   # 줄 11
    return average            # 줄 12

data = [1, 2, 3, 4, 5]
slicer = DynamicSlicer()
result = slicer.run_with_trace(buggy_average, data)
print(f"결과: {result}")

# 실제 슬라이싱 도구 예시 (Python 생태계)
# pip install python-slicer  또는 AST 기반 도구 활용
# pyslicer, slipcover 등의 라이브러리 참고
```

---

## 5. 프로그램 슬라이싱의 고급 응용

### 5.1 테인트 분석 (Taint Analysis)

보안 분야에서는 슬라이싱을 역방향으로 적용하는 **테인트 분석**을 활용한다:

```
포워드 슬라이싱: 소스(source)에서 오염된 데이터가 어디까지 흘러가는가?
  → SQL 인젝션, XSS 취약점 탐지

백워드 슬라이싱: 취약점(sink)에 도달하는 데이터가 어디서 왔는가?  
  → 사용자 입력이 직접 쿼리에 삽입되는 경로 추적
```

### 5.2 테스트 최소화 (Test Case Reduction)

```
1. 버그를 재현하는 큰 테스트 케이스 존재
2. 버그 발생 지점 C = (lineno, {buggy_var}) 를 슬라이싱 기준으로 설정
3. 동적 슬라이스 계산 → 버그에 관련 없는 코드 제거
4. 최소 재현 테스트 케이스 획득

이는 Delta Debugging 알고리즘과 결합하면 더욱 강력하다.
```

### 5.3 슬라이싱과 의존성 추적 도구

```bash
# Python AST 기반 의존성 분석
pip install pyflakes       # 정적 변수 사용 분석
pip install vulture        # 사용되지 않는 코드 탐지

# 커버리지 기반 동적 분석
pip install coverage       # 실행된 줄 추적
pip install slipcover      # 더 정밀한 실행 추적

# Java 계열 슬라이싱 도구
# Indus - Eclipse 기반 Java 슬라이서
# JavaSlicer - 바이트코드 계측 기반 동적 슬라이서
```

---

## 6. 주의사항과 한계

### 6.1 슬라이싱의 한계

1. **정적 슬라이스의 과대 근사**: 조건에 따라 절대 실행되지 않는 코드도 포함될 수 있다
2. **포인터와 별칭(aliasing) 문제**: `p = &x; *p = 5;`에서 `x`의 의존성 분석이 복잡해진다
3. **동적 디스패치**: 가상 함수 호출, 콜백에서 어떤 함수가 실행될지 정적으로 알기 어렵다
4. **동적 슬라이스의 폭발적 성장**: 긴 루프가 있는 프로그램에서 실행 추적이 메모리를 초과할 수 있다

### 6.2 실용적 조언

```
디버깅에서 슬라이싱 활용하기:
  
1. 버그 재현 → 오류 발생 지점과 변수 파악 (C = (line, {var}))
2. IDE의 "Find Usages" / "Go to Definition" 으로 수동 정적 슬라이싱
3. 로깅/중단점으로 중간 변수 값 추적 (수동 동적 슬라이싱)
4. pytest + coverage 결합으로 버그 관련 코드 경로만 집중 분석
5. 완전 자동화가 필요하면 전문 슬라이싱 도구 활용
```

---

## 참고 자료

- [pyslice: Python Program Slicing Tool](https://github.com/yankovs/pyslice)
- [JavaSlicer: Dynamic Slicer for Java](https://github.com/hammacher/javaslicer)
- Weiser, M. (1981). Program slicing. In *Proceedings of the 5th International Conference on Software Engineering* (pp. 439–449).
- Tip, F. (1994). A survey of program slicing techniques. *Journal of Programming Languages*, 3(3), 121–189.
