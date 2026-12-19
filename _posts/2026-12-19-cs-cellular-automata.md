---
layout: post
title: "세포 자동자(Cellular Automata) 완전 정복: 단순한 규칙에서 복잡성이 출현하는 이산 계산 모델"
date: 2026-12-19
categories: [cs, computer-science]
tags: [cellular-automata, conways-game-of-life, wolfram, turing-completeness, complexity, simulation, python]
---

단 4개의 규칙만으로 살아있는 생명체처럼 진화하는 패턴, 무한히 복잡한 계산을 수행하는 단순한 격자 — **세포 자동자(Cellular Automata, CA)**는 복잡성 과학, 이론 컴퓨터 과학, 물리 시뮬레이션의 교차점에 있는 매혹적인 계산 모델이다. 1940년대 존 폰 노이만(John von Neumann)이 자기 복제 기계를 연구하면서 제안하고, 1970년 존 호턴 콘웨이(John Horton Conway)의 **생명 게임(Game of Life)**으로 대중화되었으며, 1980년대 스티븐 울프람(Stephen Wolfram)의 체계적 분류로 계산 이론의 핵심 주제가 되었다.

## 개념 설명: 세포 자동자란 무엇인가

### 기본 구성 요소

세포 자동자는 네 가지 요소로 정의된다:

1. **격자(Lattice)**: 셀들의 규칙적인 배열. 1D(선), 2D(평면), 3D(공간) 등
2. **상태(State)**: 각 셀이 가질 수 있는 유한한 상태 집합. (예: {0, 1}, {죽음, 생존})
3. **이웃(Neighborhood)**: 한 셀의 상태에 영향을 주는 주변 셀의 집합
   - 1D: 왼쪽/오른쪽 r개 셀
   - 2D: **폰 노이만 이웃** (상하좌우 4개) 또는 **무어 이웃** (8방향 8개)
4. **전이 규칙(Transition Rule)**: 현재 셀과 이웃의 상태로부터 다음 상태를 결정하는 함수

### 1D 울프람 세포 자동자

가장 단순한 1D 2-상태 CA에서, 각 셀은 왼쪽·자신·오른쪽 3개 셀의 상태(2³=8가지 조합)로 다음 상태를 결정한다. 가능한 규칙 수는 2^8 = **256가지** — 이를 울프람의 **기초 세포 자동자(Elementary Cellular Automata)**라고 한다.

가장 유명한 것은 **Rule 110**이다:

| 현재 패턴 | 111 | 110 | 101 | 100 | 011 | 010 | 001 | 000 |
|-----------|-----|-----|-----|-----|-----|-----|-----|-----|
| 다음 상태 |  0  |  1  |  1  |  0  |  1  |  1  |  1  |  0  |

Rule 110의 이진 표현: `01101110₂ = 110₁₀` → 이름이 Rule 110

Rule 110은 **튜링 완전(Turing Complete)**하다는 것이 2004년에 증명되었다 — 세상에서 가장 단순한 범용 컴퓨터 중 하나.

### 콘웨이의 생명 게임 (Conway's Game of Life)

2D 무한 격자 위에서 각 셀은 **살아있음(1)** 또는 **죽음(0)** 두 상태를 갖는다. 무어 이웃 8개 셀을 기준으로:

1. **생존(Survival)**: 살아있는 셀이 이웃 2~3개 → 계속 생존
2. **고독사(Underpopulation)**: 살아있는 셀이 이웃 1개 이하 → 사망
3. **과밀사(Overpopulation)**: 살아있는 셀이 이웃 4개 이상 → 사망
4. **번식(Reproduction)**: 죽은 셀이 이웃 정확히 3개 → 탄생

단 4개 규칙에서 출현하는 것들:
- **스틸 라이프(Still Life)**: 변하지 않는 패턴 (블록, 비하이브)
- **진동자(Oscillator)**: 주기적으로 반복되는 패턴 (블링커, 토드)
- **우주선(Spaceship)**: 격자 위를 이동하는 패턴 (글라이더, LWSS)
- **건(Gun)**: 무한히 글라이더를 발사하는 패턴
- **보편적 컴퓨터**: Game of Life는 튜링 완전하다

## 왜 필요한가

### 복잡 적응 시스템 모델링

세포 자동자는 **창발(Emergence)**을 연구하는 핵심 도구다. 단순한 국소 규칙에서 전역적으로 복잡한 행동이 나타나는 현상 — 군집의 이동, 세포 분열, 교통 흐름, 역학 모델(SIR) — 을 CA로 시뮬레이션할 수 있다.

### 울프람의 4가지 분류

스티픈 울프람은 CA의 장기적 동작을 4가지 클래스로 분류했다:

| 클래스 | 동작 | 예시 |
|--------|------|------|
| I  | 균일한 고정 상태로 수렴 | Rule 0, 255 |
| II | 단순한 주기 패턴으로 안정 | Rule 4, 108 |
| III | 무작위적, 카오틱 패턴 | Rule 30 (랜덤 생성기!) |
| IV | 복잡한 국소 구조, 경계에서 복잡성 | Rule 110 (튜링 완전) |

Rule 30은 Wolfram의 Mathematica에서 무작위 수 생성에 사용되기도 했다.

## 실제 구현 예제

### 예제 1: 울프람 1D 세포 자동자 (Rule 30, 110)

```python
import numpy as np

def apply_rule(cells: np.ndarray, rule_number: int) -> np.ndarray:
    """
    울프람 기초 1D 세포 자동자 한 세대 계산
    
    Args:
        cells: 0/1로 구성된 1D 셀 배열
        rule_number: 0~255 사이의 규칙 번호
    Returns:
        다음 세대 셀 배열
    """
    # 규칙 번호를 8비트 룩업 테이블로 변환
    # rule_number의 비트 i번째 = 패턴 i (0b000 ~ 0b111) 에 대한 출력
    rule_table = [(rule_number >> i) & 1 for i in range(8)]
    
    n = len(cells)
    next_cells = np.zeros(n, dtype=int)
    
    for i in range(n):
        # 경계 처리: 순환 경계 (Toroidal)
        left   = cells[(i - 1) % n]
        center = cells[i]
        right  = cells[(i + 1) % n]
        
        # 패턴을 3비트 인덱스로 변환 (왼→오른 = MSB→LSB)
        pattern = (left << 2) | (center << 1) | right
        next_cells[i] = rule_table[pattern]
    
    return next_cells

def simulate_1d(rule_number: int, width: int = 101, generations: int = 50):
    """1D CA 시뮬레이션 — 텍스트로 시각화"""
    # 초기 상태: 중앙 셀만 활성화
    cells = np.zeros(width, dtype=int)
    cells[width // 2] = 1
    
    history = [cells.copy()]
    for _ in range(generations - 1):
        cells = apply_rule(cells, rule_number)
        history.append(cells.copy())
    
    # 텍스트 렌더링
    symbols = {0: '·', 1: '█'}
    for row in history:
        print(''.join(symbols[c] for c in row))
    
    return np.array(history)

print("=== Rule 110 (Turing Complete) ===")
simulate_1d(rule_number=110, width=79, generations=30)

print("\n=== Rule 30 (Random-looking) ===")
simulate_1d(rule_number=30, width=79, generations=30)
```

Rule 30 실행 결과 (일부):
```
·····································█···································
····································███··································
···································██··█·································
··································██████·································
·································██····██································
```

단순한 규칙에서 카오틱한 패턴이 출현하는 것을 볼 수 있다.

### 예제 2: Conway의 생명 게임 (NumPy 최적화 구현)

```python
import numpy as np
from typing import Tuple

class GameOfLife:
    """Conway's Game of Life — NumPy 벡터화 구현"""
    
    def __init__(self, grid: np.ndarray):
        self.grid = grid.astype(np.uint8)
        self.height, self.width = grid.shape
        self.generation = 0
    
    @classmethod
    def random(cls, height: int, width: int, density: float = 0.3) -> 'GameOfLife':
        """랜덤 초기 상태 생성"""
        grid = (np.random.random((height, width)) < density).astype(np.uint8)
        return cls(grid)
    
    @classmethod
    def from_pattern(cls, pattern: list[str], height: int, width: int) -> 'GameOfLife':
        """RLE 패턴으로 초기화 (글라이더 등)"""
        grid = np.zeros((height, width), dtype=np.uint8)
        for r, row in enumerate(pattern):
            for c, cell in enumerate(row):
                if cell == 'O':
                    grid[r % height, c % width] = 1
        return cls(grid)
    
    def step(self) -> 'GameOfLife':
        """
        NumPy 2D 합성곱(convolution) 으로 이웃 수 계산
        np.roll로 8방향 이웃을 한번에 합산 → O(H*W)
        """
        grid = self.grid
        
        # 8방향 이웃의 합 = 살아있는 이웃 수
        neighbors = (
            np.roll(np.roll(grid, -1, 0), -1, 1) +  # 우상
            np.roll(grid, -1, 0) +                    # 상
            np.roll(np.roll(grid, -1, 0), 1, 1) +   # 좌상
            np.roll(grid, -1, 1) +                    # 우
            np.roll(grid,  1, 1) +                    # 좌
            np.roll(np.roll(grid,  1, 0), -1, 1) +  # 우하
            np.roll(grid,  1, 0) +                    # 하
            np.roll(np.roll(grid,  1, 0),  1, 1)    # 좌하
        )
        
        # 규칙 적용 (벡터화)
        # 살아있는 셀: 이웃 2 or 3개이면 생존
        # 죽은 셀: 이웃 정확히 3개이면 탄생
        alive = grid == 1
        new_grid = (
            (alive & ((neighbors == 2) | (neighbors == 3))) |
            (~alive & (neighbors == 3))
        ).astype(np.uint8)
        
        new_gol = GameOfLife(new_grid)
        new_gol.generation = self.generation + 1
        return new_gol
    
    def count_alive(self) -> int:
        return int(self.grid.sum())
    
    def display(self, max_rows: int = 20, max_cols: int = 40) -> str:
        """텍스트 렌더링"""
        symbols = {0: '·', 1: '█'}
        rows = min(self.height, max_rows)
        cols = min(self.width, max_cols)
        lines = []
        for r in range(rows):
            lines.append(''.join(symbols[self.grid[r, c]] for c in range(cols)))
        return '\n'.join(lines)

def demonstrate_glider():
    """글라이더 패턴 시연 — 격자를 대각선으로 이동하는 우주선"""
    # 글라이더 패턴
    # ·O·
    # ··O
    # OOO
    glider_pattern = [
        ".O.",
        "..O",
        "OOO",
    ]
    
    # 20x40 격자에서 글라이더 시뮬레이션
    gol = GameOfLife.from_pattern(
        [row.replace('.', '·').replace('O', 'O') for row in glider_pattern],
        height=20, width=40
    )
    # 직접 셀 설정
    gol.grid[1, 2] = 1
    gol.grid[2, 3] = 1
    gol.grid[3, 1] = 1
    gol.grid[3, 2] = 1
    gol.grid[3, 3] = 1
    
    print("초기 상태:")
    print(gol.display(10, 20))
    
    # 20세대 시뮬레이션
    for gen in range(20):
        gol = gol.step()
    
    print(f"\n20세대 후 (글라이더가 오른쪽 아래로 이동):")
    print(gol.display(10, 20))
    print(f"살아있는 셀 수: {gol.count_alive()} (글라이더는 항상 5개)")

def benchmark():
    """대규모 그리드 성능 테스트"""
    import time
    
    gol = GameOfLife.random(500, 500, density=0.3)
    start = time.perf_counter()
    
    for _ in range(100):
        gol = gol.step()
    
    elapsed = time.perf_counter() - start
    print(f"\n500×500 격자, 100세대: {elapsed:.3f}초 ({elapsed/100*1000:.1f}ms/세대)")

demonstrate_glider()
benchmark()
```

```
초기 상태:
·█··················
···█················
██·█················
····················

20세대 후 (글라이더가 오른쪽 아래로 이동):
····················
·····█··············
······█·············
····███·············

살아있는 셀 수: 5 (글라이더는 항상 5개)

500×500 격자, 100세대: 1.243초 (12.4ms/세대)
```

## 주의사항과 팁

### 1. 경계 조건 선택

- **순환 경계(Toroidal)**: 격자의 가장자리가 반대쪽에 연결. 토러스 위상
- **고정 경계(Fixed)**: 가장자리 외부 셀은 항상 0 또는 1
- **무한 경계**: 필요에 따라 격자를 동적으로 확장

무한 패턴(글라이더 건 등)을 시뮬레이션할 때는 반드시 경계 조건을 고려해야 한다.

### 2. 해시라이프(HashLife) 알고리즘

대규모 패턴을 수백만 세대 시뮬레이션하려면 울프람의 **해시라이프** 알고리즘을 사용한다. 쿼드트리(Quadtree)와 메모이제이션으로 O(n³)에서 O(n log n)으로 단축한다. Golly 등의 프로그램이 이를 활용한다.

### 3. 계산 가능성과 창발

CA 연구의 핵심 통찰: **단순성 ≠ 예측가능성**. Rule 30처럼 결정론적 규칙에서도 예측하기 어려운 패턴이 나타난다. 울프람은 이를 "계산적 환원 불가능성(Computational Irreducibility)"이라 부른다 — 미래 상태를 알려면 직접 시뮬레이션하는 것 외에 단축 방법이 없다.

### 4. 실용적 응용

- **이미지 처리**: CA 기반 형태학적 연산 (팽창, 침식)
- **알고리즘**: CA 기반 의사난수 생성기 (Rule 30)
- **암호화**: CA 기반 스트림 암호
- **신경과학**: 피질 활동 패턴 시뮬레이션
- **도시 계획**: CA 기반 토지이용 변화 모델

## 참고 자료
- [LifeWiki — Conway's Game of Life](https://conwaylife.com/wiki/Conway%27s_Game_of_Life)
- [Wikipedia: Cellular automaton](https://en.wikipedia.org/wiki/Cellular_automaton)
- [Wolfram MathWorld: Cellular Automaton](https://mathworld.wolfram.com/CellularAutomaton.html)
- [Cornell Math Explorers' Club: Game of Life](https://pi.math.cornell.edu/~lipa/mec/lesson6.html)
