---
layout: post
title: "Rope 자료구조 완전 정복: 텍스트 에디터가 수백 MB 파일을 자유자재로 편집하는 비밀"
date: 2027-01-02
categories: [cs, computer-science]
tags: [rope, data-structure, text-editor, binary-tree, string, algorithm]
---

텍스트 에디터에서 수백 MB짜리 로그 파일 중간에 한 글자를 삽입할 때, 단순한 배열 기반 문자열이라면 뒤의 모든 바이트를 한 칸씩 밀어야 합니다. 이 O(n) 비용을 피하기 위해 고안된 것이 **Rope 자료구조**입니다. VS Code, Neovim, Xi Editor, Zed 등 현대 에디터의 핵심 엔진을 이해하려면 Rope를 알아야 합니다.

## 1. 개념 설명

**Rope**는 긴 문자열을 효율적으로 표현하기 위한 이진 트리 기반 자료구조입니다. 1995년 Hans-J. Boehm, Russ Atkinson, Michael Plass가 제안했으며, 밧줄(rope)처럼 여러 짧은 문자열 조각을 엮어 하나의 긴 문자열을 표현한다는 아이디어에서 이름이 붙었습니다.

### 구조

- **리프 노드**: 실제 문자열 조각(청크)을 저장합니다. 보통 4~64 바이트 크기의 소문자열입니다.
- **내부 노드**: 왼쪽 서브트리에 있는 문자열의 총 길이(`weight`)를 저장합니다. 자체적으로 문자열을 저장하지 않습니다.
- **전체 문자열**: 리프를 왼쪽에서 오른쪽으로 인오더(in-order) 순회하면 원래 문자열이 복원됩니다.

```
         [weight=11]
        /            \
   [weight=6]      "world!"
  /           \
"Hello, "    "CS "
```

위 트리는 `"Hello, CS world!"`를 표현합니다.

### 핵심 연산의 시간 복잡도

| 연산 | 배열 기반 문자열 | Rope |
|------|----------------|------|
| 인덱스 접근 `charAt(i)` | O(1) | O(log n) |
| 연결 `concat(s1, s2)` | O(n) | O(1) |
| 분할 `split(i)` | O(n) | O(log n) |
| 삽입 `insert(i, s)` | O(n) | O(log n) |
| 삭제 `delete(i, j)` | O(n) | O(log n) |
| 전체 순회 | O(n) | O(n) |

---

## 2. 왜 필요한가

### 문제: 단순 배열 문자열의 한계

배열 기반 문자열(예: C의 `char[]`, Java의 `String`, Python의 `str`)은 연속 메모리에 문자를 저장합니다. 이 구조는:

- **조회는 빠름**: `s[i]`는 O(1)
- **삽입/삭제는 느림**: `s[0]`에 삽입하면 전체 n 글자를 뒤로 밀어야 함
- **메모리 낭비**: 수정할 때마다 전체를 복사하거나 여분 공간 확보 필요

100MB 파일 첫 줄에 타이핑할 때마다 O(n) 복사가 발생하면 에디터는 버벅거릴 수밖에 없습니다.

### Gap Buffer와의 비교

많은 에디터(Emacs)는 **Gap Buffer**를 사용합니다. 커서 주변에 빈 공간(gap)을 두어 삽입/삭제를 O(1)로 처리하지만, 커서 이동 시 gap을 옮겨야 해서 멀리 점프할 때 O(n)이 됩니다. Rope는 이 문제를 O(log n)으로 해결합니다.

### Rope의 장점

1. **O(log n) 삽입/삭제**: 어느 위치든 동일한 성능
2. **O(1) 연결**: 두 Rope를 연결할 때 새 루트 노드 하나만 생성
3. **영속성(Persistence)**: 불변 노드를 공유하면 과거 버전을 O(log n) 공간으로 유지 → 무제한 Undo 구현 가능
4. **적은 메모리 복사**: 대형 파일 편집 시 연속 메모리 불필요

---

## 3. 실제 구현 예제

### 예제 1: Python으로 구현하는 기본 Rope

```python
from __future__ import annotations
from dataclasses import dataclass, field
from typing import Optional

CHUNK_SIZE = 8  # 청크 최대 크기

@dataclass
class RopeNode:
    left: Optional[RopeNode] = None
    right: Optional[RopeNode] = None
    chunk: str = ""          # 리프 노드에만 존재
    weight: int = 0          # 왼쪽 서브트리 길이 (리프는 chunk 길이)

    @property
    def is_leaf(self) -> bool:
        return self.left is None and self.right is None

    @property
    def length(self) -> int:
        if self.is_leaf:
            return len(self.chunk)
        right_len = self.right.length if self.right else 0
        return self.weight + right_len


def build(s: str) -> RopeNode:
    """문자열로 Rope 생성"""
    if len(s) <= CHUNK_SIZE:
        return RopeNode(chunk=s, weight=len(s))
    mid = len(s) // 2
    left = build(s[:mid])
    right = build(s[mid:])
    return RopeNode(left=left, right=right, weight=left.length)


def index(node: RopeNode, i: int) -> str:
    """i번째 문자 O(log n) 조회"""
    if node.is_leaf:
        return node.chunk[i]
    if i < node.weight:
        return index(node.left, i)
    else:
        return index(node.right, i - node.weight)


def collect(node: RopeNode) -> str:
    """전체 문자열 복원 (O(n))"""
    if node.is_leaf:
        return node.chunk
    left_str = collect(node.left) if node.left else ""
    right_str = collect(node.right) if node.right else ""
    return left_str + right_str


def concat(left: RopeNode, right: RopeNode) -> RopeNode:
    """두 Rope 연결 O(1)"""
    return RopeNode(left=left, right=right, weight=left.length)


def split(node: RopeNode, i: int) -> tuple[RopeNode, RopeNode]:
    """인덱스 i를 기준으로 분할 O(log n)"""
    if node.is_leaf:
        return (
            RopeNode(chunk=node.chunk[:i], weight=i),
            RopeNode(chunk=node.chunk[i:], weight=len(node.chunk) - i),
        )
    if i < node.weight:
        ll, lr = split(node.left, i)
        new_right = concat(lr, node.right) if node.right else lr
        return ll, new_right
    elif i > node.weight:
        rl, rr = split(node.right, i - node.weight)
        new_left = concat(node.left, rl) if node.left else rl
        return new_left, rr
    else:
        return node.left or RopeNode(chunk=""), node.right or RopeNode(chunk="")


def insert(node: RopeNode, i: int, s: str) -> RopeNode:
    """인덱스 i에 문자열 s 삽입 O(log n)"""
    left, right = split(node, i)
    return concat(concat(left, build(s)), right)


def delete(node: RopeNode, start: int, end: int) -> RopeNode:
    """[start, end) 범위 삭제 O(log n)"""
    left, rest = split(node, start)
    _, right = split(rest, end - start)
    return concat(left, right)


# ─── 동작 확인 ───────────────────────────────────────────────
if __name__ == "__main__":
    rope = build("Hello, World!")
    print(collect(rope))             # Hello, World!
    print(index(rope, 7))            # W

    rope = insert(rope, 7, "CS ")
    print(collect(rope))             # Hello, CS World!

    rope = delete(rope, 7, 10)
    print(collect(rope))             # Hello, World!
```

### 예제 2: Rust의 ropey 크레이트를 활용한 실전 예제

Rust의 `ropey` 크레이트는 Unicode-aware Rope 구현체로, 실제 텍스트 에디터 수준의 성능을 제공합니다.

```rust
// Cargo.toml에 ropey = "1.6" 추가 필요
use ropey::Rope;

fn main() {
    // ─── 생성 ───────────────────────────────────────────────
    let mut rope = Rope::from_str("Hello, World!\nSecond line.\nThird line.");
    println!("길이(chars): {}", rope.len_chars());    // 37
    println!("줄 수: {}", rope.len_lines());           // 3

    // ─── 인덱스 접근 O(log n) ─────────────────────────────
    let ch = rope.char(7);
    println!("7번째 문자: {}", ch);   // W

    // ─── 삽입 O(log n) ────────────────────────────────────
    rope.insert(7, "CS ");
    println!("삽입 후: {}", rope.slice(..20).to_string()); // Hello, CS World!

    // ─── 삭제 O(log n) ────────────────────────────────────
    rope.remove(7..10);
    println!("삭제 후: {}", rope.slice(..14).to_string()); // Hello, World!

    // ─── 줄 기반 접근 ─────────────────────────────────────
    let line0 = rope.line(0);
    println!("첫 번째 줄: {}", line0); // Hello, World!

    // ─── 저렴한 클론 (Arc 기반 공유) O(1) ────────────────
    let snapshot = rope.clone(); // O(1) — 불변 노드 공유
    rope.insert(0, "[MODIFIED] ");
    println!("원본 스냅샷: {}", snapshot.slice(..14));    // Hello, World!
    println!("수정본:     {}", rope.slice(..21));         // [MODIFIED] Hello,

    // ─── 바이트↔문자↔줄 인덱스 변환 ──────────────────────
    let char_idx = rope.line_to_char(1); // 2번째 줄 시작 문자 인덱스
    println!("2번째 줄 시작 char index: {}", char_idx);
}
```

`ropey`의 핵심은 `Arc` 기반 불변 노드 공유입니다. `clone()`이 O(1)이기 때문에 백그라운드 스레드에서 파일을 저장하는 동안 사용자는 계속 편집할 수 있습니다.

---

## 4. 주의사항과 팁

### 1. 인덱스 접근은 O(log n)

배열 문자열의 O(1) 랜덤 접근을 기대하다가 성능 문제를 겪는 경우가 많습니다. 특히 루프 안에서 `charAt(i)` 를 반복 호출하면 O(n log n)이 되므로, 순차 처리가 필요하면 이터레이터를 사용하세요.

```python
# 나쁜 예: O(n log n)
text = collect(rope)
for i in range(rope.length):
    print(index(rope, i))  # 매번 O(log n)

# 좋은 예: O(n)
for ch in collect(rope):
    print(ch)
```

### 2. 트리 불균형 주의

Rope는 연산을 거듭할수록 트리가 불균형해질 수 있습니다. Fibonacci 트리 기준으로 깊이가 1.44 log₂(n)을 넘으면 재균형(rebalancing)이 필요합니다. `ropey` 같은 성숙한 구현체는 내부적으로 B-트리 유사 구조로 이를 자동 관리합니다.

### 3. 작은 파일에는 과잉

1MB 이하의 파일이라면 간단한 배열이나 Gap Buffer가 구현 복잡성 대비 더 나은 선택일 수 있습니다. Rope는 수십 MB 이상의 대형 파일, 또는 협업 편집처럼 잦은 삽입/삭제가 있는 환경에서 真价値를 발휘합니다.

### 4. 영속 Rope로 Undo 스택 구현

불변 노드를 공유하기 때문에, 편집 히스토리를 Rope 스냅샷의 배열로 관리하면 O(log n) 공간으로 Undo/Redo를 구현할 수 있습니다.

```python
history: list[RopeNode] = []

def edit_with_undo(rope: RopeNode, i: int, s: str) -> RopeNode:
    history.append(rope)   # 이전 버전 저장 (노드 공유로 O(1))
    return insert(rope, i, s)

def undo(rope: RopeNode) -> RopeNode:
    return history.pop() if history else rope
```

### 5. 다른 언어 생태계의 Rope 구현

| 언어 | 라이브러리 | 특징 |
|------|-----------|------|
| Rust | `ropey` | Unicode-aware, B-tree 기반 |
| JavaScript | `@codemirror/state` | CodeMirror 6 내장 |
| C++ | SGI Rope (STL 확장) | 최초 상용 구현 |
| Go | `github.com/object88/rope` | 단순 구현 |

Rope는 단순한 자료구조를 넘어, 불변성·영속성·병렬 처리 친화성이라는 함수형 프로그래밍의 핵심 아이디어를 텍스트 편집이라는 실용적 문제에 접목한 걸작입니다. 에디터를 만들거나 대용량 텍스트 처리 시스템을 설계한다면 Rope는 필수 도구입니다.

## 참고 자료
- [Ropes: an Alternative to Strings (Boehm et al., 1995)](https://www.cs.tufts.edu/comp/150FP/archive/hans-boehm/ropes.pdf)
- [Rope (data structure) - Wikipedia](https://en.wikipedia.org/wiki/Rope_(data_structure))
- [ropey - Rust crate documentation](https://docs.rs/ropey/latest/ropey/)
- [Ropes: Twining Together Strings for Editors - Good Math, Bad Math](https://scienceblogs.com/goodmath/2009/01/26/ropes-twining-together-strings)
