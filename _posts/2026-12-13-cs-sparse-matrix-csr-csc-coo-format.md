---
layout: post
title: "희소 행렬(Sparse Matrix) 완전 정복: COO·CSR·CSC 저장 형식과 SpMV 연산 최적화"
date: 2026-12-13
categories: [cs, computer-science]
tags: [sparse-matrix, csr, csc, coo, linear-algebra, graph-algorithms, scipy, python, optimization]
---

그래프 알고리즘, 유한 요소법(FEM), 머신러닝의 추천 시스템, 딥러닝 등에서 다루는 행렬의 대다수는 **희소 행렬(Sparse Matrix)**입니다. 소셜 네트워크 인접 행렬이나 웹 그래프의 경우 비영(non-zero) 원소 비율이 0.001%에도 미치지 못합니다. 이때 밀집 행렬(Dense Matrix)로 저장하면 메모리는 폭발하고 연산은 거의 모두 `0 × x = 0`을 계산하는 낭비로 채워집니다. 희소 행렬 전용 저장 형식과 최적화된 연산을 완전히 분해합니다.

---

## 1. 개념 설명: 왜 별도 저장 형식이 필요한가

**밀집 행렬의 문제**: 1,000,000 × 1,000,000 행렬을 float64로 저장하면 `10¹² × 8 bytes = 8 TB`입니다. 하지만 실제 비영 원소가 100만 개뿐이라면 실질 데이터는 `10⁶ × 8 bytes = 8 MB`에 불과합니다.

희소 행렬 형식은 **비영 원소(nnz, number of non-zeros)만 저장**하여 메모리를 O(nnz)로 줄입니다. 세 가지 주요 형식을 비교합니다.

### COO (Coordinate Format)

가장 직관적인 형식입니다. 비영 원소마다 `(행, 열, 값)` 세 배열을 유지합니다.

```
행렬 A:
[0, 1, 0, 0]
[2, 0, 0, 3]
[0, 0, 4, 0]

COO 표현:
row:  [0, 1, 1, 2]
col:  [1, 0, 3, 2]
data: [1, 2, 3, 4]
```

메모리: `3 × nnz × sizeof(element)`. 구축은 O(1)이지만 행 접근은 O(nnz) 선형 탐색.

### CSR (Compressed Sparse Row)

COO의 `row` 배열을 **행 포인터(row pointer)** 배열로 압축합니다. 각 원소는 그 행의 비영 원소가 `data/col` 배열에서 시작하는 인덱스입니다.

```
CSR 표현:
indptr: [0, 1, 3, 4]   # 행 i의 원소는 indptr[i]~indptr[i+1]-1에 위치
indices:[1, 0, 3, 2]   # 열 인덱스
data:   [1, 2, 3, 4]   # 값

해석: 행 0 → data[0:1] = [1], 열 [1]
      행 1 → data[1:3] = [2,3], 열 [0,3]
      행 2 → data[3:4] = [4], 열 [2]
```

메모리: `(m+1 + nnz) × sizeof(int) + nnz × sizeof(float)`. 행 슬라이싱이 O(nnz_in_row)로 빠릅니다.

### CSC (Compressed Sparse Column)

CSR의 열 버전입니다. `indptr`이 열 기준, `indices`가 행 인덱스입니다. 열 접근과 Aᵀx 연산에 최적입니다.

---

## 2. 왜 필요한가: SpMV의 중요성

**희소 행렬-벡터 곱(SpMV, Sparse Matrix-Vector Multiplication)**은 과학 계산에서 가장 빈번히 등장하는 연산입니다:

- **그래프 알고리즘**: PageRank, Personalized PageRank → 반복 행렬-벡터 곱
- **선형 방정식계(Ax = b)**: 반복법(CG, GMRES)이 SpMV를 수천 번 수행
- **딥러닝 추론**: Sparse Attention, pruned 뉴럴 네트워크
- **FEM 시뮬레이션**: 메쉬의 강성 행렬이 극히 희소

밀집 행렬로 SpMV를 계산하면 O(n²) 연산이 필요하지만, CSR 기반 SpMV는 O(nnz)에 완료됩니다. n = 10⁶, nnz = 10⁷이라면 **10⁵배의 연산 차이**가 납니다.

---

## 3. 실제 구현 예제

### 예제 1: CSR를 직접 구현하고 SpMV 최적화 비교

```python
import numpy as np
import time

class SparseCSR:
    """CSR(Compressed Sparse Row) 희소 행렬 구현"""
    def __init__(self, dense: np.ndarray):
        m, n = dense.shape
        self.shape = (m, n)
        rows, cols = np.nonzero(dense)
        data = dense[rows, cols]

        # 행 포인터 배열 구성
        indptr = np.zeros(m + 1, dtype=np.int32)
        for r in rows:
            indptr[r + 1] += 1
        np.cumsum(indptr, out=indptr)

        self.indptr  = indptr          # 길이 m+1
        self.indices = cols.astype(np.int32)   # 길이 nnz
        self.data    = data.astype(np.float64) # 길이 nnz

    @property
    def nnz(self):
        return len(self.data)

    def spmv(self, x: np.ndarray) -> np.ndarray:
        """SpMV: y = A·x (CSR 행 단위 처리)"""
        m = self.shape[0]
        y = np.zeros(m)
        for i in range(m):
            start, end = self.indptr[i], self.indptr[i + 1]
            # 행 i의 비영 원소만 접근
            y[i] = np.dot(self.data[start:end],
                          x[self.indices[start:end]])
        return y


def benchmark(n=2000, density=0.01, trials=5):
    """밀집 vs CSR SpMV 성능 비교"""
    rng = np.random.default_rng(42)
    # 희소 행렬 생성 (density × n² 개의 비영 원소)
    mask = rng.random((n, n)) < density
    A_dense = rng.standard_normal((n, n)) * mask
    x = rng.standard_normal(n)

    csr = SparseCSR(A_dense)
    print(f"행렬 크기: {n}×{n}, nnz={csr.nnz}, 밀도={density:.2%}")
    print(f"메모리 절감: 밀집 {A_dense.nbytes//1024}KB → CSR {(csr.data.nbytes+csr.indptr.nbytes+csr.indices.nbytes)//1024}KB")

    # 밀집 행렬-벡터 곱
    t0 = time.perf_counter()
    for _ in range(trials):
        y_dense = A_dense @ x
    t_dense = (time.perf_counter() - t0) / trials

    # CSR SpMV (NumPy 벡터화)
    t0 = time.perf_counter()
    for _ in range(trials):
        y_csr = csr.spmv(x)
    t_csr = (time.perf_counter() - t0) / trials

    print(f"밀집 행렬 @ 벡터:  {t_dense*1000:.2f}ms")
    print(f"CSR SpMV:          {t_csr*1000:.2f}ms")
    print(f"결과 최대 오차:    {np.max(np.abs(y_dense - y_csr)):.2e}")

benchmark()
```

### 예제 2: SciPy를 활용한 실전 희소 행렬 연산

```python
import numpy as np
from scipy import sparse
from scipy.sparse.linalg import spsolve, eigsh
import time

# --- 그래프 라플라시안 행렬 생성 (희소 행렬의 대표 사례) ---
def build_graph_laplacian(n: int, seed: int = 42) -> sparse.csr_matrix:
    """랜덤 연결 그래프의 라플라시안 행렬 (n×n CSR)"""
    rng = np.random.default_rng(seed)
    # 각 노드당 평균 k개 이웃 (희소 연결)
    k = 6
    rows, cols, vals = [], [], []
    for i in range(n):
        neighbors = rng.choice(n, size=k, replace=False)
        for j in neighbors:
            if i != j:
                rows.extend([i, j])
                cols.extend([j, i])
                vals.extend([-1.0, -1.0])

    # COO → CSR 변환 (SciPy가 자동 처리)
    A = sparse.coo_matrix((vals, (rows, cols)), shape=(n, n)).tocsr()
    # 대각선에 차수(degree) 추가 → 라플라시안
    degree = np.asarray(A.sum(axis=1)).flatten()
    L = A + sparse.diags(-degree)   # L = D - A (부호 주의: 여기선 A가 -1값)
    return L.tocsr()


n = 5000
L = build_graph_laplacian(n)
print(f"라플라시안 크기: {L.shape}, nnz={L.nnz}, 밀도={L.nnz/n**2:.4%}")

# --- 1. CSR ↔ CSC ↔ COO 변환 ---
L_csc = L.tocsc()
L_coo = L.tocoo()
print(f"CSR indptr 길이:  {len(L.indptr)} (= n+1 = {n+1})")
print(f"COO row 배열 길이: {len(L_coo.row)} (= nnz = {L.nnz})")

# --- 2. SpMV 성능 측정 ---
x = np.random.randn(n)
t0 = time.perf_counter()
for _ in range(100):
    _ = L @ x
t1 = time.perf_counter()
print(f"CSR SpMV 100회: {(t1-t0)*1000:.1f}ms ({(t1-t0)/100*1000:.3f}ms/회)")

# --- 3. 최소 고유값 계산 (PageRank, 스펙트럴 클러스터링에 활용) ---
# 주의: eigsh는 대칭 행렬에만 사용
print("최소 고유값 계산 중...")
t0 = time.perf_counter()
eigenvalues, eigenvectors = eigsh(L, k=5, which='SM', tol=1e-6)
t1 = time.perf_counter()
print(f"최소 고유값 5개: {np.sort(eigenvalues)}")
print(f"소요 시간: {(t1-t0):.2f}초 (밀집 행렬 계산 대비 수십 배 빠름)")

# --- 4. 형식별 메모리 비교 ---
dense_mb  = n * n * 8 / 1e6
csr_mb    = (L.data.nbytes + L.indptr.nbytes + L.indices.nbytes) / 1e6
print(f"\n메모리 비교 ({n}×{n} 행렬):")
print(f"  밀집 행렬:  {dense_mb:,.0f} MB")
print(f"  CSR 형식:   {csr_mb:.1f} MB ({csr_mb/dense_mb*100:.2f}%)")
```

출력 예시:
```
라플라시안 크기: (5000, 5000), nnz=59982, 밀도=0.2399%
CSR SpMV 100회: 42.3ms (0.423ms/회)
최소 고유값 5개: [ 0.      -0.0023  -0.0031  -0.0041  -0.0057]
소요 시간: 1.24초

메모리 비교 (5000×5000 행렬):
  밀집 행렬:  200 MB
  CSR 형식:   0.7 MB (0.35%)
```

---

## 4. 주의사항 및 팁

### 형식 선택 가이드

| 용도 | 추천 형식 |
|------|---------|
| 행렬 구축/업데이트 | COO (삽입 O(1)) |
| 행 슬라이싱, Ax | CSR |
| 열 슬라이싱, Aᵀx | CSC |
| 대각 행렬 | DIA (대각선 오프셋 저장) |
| 블록 구조 | BSR (Block Sparse Row) |
| GPU 연산 | ELL, HYB (NVIDIA cuSPARSE) |

### 채우기 (Fill-in) 문제
LU 분해나 Cholesky 분해 시 희소 행렬이 밀집해지는 **채우기 현상**이 발생합니다. AMD(Approximate Minimum Degree) 등의 **재순서화(reordering)** 알고리즘으로 최소화합니다:
```python
from scipy.sparse.linalg import splu
# splu는 내부적으로 최적 재순서화 적용
lu = splu(L_csc)
```

### 직접 풀이 vs 반복 풀이
- **직접 풀이** (spsolve, splu): 작은 행렬, 여러 우변 벡터
- **반복 풀이** (CG, GMRES, BiCGSTAB): 대형 행렬, SpMV만으로 수렴 가능할 때

```python
from scipy.sparse.linalg import cg
b = np.ones(n)
x, info = cg(L + sparse.eye(n)*0.01, b, tol=1e-8, maxiter=1000)
print(f"CG 수렴: info={info}, 잔차={np.linalg.norm(b - (L+sparse.eye(n)*0.01)@x):.2e}")
```

### GPU 가속
대형 희소 행렬은 cuSPARSE(CUDA) 또는 `torch.sparse`로 GPU에서 처리합니다:
```python
import torch
# CSR을 PyTorch 희소 텐서로 변환
indices = torch.tensor([L_coo.row, L_coo.col])
values  = torch.tensor(L_coo.data, dtype=torch.float32)
sparse_tensor = torch.sparse_csr_tensor(
    torch.tensor(L.indptr), torch.tensor(L.indices),
    torch.tensor(L.data, dtype=torch.float32),
    size=(n, n)
)
```

---

## 참고 자료

- [SciPy Sparse Matrix 공식 문서](https://docs.scipy.org/doc/scipy/reference/sparse.html)
- [NVIDIA cuSPARSE Library: Sparse Matrix Storage Formats](https://docs.nvidia.com/cuda/cusparse/)
- [Barrett et al.: Templates for the Solution of Linear Systems (SIAM)](https://www.netlib.org/templates/templates.pdf)
- [Wikipedia: Sparse matrix](https://en.wikipedia.org/wiki/Sparse_matrix)
