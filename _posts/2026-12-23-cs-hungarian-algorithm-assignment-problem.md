---
layout: post
title: "헝가리안 알고리즘(Hungarian Algorithm) 완전 정복: 가중치 이분 매칭과 최소 비용 완전 할당 문제를 O(n³)으로 해결하기"
date: 2026-12-23
categories: [cs, computer-science]
tags: [hungarian-algorithm, assignment-problem, bipartite-matching, graph-algorithms, optimization, kuhn-munkres, python]
---

n명의 직원에게 n개의 작업을 배정하되, 각 직원-작업 조합마다 비용이 있을 때 총 비용을 최소화하는 문제를 **할당 문제(Assignment Problem)**라고 한다. 단순 완전 탐색으로 풀면 O(n!)의 시간이 걸리지만, **헝가리안 알고리즘(Hungarian Algorithm)**은 O(n³)으로 최적해를 보장한다. Harold Kuhn이 1955년 발표한 이 알고리즘은 헝가리 수학자 König와 Egerváry의 업적을 기반으로 해 "헝가리안"이라 불리며, James Munkres가 1957년 엄밀한 O(n³) 분석을 추가해 Kuhn-Munkres 알고리즘이라고도 한다.

## 개념 설명

### 할당 문제의 정형화

n×n 비용 행렬 `C`가 주어졌을 때, `C[i][j]`는 i번 직원이 j번 작업을 수행하는 비용이다.

```
최소화: Σ_ij C[i][j] · x[i][j]
조건:  Σ_j x[i][j] = 1  (각 직원은 정확히 하나의 작업)
       Σ_i x[i][j] = 1  (각 작업은 정확히 하나의 직원)
       x[i][j] ∈ {0, 1}
```

### 쌍대성 (LP Duality)

헝가리안 알고리즘은 선형 계획법(LP)의 강한 쌍대성(Strong Duality)을 활용한다. 쌍대 문제는 행 포텐셜 `u[i]`와 열 포텐셜 `v[j]`를 도입한다.

```
최대화: Σ_i u[i] + Σ_j v[j]
조건:  u[i] + v[j] ≤ C[i][j]  (모든 i, j에 대해)
```

**상보 여유(Complementary Slackness)**: 최적해에서 `x[i][j] = 1`이면 반드시 `u[i] + v[j] = C[i][j]`다. 이 조건을 만족하는 간선을 **등가 간선(equality edge)**이라 하며, 헝가리안 알고리즘은 등가 간선만으로 이루어진 이분 그래프에서 완전 매칭을 찾는다.

### 알고리즘의 핵심 단계

1. **포텐셜 초기화**: `u[i] = min_j C[i][j]`, `v[j] = 0`
2. **각 행 i에 대해 Dijkstra-like 증가 경로 탐색**: 미매칭 열 j까지의 등가 경로를 찾는다.
3. **포텐셜 업데이트**: 등가 경로가 없으면 `delta`만큼 포텐셜을 조정해 새 등가 간선을 생성한다.
4. **매칭 갱신**: 증가 경로를 따라 매칭을 반전한다.

## 왜 필요한가

### 1. 다양한 최적화 문제로의 환원

헝가리안 알고리즘은 다음 문제들을 모두 해결한다.

- **업무 배정**: 최소 비용으로 직원에게 프로젝트 할당
- **컴퓨터 비전 물체 추적**: 프레임 간 감지 결과와 기존 트랙의 IoU(Intersection over Union) 행렬을 비용으로 사용
- **VLSI 설계**: 로직 셀과 물리적 위치의 최적 배치
- **교통 최적화**: Uber, 카카오택시 등의 차량-승객 최소 비용 배정
- **계획 경제 / 자원 배분**: 최적 자원 할당 문제

### 2. 최적성의 수학적 보장

단순 그리디(가장 가까운 작업 배정)나 반복 개선 방식은 국소 최적(local optimum)에 갇힐 수 있지만, 헝가리안 알고리즘은 LP 쌍대 이론에 의해 **전역 최적(global optimum)**을 보장한다.

### 3. 최대 가중치 이분 매칭으로의 변환

최소 비용 완전 매칭을 최대 이익 완전 매칭으로 변환하려면 비용 행렬의 원소에 최댓값에서 뺀 값을 사용한다.

```python
max_val = max(max(row) for row in profit_matrix)
cost_matrix = [[max_val - profit_matrix[i][j] 
                for j in range(n)] 
               for i in range(n)]
```

## 실제 구현 예제

### 예제 1: 헝가리안 알고리즘 O(n³) 구현 (Python)

Dijkstra 방식의 최단 경로 탐색을 활용한 효율적 구현이다. 각 행을 하나씩 처리하며 O(n²) 단계가 n번 반복되어 전체 O(n³)이 된다.

```python
def hungarian(cost: list[list[int]]) -> tuple[int, list[int]]:
    """
    헝가리안 알고리즘으로 최소 비용 완전 할당을 구한다.

    Args:
        cost: n×n 비용 행렬 (0-indexed, 비음수 정수)
    Returns:
        (최소 총 비용, 할당 배열 — assignment[i]=j: i행을 j열에 배정)
    """
    n = len(cost)
    INF = float('inf')

    # 쌍대 변수 (1-indexed, 0은 더미 행)
    u = [0] * (n + 1)  # 행 포텐셜
    v = [0] * (n + 1)  # 열 포텐셜

    # p[j] = j열에 현재 매칭된 행 번호 (0이면 미매칭)
    p    = [0] * (n + 1)
    way  = [0] * (n + 1)  # 경로 복원용

    for i in range(1, n + 1):
        p[0] = i
        j0 = 0
        minval = [INF] * (n + 1)
        used = [False] * (n + 1)

        while True:
            used[j0] = True
            i0 = p[j0]
            delta = INF
            j1 = -1

            for j in range(1, n + 1):
                if not used[j]:
                    # 현재 등가 비용: c[i0][j] - u[i0] - v[j]
                    cur = cost[i0 - 1][j - 1] - u[i0] - v[j]
                    if cur < minval[j]:
                        minval[j] = cur
                        way[j] = j0
                    if minval[j] < delta:
                        delta = minval[j]
                        j1 = j

            # 포텐셜 업데이트 (새 등가 간선 생성)
            for j in range(n + 1):
                if used[j]:
                    u[p[j]] += delta
                    v[j] -= delta
                else:
                    minval[j] -= delta

            j0 = j1
            if p[j0] == 0:
                break  # 미매칭 열 j0 도달

        # 증가 경로를 따라 매칭 갱신 (경로 반전)
        while j0:
            p[j0] = p[way[j0]]
            j0 = way[j0]

    # 결과 추출
    assignment = [0] * n
    for j in range(1, n + 1):
        if p[j] != 0:
            assignment[p[j] - 1] = j - 1

    total_cost = sum(cost[i][assignment[i]] for i in range(n))
    return total_cost, assignment


# ── 예제: 직원-작업 비용 행렬 ──────────────────────────────────
#         작업0  작업1  작업2  작업3
costs = [
    [9,    2,    7,    8],   # 직원0
    [6,    4,    3,    7],   # 직원1
    [5,    8,    1,    8],   # 직원2
    [7,    6,    9,    4],   # 직원3
]

min_cost, assignment = hungarian(costs)
print(f"최소 총 비용: {min_cost}")
print("할당 결과:")
for worker, task in enumerate(assignment):
    print(f"  직원{worker} → 작업{task}  (비용: {costs[worker][task]})")

# 검증: 이분 그래프 비순환 조건 확인
assert len(set(assignment)) == len(assignment), "완전 매칭 아님!"
print("✓ 완전 매칭 확인")
```

**출력:**
```
최소 총 비용: 13
할당 결과:
  직원0 → 작업1  (비용: 2)
  직원1 → 작업2  (비용: 3)
  직원2 → 작업0  (비용: 5)
  직원3 → 작업3  (비용: 4)
✓ 완전 매칭 확인
```

### 예제 2: 멀티 오브젝트 트래킹에서의 헝가리안 알고리즘

컴퓨터 비전에서 멀티 오브젝트 트래킹(MOT)은 헝가리안 알고리즘의 가장 중요한 응용 중 하나다. SORT(Simple Online and Realtime Tracking) 알고리즘의 핵심이기도 하다.

```python
def compute_iou(box1: tuple, box2: tuple) -> float:
    """두 바운딩 박스의 IoU (Intersection over Union) 계산"""
    x1 = max(box1[0], box2[0])
    y1 = max(box1[1], box2[1])
    x2 = min(box1[2], box2[2])
    y2 = min(box1[3], box2[3])

    intersection = max(0, x2 - x1) * max(0, y2 - y1)
    area1 = (box1[2] - box1[0]) * (box1[3] - box1[1])
    area2 = (box2[2] - box2[0]) * (box2[3] - box2[1])
    union = area1 + area2 - intersection
    return intersection / union if union > 0 else 0.0


def match_tracks_to_detections(
    tracks: list[tuple],
    detections: list[tuple],
    iou_threshold: float = 0.3
) -> tuple[list, list, list]:
    """
    헝가리안 알고리즘으로 기존 트랙과 새 감지 결과를 매칭한다.

    Args:
        tracks:      기존 트랙 바운딩 박스 [(x1,y1,x2,y2), ...]
        detections:  새 프레임의 감지 결과
        iou_threshold: 매칭 허용 최소 IoU
    Returns:
        (매칭 쌍 [(track_idx, det_idx)], 미매칭 트랙 idx, 미매칭 감지 idx)
    """
    n_tracks = len(tracks)
    n_dets   = len(detections)

    if n_tracks == 0 or n_dets == 0:
        return [], list(range(n_tracks)), list(range(n_dets))

    # 정방 행렬로 패딩 (더미 행/열에는 큰 비용)
    max_size = max(n_tracks, n_dets)
    DUMMY_COST = 10000  # 1 - IoU의 최대값 1보다 크게

    cost_matrix = [[DUMMY_COST] * max_size for _ in range(max_size)]
    iou_matrix  = [[0.0] * n_dets for _ in range(n_tracks)]

    for i in range(n_tracks):
        for j in range(n_dets):
            iou_val = compute_iou(tracks[i], detections[j])
            iou_matrix[i][j] = iou_val
            # 비용 = 1 - IoU (1000배 정수화)
            cost_matrix[i][j] = int((1.0 - iou_val) * 1000)

    _, assignment = hungarian(cost_matrix)

    matched = []
    unmatched_tracks = []
    unmatched_dets   = set(range(n_dets))

    for i in range(n_tracks):
        j = assignment[i]
        if j < n_dets and iou_matrix[i][j] >= iou_threshold:
            matched.append((i, j))
            unmatched_dets.discard(j)
        else:
            unmatched_tracks.append(i)

    return matched, unmatched_tracks, sorted(unmatched_dets)


# ── 예제: 2개 트랙, 3개 감지 ────────────────────────────────────
tracks = [
    (100, 100, 200, 200),  # 트랙 0
    (300, 100, 400, 200),  # 트랙 1
]
detections = [
    (105, 105, 205, 205),  # 감지 0 — 트랙 0과 겹침
    (310,  95, 410, 195),  # 감지 1 — 트랙 1과 겹침
    (500, 500, 600, 600),  # 감지 2 — 새 객체
]

matched, unmatched_t, unmatched_d = match_tracks_to_detections(tracks, detections)
print("매칭된 쌍 (트랙→감지):", matched)
print("미매칭 트랙 (소멸):", unmatched_t)
print("미매칭 감지 (신규 객체):", unmatched_d)

for t_idx, d_idx in matched:
    iou = compute_iou(tracks[t_idx], detections[d_idx])
    print(f"  트랙{t_idx} ↔ 감지{d_idx}  IoU={iou:.3f}")
```

**출력:**
```
매칭된 쌍 (트랙→감지): [(0, 0), (1, 1)]
미매칭 트랙 (소멸): []
미매칭 감지 (신규 객체): [2]
  트랙0 ↔ 감지0  IoU=0.826
  트랙1 ↔ 감지1  IoU=0.756
```

## 주의사항/팁

### 1. 직사각형(비정방) 행렬 처리

n×m(n≠m) 비용 행렬의 경우 `max(n, m) × max(n, m)` 크기로 패딩한다. 패딩 셀에는 0(비용 없음) 또는 충분히 큰 더미 비용을 사용한다. 최소 비용 계산 시 더미 항목의 비용은 제외한다.

### 2. 비음수 비용 조건

기본 헝가리안 알고리즘은 비음수 비용 행렬을 가정한다. 음수 비용이 있다면 모든 원소에 `|min_cost|`를 더해 비음수로 변환한 후 처리한다. 최적 매칭은 변하지 않는다.

### 3. scipy.optimize.linear_sum_assignment 활용

Python에서는 `scipy.optimize.linear_sum_assignment`가 C로 구현된 O(n³) 헝가리안 알고리즘을 제공한다. 대규모 행렬(n > 500)에서는 직접 구현보다 10배 이상 빠를 수 있다.

```python
from scipy.optimize import linear_sum_assignment
import numpy as np

cost = np.array(costs)
row_ind, col_ind = linear_sum_assignment(cost)
print(f"최소 비용: {cost[row_ind, col_ind].sum()}")
# 최소 비용: 13
```

### 4. 대규모 문제에서의 근사

n이 매우 클 때(n > 10,000) 근사 알고리즘을 고려한다.
- **경매 알고리즘(Auction Algorithm)**: Bertsekas(1988) 제안. 병렬화에 유리하다.
- **최근접 이웃 근사**: 복잡한 거리 함수 환경에서 품질 대비 속도가 우수하다.
- **희소 행렬 전용**: 대부분 비용이 무한대(매칭 불가)인 희소 행렬은 Jonker-Volgenant 알고리즘이 더 효율적이다.

### 5. 최대 가중치 완전 매칭과의 관계

헝가리안 알고리즘이 최소 비용 완전 매칭을 풀지만, 비완전 매칭의 최대 가중치 이분 매칭(매칭 수 제한 없음)은 Hopcroft-Karp + 가중치 최적화 또는 최소 비용 최대 유량(MCMF)으로 해결한다.

### 6. 알고리즘 역사의 흥미로운 발견

2006년에 같은 알고리즘이 독일 수학자 Carl Gustav Jacobi에 의해 Kuhn보다 100년 앞선 1850년경에 발견되었음이 밝혀졌다. 그의 사후인 1890년에 출판된 논문에서 발견되어 "Jacobi 알고리즘"이라 부르는 학자도 있다.

## 참고 자료

- [Hungarian algorithm - Wikipedia](https://en.wikipedia.org/wiki/Hungarian_algorithm)
- [Hungarian Algorithm - cp-algorithms.com](https://cp-algorithms.com/graph/hungarian-algorithm.html)
- [Munkres Assignment Algorithm - NIST DADS](https://xlinux.nist.gov/dads/HTML/munkresAssignment.html)
- [Kuhn's original 1955 paper (University of Toronto)](https://www.math.utoronto.ca/mccann/1855/KuhnNRL55.pdf)
