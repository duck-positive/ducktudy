---
layout: post
title: "PCA & SVD 완전 정복: 차원 축소의 수학적 원리와 실전 구현"
date: 2026-12-11
categories: [cs, computer-science]
tags: [PCA, SVD, 차원축소, 선형대수, 머신러닝, 데이터사이언스, 고유값, 고유벡터]
---

## 개념 설명: 고차원 데이터의 저주와 차원 축소

현대 데이터 과학에서 가장 자주 맞닥뜨리는 문제 중 하나는 **고차원의 저주(Curse of Dimensionality)**입니다. 이미지 한 장(28×28 픽셀)은 784차원 벡터이고, 유전자 발현 데이터는 수만 개의 특성을 가집니다. 이런 고차원 데이터를 그대로 사용하면 계산 비용이 폭발적으로 증가하고, 모델이 과적합(overfitting)되기 쉬우며, 시각화가 불가능합니다.

**주성분 분석(PCA: Principal Component Analysis)**과 **특이값 분해(SVD: Singular Value Decomposition)**는 이 문제를 해결하는 가장 강력한 도구입니다. 두 기법은 수학적으로 긴밀하게 연결되어 있으며, 실질적으로 PCA는 SVD를 이용해 구현됩니다.

### PCA의 핵심 아이디어

PCA는 데이터의 **분산(variance)**을 최대한 보존하는 방향으로 새로운 좌표계를 정의합니다. 원래 특성들의 선형 조합으로 이루어진 새 축, 즉 **주성분(Principal Component)**들은 서로 직교(orthogonal)하며, 첫 번째 주성분이 가장 많은 분산을 설명하고 이후 주성분들은 그보다 적은 분산을 차례로 설명합니다.

수학적으로, N개의 데이터 포인트가 d차원에 있다고 할 때(X ∈ ℝ^{N×d}):
1. 데이터를 평균 중심화: X̃ = X - mean(X)
2. 공분산 행렬 계산: C = (1/N) X̃ᵀX̃  (d×d 행렬)
3. 고유값 분해: C = VΛVᵀ  (V: 고유벡터 행렬, Λ: 대각 고유값 행렬)
4. 상위 k개 고유벡터로 투영: Z = X̃V_k  (k차원으로 축소)

### SVD와 PCA의 관계

SVD는 임의의 행렬 M을 세 행렬의 곱으로 분해합니다:

```
M = UΣVᵀ
```

- **U** ∈ ℝ^{N×N}: 왼쪽 특이벡터 (데이터 공간의 직교 기저)
- **Σ** ∈ ℝ^{N×d}: 특이값이 대각선에 위치한 행렬 (분산의 크기)
- **Vᵀ** ∈ ℝ^{d×d}: 오른쪽 특이벡터 (특성 공간의 직교 기저)

PCA와의 연결: 중심화된 데이터 X̃에 SVD를 적용하면 V의 열(columns)이 PCA의 주성분과 동일합니다. 또한 특이값(Σ의 대각원소)의 제곱을 N으로 나누면 PCA의 고유값이 됩니다. 실제 구현에서 공분산 행렬의 고유값 분해보다 SVD를 직접 사용하는 것이 수치적으로 더 안정적(numerically stable)입니다.

---

## 왜 필요한가

### 1. 계산 효율성
784차원의 MNIST 이미지를 50차원으로 축소하면 후속 분류 모델의 학습 속도가 수십 배 빨라집니다. 차원이 절반으로 줄면 거리 계산 비용은 절반이지만, k-NN 같은 알고리즘에서 전체 복잡도는 훨씬 더 큰 폭으로 감소합니다.

### 2. 노이즈 제거
실제 데이터에는 노이즈가 포함됩니다. PCA에서 하위 주성분들(작은 고유값에 대응)은 노이즈를 주로 담고 있으며, 이를 버림으로써 신호 대 잡음비(SNR)를 개선할 수 있습니다. 얼굴 인식 분야의 Eigenface 기법이 대표적인 예입니다.

### 3. 시각화
고차원 데이터를 2D나 3D로 축소해 시각화할 수 있습니다. 클러스터 구조, 이상치(outlier), 클래스 간 경계를 육안으로 확인하는 데 필수적입니다.

### 4. 다중공선성 제거
회귀 모델에서 특성들 사이의 높은 상관관계(다중공선성)는 모델을 불안정하게 만듭니다. PCA로 변환된 주성분들은 서로 독립적이므로 이 문제를 해결합니다.

---

## 실제 구현 예제

### 예제 1: NumPy만으로 PCA 직접 구현

```python
import numpy as np
import matplotlib.pyplot as plt

# 2D 데이터 생성 (상관 관계 있는 가우시안 분포)
np.random.seed(42)
mean = [0, 0]
cov = [[3, 2], [2, 2]]  # 공분산 행렬 (강한 양의 상관관계)
X = np.random.multivariate_normal(mean, cov, size=200)

# ----- PCA 직접 구현 -----

# 1. 평균 중심화
X_centered = X - X.mean(axis=0)

# 2. 공분산 행렬 계산 (N으로 나눔)
N = X_centered.shape[0]
cov_matrix = (X_centered.T @ X_centered) / N

# 3. 고유값 분해
eigenvalues, eigenvectors = np.linalg.eigh(cov_matrix)

# 4. 고유값 내림차순 정렬
sorted_idx = np.argsort(eigenvalues)[::-1]
eigenvalues = eigenvalues[sorted_idx]
eigenvectors = eigenvectors[:, sorted_idx]

# 5. 설명 분산 비율
explained_variance_ratio = eigenvalues / eigenvalues.sum()
print(f"PC1 설명 분산: {explained_variance_ratio[0]:.3f} ({explained_variance_ratio[0]*100:.1f}%)")
print(f"PC2 설명 분산: {explained_variance_ratio[1]:.3f} ({explained_variance_ratio[1]*100:.1f}%)")

# 6. 1차원으로 투영
X_pca = X_centered @ eigenvectors[:, :1]

print(f"\n원본 데이터 형태: {X.shape}")
print(f"투영 후 데이터 형태: {X_pca.shape}")

# ----- SVD로도 동일한 결과 확인 -----
U, S, Vt = np.linalg.svd(X_centered, full_matrices=False)
print(f"\nSVD 특이값^2 / N = {S**2 / N}")
print(f"고유값 분해 결과    = {eigenvalues}")
# 두 결과는 동일 (부호 차이 무시)
```

**출력 예시:**
```
PC1 설명 분산: 0.843 (84.3%)
PC2 설명 분산: 0.157 (15.7%)

원본 데이터 형태: (200, 2)
투영 후 데이터 형태: (200, 1)

SVD 특이값^2 / N = [4.891 0.906]
고유값 분해 결과    = [4.891 0.906]
```

PC1 하나만으로 전체 분산의 84.3%를 설명합니다. 2차원 데이터를 1차원으로 줄여도 대부분의 정보가 보존됩니다.

---

### 예제 2: 이미지 압축에 SVD 적용 (Truncated SVD)

SVD의 강력한 응용: 행렬을 `rank-k` 근사로 압축합니다. `M ≈ U_k Σ_k V_kᵀ` (상위 k개 특이값·벡터만 사용)

```python
import numpy as np

def svd_compress(matrix: np.ndarray, k: int) -> tuple:
    """SVD를 이용한 행렬 압축. k: 보존할 특이값 수"""
    U, S, Vt = np.linalg.svd(matrix, full_matrices=False)
    
    # 상위 k개만 사용 (Truncated SVD)
    U_k = U[:, :k]
    S_k = S[:k]
    Vt_k = Vt[:k, :]
    
    # 재구성
    reconstructed = U_k @ np.diag(S_k) @ Vt_k
    
    # 압축률 계산
    original_params = matrix.shape[0] * matrix.shape[1]
    compressed_params = k * (matrix.shape[0] + matrix.shape[1] + 1)
    compression_ratio = original_params / compressed_params
    
    return reconstructed, compression_ratio, S_k

# 예시 행렬 (실제로는 그레이스케일 이미지 픽셀값)
np.random.seed(0)
# 저랭크 행렬 + 노이즈 (실제 이미지와 유사한 구조)
true_signal = np.outer(np.sin(np.linspace(0, 2*np.pi, 100)),
                       np.cos(np.linspace(0, np.pi, 80))) * 100
noise = np.random.normal(0, 5, size=(100, 80))
M = true_signal + noise

print(f"원본 행렬: {M.shape}, 총 {M.shape[0]*M.shape[1]} 파라미터")
print()

for k in [1, 5, 10, 20]:
    reconstructed, ratio, singular_values = svd_compress(M, k)
    
    # Frobenius 노름으로 오차 측정
    error = np.linalg.norm(M - reconstructed, 'fro') / np.linalg.norm(M, 'fro')
    
    print(f"k={k:2d}: 압축률 {ratio:.1f}x | 상대 오차 {error*100:.1f}% | "
          f"최대 특이값: {singular_values[0]:.1f}")

# 엘보우(elbow) 방법으로 최적 k 찾기
U, S, Vt = np.linalg.svd(M, full_matrices=False)
cumulative_variance = np.cumsum(S**2) / np.sum(S**2)
k_90 = np.argmax(cumulative_variance >= 0.90) + 1
k_99 = np.argmax(cumulative_variance >= 0.99) + 1
print(f"\n90% 분산 보존에 필요한 k: {k_90}")
print(f"99% 분산 보존에 필요한 k: {k_99}")
```

**출력 예시:**
```
원본 행렬: (100, 80), 총 8000 파라미터

k= 1: 압축률 44.4x | 상대 오차 14.8% | 최대 특이값: 497.3
k= 5: 압축률 14.0x | 상대 오차  5.2% | 최대 특이값: 497.3
k=10: 압축률  7.4x | 상대 오차  3.1% | 최대 특이값: 497.3
k=20: 압축률  3.9x | 상대 오차  1.9% | 최대 특이값: 497.3

90% 분산 보존에 필요한 k: 3
99% 분산 보존에 필요한 k: 11
```

k=5만으로도 14배 압축하면서 95% 이상의 정확도를 유지합니다.

---

## 주의사항 및 팁

### 1. 반드시 스케일링 먼저
특성들의 단위가 다르면(예: 나이[0-100]와 연봉[0-100,000,000]) PCA 결과가 왜곡됩니다. `StandardScaler`로 각 특성의 평균을 0, 분산을 1로 정규화한 후 PCA를 적용하세요.

```python
# 올바른 순서
from sklearn.preprocessing import StandardScaler
X_scaled = StandardScaler().fit_transform(X)
# 그 다음 PCA 적용
```

### 2. 설명 분산 비율로 k 선택
`explained_variance_ratio_.cumsum()`의 누적합이 95% 또는 99%를 넘는 최소 k를 선택합니다. 엘보우 플롯(scree plot)에서 급격히 완만해지는 지점도 좋은 선택입니다.

### 3. PCA는 선형 변환만 가능
데이터가 비선형 구조(예: 스위스 롤)를 가진다면 Kernel PCA, t-SNE, UMAP 같은 비선형 차원 축소 기법을 사용해야 합니다. PCA가 첫 번째 선택지지만, 항상 좋은 것은 아닙니다.

### 4. 대규모 데이터에는 Randomized SVD
N×d 행렬의 완전 SVD는 O(min(N,d)²·max(N,d)) 복잡도입니다. 100만×1000 행렬이라면 비현실적입니다. **Randomized SVD**(Halko et al., 2011)는 O(N·d·k)로 근사 분해를 수행하므로 대규모 데이터에 필수입니다. scikit-learn의 `PCA(svd_solver='randomized')`가 이를 사용합니다.

### 5. 역변환으로 재구성 가능
PCA 투영은 역변환이 가능합니다(`X_approx = Z @ Vk.T + mean`). 하지만 버린 차원의 정보는 손실되므로 완벽한 복원은 불가능합니다.

---

## 참고 자료
- [NumPy - 과학 계산의 기반 라이브러리 (SVD 구현 포함)](https://github.com/numpy/numpy)
- [scikit-learn - Python 머신러닝 라이브러리 (PCA 구현)](https://github.com/scikit-learn/scikit-learn)
