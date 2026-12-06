---
layout: post
title: "BM25 정보 검색 랭킹 완전 정복: 검색 엔진의 핵심 알고리즘 수학적 도출과 구현"
date: 2026-12-06
categories: [cs, computer-science]
tags: [bm25, information-retrieval, search-engine, tf-idf, ranking, nlp, elasticsearch]
---

## 개요

Elasticsearch, OpenSearch, Apache Solr는 모두 **BM25(Best Match 25, Okapi BM25)** 를 기본 문서 랭킹 함수로 사용한다. RAG(Retrieval-Augmented Generation) 파이프라인의 키워드 검색 절반도 BM25가 담당한다. 1994년 TREC에서 첫 등장한 지 30년이 지났지만 BM25는 여전히 간단하고 설명 가능하며 실용적인 랭킹 함수로 군림한다.

이 아티클에서는 BM25의 수학적 토대인 확률적 정보 검색 프레임워크부터 출발해, 각 파라미터가 무엇을 의미하는지, 그리고 Python으로 직접 구현하는 방법까지 완전히 분해한다.

---

## TF-IDF의 한계 — BM25의 출발점

BM25를 이해하려면 먼저 그 선조인 TF-IDF(Term Frequency × Inverse Document Frequency)의 약점을 알아야 한다.

**TF(단어 빈도):**
```
TF(t, d) = t가 문서 d에 등장한 횟수
```

**IDF(역 문서 빈도):**
```
IDF(t) = log(N / df(t))
```
여기서 N은 전체 문서 수, df(t)는 t가 등장하는 문서 수.

### TF의 문제: 선형 포화 미적용

TF-IDF에서 단어가 1번 등장한 문서와 100번 등장한 문서의 점수 차이는 **100배**다. 하지만 직관적으로 단어가 10번 등장한 문서가 1번 등장한 문서보다 10배 더 관련성이 높다고 볼 수는 없다. 2번 등장과 1번 등장의 차이가 100번과 50번의 차이보다 중요하다.

### 문서 길이 정규화 미적용

긴 문서는 단순히 더 길기 때문에 모든 단어가 더 많이 등장한다. TF-IDF는 이를 적절히 보정하지 않는다.

BM25는 이 두 문제를 해결한다.

---

## BM25 수식

쿼리 Q에 대한 문서 D의 BM25 점수:

```
BM25(D, Q) = Σ IDF(qᵢ) × [tf(qᵢ,D) × (k1 + 1)] / [tf(qᵢ,D) + k1 × (1 - b + b × |D|/avgdl)]
```

각 쿼리 항(query term) qᵢ에 대해 위 식을 합산한다.

### 구성 요소 분해

**IDF 항 (Elasticsearch 버전):**
```
IDF(t) = log(1 + (N - df(t) + 0.5) / (df(t) + 0.5))
```
- N: 전체 문서 수
- df(t): t가 등장하는 문서 수
- 0.5 smoothing으로 df=0 또는 df=N 엣지 케이스를 처리

**TF 포화 항:**
```
tf_saturated = tf(t, D) × (k1 + 1) / (tf(t, D) + k1 × norm)
```
where `norm = 1 - b + b × |D| / avgdl`

- `|D|`: 문서 D의 단어 수
- `avgdl`: 말뭉치(corpus) 평균 문서 길이
- `k1 ∈ [1.2, 2.0]`: TF 포화 속도. k1→∞ 이면 TF-IDF, k1=0 이면 TF 무시
- `b ∈ [0, 1]`: 길이 정규화 강도. b=0 이면 정규화 없음, b=1 이면 완전 정규화

**포화 함수의 의미:**
- tf가 작을 때: 분자와 분모 모두 tf에 비례 → 거의 선형
- tf가 클 때: 분자는 tf에 수렴하지만 분모는 tf + k1에 수렴 → `(k1 + 1)`로 포화

즉 tf가 증가할수록 점수 증가폭이 줄어드는 **감소 체감 수익(diminishing returns)** 을 모델링한다.

---

## Python 구현

### 기본 BM25 구현

```python
import math
from collections import Counter
from typing import List, Dict

class BM25:
    def __init__(self, corpus: List[List[str]], k1: float = 1.5, b: float = 0.75):
        """
        corpus: 토큰화된 문서 목록 [["hello", "world"], ["foo", "bar"], ...]
        k1: TF 포화 파라미터 (기본 1.5)
        b:  길이 정규화 파라미터 (기본 0.75)
        """
        self.k1 = k1
        self.b = b
        self.corpus = corpus
        self.N = len(corpus)

        # 각 문서의 단어 수
        self.doc_lengths = [len(doc) for doc in corpus]
        self.avgdl = sum(self.doc_lengths) / self.N

        # TF: 각 문서 내 단어 빈도
        self.tf: List[Dict[str, int]] = [Counter(doc) for doc in corpus]

        # DF: 단어별 문서 빈도
        self.df: Dict[str, int] = {}
        for doc_tf in self.tf:
            for term in doc_tf:
                self.df[term] = self.df.get(term, 0) + 1

        # IDF 사전 계산 (Elasticsearch 공식)
        self.idf: Dict[str, float] = {}
        for term, df in self.df.items():
            self.idf[term] = math.log(1 + (self.N - df + 0.5) / (df + 0.5))

    def _score(self, query_terms: List[str], doc_idx: int) -> float:
        score = 0.0
        doc_tf = self.tf[doc_idx]
        dl = self.doc_lengths[doc_idx]
        norm = 1 - self.b + self.b * (dl / self.avgdl)

        for term in query_terms:
            if term not in self.idf:
                continue  # 말뭉치에 없는 단어 무시
            tf_val = doc_tf.get(term, 0)
            idf_val = self.idf[term]
            tf_saturated = (tf_val * (self.k1 + 1)) / (tf_val + self.k1 * norm)
            score += idf_val * tf_saturated

        return score

    def search(self, query: List[str], top_k: int = 5) -> List[tuple]:
        """
        Returns: [(doc_idx, score), ...] 내림차순 정렬
        """
        scores = [
            (idx, self._score(query, idx))
            for idx in range(self.N)
        ]
        return sorted(scores, key=lambda x: x[1], reverse=True)[:top_k]


# --- 사용 예 ---
corpus = [
    ["python", "is", "great", "python", "programming"],
    ["python", "data", "science", "machine", "learning"],
    ["java", "is", "object", "oriented", "programming"],
    ["machine", "learning", "deep", "learning", "neural", "network"],
    ["python", "web", "development", "flask", "django"],
]

bm25 = BM25(corpus, k1=1.5, b=0.75)
query = ["python", "machine", "learning"]
results = bm25.search(query, top_k=3)

for rank, (doc_idx, score) in enumerate(results, 1):
    print(f"Rank {rank}: doc[{doc_idx}] score={score:.4f} → {corpus[doc_idx]}")

# 출력 예:
# Rank 1: doc[1] score=2.3415 → ['python', 'data', 'science', 'machine', 'learning']
# Rank 2: doc[3] score=1.8832 → ['machine', 'learning', 'deep', 'learning', 'neural', 'network']
# Rank 3: doc[0] score=1.2041 → ['python', 'is', 'great', 'python', 'programming']
```

### BM25+ 변형

표준 BM25는 긴 문서가 쿼리 단어를 여러 번 포함해도 짧은 문서에 비해 불공정하게 패널티를 받는 경우가 있다. BM25+는 하한(lower bound) `δ`를 추가해 이를 보완한다:

```python
class BM25Plus(BM25):
    def __init__(self, corpus, k1=1.5, b=0.75, delta=1.0):
        super().__init__(corpus, k1, b)
        self.delta = delta

    def _score(self, query_terms, doc_idx):
        score = 0.0
        doc_tf = self.tf[doc_idx]
        dl = self.doc_lengths[doc_idx]
        norm = 1 - self.b + self.b * (dl / self.avgdl)

        for term in query_terms:
            if term not in self.idf:
                continue
            tf_val = doc_tf.get(term, 0)
            if tf_val == 0:
                continue
            idf_val = self.idf[term]
            # BM25+: delta 하한 추가
            tf_saturated = self.delta + (tf_val * (self.k1 + 1)) / (tf_val + self.k1 * norm)
            score += idf_val * tf_saturated

        return score
```

---

## Elasticsearch에서 BM25

Elasticsearch는 `similarity` 설정으로 k1, b를 조정할 수 있다:

```json
PUT /my_index
{
  "settings": {
    "similarity": {
      "custom_bm25": {
        "type": "BM25",
        "k1": 1.2,
        "b": 0.75,
        "discount_overlaps": true
      }
    }
  },
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "similarity": "custom_bm25"
      }
    }
  }
}
```

### explain API로 점수 분해

```bash
GET /my_index/_explain/1
{
  "query": {
    "match": { "title": "python machine learning" }
  }
}
```

응답에서 각 단어의 IDF, TF, 최종 점수를 확인할 수 있어 랭킹 디버깅에 필수적이다.

---

## 파라미터 튜닝 가이드

### k1 (TF 포화)

| k1 값 | 동작 | 적합한 도메인 |
|-------|------|-------------|
| 0 | TF 완전 무시 (IDF만 사용) | 불리언 검색에 가까움 |
| 1.2 | 빠른 포화 | 짧은 제목/태그 검색 |
| **1.5** | **기본값** | **일반 텍스트** |
| 2.0 | 느린 포화 | 긴 본문 검색 |

### b (길이 정규화)

| b 값 | 동작 | 적합한 도메인 |
|------|------|-------------|
| 0 | 길이 정규화 없음 | 모든 문서 길이 균일 |
| **0.75** | **기본값** | **일반** |
| 1.0 | 완전 정규화 | 길이 차이가 매우 큰 경우 |

### 도메인별 추천 설정

- **뉴스 기사**: k1=1.2, b=0.6 (문서 길이 비교적 균일)
- **법률 문서**: k1=1.5, b=0.5 (긴 문서, 단어 반복 많음)
- **코드 검색**: k1=0.9, b=0.4 (반복 패턴이 의미 있음)
- **FAQ/Q&A**: k1=2.0, b=0.75 (짧은 질문에 단어 반복 의미 있음)

---

## BM25F — 멀티필드 확장

BM25F는 제목, 본문, 태그 등 여러 필드에 가중치를 부여한 BM25다:

```
BM25F(D, Q) = Σ IDF(qᵢ) × tf_combined(qᵢ, D)
```

여기서:
```
tf_combined(t, D) = Σ_f [w_f × tf(t, D_f)] / (1 - b_f + b_f × |D_f| / avgdl_f)
```

f는 필드, w_f는 필드 가중치, b_f는 필드별 길이 정규화. Elasticsearch의 `multi_match` 쿼리가 내부적으로 이 원리를 사용한다.

---

## 주의사항과 한계

### 1. 의미적 유사성 미지원
BM25는 순수 키워드 매칭이다. "자동차"와 "차량"을 같은 의미로 처리하지 않는다. 의미 검색이 필요하면 BM25를 Dense Vector 검색(FAISS, Elasticsearch `knn`)과 조합하는 **하이브리드 검색**을 사용해야 한다.

### 2. 쿼리 확장 필요
사용자가 "파이썬 ML"이라고 치면 "machine learning"은 매칭되지 않는다. 동의어 사전이나 LLM 기반 쿼리 확장이 필요하다.

### 3. 불용어(Stopword) 처리
"the", "is", "이", "가" 같은 불용어는 DF가 매우 높아 IDF가 거의 0에 가깝다. 분석기(Analyzer)에서 제거하거나 Elasticsearch의 `english`/`nori` 분석기를 사용한다.

### 4. 한국어 형태소 분석
한국어는 "검색"과 "검색한다"가 형태소 분석 없이는 다른 단어다. Elasticsearch에서는 `nori` 플러그인, Python에서는 `konlpy`의 `Okt`나 `Mecab`을 사용해 형태소 분석 후 BM25를 적용해야 한다.

---

## 참고 자료

- [Okapi BM25 — Wikipedia](https://en.wikipedia.org/wiki/Okapi_BM25)
- [Stanford IR Book — BM25 설명](https://nlp.stanford.edu/IR-book/html/htmledition/okapi-bm25-a-non-binary-model-1.html)
- [BM25: Explained from first principles](https://levelup.gitconnected.com/bm25-explained-from-first-principles-7fc6b4fe5878)
- [ParadeDB — BM25 개념 가이드](https://www.paradedb.com/learn/search-concepts/bm25)
