---
layout: post
title: "능동 학습(Active Learning) 완전 정복: 최소 레이블로 최대 성능을 달성하는 ML 패러다임"
date: 2026-12-16
categories: [cs, computer-science]
tags: [active-learning, machine-learning, uncertainty-sampling, query-by-committee, annotation, label-efficiency]
---

머신러닝 모델을 훈련하려면 레이블된 데이터가 필요합니다. 그런데 레이블링은 비쌉니다. 의료 영상 분류라면 전문 방사선의가, 법률 문서 분류라면 변호사가 직접 검토해야 합니다. 레이블 한 건에 수만 원이 드는 경우도 흔합니다. 반면 레이블 없는 데이터는 대부분 무한에 가깝게 존재합니다.

**능동 학습(Active Learning)**은 이 비대칭성을 활용합니다. 모델이 "어떤 데이터를 레이블해야 가장 많이 배울 수 있는가"를 스스로 판단해 선택하게 함으로써, 무작위 샘플링보다 훨씬 적은 레이블로 동등한 성능을 달성합니다. Burr Settles의 연구(2009)에 따르면 능동 학습은 무작위 선택 대비 50~90%의 레이블 비용을 절감할 수 있습니다.

## 1. 능동 학습의 세 가지 시나리오

능동 학습에는 데이터가 어떻게 주어지는지에 따라 세 가지 프레임워크가 있습니다.

### 1.1 풀 기반 샘플링 (Pool-Based Sampling)

가장 일반적인 설정입니다. 대규모 레이블 없는 데이터 풀 U가 존재하고, 모델은 이 중에서 레이블할 가치가 가장 높은 인스턴스를 선택합니다.

```
[ 레이블된 풀 L ] ←─────────────────────────────────────────
                                                            ↑ Oracle 레이블링
[ 레이블 없는 풀 U ] → 쿼리 전략 → 가장 유익한 x* 선택 ──→ ┘
        ↓ 반복
     모델 재훈련 → 성능 향상
```

### 1.2 스트림 기반 선택적 샘플링 (Stream-Based Selective Sampling)

데이터가 스트림으로 하나씩 도착합니다. 모델은 각 인스턴스를 보고 레이블을 요청할지 버릴지 즉시 결정합니다. IoT 센서 데이터나 실시간 텍스트 분류에 적합합니다.

### 1.3 멤버십 쿼리 합성 (Membership Query Synthesis)

모델이 임의의 인스턴스를 직접 생성해 레이블을 요청합니다. 훈련 분포를 벗어날 수 있어 실제 도메인에서는 사용이 제한적이나, 로봇공학이나 시뮬레이션 환경에서 유용합니다.

## 2. 쿼리 전략: 무엇을 물어봐야 하는가

쿼리 전략은 능동 학습의 핵심입니다. 어떤 인스턴스가 모델 학습에 가장 도움이 될지를 결정합니다.

### 2.1 불확실성 샘플링 (Uncertainty Sampling)

가장 단순하고 효과적인 전략입니다. 모델이 가장 확신하지 못하는 인스턴스를 선택합니다.

**최소 신뢰도 (Least Confidence)**:

```
x* = argmin P(ŷ | x)
      x∈U
```

가장 높은 클래스 확률이 가장 낮은 인스턴스를 선택합니다. 이진 분류에서는 P(y=1|x)가 0.5에 가장 가까운 샘플입니다.

**마진 샘플링 (Margin Sampling)**:

```
x* = argmin [ P(ŷ₁ | x) - P(ŷ₂ | x) ]
      x∈U
```

1위와 2위 클래스 확률 차이가 가장 작은 샘플을 선택합니다. 다중 클래스 문제에 효과적입니다.

**엔트로피 샘플링 (Entropy Sampling)**:

```
x* = argmax [ -Σᵢ P(yᵢ | x) log P(yᵢ | x) ]
      x∈U
```

예측 분포의 엔트로피(불확실성)가 가장 높은 샘플을 선택합니다. 모든 클래스에 걸쳐 불확실성을 고루 측정합니다.

```python
import numpy as np
from sklearn.datasets import make_classification
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split

def least_confidence(probs: np.ndarray) -> np.ndarray:
    """최소 신뢰도 점수 (높을수록 불확실)."""
    max_probs = probs.max(axis=1)
    return 1.0 - max_probs

def margin_sampling(probs: np.ndarray) -> np.ndarray:
    """마진 샘플링 점수 (낮을수록 불확실)."""
    sorted_probs = np.sort(probs, axis=1)[:, ::-1]
    return sorted_probs[:, 0] - sorted_probs[:, 1]

def entropy_sampling(probs: np.ndarray) -> np.ndarray:
    """엔트로피 점수 (높을수록 불확실)."""
    eps = 1e-10
    return -np.sum(probs * np.log(probs + eps), axis=1)

def query_by_uncertainty(model, X_pool: np.ndarray,
                         n_query: int, strategy: str = "entropy") -> np.ndarray:
    """풀에서 n_query개의 가장 불확실한 인스턴스 인덱스를 반환."""
    probs = model.predict_proba(X_pool)
    
    if strategy == "least_confidence":
        scores = least_confidence(probs)
        indices = np.argsort(scores)[::-1][:n_query]
    elif strategy == "margin":
        scores = margin_sampling(probs)
        indices = np.argsort(scores)[:n_query]  # 낮은 마진 = 불확실
    else:  # entropy
        scores = entropy_sampling(probs)
        indices = np.argsort(scores)[::-1][:n_query]
    
    return indices
```

### 2.2 위원회에 의한 쿼리 (Query-By-Committee, QBC)

여러 모델(위원회)을 각기 다른 방식으로 훈련하고, 위원회 모델들이 가장 의견이 갈리는(disagreement가 큰) 인스턴스를 쿼리합니다. 이는 버전 공간(version space)을 가장 빠르게 축소합니다.

```python
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier
from sklearn.svm import SVC
import numpy as np

class QueryByCommittee:
    def __init__(self, n_members: int = 5):
        self.committee = [
            DecisionTreeClassifier(max_depth=d, random_state=i)
            for i, d in enumerate(range(2, 2 + n_members))
        ]
    
    def fit(self, X_labeled, y_labeled):
        # 각 위원회 멤버를 부트스트랩 샘플로 훈련
        n = len(X_labeled)
        for member in self.committee:
            idx = np.random.choice(n, size=n, replace=True)
            member.fit(X_labeled[idx], y_labeled[idx])
    
    def vote_entropy(self, X_pool: np.ndarray) -> np.ndarray:
        """각 인스턴스에 대한 위원회 투표의 엔트로피를 계산."""
        n_classes = self.committee[0].n_classes_
        votes = np.zeros((len(X_pool), n_classes))
        
        for member in self.committee:
            preds = member.predict(X_pool)
            for i, cls in enumerate(preds):
                votes[i, cls] += 1
        
        # 투표 비율로 엔트로피 계산
        probs = votes / len(self.committee)
        eps = 1e-10
        entropy = -np.sum(probs * np.log(probs + eps), axis=1)
        return entropy
    
    def query(self, X_pool: np.ndarray, n_query: int) -> np.ndarray:
        entropy = self.vote_entropy(X_pool)
        return np.argsort(entropy)[::-1][:n_query]
```

## 3. 완전한 능동 학습 루프 구현

다음은 풀 기반 능동 학습의 전체 루프를 구현한 예제입니다.

```python
import numpy as np
from sklearn.datasets import make_classification
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt

def active_learning_loop(
    X_train, y_train, X_test, y_test,
    initial_labeled: int = 10,
    n_query_per_iter: int = 5,
    n_iterations: int = 20,
    strategy: str = "entropy"
):
    """
    능동 학습 루프.
    Returns: (iterations, accuracy_history)
    """
    n = len(X_train)
    rng = np.random.default_rng(42)
    
    # 초기 레이블된 인덱스 (무작위 선택)
    labeled_idx = set(rng.choice(n, initial_labeled, replace=False))
    pool_idx = set(range(n)) - labeled_idx
    
    accuracy_history = []
    
    for iteration in range(n_iterations):
        # 현재 레이블 세트로 모델 훈련
        L_idx = list(labeled_idx)
        model = LogisticRegression(max_iter=1000, random_state=42)
        model.fit(X_train[L_idx], y_train[L_idx])
        
        # 테스트 정확도 기록
        acc = accuracy_score(y_test, model.predict(X_test))
        accuracy_history.append(acc)
        print(f"Iter {iteration+1:2d}: labeled={len(labeled_idx):3d}, "
              f"accuracy={acc:.4f}")
        
        if not pool_idx:
            break
        
        # 쿼리: 가장 불확실한 인스턴스 선택
        P_idx = list(pool_idx)
        X_pool = X_train[P_idx]
        query_local_idx = query_by_uncertainty(model, X_pool, n_query_per_iter, strategy)
        query_global_idx = [P_idx[i] for i in query_local_idx]
        
        # 레이블 추가 (Oracle이 레이블링한다고 가정)
        labeled_idx.update(query_global_idx)
        pool_idx -= set(query_global_idx)
    
    return accuracy_history


# 실험: 능동 학습 vs 무작위 샘플링 비교
X, y = make_classification(n_samples=2000, n_features=20,
                            n_informative=10, random_state=42)
X_train, X_test = X[:1500], X[1500:]
y_train, y_test = y[:1500], y[1500:]

print("=== 능동 학습 (엔트로피 샘플링) ===")
al_history = active_learning_loop(
    X_train, y_train, X_test, y_test,
    initial_labeled=10, n_query_per_iter=5, n_iterations=20,
    strategy="entropy"
)
```

## 4. 밀도 가중 불확실성 샘플링

순수 불확실성 샘플링의 약점은 아웃라이어를 선택하는 경향입니다. 아웃라이어는 불확실하지만 대표성이 없어 학습에 도움이 되지 않습니다. **정보 밀도(Information Density)** 방법은 불확실성과 함께 해당 인스턴스가 얼마나 대표적인지도 고려합니다.

```python
from sklearn.metrics.pairwise import cosine_similarity

def information_density(model, X_pool: np.ndarray,
                        X_all: np.ndarray, beta: float = 1.0) -> np.ndarray:
    """
    정보 밀도 = 불확실성 × 평균 유사도^beta
    beta가 클수록 밀도를 더 중요하게 봄
    """
    # 불확실성 계산
    probs = model.predict_proba(X_pool)
    eps = 1e-10
    uncertainty = -np.sum(probs * np.log(probs + eps), axis=1)
    
    # 전체 데이터에 대한 평균 코사인 유사도
    sim_matrix = cosine_similarity(X_pool, X_all)
    avg_similarity = sim_matrix.mean(axis=1)
    
    # 정보 밀도 점수
    scores = uncertainty * (avg_similarity ** beta)
    return scores
```

## 5. 주의사항과 팁

**콜드 스타트 문제**: 모델이 아직 아무것도 모를 때(초기 레이블 없음) 쿼리 전략이 무작위와 다를 바 없습니다. 클러스터링 기반 초기화나 Core-Set 방법으로 대표적인 초기 셋을 먼저 선택하는 것이 좋습니다.

**레이블 품질**: Oracle(레이블러)이 항상 완벽하지 않습니다. 노이즈 레이블을 다루는 Robust Active Learning이나, 여러 Annotator의 의견을 집계하는 방법을 고려해야 합니다.

**배치 능동 학습**: 한 번에 하나씩 쿼리하면 Oracle과 모델 재훈련이 과도하게 발생합니다. 한 번에 k개를 선택하는 Batch Active Learning에서는 선택된 샘플 간 다양성도 고려해야 합니다(탐욕적 Core-Set, BALD 등).

**딥러닝과의 통합**: 딥러닝 모델에서 불확실성 추정은 까다롭습니다. MC Dropout(훈련 시의 드롭아웃을 추론 시에도 유지해 여러 번 예측), Deep Ensembles, 또는 베이지안 딥러닝(BNN)을 활용합니다.

**종료 기준**: 성능 향상 폭이 임계값 이하로 떨어지거나, 레이블 예산이 소진되거나, 불확실성 점수의 최댓값이 기준 이하로 내려가면 종료합니다.

**도메인 이동(Domain Shift)**: 테스트 분포가 풀 데이터와 다를 때 불확실성 샘플링이 오히려 나쁜 샘플을 고를 수 있습니다. 이때는 테스트 분포의 샘플을 쿼리 전략에 포함하는 Domain Adaptation 기법과 결합합니다.

## 참고 자료

- [modAL: 파이썬 능동 학습 프레임워크](https://github.com/modAL-python/modAL)
- [scikit-learn 준지도 학습 모듈](https://github.com/scikit-learn/scikit-learn/blob/main/sklearn/semi_supervised/_self_training.py)
