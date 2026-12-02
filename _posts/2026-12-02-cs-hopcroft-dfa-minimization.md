---
layout: post
title: "Hopcroft's DFA 최소화 알고리즘 완전 정복: O(n log n) 분할 세련화로 최소 오토마타 구성하기"
date: 2026-12-02
categories: [cs, computer-science]
tags: [hopcroft, DFA, minimization, automata, partition-refinement, Myhill-Nerode, regex, compiler]
---

## 개념 설명

DFA(결정적 유한 오토마타) 최소화는 주어진 DFA와 동일한 언어를 인식하면서 상태 수가 최소인 DFA를 구성하는 문제입니다. 1971년 존 홉크로프트(John Hopcroft)가 O(n |Σ| log n) 알고리즘을 제안했으며, 이는 여전히 이 문제의 가장 효율적인 알고리즘으로 알려져 있습니다.

정규 표현식 엔진, 렉서(lexer) 생성기, 하드웨어 로직 최소화, 형식 검증 등 광범위한 분야에서 사용됩니다.

### Myhill-Nerode 정리

DFA 최소화의 이론적 토대는 **Myhill-Nerode 정리**입니다. 언어 L에 대해 두 문자열 x, y가 **L-동치(L-equivalent)**라는 것은:

```
x ≡_L y  ⟺  ∀z ∈ Σ*, (xz ∈ L ⟺ yz ∈ L)
```

즉, x 뒤에 어떤 문자열을 붙여도 항상 같은 수용/거부 판정이 나오면 x와 y는 동치입니다.

**Myhill-Nerode 정리**: L이 정규 언어일 때, ≡_L의 동치류 개수는 유한하며, 그 개수가 최소 DFA의 상태 수와 정확히 일치합니다.

이를 DFA 상태로 번역하면: 두 상태 p, q가 **구별 불가능(indistinguishable)**하다는 것은 모든 입력 w에 대해 p에서 w를 읽었을 때의 수용 여부와 q에서 w를 읽었을 때의 수용 여부가 같다는 뜻입니다. 구별 불가능한 상태들은 하나로 합칠 수 있습니다.

### 세 가지 주요 알고리즘 비교

| 알고리즘 | 시간 복잡도 | 공간 복잡도 | 방식 |
|---------|-----------|------------|------|
| Table-Filling (Myhill/Moore) | O(n² × \|Σ\|) | O(n²) | 구별 가능한 쌍을 표시 |
| Moore 반복 분할 | O(n² × \|Σ\|) | O(n) | 등가 클래스 반복 세련화 |
| **Hopcroft** | **O(n \|Σ\| log n)** | O(n) | 역방향 분할 세련화 + 소규칙 |

---

## 왜 필요한가

### 정규 표현식 엔진 최적화

Python `re`, `grep`, `awk`는 내부적으로 NFA → DFA 변환 후 DFA 최소화를 수행합니다. 패턴 컴파일 시 최소화된 DFA를 사용하면 매칭 속도가 향상되고 메모리 사용량이 줄어듭니다.

특히 부분집합 구성(subset construction)으로 DFA를 만들 때, 상태 수가 최악 2^N까지 증가할 수 있습니다. 최소화는 이를 최적 크기로 압축합니다.

### 렉서 생성기

Flex, ANTLR 같은 렉서 생성기는 각 토큰 패턴을 DFA로 변환한 뒤 최소화하여 작은 전이 테이블을 생성합니다. 전이 테이블이 작을수록 캐시 효율이 높아집니다.

### 형식 검증 (Model Checking)

소프트웨어/하드웨어 모델을 오토마타로 표현하고 등가 검사(language equivalence)를 수행할 때, 최소 DFA로 변환하면 비교가 O(n) 에 가능합니다 (두 최소 DFA가 동형이면 동일한 언어를 인식).

---

## 알고리즘 상세

### Table-Filling 알고리즘 (O(n²))

```
기저 사례: (p ∈ F, q ∉ F) 또는 (p ∉ F, q ∈ F) → distinguishable(p, q) = true
귀납 사례: ∃a, distinguishable(δ(p,a), δ(q,a)) → distinguishable(p, q) = true
반복: 더 이상 새로운 쌍이 표시되지 않을 때까지
```

### Hopcroft 알고리즘 (O(n |Σ| log n))

**분할 세련화(Partition Refinement)**를 역방향으로 수행합니다.

```
초기 분할: P = {F, Q\F}
작업 큐  : W = {min(F, Q\F)} × Σ

while W ≠ ∅:
  (C, a) = W에서 꺼냄  -- C: 쪼갤 기준 블록 (splitter)
  Reach(C, a) = {q | δ(q, a) ∈ C}  -- a로 C에 도달하는 상태 집합
  
  for each B ∈ P:
    B1 = B ∩ Reach(C, a)
    B2 = B \ Reach(C, a)
    if B1 ≠ ∅ and B2 ≠ ∅:
      P = (P \ {B}) ∪ {B1, B2}
      -- 소규칙(smaller half rule): 더 작은 쪽만 큐에
      W = W ∪ {(min(B1,B2), a') | a' ∈ Σ}
```

**왜 O(n log n)인가?**

각 상태 s는 처음에 하나의 블록에 속합니다. 블록이 쪼개질 때마다 s가 속한 블록의 크기는 최소 반으로 줄어듭니다(작은 쪽에 넣으므로). 따라서 s는 최대 O(log n)번 "쪼개짐"을 경험하고, n개 상태 × |Σ| 심볼 × O(log n) = O(n |Σ| log n)입니다.

---

## 실제 구현 예제

### 예제 1: Table-Filling 알고리즘 (Python)

```python
from collections import defaultdict
from typing import Dict, FrozenSet, List, Set, Tuple

class DFA:
    def __init__(self, num_states: int, alphabet: List[str],
                 delta: Dict[Tuple[int, str], int],
                 start: int, accepting: Set[int]):
        self.n = num_states
        self.alphabet = alphabet
        self.delta = delta
        self.start = start
        self.accepting = accepting


def table_filling_minimize(dfa: DFA) -> Dict[int, int]:
    """
    테이블 채우기 DFA 최소화. O(n² |Σ|) 시간.
    반환값: {old_state: representative_state} 매핑
    """
    n = dfa.n
    # distinguishable[p][q] = True이면 p, q는 구별 가능
    dist = [[False] * n for _ in range(n)]

    # 기저 사례: 한쪽만 수용 상태
    for p in range(n):
        for q in range(p + 1, n):
            if (p in dfa.accepting) != (q in dfa.accepting):
                dist[p][q] = dist[q][p] = True

    # 반복 전파
    changed = True
    while changed:
        changed = False
        for p in range(n):
            for q in range(p + 1, n):
                if dist[p][q]:
                    continue
                for a in dfa.alphabet:
                    r = dfa.delta.get((p, a), p)
                    s = dfa.delta.get((q, a), q)
                    if r != s and dist[min(r, s)][max(r, s)]:
                        dist[p][q] = dist[q][p] = True
                        changed = True
                        break

    # 동치류: Union-Find로 같은 클래스 묶기
    parent = list(range(n))

    def find(x: int) -> int:
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x

    def union(x: int, y: int):
        px, py = find(x), find(y)
        if px != py:
            parent[max(px, py)] = min(px, py)

    for p in range(n):
        for q in range(p + 1, n):
            if not dist[p][q]:
                union(p, q)

    return {i: find(i) for i in range(n)}


# 테스트: (a|b)*abb 패턴의 5-상태 DFA
dfa = DFA(
    num_states=5,
    alphabet=['a', 'b'],
    delta={
        (0, 'a'): 1, (0, 'b'): 0,
        (1, 'a'): 1, (1, 'b'): 2,
        (2, 'a'): 1, (2, 'b'): 3,
        (3, 'a'): 1, (3, 'b'): 0,
        (4, 'a'): 1, (4, 'b'): 0,  # 상태 4는 상태 3과 동치
    },
    start=0,
    accepting={3}
)

rep = table_filling_minimize(dfa)
print("대표 상태 매핑:", rep)
# 상태 4가 상태 3으로 합쳐짐 → 최소화 후 4개 상태

# 최소화된 DFA 재구성
new_states = set(rep.values())
print(f"최소화 전: {dfa.n}개 상태, 최소화 후: {len(new_states)}개 상태")

new_delta = {}
for (src, sym), dst in dfa.delta.items():
    new_src = rep[src]
    new_dst = rep[dst]
    new_delta[(new_src, sym)] = new_dst

new_accepting = {rep[s] for s in dfa.accepting}
print("최소화된 수용 상태:", new_accepting)
print("최소화된 전이:", new_delta)
```

### 예제 2: Hopcroft 알고리즘 (Rust)

```rust
use std::collections::{HashMap, HashSet, VecDeque};

pub struct MinimizedDFA {
    pub num_states: usize,
    pub transitions: HashMap<(usize, char), usize>,
    pub start: usize,
    pub accepting: HashSet<usize>,
}

pub fn hopcroft_minimize(
    num_states: usize,
    alphabet: &[char],
    delta: &HashMap<(usize, char), usize>,
    start: usize,
    accepting: &HashSet<usize>,
) -> MinimizedDFA {
    let non_accepting: HashSet<usize> = (0..num_states)
        .filter(|s| !accepting.contains(s))
        .collect();

    // 초기 분할: {수용 상태, 비수용 상태}
    let mut partition: Vec<HashSet<usize>> = Vec::new();
    if !accepting.is_empty() {
        partition.push(accepting.clone());
    }
    if !non_accepting.is_empty() {
        partition.push(non_accepting.clone());
    }

    // 역방향 전이: state → [(predecessor, symbol)]
    let mut rev: HashMap<usize, Vec<(usize, char)>> = HashMap::new();
    for (&(src, sym), &dst) in delta {
        rev.entry(dst).or_default().push((src, sym));
    }

    // 상태 → 블록 인덱스
    let mut state_block: Vec<usize> = vec![0; num_states];
    for (bi, block) in partition.iter().enumerate() {
        for &s in block {
            state_block[s] = bi;
        }
    }

    // 작업 큐: (block_index, symbol)
    let mut worklist: VecDeque<(usize, char)> = VecDeque::new();
    for a in alphabet {
        // 더 작은 초기 블록을 큐에 추가 (소규칙)
        let smaller_idx = if accepting.len() <= non_accepting.len() { 0 } else { 1 };
        if smaller_idx < partition.len() {
            worklist.push_back((smaller_idx, *a));
        }
    }

    while let Some((split_idx, a)) = worklist.pop_front() {
        if split_idx >= partition.len() {
            continue;
        }
        let splitter = partition[split_idx].clone();

        // splitter로 역방향 도달 가능한 상태 집합 계산
        let mut predecessors: HashSet<usize> = HashSet::new();
        for &s in &splitter {
            if let Some(preds) = rev.get(&s) {
                for &(pred, sym) in preds {
                    if sym == a {
                        predecessors.insert(pred);
                    }
                }
            }
        }

        if predecessors.is_empty() {
            continue;
        }

        // 각 블록을 predecessors로 분할
        let mut splits: Vec<(usize, HashSet<usize>, HashSet<usize>)> = Vec::new();
        for (bi, block) in partition.iter().enumerate() {
            let inter: HashSet<usize> = block.intersection(&predecessors).copied().collect();
            let diff: HashSet<usize> = block.difference(&predecessors).copied().collect();
            if !inter.is_empty() && !diff.is_empty() {
                splits.push((bi, inter, diff));
            }
        }

        for (bi, inter, diff) in splits {
            let new_idx = partition.len();

            // 더 작은 쪽을 새 블록으로, 큰 쪽을 기존 블록에 유지
            let (keep, add) = if inter.len() >= diff.len() {
                (inter, diff)
            } else {
                (diff, inter)
            };

            partition[bi] = keep;
            for &s in &partition[bi] {
                state_block[s] = bi;
            }

            partition.push(add.clone());
            for &s in &add {
                state_block[s] = new_idx;
            }

            // 더 작은 새 블록을 큐에 추가 (소규칙)
            for &sym in alphabet {
                worklist.push_back((new_idx, sym));
            }
        }
    }

    // 최소화된 DFA 구성
    let mut new_delta: HashMap<(usize, char), usize> = HashMap::new();
    for (&(src, sym), &dst) in delta {
        new_delta.insert((state_block[src], sym), state_block[dst]);
    }

    let new_accepting: HashSet<usize> = accepting
        .iter()
        .map(|&s| state_block[s])
        .collect();

    MinimizedDFA {
        num_states: partition.len(),
        transitions: new_delta,
        start: state_block[start],
        accepting: new_accepting,
    }
}

fn main() {
    // (a|b)*abb 패턴 DFA (5개 상태)
    let alphabet = vec!['a', 'b'];
    let accepting: HashSet<usize> = [3].into();
    let delta: HashMap<(usize, char), usize> = [
        ((0, 'a'), 1), ((0, 'b'), 0),
        ((1, 'a'), 1), ((1, 'b'), 2),
        ((2, 'a'), 1), ((2, 'b'), 3),
        ((3, 'a'), 1), ((3, 'b'), 0),
        ((4, 'a'), 1), ((4, 'b'), 0), // 상태 4는 상태 3과 동치
    ].into();

    let minimized = hopcroft_minimize(5, &alphabet, &delta, 0, &accepting);
    println!("원본 상태 수: 5");
    println!("최소화 후 상태 수: {}", minimized.num_states);
    println!("시작 상태: {}", minimized.start);
    println!("수용 상태: {:?}", minimized.accepting);
}
```

---

## Hopcroft 알고리즘 수행 과정 추적

다음 DFA를 예시로 단계별로 추적합니다: **a로 끝나는 문자열** `(a|b)*a`

```
상태: {0, 1, 2}
전이: δ(0,a)=1, δ(0,b)=2, δ(1,a)=1, δ(1,b)=2, δ(2,a)=1, δ(2,b)=2
수용: {1}
```

| 단계 | 현재 분할 | 처리 | 결과 |
|------|---------|------|------|
| 초기 | `{1}, {0,2}` | — | W = `{({1},a), ({1},b)}` |
| 1 | `{1}, {0,2}` | splitter={1}, a | Reach={0,1,2} → {1}∩{0,2}=∅, 쪼갬 없음 |
| 2 | `{1}, {0,2}` | splitter={1}, b | Reach=∅ → 쪼갬 없음 |
| 종료 | `{1}, {0,2}` | — | 상태 0과 2가 동치 → 2상태 최소 DFA |

최소화 결과: 상태 `{A={1}, B={0,2}}`로 구성된 2-상태 DFA.

---

## 주의사항과 팁

**1. 접근 불가능한 상태 먼저 제거하세요**

최소화 전 BFS/DFS로 도달 불가능한 상태(unreachable states)를 먼저 제거하세요. 그렇지 않으면 알고리즘이 올바르지 않은 결과를 낼 수 있습니다.

```python
def remove_unreachable(dfa: DFA) -> DFA:
    from collections import deque
    reachable = set()
    queue = deque([dfa.start])
    while queue:
        s = queue.popleft()
        if s in reachable:
            continue
        reachable.add(s)
        for a in dfa.alphabet:
            t = dfa.delta.get((s, a))
            if t is not None and t not in reachable:
                queue.append(t)
    # reachable 상태만 유지하여 새 DFA 반환
    ...
```

**2. 완전 DFA가 필요합니다**

모든 상태에서 모든 알파벳 심볼에 대한 전이가 정의되어야 합니다. 없는 전이는 거부 싱크 상태(dead state)로 연결하세요.

**3. 큰 알파벳에서의 최적화**

알파벳이 큰 경우(예: 유니코드 128k 코드포인트) O(n |Σ| log n)의 |Σ| 항이 지배적이 됩니다. 전이 함수를 구간(character range)으로 압축하여 처리하면 실질적 |Σ|를 줄일 수 있습니다.

**4. NFA 최소화는 PSPACE-완전입니다**

DFA 최소화는 효율적이지만, NFA의 최소화(가장 작은 NFA 찾기)는 PSPACE-완전 문제입니다. 따라서 NFA → DFA → 최소 DFA 경로가 실용적입니다.

**5. 두 DFA의 등가 검사에 활용하세요**

두 DFA가 같은 언어를 인식하는지 검사할 때, 각각 최소화한 뒤 동형(isomorphic)인지 비교하면 O(n)에 가능합니다. 이는 컴파일러 최적화의 등가 변환 검증에 활용됩니다.

---

## 참고 자료

- [Wikipedia: DFA minimization](https://en.wikipedia.org/wiki/DFA_minimization)
- [Knuutila (2001). Re-describing an algorithm by Hopcroft (CMU)](https://www.cs.cmu.edu/~cdm/resources/Knuutila2001.pdf)
- [Algorithm Wiki: Hopcroft's algorithm (CSAIL MIT)](https://algorithm-wiki.csail.mit.edu/wiki/Hopcroft%27s_algorithm_(DFA_Minimization_DFA_Minimization))
- [UC Davis 강의자료: DFA Minimization](https://www.cs.ucdavis.edu/~rogaway/classes/120/winter12/minimization.pdf)
