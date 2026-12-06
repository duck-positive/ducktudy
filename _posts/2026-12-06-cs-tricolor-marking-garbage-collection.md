---
layout: post
title: "삼색 마킹 가비지 컬렉션 완전 정복: 증분·병행 GC 알고리즘의 수학적 토대"
date: 2026-12-06
categories: [cs, computer-science]
tags: [garbage-collection, tricolor-marking, incremental-gc, concurrent-gc, write-barrier, dijkstra, gc-algorithm]
---

## 개요

현대 가비지 컬렉터(G1GC, ZGC, Shenandoah, Go GC, V8 Orinoco, CPython GC)는 모두 **삼색 마킹(Tricolor Marking)** 알고리즘의 직계 후손이다. 1978년 다익스트라(Dijkstra) 등이 "On-the-Fly Garbage Collection" 논문에서 제안한 이 알고리즘은, Stop-The-World 없이(혹은 최소화하면서) GC를 수행하기 위한 이론적 토대를 제공했다.

이 아티클에서는 삼색 마킹의 수학적 불변식부터, 뮤테이터(프로그램)와 콜렉터가 동시에 실행될 때 발생하는 문제와 해법(쓰기 장벽, 스냅숏 기법)을 Python과 의사코드로 구현하면서 완전히 분해한다.

---

## 기본 개념: 객체 그래프와 가비지

GC의 목표는 **도달 가능하지 않은(unreachable) 객체**를 찾아 메모리를 회수하는 것이다. 힙(heap)의 모든 객체는 방향 그래프를 형성한다:
- **노드**: 개별 객체
- **엣지**: 참조(포인터)
- **루트(root)**: 스택, 전역 변수, 레지스터 등에서 직접 참조되는 객체

루트에서 도달 가능한 모든 객체가 살아있고(live), 나머지는 가비지(garbage)다.

---

## 삼색 마킹의 세 가지 색상

삼색 마킹은 모든 객체를 세 가지 상태로 분류한다:

| 색상 | 의미 |
|------|------|
| **흰색(White)** | 아직 방문하지 않은 객체. GC 종료 후 흰색 = 가비지 |
| **회색(Gray)** | 방문했지만 자식을 아직 처리하지 않은 객체. 처리 대기 큐 |
| **검은색(Black)** | 방문했고 모든 자식도 처리 완료한 객체. 살아있음 확정 |

### 알고리즘 단계

```
초기화:
  - 모든 객체를 흰색으로 설정
  - 루트에서 직접 참조되는 객체를 회색으로 설정 (루트 스캔)

반복 (회색 집합이 비어 있을 때까지):
  - 임의의 회색 객체 O를 선택
  - O의 모든 흰색 자식을 회색으로 변경 (그레이 스캐닝)
  - O를 검은색으로 변경

종료:
  - 흰색 객체 = 가비지 → 메모리 회수
  - 검은색 객체 = 살아있는 객체 → 보존
```

이 알고리즘의 **불변식(invariant)**: _어떤 검은 객체도 흰색 객체를 직접 가리키지 않는다_. 이 불변식이 유지되는 한 알고리즘은 올바르게 종료된다.

---

## Stop-The-World GC 구현

먼저 뮤테이터를 완전히 멈추는 단순한 버전을 Python으로 구현한다.

```python
from dataclasses import dataclass, field
from typing import Dict, Set, List, Optional
from enum import Enum
from collections import deque

class Color(Enum):
    WHITE = "white"
    GRAY  = "gray"
    BLACK = "black"

@dataclass
class GCObject:
    id: int
    children: List['GCObject'] = field(default_factory=list)
    color: Color = Color.WHITE
    data: object = None

class TricolorGC:
    """Stop-The-World 삼색 마킹 GC"""

    def __init__(self):
        self.heap: Dict[int, GCObject] = {}
        self.roots: Set[int] = set()
        self.gray_queue: deque = deque()
        self._next_id = 0

    def allocate(self, data=None) -> GCObject:
        obj = GCObject(id=self._next_id, data=data)
        self.heap[self._next_id] = obj
        self._next_id += 1
        return obj

    def add_root(self, obj: GCObject):
        self.roots.add(obj.id)

    def collect(self) -> int:
        """Stop-The-World GC 실행. 회수한 객체 수 반환."""
        # 1단계: 초기화 — 모든 객체 흰색
        for obj in self.heap.values():
            obj.color = Color.WHITE

        # 2단계: 루트 스캔 — 루트를 회색으로
        self.gray_queue.clear()
        for root_id in self.roots:
            if root_id in self.heap:
                obj = self.heap[root_id]
                obj.color = Color.GRAY
                self.gray_queue.append(obj)

        # 3단계: 마킹 단계 — 회색 큐 처리
        while self.gray_queue:
            obj = self.gray_queue.popleft()
            # 자식을 회색으로
            for child in obj.children:
                if child.color == Color.WHITE:
                    child.color = Color.GRAY
                    self.gray_queue.append(child)
            # 자신은 검은색으로
            obj.color = Color.BLACK

        # 4단계: 스위핑 — 흰색 객체(가비지) 회수
        garbage_ids = [
            oid for oid, obj in self.heap.items()
            if obj.color == Color.WHITE
        ]
        for oid in garbage_ids:
            del self.heap[oid]

        return len(garbage_ids)


# --- 사용 예 ---
gc = TricolorGC()

# 객체 그래프 생성
a = gc.allocate("A")  # 루트
b = gc.allocate("B")
c = gc.allocate("C")
d = gc.allocate("D")  # 가비지 (루트에서 도달 불가)

a.children = [b, c]
b.children = [c]  # 사이클 아님, c를 공유

gc.add_root(a)

collected = gc.collect()
print(f"회수된 객체 수: {collected}")  # 1 (d만 가비지)
print(f"살아있는 객체: {list(gc.heap.keys())}")  # [0, 1, 2] (a, b, c)
```

---

## 병행 GC의 문제: 불변식 위반

Stop-The-World GC는 모든 프로그램을 멈추므로 레이턴시가 증가한다(자바 `Full GC` 의 "세계 중단"). 이를 해결하기 위해 뮤테이터(프로그램)와 콜렉터를 **동시에** 실행하면 치명적인 문제가 발생한다.

### 위반 시나리오

```
초기 상태:
  A(검은) → B(회색) → C(흰색)

GC가 B를 처리하기 직전, 뮤테이터가:
  1. A.ref = C    (A에서 C로 새 포인터 생성)
  2. B.ref = None (B에서 C로의 포인터 삭제)

결과:
  A(검은) → C(흰색)   ← 불변식 위반! 검은→흰색 포인터
  B(회색)              ← B에는 더 이상 C 없음

GC가 B를 검은색으로 바꿔도 C는 회색이 되지 않음
→ C는 흰색으로 남아 가비지로 잘못 회수됨 → 위험!
```

이 현상을 **흑백 무결성 위반(Black-White Violation)** 또는 **객체 소실(Object Loss)** 이라 한다.

---

## 해법: 쓰기 장벽(Write Barrier)

쓰기 장벽은 뮤테이터가 포인터를 쓸 때마다 호출되는 코드 조각이다. 두 가지 주요 전략이 있다.

### 1. 증분 갱신 장벽 (Incremental Update Barrier)

Dijkstra의 원래 접근법: **새로운 흰색 → 검은 포인터가 생성될 때** 흰색 객체를 회색으로 만든다.

```python
class IncrementalUpdateBarrier:
    """
    증분 갱신 쓰기 장벽.
    검은 객체가 흰색 객체를 가리키게 될 때 흰색을 회색으로 전환.
    """
    def __init__(self, gc: 'ConcurrentTricolorGC'):
        self.gc = gc

    def write(self, source: GCObject, target: Optional[GCObject]):
        """source.ref = target 대입 시 호출"""
        if target is not None and target.color == Color.WHITE:
            if source.color == Color.BLACK:
                # 불변식 위반 방지: target을 회색으로
                target.color = Color.GRAY
                self.gc.gray_queue.append(target)
        # 실제 포인터 쓰기
        return target
```

**단점**: 뮤테이터가 삭제한 포인터가 반영되지 않아 일부 가비지가 현재 사이클에서 회수되지 않을 수 있다(부동 쓰레기, Floating Garbage). 다음 GC 사이클에서 처리된다.

### 2. 스냅숏 쓰기 장벽 (Snapshot-At-The-Beginning, SATB)

Go GC, V8의 Orinoco, Shenandoah GC가 사용하는 방식: GC 시작 시 도달 가능했던 모든 객체는 살아있다고 보존한다. 포인터가 **삭제되기 직전** 그 값을 보존한다.

```python
class SATBBarrier:
    """
    스냅숏 쓰기 장벽 (Snapshot-At-The-Beginning).
    포인터가 덮어쓰이거나 삭제되기 직전 기존 참조를 보존.
    """
    def __init__(self, gc: 'ConcurrentTricolorGC'):
        self.gc = gc

    def write(self, source: GCObject, field_name: str, new_target: Optional[GCObject]):
        """source.field = new_target 대입 시 호출"""
        old_target = getattr(source, field_name, None)
        # 기존 참조가 있고 흰색이면 회색으로 보존 (스냅숏 보존)
        if old_target is not None and old_target.color == Color.WHITE:
            old_target.color = Color.GRAY
            self.gc.gray_queue.append(old_target)
        # 실제 쓰기
        setattr(source, field_name, new_target)
```

**SATB의 장점**:
- GC 시작 시점의 도달 가능 집합을 항상 보존하므로 증명이 단순
- 삭제된 포인터도 추적하므로 더 보수적

**SATB의 단점**:
- 더 많은 부동 쓰레기(GC 중 새로 죽은 객체는 현재 사이클에서 못 잡음)

---

## 증분 GC와 병행 GC의 차이

| 특성 | 증분 GC (Incremental) | 병행 GC (Concurrent) |
|------|----------------------|---------------------|
| 뮤테이터 일시 중단 | 짧게 여러 번 중단 | 거의 중단 없음 |
| GC 실행 시점 | 뮤테이터 멈춘 사이 | 뮤테이터와 동시 |
| 복잡도 | 중간 | 높음 (스레드 동기화 필요) |
| 대표 구현 | V8 (증분 마킹) | Go GC, ZGC, Shenandoah |

### JVM ZGC의 접근

ZGC는 **로드 장벽(Load Barrier)** 을 사용한다. 포인터를 _읽을_ 때마다 장벽이 실행되어 해당 객체가 올바른 상태인지 확인한다:

```
// ZGC Load Barrier 의사코드
Object read_barrier(Object* ref) {
    Object obj = *ref;
    if (obj.color == REMAPPED || is_bad_color(obj)) {
        obj = slow_path_remap(ref);  // 재배치된 주소로 갱신
    }
    return obj;
}
```

ZGC의 목표는 **10ms 이하의 일시 중단**이며, 힙 크기와 무관하다.

---

## 세대별 GC와 삼색 마킹

현대 GC는 삼색 마킹을 **세대별 가설(Generational Hypothesis)** 과 결합한다:
- 대부분의 객체는 금방 죽는다 (짧은 수명)
- 살아남은 객체는 오래 산다

이에 따라 힙을 Young Generation(에덴, 서바이버)과 Old Generation으로 분리하고, Young Gen을 자주(Minor GC), Old Gen을 드물게(Major GC) 수집한다.

**카드 테이블(Card Table)**: Old → Young 참조를 추적하기 위해 힙을 카드(512바이트) 단위로 나누고, Old에서 Young을 가리키는 카드를 더티(dirty)로 표시한다. Minor GC 시 더티 카드만 루트로 추가해 Old 전체를 스캔하지 않는다.

```
힙 레이아웃:
┌─────────────────────────────────────────────┐
│          Young Generation                    │
│  ┌────────┐  ┌──────────┐  ┌──────────┐    │
│  │  Eden  │  │Survivor 0│  │Survivor 1│    │
│  └────────┘  └──────────┘  └──────────┘    │
├─────────────────────────────────────────────┤
│          Old Generation                      │
│  ┌─────────────────────────────────────┐    │
│  │   장수 객체들 + 카드 테이블           │    │
│  └─────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```

---

## 주요 GC의 삼색 마킹 활용

| GC | 언어/런타임 | 쓰기 장벽 | 특징 |
|----|-----------|---------|------|
| Go GC | Go | SATB (하이브리드) | 병행 마킹, 짧은 STW |
| Shenandoah | JVM | Brooks Pointer | 병행 압축 |
| ZGC | JVM | Load Barrier + Colored Pointers | 힙 크기 무관 10ms 이하 |
| V8 Orinoco | JavaScript | 증분 갱신 | 증분 마킹, 병행 스위핑 |
| CPython | Python | 참조 카운팅 + 삼색 | 순환 참조 탐지에 삼색 사용 |

---

## 주의사항과 튜닝 팁

### 1. 쓰기 장벽의 비용
쓰기 장벽은 모든 포인터 쓰기에 추가 명령을 삽입한다. JIT 컴파일러가 최적화하더라도 약 5~15%의 처리량 감소가 발생할 수 있다. 쓰기가 많은 코드에서 GC 압박을 줄이려면 불변 객체(immutable)를 선호해야 한다.

### 2. 부동 쓰레기
병행 GC에서는 현재 GC 사이클 중 새로 죽은 객체가 다음 사이클까지 살아있을 수 있다. 이는 정상이며 메모리 누수가 아니다.

### 3. GC 로그 분석

```bash
# JVM GC 로그 출력
java -Xlog:gc*:file=gc.log:time,uptime,level,tags -jar app.jar

# ZGC 통계
-XX:+UseZGC -Xlog:gc+stats
```

STW 일시 중단이 50ms를 초과한다면 힙 크기 증가, GC 튜닝, 또는 ZGC/Shenandoah 전환을 검토해야 한다.

### 4. Go GC 튜닝
Go에서는 `GOGC` 환경 변수로 GC 임계값을 조정한다. `GOGC=100`(기본)은 살아있는 힙의 100% 증가 시 GC를 트리거한다. `GOGC=200`으로 늘리면 GC 빈도가 줄어들지만 메모리 사용량이 증가한다.

```go
import "runtime/debug"

// 런타임에 GOGC 조정
debug.SetGCPercent(200)  // 더 적은 GC, 더 많은 메모리
debug.SetGCPercent(50)   // 더 자주 GC, 적은 메모리 사용
```

---

## 참고 자료

- [Dijkstra et al. — On-the-Fly Garbage Collection (EWD 496)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD496B.html)
- [Cornell CS4120 — Garbage Collection Lecture Notes](https://www.cs.cornell.edu/courses/cs4120/2018sp/lectures/39gc/lec39-sp18.pdf)
- [Dr. Dobb's — Garbage Collection on the Run](https://www.drdobbs.com/garbage-collection-on-the-run/184404063)
- [Printezis & Detlefs — A Generational Mostly-Concurrent GC (Purdue)](https://www.cs.purdue.edu/homes/hosking/ismm2000/papers/printezis.pdf)
