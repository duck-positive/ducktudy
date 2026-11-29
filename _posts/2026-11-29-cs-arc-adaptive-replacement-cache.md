---
layout: post
title: "ARC(Adaptive Replacement Cache) 완전 정복: LRU와 LFU를 넘어선 자가 적응 캐시 교체 알고리즘"
date: 2026-11-29
categories: [cs, computer-science]
tags: [cache, arc, lru, lfu, algorithm, storage, database, operating-system]
---

# ARC(Adaptive Replacement Cache) 완전 정복: LRU와 LFU를 넘어선 자가 적응 캐시 교체 알고리즘

## 개념 설명

ARC(Adaptive Replacement Cache)는 2003년 IBM Almaden Research Center의 Nimrod Megiddo와 Dharmendra S. Modha가 USENIX FAST '03에서 발표한 캐시 교체 알고리즘입니다. ARC는 **최근성(Recency)** 과 **빈도(Frequency)** 를 동시에 고려하면서, 워크로드의 특성에 따라 두 요소의 비중을 **자동으로 조정**하는 것이 핵심입니다.

기존 알고리즘들의 한계를 명확히 이해해야 ARC의 필요성이 보입니다.

| 알고리즘 | 핵심 원리 | 취약점 |
|---------|---------|-------|
| LRU | 최근에 사용된 항목을 보존 | 순차 탐색(sequential scan)에 취약 — 한 번씩만 스캔하는 대용량 데이터가 유용한 캐시를 모두 밀어냄 |
| LFU | 자주 사용된 항목을 보존 | 오래된 인기 항목이 오랫동안 캐시를 점유 — 최신 접근 패턴 반영이 느림 |
| ARC | 최근성 + 빈도를 적응적으로 결합 | IBM 특허(US6,996,676)로 일부 환경에서 직접 사용 불가 (변형 알고리즘 LIRS, CAR, CART 등 존재) |

### ARC의 내부 구조: 4개의 리스트

ARC는 캐시 슬롯 크기 `c`를 가지며, 내부적으로 **4개의 리스트**를 관리합니다.

```
┌─────────────────────────────────────────────────────────────────┐
│  캐시에 실제 데이터가 존재 (합계 = c)                           │
│  ┌─────────────────┐    ┌─────────────────┐                     │
│  │  T1 (크기: c-p) │    │  T2 (크기: p)   │                     │
│  │ 최근 1회 접근   │    │ 최근 2회+ 접근  │                     │
│  └─────────────────┘    └─────────────────┘                     │
├─────────────────────────────────────────────────────────────────┤
│  데이터는 없고 키만 존재 (유령 항목, Ghost Entry)               │
│  ┌─────────────────┐    ┌─────────────────┐                     │
│  │  B1 (T1 유령)   │    │  B2 (T2 유령)   │                     │
│  │ T1에서 퇴출된   │    │ T2에서 퇴출된   │                     │
│  └─────────────────┘    └─────────────────┘                     │
└─────────────────────────────────────────────────────────────────┘
```

- **T1**: 한 번만 접근된 최신 페이지들 (LRU 방식)
- **T2**: 두 번 이상 접근된 페이지들 (LFU 방식)
- **B1**: T1에서 쫓겨난 페이지들의 키만 기록 (캐시 미스 이력)
- **B2**: T2에서 쫓겨난 페이지들의 키만 기록

매개변수 **p**는 T1에 할당할 최소 슬롯 수를 나타내며, 캐시 히트 패턴에 따라 동적으로 증감합니다.

---

## 왜 필요한가

### 스캔 저항성(Scan Resistance)

데이터베이스 풀 테이블 스캔을 생각해 보십시오. 1,000만 개의 레코드를 순서대로 한 번씩 읽으면, LRU 캐시는 이 데이터로 가득 차서 실제로 자주 쓰이는 인덱스나 작업 셋 데이터가 모두 쫓겨납니다. ARC의 T1은 한 번만 접근된 항목을 담으므로, B1 유령 이력을 통해 "이 데이터는 한 번만 보이는 스캔 데이터"임을 인식하고 p를 낮춰 T2(자주 쓰는 데이터)를 보호합니다.

### 자동 튜닝

LRU와 LFU를 하이브리드로 사용하려면 보통 "최근 항목에 w1%, 자주 쓰는 항목에 w2%"처럼 가중치를 수동으로 설정해야 합니다. ARC는 이 비율을 **온라인으로 자동 조정**하므로 사전 튜닝이 불필요합니다.

**실제 성능 비교** (USENIX FAST '03 논문 기준, 4GB 캐시, SPC1 벤치마크):

| 알고리즘 | 히트율 |
|---------|-------|
| LRU | 9.19% |
| ARC | 20.00% |

---

## 실제 구현 예제

### 예제 1: ARC 완전 구현 (Python)

```python
from collections import OrderedDict

class ARC:
    """
    Adaptive Replacement Cache 구현.
    c: 캐시 슬롯 수
    """
    def __init__(self, c: int):
        self.c = c
        self.p = 0          # T1 목표 크기 (동적으로 변함)
        # T1, T2: 실제 데이터를 가진 LRU 리스트
        self.T1 = OrderedDict()
        self.T2 = OrderedDict()
        # B1, B2: 유령 항목 (키만 존재, 데이터 없음)
        self.B1 = OrderedDict()
        self.B2 = OrderedDict()

    def _replace(self, key_in_b2: bool):
        """
        캐시가 가득 찼을 때 퇴출할 항목을 선택하고 유령 리스트로 이동.
        """
        t1_len = len(self.T1)
        # T1이 목표 크기 이상이고, B2 히트가 아닌 경우 T1에서 퇴출
        if t1_len > 0 and (t1_len > self.p or
                           (key_in_b2 and t1_len == self.p)):
            # T1의 LRU 항목(가장 오래된 것)을 B1(유령)으로
            old_key, _ = self.T1.popitem(last=False)
            self.B1[old_key] = None
        else:
            # T2의 LRU 항목을 B2(유령)으로
            old_key, _ = self.T2.popitem(last=False)
            self.B2[old_key] = None

    def get(self, key) -> object:
        """캐시에서 값을 읽는다. 미스이면 None 반환."""
        if key in self.T1:
            # T1 히트 → T2로 승격 (두 번 이상 접근됨)
            val = self.T1.pop(key)
            self.T2[key] = val
            self.T2.move_to_end(key)
            return val
        if key in self.T2:
            # T2 히트 → T2 내에서 MRU로 이동
            self.T2.move_to_end(key)
            return self.T2[key]
        return None  # 캐시 미스

    def put(self, key, value):
        """캐시에 값을 삽입한다."""
        # 이미 T1 또는 T2에 있으면 get 후 갱신
        if key in self.T1:
            self.T1.pop(key)
            self.T2[key] = value
            return
        if key in self.T2:
            self.T2[key] = value
            self.T2.move_to_end(key)
            return

        total = len(self.T1) + len(self.T2)

        if key in self.B1:
            # B1 히트: T1 목표 크기를 늘림 (최근성을 더 중시)
            delta = max(1, len(self.B2) // max(len(self.B1), 1))
            self.p = min(self.p + delta, self.c)
            self.B1.pop(key)
            if total >= self.c:
                self._replace(key_in_b2=False)
            self.T2[key] = value

        elif key in self.B2:
            # B2 히트: T1 목표 크기를 줄임 (빈도를 더 중시)
            delta = max(1, len(self.B1) // max(len(self.B2), 1))
            self.p = max(self.p - delta, 0)
            self.B2.pop(key)
            if total >= self.c:
                self._replace(key_in_b2=True)
            self.T2[key] = value

        else:
            # 완전한 캐시 미스 (B1, B2에도 없음)
            if total < self.c:
                # 아직 여유 공간 있음
                self.T1[key] = value
            else:
                # 캐시가 가득 참
                b_total = len(self.B1) + len(self.B2)
                if b_total >= self.c:
                    # 유령 리스트도 가득 찼으면 B2 LRU 항목 제거
                    if len(self.B2) > 0:
                        self.B2.popitem(last=False)
                    else:
                        self.B1.popitem(last=False)
                self._replace(key_in_b2=False)
                self.T1[key] = value

    def info(self) -> dict:
        return {
            "p (T1 목표)": self.p,
            "T1 크기": len(self.T1),
            "T2 크기": len(self.T2),
            "B1 크기": len(self.B1),
            "B2 크기": len(self.B2),
        }


# 사용 예시
if __name__ == "__main__":
    arc = ARC(c=4)

    # 처음 접근 → T1에 들어감
    for k in [1, 2, 3, 4]:
        arc.put(k, f"data_{k}")

    # key=1 재접근 → T2로 승격
    arc.get(1)
    print("1번 재접근 후:", arc.info())
    # {'p (T1 목표)': 0, 'T1 크기': 3, 'T2 크기': 1, ...}

    # 새 항목 삽입 → 캐시 가득 참, _replace 호출
    arc.put(5, "data_5")
    print("5번 삽입 후:", arc.info())
```

### 예제 2: LRU vs ARC 히트율 비교 시뮬레이션 (Python)

```python
from collections import OrderedDict
import random

class LRU:
    def __init__(self, capacity):
        self.cap = capacity
        self.cache = OrderedDict()

    def get(self, key):
        if key in self.cache:
            self.cache.move_to_end(key)
            return True
        return False

    def put(self, key):
        if key in self.cache:
            self.cache.move_to_end(key)
        else:
            if len(self.cache) >= self.cap:
                self.cache.popitem(last=False)
            self.cache[key] = True


def simulate(capacity, requests):
    arc = ARC(capacity)
    lru = LRU(capacity)
    arc_hits = lru_hits = 0

    for key in requests:
        # ARC
        if arc.get(key) is not None:
            arc_hits += 1
        else:
            arc.put(key, True)

        # LRU
        if lru.get(key):
            lru_hits += 1
        else:
            lru.put(key)

    n = len(requests)
    print(f"캐시 크기={capacity}, 요청={n}개")
    print(f"  LRU 히트율: {lru_hits/n*100:.1f}%")
    print(f"  ARC 히트율: {arc_hits/n*100:.1f}%")


# 시나리오 1: 반복 접근 위주 (ARC와 LRU 비슷)
random.seed(42)
hot_set = list(range(10))          # 자주 쓰는 10개 키
requests_hot = [random.choice(hot_set) for _ in range(1000)]
simulate(capacity=5, requests=requests_hot)

# 시나리오 2: 주기적 순차 탐색 (ARC가 유리)
warm = list(range(5))
scan = list(range(100, 150))       # 한 번씩 순차 탐색
requests_scan = []
for _ in range(5):
    requests_scan += warm + scan   # 워크셋 + 스캔 반복
simulate(capacity=10, requests=requests_scan)
```

---

## 주의사항과 팁

### 1. IBM 특허 문제
ARC 알고리즘 자체는 IBM 특허(US 6,996,676)로 보호되어 있습니다. OpenZFS는 ARC의 변형을 사용하며, 많은 오픈소스 프로젝트는 **LIRS**, **CAR(Clock with Adaptive Replacement)**, **CART** 등 특허를 피한 변형 알고리즘을 채택합니다. 상용 제품에 직접 ARC를 구현할 때는 법적 검토가 필요합니다.

### 2. 메모리 오버헤드
유령 리스트(B1, B2)는 실제 데이터가 없지만 키는 저장합니다. 키 크기가 클 경우 오버헤드가 될 수 있습니다. 실제 구현에서는 B1, B2의 최대 크기를 제한하는 것이 일반적입니다.

### 3. ZFS의 ARC 구현
OpenZFS의 ARC는 MFU(Most Frequently Used)와 MRU(Most Recently Used) 두 개의 리스트로 단순화되어 있으며, 메인 메모리와 L2ARC(SSD 2차 캐시)를 계층적으로 활용합니다. `arc_summary` 도구로 ZFS ARC 상태를 모니터링할 수 있습니다.

### 4. 적합한 사용 사례
- **데이터베이스 버퍼 풀**: MySQL InnoDB의 LRU 변형 대신 ARC를 쓰면 풀 테이블 스캔 시 성능 개선
- **운영체제 파일 시스템 캐시**: 혼합 워크로드(순차 + 반복 접근)에서 효과적
- **CDN 캐시**: 인기 콘텐츠와 일회성 접근 콘텐츠가 섞이는 환경

---

## 참고 자료

- [ARC: A Self-Tuning, Low Overhead Replacement Cache — USENIX FAST '03](https://www.usenix.org/conference/fast-03/arc-self-tuning-low-overhead-replacement-cache)
- [Outperforming LRU with an Adaptive Replacement Cache Algorithm — The Morning Paper](https://blog.acolyer.org/2014/10/08/outperforming-lru-with-an-adaptive-replacement-cache-algorithm/)
- [Adaptive replacement cache — Wikipedia](https://en.wikipedia.org/wiki/Adaptive_replacement_cache)
- [ARC vs CLOCK-Pro: Performance Comparison — CMU 15-440 Reading](https://www.andrew.cmu.edu/course/15-440/assets/READINGS/megiddo-computer2004.pdf)
