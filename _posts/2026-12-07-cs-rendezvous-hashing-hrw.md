---
layout: post
title: "Rendezvous Hashing 완전 정복: 분산 캐시의 균일한 키-서버 매핑 알고리즘"
date: 2026-12-07
categories: [cs, computer-science]
tags: [rendezvous-hashing, hrw, highest-random-weight, consistent-hashing, distributed-cache, load-balancing, carp, cdn]
---

분산 시스템에서 "이 데이터를 어느 서버에 저장할까?"라는 문제는 단순히 `hash(key) % N`으로 풀 수 없습니다. 서버가 추가되거나 제거될 때 거의 모든 키가 재배치되기 때문입니다. 이 문제를 해결하는 대표적 방법으로 **Consistent Hashing(일관 해싱)** 이 널리 알려져 있지만, 1996년 Thaler과 Ravishankar가 제안한 **Rendezvous Hashing**(또는 **Highest Random Weight, HRW**)은 더 간단하면서도 여러 측면에서 Consistent Hashing을 능가합니다. Microsoft의 CARP(Cache Array Routing Protocol)를 비롯해 현대 CDN, 분산 데이터베이스에서 조용히 활약하는 이 알고리즘을 완전히 파헤칩니다.

## 개념 설명: 가장 높은 가중치를 가진 서버로

Rendezvous Hashing의 아이디어는 간결합니다:

> 각 (키, 서버) 쌍에 대해 가중치를 계산하고, 가중치가 가장 높은 서버를 선택한다.

알고리즘:

```
function assign(key, servers):
    best_server = None
    best_weight = -∞
    for server in servers:
        w = hash(key + server)   // 또는 hash(key, server)
        if w > best_weight:
            best_weight = w
            best_server = server
    return best_server
```

이게 전부입니다. 클라이언트는 모든 서버 목록만 알면 되고, 중앙 조정자나 링 자료구조가 필요 없습니다.

## 왜 Rendezvous Hashing인가?

### Consistent Hashing의 문제점

Consistent Hashing(CH)은 가상 노드(virtual node) 개념으로 고른 분산을 달성하지만 몇 가지 단점이 있습니다:

1. **불균형한 기본 분포**: 가상 노드 없이는 서버별 담당 범위가 크게 달라집니다. 가상 노드를 충분히 많이 추가해야 균형이 잡히는데, 이는 메모리 오버헤드를 증가시킵니다.
2. **구현 복잡도**: 정렬된 링 자료구조 유지, 이진 탐색 등이 필요합니다.
3. **노드 추가/제거 시 불균형**: CH에서 한 노드가 제거되면 그 노드의 담당 키가 **인접한 하나의 노드**에 몰립니다.

### Rendezvous Hashing의 장점

**완벽한 균등 분산**: 각 서버는 기댓값으로 전체 키의 $1/N$을 담당합니다. 가상 노드 없이도 수학적으로 보장됩니다.

**최소 재배치**: 서버 하나가 추가/제거될 때 재배치되는 키는 정확히 $1/(N+1)$ 또는 $1/N$입니다. CH와 동일하지만, 재배치 대상이 **모든 나머지 서버에 균등하게 분산**됩니다.

**단순성**: 별도의 자료구조 없이 O(N) 순회로 동작합니다. 서버 목록 하나만 있으면 됩니다.

**복제 친화적**: 상위 K개의 가중치를 가진 서버 K개를 고르면 K-복제가 자연스럽게 됩니다.

단점은 서버 수 N에 비례하는 $O(N)$ 조회 비용입니다. 서버가 수백 대 이하라면 실용적 문제가 없지만, 수천 대 이상에서는 계층화 변형이 필요합니다.

## 실제 구현 예제

### 예제 1: 기본 Rendezvous Hashing 구현 (Python)

```python
import hashlib
import struct
from typing import TypeVar, Generic

T = TypeVar('T')

class RendezvousHasher:
    """
    Rendezvous Hashing (Highest Random Weight, HRW) 구현.
    서버 추가/제거 시 최소한의 키 재배치를 보장.
    """

    def __init__(self, servers: list[str]):
        self.servers = list(servers)

    def _weight(self, key: str, server: str) -> int:
        """
        (key, server) 쌍의 가중치 계산.
        SipHash 계열의 빠른 비암호학적 해시 사용 가능하지만,
        여기서는 명확성을 위해 SHA-256 사용.
        """
        h = hashlib.sha256(f"{key}:{server}".encode()).digest()
        # 상위 8바이트를 uint64로 해석
        return struct.unpack('>Q', h[:8])[0]

    def get_server(self, key: str) -> str | None:
        """키를 담당할 서버 반환"""
        if not self.servers:
            return None
        return max(self.servers, key=lambda s: self._weight(key, s))

    def get_servers(self, key: str, k: int) -> list[str]:
        """키를 담당할 상위 k개 서버 반환 (복제용)"""
        scored = [(self._weight(key, s), s) for s in self.servers]
        scored.sort(reverse=True)
        return [s for _, s in scored[:k]]

    def add_server(self, server: str) -> None:
        if server not in self.servers:
            self.servers.append(server)

    def remove_server(self, server: str) -> None:
        self.servers.remove(server)


def demonstrate_redistribution():
    """서버 추가/제거 시 재배치 비율 측정"""
    import random

    servers = [f"server-{i}" for i in range(5)]
    hasher = RendezvousHasher(servers)

    # 1000개 키의 초기 배치
    keys = [f"key-{i}" for i in range(1000)]
    initial = {k: hasher.get_server(k) for k in keys}
    print(f"초기 서버 수: {len(servers)}")

    # 서버 추가
    hasher.add_server("server-5")
    after_add = {k: hasher.get_server(k) for k in keys}
    moved = sum(1 for k in keys if initial[k] != after_add[k])
    print(f"서버 추가 후 재배치: {moved}/1000 ({moved/10:.1f}%) — 이론값 {1000/6:.0f} ({100/6:.1f}%)")

    # 서버 제거
    hasher_before = RendezvousHasher(servers)
    before = {k: hasher_before.get_server(k) for k in keys}

    hasher2 = RendezvousHasher([s for s in servers if s != "server-0"])
    after_remove = {k: hasher2.get_server(k) for k in keys}

    moved2 = sum(1 for k in keys if before[k] != after_remove[k])
    print(f"서버 제거 후 재배치: {moved2}/1000 ({moved2/10:.1f}%) — 이론값 200 (20%)")

    # 분산 균등성 확인
    from collections import Counter
    dist = Counter(after_add.values())
    print("\n서버별 키 분포 (서버 6대, 이상적=167개):")
    for s in sorted(dist.keys()):
        bar = '#' * (dist[s] // 5)
        print(f"  {s}: {dist[s]:4d} {bar}")


demonstrate_redistribution()

# 복제 예시
hasher = RendezvousHasher([f"node-{i}" for i in range(10)])
print("\n'user:12345' 복제 대상 3개:", hasher.get_servers("user:12345", k=3))
```

### 예제 2: 고성능 구현 (xxHash + 가중치 서버 지원)

실제 프로덕션에서는 SHA-256보다 빠른 비암호학적 해시와, 서버별 용량 비율을 반영한 **가중치(weighted) HRW** 가 필요합니다.

```python
import struct
import xxhash  # pip install xxhash

class WeightedRendezvousHasher:
    """
    가중치를 반영한 Rendezvous Hashing.
    서버별로 담당 비율을 다르게 설정 가능.
    """

    def __init__(self):
        self.servers: list[tuple[str, float]] = []  # (server, weight)

    def add_server(self, server: str, weight: float = 1.0):
        self.servers.append((server, weight))

    def _normalized_weight(self, key: str, server: str, server_weight: float) -> float:
        """
        가중치 정규화: Thaler의 공식
        각 서버의 균등 분포 가중치를 서버 가중치로 보정.
        
        h = hash(key, server) → [0, 1) 범위로 정규화
        normalized = h^(1/server_weight)
        → 가중치가 클수록 높은 값이 나올 확률 증가
        """
        h = xxhash.xxh64(f"{key}:{server}").intdigest()
        # [0, 1) 범위로 변환 (0 제외)
        u = (h + 0.5) / (1 << 64)
        # 가중치 적용: -ln(u) / weight → 더 작은 값이 더 높은 우선순위
        import math
        return -math.log(u) / server_weight

    def get_server(self, key: str) -> str | None:
        """가장 낮은 정규화 가중치를 가진 서버 선택 (최소 경쟁 방식)"""
        if not self.servers:
            return None
        return min(
            self.servers,
            key=lambda sv: self._normalized_weight(key, sv[0], sv[1])
        )[0]

    def get_servers(self, key: str, k: int) -> list[str]:
        scored = sorted(
            self.servers,
            key=lambda sv: self._normalized_weight(key, sv[0], sv[1])
        )
        return [s for s, _ in scored[:k]]


# 예시: 용량이 다른 서버들
hasher = WeightedRendezvousHasher()
hasher.add_server("small-node",   weight=1.0)   # 1 unit 용량
hasher.add_server("medium-node",  weight=2.0)   # 2x 용량
hasher.add_server("large-node",   weight=4.0)   # 4x 용량

from collections import Counter
dist = Counter()
for i in range(7000):
    s = hasher.get_server(f"key-{i}")
    dist[s] += 1

total = 7000
print("가중치 적용 분포 (1:2:4 비율 → 이상적: 1000:2000:4000):")
for s in ["small-node", "medium-node", "large-node"]:
    print(f"  {s}: {dist[s]:5d} ({dist[s]/total*100:.1f}%)")
```

## 분산 캐시 적용 사례: CARP

Microsoft의 **CARP(Cache Array Routing Protocol)** 는 1998년 Rendezvous Hashing을 웹 프록시 캐시 배열에 적용한 초기 사례입니다. 여러 프록시 서버로 구성된 캐시 배열에서, 각 URL을 담당 프록시에 일관되게 라우팅함으로써 캐시 적중률을 최대화합니다.

```
클라이언트 요청: GET http://cdn.example.com/image.jpg

CARP 프록시 선택:
  weight("image.jpg", "proxy-A") = H("image.jpg:proxy-A") = 0.72
  weight("image.jpg", "proxy-B") = H("image.jpg:proxy-B") = 0.91  ← 최대
  weight("image.jpg", "proxy-C") = H("image.jpg:proxy-C") = 0.44

→ proxy-B가 담당. 모든 클라이언트가 image.jpg 요청 시 proxy-B로 라우팅
→ proxy-B에 image.jpg 캐시 hit 확률 극대화
```

Nginx의 `hash $uri consistent` 지시어, Varnish Cache의 클러스터링, Envoy의 `RingHash` 및 `Maglev` 로드밸런서 등 다양한 현대 인프라가 Rendezvous Hashing 변형을 사용합니다.

## Consistent Hashing vs Rendezvous Hashing 비교

| 특성 | Consistent Hashing | Rendezvous Hashing |
|------|-------------------|-------------------|
| 균등 분포 | 가상 노드 필요 | 기본으로 보장 |
| 조회 비용 | O(log N) | O(N) |
| 구현 복잡도 | 중간 (정렬 링) | 낮음 (단순 순회) |
| 노드 제거 시 재배치 | 인접 노드에 집중 | 균등 분산 |
| 복제 지원 | 추가 구현 필요 | 자연스럽게 지원 |
| 메모리 | O(N × 가상노드) | O(N) |
| 적합한 규모 | 수백~수만 노드 | 수십~수백 노드 |

서버 수가 수백 이하이고 균등 분산이 중요한 상황(CDN 오리진 선택, 소규모 분산 캐시, 로드밸런서)에서는 Rendezvous Hashing이 더 단순하고 효과적입니다.

## 계층화(Hierarchical) Rendezvous Hashing

서버 수가 매우 많을 때 O(N) 비용을 O(log N)으로 줄이는 변형:

```python
class HierarchicalRendezvousHasher:
    """
    그룹화로 O(N) → O(√N) 조회 달성.
    1단계: 그룹 선택 (√N개 그룹)
    2단계: 그룹 내 서버 선택 (√N개 서버/그룹)
    """

    def __init__(self, servers: list[str], group_size: int = 10):
        import math
        self.groups: dict[str, list[str]] = {}
        for i, s in enumerate(servers):
            group = f"group-{i // group_size}"
            self.groups.setdefault(group, []).append(s)

    def _weight(self, key: str, node: str) -> int:
        import hashlib, struct
        h = hashlib.sha256(f"{key}:{node}".encode()).digest()
        return struct.unpack('>Q', h[:8])[0]

    def get_server(self, key: str) -> str | None:
        # 1단계: 최적 그룹 선택
        best_group = max(self.groups.keys(), key=lambda g: self._weight(key, g))
        # 2단계: 그룹 내 최적 서버 선택
        return max(self.groups[best_group], key=lambda s: self._weight(key, s))
```

## 주의사항과 팁

**1. 해시 함수 선택**  
보안이 필요 없는 내부 시스템이라면 xxHash, MurmurHash3 같은 비암호학적 해시가 SHA-256보다 10~50배 빠릅니다. 단, 외부 입력을 키로 사용하는 경우 Hash DoS를 막기 위해 SipHash나 HighwayHash를 사용하세요.

**2. 서버 목록 일관성**  
모든 클라이언트가 동일한 서버 목록을 사용해야 합니다. Rendezvous Hashing의 가장 큰 가정은 "모두가 같은 목록을 본다"는 것입니다. 서버 추가/제거가 점진적으로 반영되는 과도기에는 일시적으로 키가 두 서버를 가리킬 수 있으므로, 캐시 무효화 또는 write-through 정책으로 보완해야 합니다.

**3. 빈 서버 목록 처리**  
서버가 0개일 때의 fallback을 반드시 처리하세요. 프로덕션에서 모든 서버가 헬스체크 실패로 제거된 상황은 발생 가능합니다.

**4. 복제 일관성**  
`get_servers(key, k=3)`으로 3개의 복제 서버를 선택할 때, 서버가 추가/제거되어도 나머지 k-1개 복제 서버는 변경되지 않는다는 보장이 없습니다. 복제 위치가 바뀌면 데이터 마이그레이션이 필요합니다.

**5. 성능 프로파일링**  
서버 수 N이 커지면 `get_server`가 O(N) 연산이 됩니다. N=1000, 초당 100만 요청이라면 초당 10억 번의 해시 계산이 필요합니다. xxHash로도 약 1초당 10억 해시가 가능하므로 경계값을 측정하고 필요시 계층화 변형을 도입하세요.

## 참고 자료
- [Rendezvous hashing - Wikipedia](https://en.wikipedia.org/wiki/Rendezvous_hashing)
- [Rendezvous Hashing: an alternative to Consistent Hashing (Medium)](https://medium.com/i0exception/rendezvous-hashing-8c00e2fb58b0)
- [IETF Draft: Weighted HRW and its Applications](https://datatracker.ietf.org/doc/html/draft-ietf-bess-weighted-hrw-01)
- [Local Rendezvous Hashing (arXiv 2025)](https://arxiv.org/abs/2512.23434)
