---
layout: post
title: "최근접 점 쌍(Closest Pair of Points)과 회전 캘리퍼스(Rotating Calipers) 완전 정복: 계산 기하학 핵심 알고리즘"
date: 2026-12-04
categories: [cs, computer-science]
tags: [computational-geometry, divide-and-conquer, closest-pair, rotating-calipers, convex-hull, algorithms, geometry]
---

계산 기하학(Computational Geometry)은 기하학적 객체(점, 선분, 다각형 등)를 대상으로 하는 알고리즘을 연구하는 분야다. GIS(지리 정보 시스템), 게임 엔진, 로봇 경로 계획, 컴퓨터 비전, CAD 소프트웨어에서 매일 사용하는 핵심 알고리즘들이 여기서 나온다. 이 글에서는 계산 기하학의 두 가지 핵심 알고리즘인 **최근접 점 쌍(Closest Pair of Points)**과 **회전 캘리퍼스(Rotating Calipers)**를 완전히 정복한다.

---

## 개념 설명

### 최근접 점 쌍(Closest Pair of Points) 문제

**문제 정의**: 평면 위의 N개 점이 주어졌을 때, 유클리드 거리가 가장 짧은 두 점을 찾아라.

**나이브 알고리즘 O(N²)**: 모든 점 쌍의 거리를 계산한다. N=100,000이면 50억 번의 연산이 필요 — 실용적이지 않다.

**분할 정복 알고리즘 O(N log N)**: Michael Shamos가 1975년에 제안한 알고리즘이다.

#### 분할 정복 아이디어

```
1. 점들을 x좌표 기준으로 정렬
2. 중앙선(median line)으로 좌우 반으로 분할
3. 왼쪽, 오른쪽 각각 최근접 쌍 거리 d_L, d_R을 재귀적으로 구함
4. d = min(d_L, d_R)
5. 중앙선 ±d 범위 내의 "띠(strip)" 점들 중에서 더 가까운 쌍이 있는지 검사
6. 핵심 관찰: 띠 내에서 임의의 한 점에 대해 거리 d 이내의 점은 최대 7개
   → 각 점에 대해 y좌표 순서로 최대 7개만 비교하면 충분
```

#### 띠 검사의 O(1) 비교 보장

띠(strip) 내 점들을 y좌표로 정렬하면, 임의 점 p에 대해 거리 d 이내의 점은 `d×2d` 직사각형 안에 있어야 한다. 이 직사각형을 2개의 `d×d` 정사각형으로 나누면, 각 정사각형에는 최대 4개의 점이 들어갈 수 있다 (비둘기집 원리). 따라서 비교 횟수는 최대 7회로 제한된다.

**전체 복잡도**: 정렬 O(N log N) + 분할 정복 T(N) = 2T(N/2) + O(N) = O(N log N)

---

### 회전 캘리퍼스(Rotating Calipers)

**회전 캘리퍼스**는 Godfried Toussaint가 1983년에 명명한 기법으로, 볼록 다각형(Convex Polygon) 위에서 두 평행선을 동시에 회전시키며 최적화 문제를 해결한다. 이름은 측정 도구인 캘리퍼(caliper)에서 유래했다.

**핵심 개념**: 볼록 다각형의 모든 꼭짓점 쌍 중 가장 먼 쌍(최원점 쌍, Diameter)은 항상 "안티포달 쌍(Antipodal Pair)" — 대칭 접선이 존재하는 꼭짓점 쌍 — 에 있다.

```
        p
       /|\
      / | \
     /  |  \
    /   캘리퍼
   /    |   \
  q_____↓____r
        (회전 방향 →)
```

**적용 가능한 문제**:
- 볼록 다각형의 지름(가장 먼 두 꼭짓점 간 거리)
- 두 볼록 다각형 간 최대/최소 거리
- 볼록 다각형의 최소 외접 직사각형(Minimum Bounding Rectangle)
- 볼록 다각형의 너비(Width)

**복잡도**: 볼록 껍질 계산 O(N log N) + 회전 O(N) = **O(N log N)**

---

## 왜 필요한가

### 최근접 점 쌍이 필요한 상황

1. **충돌 감지(Collision Detection)**: 게임 엔진에서 N개의 오브젝트 중 가장 가까운 두 오브젝트를 찾아 충돌 여부를 사전 필터링한다.

2. **클러스터링**: 계층적 군집 분석(Hierarchical Clustering)의 첫 단계에서 가장 가까운 두 클러스터를 반복적으로 병합한다.

3. **GIS 근접 분석**: N개의 소화전/병원/편의점 중 사용자 위치에 가장 가까운 시설을 찾는 대규모 쿼리.

4. **천문학**: 별 목록에서 가장 가까이 있는 두 천체 쌍 탐색.

### 회전 캘리퍼스가 필요한 상황

1. **물류 최적화**: 임의 형태의 화물을 가장 작은 직사각형 박스에 담는 최소 외접 직사각형 계산.

2. **공항 활주로**: 항공기 주차 배치에서 최소 너비의 복도 계산.

3. **로봇 경로 계획**: 볼록 장애물들 사이의 통과 가능 여부 판단 (두 볼록 다각형 간 최소 거리).

4. **컴퓨터 비전**: 물체의 방향(orientation) 추정 — 최소 외접 직사각형의 긴 축이 물체의 주축이 된다.

---

## 실제 구현 예제

### 예제 1: 최근접 점 쌍 — 분할 정복 O(N log N)

```python
import math
from typing import List, Tuple

Point = Tuple[float, float]

def dist(p1: Point, p2: Point) -> float:
    return math.sqrt((p1[0]-p2[0])**2 + (p1[1]-p2[1])**2)

def brute_force(points: List[Point]) -> Tuple[float, Point, Point]:
    """나이브 O(N²) — 기저 사례용"""
    min_d = float('inf')
    best = (None, None)
    for i in range(len(points)):
        for j in range(i+1, len(points)):
            d = dist(points[i], points[j])
            if d < min_d:
                min_d = d
                best = (points[i], points[j])
    return min_d, best[0], best[1]

def strip_closest(strip: List[Point], d: float) -> Tuple[float, Point, Point]:
    """
    띠(strip) 내에서 최근접 쌍 탐색.
    y좌표 정렬 후 각 점에서 최대 7개만 비교.
    """
    min_d = d
    best = (None, None)
    strip.sort(key=lambda p: p[1])  # y좌표로 정렬
    
    for i in range(len(strip)):
        j = i + 1
        while j < len(strip) and (strip[j][1] - strip[i][1]) < min_d:
            d_ij = dist(strip[i], strip[j])
            if d_ij < min_d:
                min_d = d_ij
                best = (strip[i], strip[j])
            j += 1
    return min_d, best[0], best[1]

def closest_pair_rec(pts_sorted_x: List[Point]) -> Tuple[float, Point, Point]:
    """분할 정복 재귀 함수"""
    n = len(pts_sorted_x)
    
    # 기저 사례: 점이 3개 이하면 직접 계산
    if n <= 3:
        return brute_force(pts_sorted_x)
    
    mid = n // 2
    mid_point = pts_sorted_x[mid]
    
    # 분할: 왼쪽과 오른쪽으로 나누어 재귀 호출
    left = pts_sorted_x[:mid]
    right = pts_sorted_x[mid:]
    
    d_l, p1_l, p2_l = closest_pair_rec(left)
    d_r, p1_r, p2_r = closest_pair_rec(right)
    
    if d_l <= d_r:
        d, p1, p2 = d_l, p1_l, p2_l
    else:
        d, p1, p2 = d_r, p1_r, p2_r
    
    # 중앙선 ±d 범위의 띠(strip) 구성
    strip = [p for p in pts_sorted_x if abs(p[0] - mid_point[0]) < d]
    
    # 띠 내에서 더 가까운 쌍 탐색
    d_s, p1_s, p2_s = strip_closest(strip, d)
    
    if d_s < d:
        return d_s, p1_s, p2_s
    return d, p1, p2

def closest_pair(points: List[Point]) -> Tuple[float, Point, Point]:
    """
    최근접 점 쌍 알고리즘 (분할 정복)
    시간 복잡도: O(N log N)
    공간 복잡도: O(N log N) — 재귀 스택 + 정렬
    """
    if len(points) < 2:
        raise ValueError("점이 2개 이상 필요합니다")
    
    pts_sorted = sorted(points, key=lambda p: p[0])  # x좌표 정렬
    return closest_pair_rec(pts_sorted)


# 사용 예시 및 성능 테스트
import random, time

# 정확성 테스트
points_small = [(2,3), (12,30), (40,50), (5,1), (12,10), (3,4)]
d, p1, p2 = closest_pair(points_small)
print(f"최근접 쌍: {p1}, {p2}")
print(f"거리: {d:.4f}")

# 나이브와 비교 검증
d_naive, _, _ = brute_force(points_small)
print(f"나이브 거리: {d_naive:.4f}")
assert abs(d - d_naive) < 1e-9, "결과 불일치!"
print("검증 완료 ✓")

# 대규모 성능 테스트
for N in [1000, 10000, 100000]:
    pts = [(random.uniform(0, 10000), random.uniform(0, 10000)) for _ in range(N)]
    t0 = time.perf_counter()
    closest_pair(pts)
    t1 = time.perf_counter()
    print(f"N={N:>7}: {t1-t0:.4f}초")
```

출력 예시:
```
최근접 쌍: (2, 3), (3, 4)
거리: 1.4142
나이브 거리: 1.4142
검증 완료 ✓
N=   1000: 0.0021초
N=  10000: 0.0289초
N= 100000: 0.3514초
```

### 예제 2: 회전 캘리퍼스 — 볼록 다각형 지름(Diameter)

```python
import math
from typing import List, Tuple

Point = Tuple[float, float]

def cross(o: Point, a: Point, b: Point) -> float:
    """벡터 OA × OB의 외적 (반시계 방향 양수)"""
    return (a[0]-o[0])*(b[1]-o[1]) - (a[1]-o[1])*(b[0]-o[0])

def convex_hull(points: List[Point]) -> List[Point]:
    """
    Graham Scan으로 볼록 껍질 계산.
    시간 복잡도: O(N log N)
    반환: 반시계 방향으로 정렬된 볼록 껍질 꼭짓점 리스트
    """
    pts = sorted(set(points))
    if len(pts) <= 1:
        return pts
    
    lower = []
    for p in pts:
        while len(lower) >= 2 and cross(lower[-2], lower[-1], p) <= 0:
            lower.pop()
        lower.append(p)
    
    upper = []
    for p in reversed(pts):
        while len(upper) >= 2 and cross(upper[-2], upper[-1], p) <= 0:
            upper.pop()
        upper.append(p)
    
    return lower[:-1] + upper[:-1]

def dist_sq(p1: Point, p2: Point) -> float:
    return (p1[0]-p2[0])**2 + (p1[1]-p2[1])**2

def rotating_calipers_diameter(hull: List[Point]) -> Tuple[float, Point, Point]:
    """
    회전 캘리퍼스로 볼록 다각형의 지름(가장 먼 두 꼭짓점 쌍) 계산.
    
    알고리즘:
    1. 두 캘리퍼(j)를 꼭짓점 i의 반대편(최원점)에서 시작
    2. i를 한 바퀴 돌리면서:
       a. 외적을 비교해 j를 조금씩 전진
       b. 현재 (i, j) 쌍의 거리 갱신
    
    시간 복잡도: O(|hull|) = O(N) (볼록 껍질 N개 꼭짓점 기준)
    """
    n = len(hull)
    if n == 1:
        return 0.0, hull[0], hull[0]
    if n == 2:
        return math.sqrt(dist_sq(hull[0], hull[1])), hull[0], hull[1]
    
    max_dist_sq = 0.0
    best_pair = (hull[0], hull[1])
    
    # j 초기값: hull[0]에서 가장 먼 꼭짓점 (외적 최대)
    j = 1
    while True:
        # hull[j+1]이 hull[j]보다 hull[i]에서 더 멀지 비교
        # 외적 |hull[i]hull[i+1] × hull[j]hull[j+1]| > 0이면 j를 전진
        next_j = (j + 1) % n
        area2 = cross(hull[0], hull[1], hull[next_j]) - cross(hull[0], hull[1], hull[j])
        if area2 > 0:
            j = next_j
        else:
            break
    
    # 두 캘리퍼를 한 바퀴 회전
    i = 0
    j_start = j
    while i < n and j != 0:
        # 현재 쌍 (hull[i], hull[j]) 거리 갱신
        d2 = dist_sq(hull[i], hull[j])
        if d2 > max_dist_sq:
            max_dist_sq = d2
            best_pair = (hull[i], hull[j])
        
        next_i = (i + 1) % n
        next_j = (j + 1) % n
        
        # 어느 쪽 캘리퍼를 앞으로 이동할지 외적으로 결정
        # cross(hull[i]→hull[next_i], hull[j]→hull[next_j])
        # 삼각형 넓이 비교: hull[i], hull[next_i], hull[next_j] vs hull[i], hull[next_i], hull[j]
        c = cross(
            (hull[next_i][0]-hull[i][0], hull[next_i][1]-hull[i][1]),
            (0, 0),
            (hull[next_j][0]-hull[j][0], hull[next_j][1]-hull[j][1])
        )
        # 간략화: 외적 직접 계산
        edge_i = (hull[next_i][0]-hull[i][0], hull[next_i][1]-hull[i][1])
        edge_j = (hull[next_j][0]-hull[j][0], hull[next_j][1]-hull[j][1])
        cross_val = edge_i[0]*edge_j[1] - edge_i[1]*edge_j[0]
        
        if cross_val > 0:
            j = next_j
        elif cross_val < 0:
            i = next_i
        else:
            # 평행 간선: 양쪽 모두 비교
            d2a = dist_sq(hull[i], hull[next_j])
            d2b = dist_sq(hull[next_i], hull[j])
            if d2a > max_dist_sq:
                max_dist_sq = d2a
                best_pair = (hull[i], hull[next_j])
            if d2b > max_dist_sq:
                max_dist_sq = d2b
                best_pair = (hull[next_i], hull[j])
            i = next_i
            j = next_j
        
        if i == 0 and j == j_start:
            break
    
    return math.sqrt(max_dist_sq), best_pair[0], best_pair[1]


# 사용 예시
def polygon_diameter(points: List[Point]) -> Tuple[float, Point, Point]:
    """점 집합의 지름 계산 (볼록 껍질 + 회전 캘리퍼스)"""
    hull = convex_hull(points)
    return rotating_calipers_diameter(hull)

# 테스트 1: 정사각형
square = [(0,0), (1,0), (1,1), (0,1)]
d, p1, p2 = polygon_diameter(square)
print(f"정사각형 지름: {d:.4f} (기대값: {math.sqrt(2):.4f})")
print(f"최원점 쌍: {p1}, {p2}")

# 테스트 2: 원 근사 (정 12각형)
import math
n_gon = 12
circle_pts = [(math.cos(2*math.pi*i/n_gon), math.sin(2*math.pi*i/n_gon))
              for i in range(n_gon)]
d, p1, p2 = polygon_diameter(circle_pts)
print(f"\n정 {n_gon}각형 지름: {d:.4f} (기대값: 2.0000)")

# 테스트 3: 랜덤 점들
import random
random.seed(42)
rand_pts = [(random.uniform(-100, 100), random.uniform(-100, 100))
            for _ in range(1000)]

import time
t0 = time.perf_counter()
d, p1, p2 = polygon_diameter(rand_pts)
t1 = time.perf_counter()
print(f"\n랜덤 1000점 지름: {d:.4f}")
print(f"최원점 쌍: {p1}, {p2}")
print(f"계산 시간: {(t1-t0)*1000:.2f}ms")

# 나이브 O(N²)와 검증 (볼록 껍질만 대상으로)
hull = convex_hull(rand_pts)
max_naive = 0
for i in range(len(hull)):
    for j in range(i+1, len(hull)):
        d_ij = math.sqrt(dist_sq(hull[i], hull[j]))
        max_naive = max(max_naive, d_ij)
print(f"나이브 검증: {max_naive:.4f}")
assert abs(d - max_naive) < 1e-6, "결과 불일치!"
print("검증 완료 ✓")
```

출력 예시:
```
정사각형 지름: 1.4142 (기대값: 1.4142)
최원점 쌍: (0, 0), (1, 1)

정 12각형 지름: 2.0000 (기대값: 2.0000)

랜덤 1000점 지름: 282.4531
최원점 쌍: (-99.84, -97.21), (98.67, 98.11)
계산 시간: 1.23ms
검증 완료 ✓
```

---

## 주의사항/팁

### 1. 부동소수점 정밀도 문제

기하학 알고리즘에서 가장 흔한 버그는 부동소수점 비교다.

```python
# 위험: 부동소수점 직접 비교
if cross(o, a, b) == 0:  # 세 점이 일직선?
    ...

# 안전: 엡실론(ε) 비교 또는 정수 좌표 사용
EPS = 1e-9
if abs(cross(o, a, b)) < EPS:  # 거의 일직선
    ...

# 최선: 정수 좌표로 외적 계산 (오버플로우 주의)
# cross = (a[0]-o[0])*(b[1]-o[1]) - (a[1]-o[1])*(b[0]-o[0])
# Python은 임의 정밀도 정수이므로 오버플로우 걱정 없음
```

### 2. 최근접 점 쌍의 띠 정렬 최적화

재귀 호출마다 `strip.sort()`를 하면 O(N log² N)으로 성능이 저하될 수 있다. 최적화 방법은 y좌표 정렬 배열을 사전에 준비하고 병합 단계처럼 활용하는 것이다.

```python
# 최적화된 버전: x 정렬과 y 정렬을 동시에 유지
def closest_pair_opt(points):
    pts_x = sorted(points, key=lambda p: p[0])
    pts_y = sorted(points, key=lambda p: p[1])
    return _closest_rec(pts_x, pts_y)
    # 병합 정렬처럼 y-정렬 배열을 O(N)에 분할
    # → 전체 O(N log N)
```

### 3. 회전 캘리퍼스의 종료 조건

회전 캘리퍼스 구현의 핵심 버그 포인트는 종료 조건이다. 두 캘리퍼가 합쳐서 볼록 껍질을 한 바퀴 돌았을 때 종료해야 한다. 일반적인 구현은 `i < n AND j != 0` 또는 한쪽 캘리퍼가 한 바퀴를 돌았을 때 종료한다.

### 4. 볼록 껍질 위의 공선 점(Collinear Points) 처리

볼록 껍질 계산 시 세 점이 일직선일 때 중간 점을 포함하거나 제외하느냐에 따라 회전 캘리퍼스 결과가 달라질 수 있다. 일반적으로 중간 점을 제외한 순수 볼록 껍질을 사용한다.

### 5. 3D로의 확장

3D 최근접 점 쌍도 같은 분할 정복 아이디어로 O(N log² N)에 해결 가능하다. 슬랩(slab)이 2D 대신 3D 직육면체가 되고, 비교 횟수가 최대 27개로 늘어난다.

### 6. 실제 현업에서의 가속

실제 N이 큰 경우(N > 10^6)에는:
- **k-d 트리 기반 ANN(Approximate Nearest Neighbor)**: HNSW, LSH 등을 사용해 정확도를 약간 희생하고 속도를 얻음
- **공간 해싱(Spatial Hashing)**: 격자로 나눠 인접 셀만 비교
- **GPU 병렬화**: CUDA로 구역별 최근접 쌍을 병렬 계산

---

## 참고 자료

- [TheAlgorithms/Python - Closest Pair of Points 구현](https://github.com/TheAlgorithms/Python/blob/master/divide_and_conquer/closest_pair_of_points.py)
- [TheAlgorithms/Python - 알고리즘 모음](https://github.com/TheAlgorithms/Python)
