---
layout: post
title: "Interval Scheduling 완전 정복: Greedy 증명·Weighted DP·기계 배정 문제"
date: 2026-12-03
categories: [cs, computer-science]
tags: [interval-scheduling, greedy-algorithm, dynamic-programming, algorithms, activity-selection, job-scheduling]
---

스케줄링 문제는 알고리즘 설계의 핵심 주제 중 하나다. "회의실을 최대로 활용하려면?", "한정된 CPU 시간에 보상이 가장 큰 작업을 선택하려면?", "최소한의 기계로 모든 작업을 처리하려면?" — 이 모든 질문이 **Interval Scheduling(구간 스케줄링)** 문제의 변형이다. 이 글에서는 단순 Greedy 해법부터 가중치 최적화를 위한 Dynamic Programming, 그리고 다중 기계 배정 문제까지 체계적으로 다룬다.

## 기본 Interval Scheduling: Activity Selection Problem

### 문제 정의

n개의 작업이 있으며, 각 작업 i는 시작 시간 `s[i]`와 종료 시간 `f[i]`를 가진다. 하나의 자원(기계, 회의실, CPU 등)에서 **겹치지 않는 최대 작업 수**를 선택하는 것이 목표다.

두 작업 i와 j가 **호환(compatible)**되려면 `f[i] ≤ s[j]` 또는 `f[j] ≤ s[i]`이어야 한다 (경계는 겹쳐도 됨).

### Greedy 알고리즘: 최조 종료 시간 우선

이 문제의 최적 Greedy 전략은 **종료 시간이 가장 빠른 작업을 먼저 선택**하는 것이다.

```
알고리즘:
1. 모든 작업을 종료 시간 f[i] 오름차순으로 정렬
2. 첫 번째 작업 선택
3. 이전에 선택한 작업과 호환되는(겹치지 않는) 작업 중 종료 시간이 가장 빠른 것 선택
4. 작업이 없을 때까지 반복
```

```python
from typing import List, Tuple

def activity_selection(activities: List[Tuple[int, int]]) -> List[int]:
    """
    activities: (start, finish) 튜플의 리스트
    반환: 선택된 작업 인덱스 리스트
    """
    # (종료 시간, 시작 시간, 원래 인덱스) 로 정렬
    indexed = sorted(enumerate(activities), key=lambda x: x[1][1])
    
    selected = []
    last_finish = -1  # 마지막 선택 작업의 종료 시간
    
    for orig_idx, (start, finish) in indexed:
        if start >= last_finish:  # 호환 가능
            selected.append(orig_idx)
            last_finish = finish
    
    return selected


# 예시
activities = [(1, 4), (3, 5), (0, 6), (5, 7), (3, 9), (5, 9), (6, 10), (8, 11), (8, 12), (2, 14), (12, 16)]
result = activity_selection(activities)
print(f"선택된 작업 인덱스: {result}")
print(f"선택된 작업: {[activities[i] for i in result]}")
# → (1,4), (5,7), (8,11), (12,16) — 4개
```

**시간 복잡도**: 정렬 O(n log n) + 선형 스캔 O(n) = **O(n log n)**

### Greedy 최적성 증명: 교환 논법(Exchange Argument)

왜 이 Greedy가 최적인가를 엄밀하게 증명할 수 있다.

**귀납적 주장**: "최조 종료 시간 작업을 먼저 선택하는 것이 항상 최적 해의 일부다."

**증명**: 최적 해 OPT가 Greedy의 첫 번째 선택 a_1 대신 다른 작업 b_1을 선택했다고 가정하자. `f(a_1) ≤ f(b_1)`이므로(a_1이 최소 종료 시간이므로), b_1을 a_1으로 교체해도 이후 작업들과의 호환성은 최소한 OPT만큼 보장된다. 따라서 a_1을 포함하는 해도 OPT와 같거나 더 나은 개수를 달성할 수 있다. 귀납적으로 Greedy의 모든 선택에 적용하면 Greedy 해 = OPT 개수임이 증명된다.

**왜 다른 Greedy는 틀리는가?**
- 최소 시작 시간 우선: 반례 — (0, 100), (1, 2), (3, 4) → 가장 먼저 시작하는 (0,100)을 선택하면 2개 가능한데 1개만 선택
- 최단 작업 우선: 반례 — (0, 5), (4, 6), (5, 10) → (4,6)을 먼저 선택하면 1개, 최조 종료 시간으로는 2개

## Weighted Interval Scheduling: Greedy 실패, DP 필요

### 문제 변형

각 작업 i에 가중치(보상) `w[i]`가 주어질 때, **겹치지 않는 작업들의 가중치 합을 최대화**하는 것이 목표다.

이 문제에서는 **어떤 Greedy도 최적임이 보장되지 않는다**.

```
반례:
작업 A: (0, 10), 가중치 = 100
작업 B: (0, 4),  가중치 = 20
작업 C: (5, 10), 가중치 = 20

최조 종료 시간 Greedy: B → (B와 겹치지 않는) C = 40
최적: A = 100

가장 무거운 작업 Greedy: A = 100 ✓ (우연히 맞지만...)

다른 반례:
작업 D: (0, 11), 가중치 = 50
작업 E: (0, 5),  가중치 = 30
작업 F: (6, 11), 가중치 = 30

가장 무거운 Greedy: D = 50
최적: E + F = 60
```

### DP 해법

**핵심 아이디어**: 각 작업 j에 대해 `p(j)`를 정의한다 — 작업 j가 끝나기 전에 종료되는 가장 늦은 호환 작업의 번호(작업을 종료 시간 순으로 번호 매길 때).

**점화식**:
```
OPT(j) = max(OPT(j-1), w[j] + OPT(p(j)))
         ↑ 작업 j 제외   ↑ 작업 j 포함
```

```python
import bisect

def weighted_interval_scheduling(activities: List[Tuple[int, int, int]]) -> Tuple[int, List[int]]:
    """
    activities: (start, finish, weight) 튜플의 리스트
    반환: (최대 가중치 합, 선택된 작업 인덱스 리스트)
    """
    n = len(activities)
    if n == 0:
        return 0, []
    
    # 종료 시간 기준 정렬, 원래 인덱스 보존
    jobs = sorted(range(n), key=lambda i: activities[i][1])
    starts  = [activities[j][0] for j in jobs]
    finishes = [activities[j][1] for j in jobs]
    weights  = [activities[j][2] for j in jobs]
    
    # p[i]: jobs[i]와 겹치지 않는 가장 최근 작업 인덱스 (-1이면 없음)
    p = []
    for i in range(n):
        # bisect_right(finishes, starts[i] - 1) - 1
        # starts[i] 이전에 끝나는 작업 중 가장 늦은 것
        idx = bisect.bisect_right(finishes, starts[i] - 1, 0, i) - 1
        p.append(idx)
    
    # DP 테이블
    dp = [0] * (n + 1)
    for i in range(1, n + 1):
        include = weights[i-1] + (dp[p[i-1] + 1] if p[i-1] >= 0 else 0)
        exclude = dp[i-1]
        dp[i] = max(include, exclude)
    
    # 역추적으로 선택된 작업 복원
    selected_jobs = []
    i = n
    while i > 0:
        include = weights[i-1] + (dp[p[i-1] + 1] if p[i-1] >= 0 else 0)
        if include >= dp[i-1]:
            selected_jobs.append(jobs[i-1])  # 원래 인덱스
            i = p[i-1] + 1 if p[i-1] >= 0 else 0
        else:
            i -= 1
    
    return dp[n], sorted(selected_jobs)


# 테스트
activities = [
    (0, 3, 5),   # 작업 0
    (1, 4, 1),   # 작업 1
    (3, 5, 8),   # 작업 2
    (0, 6, 4),   # 작업 3
    (4, 7, 6),   # 작업 4
    (3, 9, 2),   # 작업 5
    (5, 10, 4),  # 작업 6
    (6, 11, 11), # 작업 7
    (8, 12, 3),  # 작업 8
]

max_weight, selected = weighted_interval_scheduling(activities)
print(f"최대 가중치: {max_weight}")
print(f"선택된 작업: {selected}")
print(f"선택된 작업 상세: {[activities[i] for i in selected]}")
```

**시간 복잡도**: O(n log n) (정렬 + 이분 탐색으로 p 계산)

## Interval Scheduling Maximization: 다중 기계 배정

### 문제: 최소 기계로 모든 작업 처리

겹치는 작업들을 서로 다른 기계에 배정해야 한다면 필요한 **최소 기계 수**는 얼마인가? 그리고 최적 배정 방법은?

**핵심 관찰**: 필요한 기계 수의 하한(lower bound)은 가장 많이 겹치는 순간의 작업 수(**깊이, depth**)다.

**최적 Greedy**: 작업을 시작 시간 순으로 처리하면서, 이미 종료된 기계(가장 빨리 종료된)가 있으면 재사용하고 없으면 새 기계를 추가한다.

```python
import heapq

def min_machines(activities: List[Tuple[int, int]]) -> Tuple[int, List[List[int]]]:
    """
    활동들을 최소 기계로 배정
    반환: (기계 수, 각 기계의 작업 인덱스 리스트)
    """
    n = len(activities)
    if n == 0:
        return 0, []
    
    # (시작시간, 종료시간, 원래 인덱스) 로 시작 시간 정렬
    jobs = sorted(range(n), key=lambda i: activities[i][0])
    
    # min-heap: (종료 시간, 기계 번호)
    machines = []  # heap
    machine_schedules: List[List[int]] = []  # 각 기계의 할당된 작업
    
    for job_idx in jobs:
        start, finish = activities[job_idx]
        
        if machines and machines[0][0] <= start:
            # 가장 먼저 끝난 기계 재사용
            _, machine_no = heapq.heappop(machines)
        else:
            # 새 기계 생성
            machine_no = len(machine_schedules)
            machine_schedules.append([])
        
        machine_schedules[machine_no].append(job_idx)
        heapq.heappush(machines, (finish, machine_no))
    
    return len(machine_schedules), machine_schedules


# 예시
activities = [(0, 4), (1, 5), (2, 6), (3, 8), (5, 9), (6, 10)]
num_machines, schedules = min_machines(activities)
print(f"필요한 기계 수: {num_machines}")
for i, sched in enumerate(schedules):
    print(f"기계 {i}: {[activities[j] for j in sched]}")
```

**시간 복잡도**: O(n log n) (정렬 + heap 연산)

**정리**: 이 Greedy의 최적성은 depth = 최소 기계 수라는 사실에서 보장된다. 최소 기계 수 ≥ depth이고 (겹치는 작업은 별도 기계 필요), 이 Greedy는 정확히 depth개의 기계를 사용하므로 최적이다.

## 고급 변형들

### Interval Graph Coloring

구간 집합에서 겹치는 구간들이 서로 다른 색을 가지도록 최소 색상 수로 색칠하는 문제는 다중 기계 배정 문제와 동일하다. 이를 **구간 그래프(Interval Graph)**의 Chromatic Number 계산이라고 하며, 구간 그래프는 항상 완전 그래프(clique)가 없는 완전 Perfect Graph이므로 Greedy로 최적 해를 얻을 수 있다.

### Job Scheduling on Identical Machines (Makespan Minimization)

m개의 기계에서 작업들의 **최대 완료 시간(Makespan)**을 최소화하는 문제는 NP-hard다. LPT(Longest Processing Time first) Greedy는 근사비 4/3 − 1/(3m)을 보장한다. 더 정확한 해는 Integer Linear Programming이나 Branch and Bound로 구한다.

## 주의사항과 실전 팁

**1. 경계값 처리**: "끝점이 겹쳐도 되는가?"에 따라 `s[j] ≥ f[i]`(겹침 허용) 또는 `s[j] > f[i]`(엄격 분리)를 선택해야 한다. 문제 명세를 항상 확인하라.

**2. 가중치 DP의 `p(j)` 계산**: 경계를 주의해야 한다. `bisect_right(finishes, starts[j] - 1)`은 정수 시간에서 올바르지만, 실수 시간에서는 epsilon 비교가 필요하다.

**3. 복잡도 함정**: 가중 Interval Scheduling DP는 O(n log n)으로 보이지만, `p(j)` 계산에 선형 탐색을 쓰면 O(n²)가 된다. 이분 탐색으로 최적화해야 한다.

**4. 현실 적용**: 클라우드 스케줄러(Kubernetes, Slurm), 광고 슬롯 배정, 항공편 게이트 배정, 미팅 룸 예약 시스템 등에서 이 문제의 변형이 직접 사용된다.

Interval Scheduling은 "Greedy가 왜 작동하는지"와 "언제 DP가 필요한지"를 가장 명확하게 보여주는 알고리즘 교과서의 핵심 사례다. Exchange Argument를 통한 Greedy 증명과 DP 점화식의 아름다움은 알고리즘 설계의 정수를 담고 있다.

## 참고 자료
- [UMD CMSC 451 — DP and Interval Scheduling Lecture](https://cs.umd.edu/class/spring2025/cmsc451-0101/Lects/lect08-dp-intv-sched.pdf)
- [University of Washington CSE 421 — DP Lecture 12](https://courses.cs.washington.edu/courses/cse421/25wi/files/slides/lecture12_dp1.pdf)
- [University of Edinburgh — Dynamic Programming and Weighted Interval Scheduling](https://opencourse.inf.ed.ac.uk/sites/default/files/2024-01/lecture_18_-_dynamics_programming_and_weighted_interval_scheduling.pdf)
- [McGill COMP 251 — Interval Scheduling Lecture](https://www.cs.mcgill.ca/~jeromew/teachings/251/F2022/COMP251_Lecture18_F2022.pdf)
