---
layout: post
title: "CXL (Compute Express Link): 차세대 메모리 인터커넥트 심층 분석"
date: 2026-12-14
categories: [cs, computer-science]
tags: [cxl, memory, interconnect, hardware, cpu, datacenter, distributed-systems]
---

## CXL이란 무엇인가?

CXL(Compute Express Link)은 CPU와 외부 장치(가속기, 메모리 확장 모듈, 스마트 NIC 등) 사이를 고속으로 연결하는 개방형 산업 표준 인터커넥트 프로토콜입니다. Intel, AMD, ARM, Google, Meta, Microsoft 등 주요 반도체·클라우드 기업들이 참여하는 CXL 컨소시엄이 명세를 관리합니다.

PCIe 5.0/6.0 물리 계층 위에서 동작하며, PCIe와 호환되는 전기적 특성을 그대로 사용하면서도 완전히 새로운 세 가지 프로토콜 계층(`CXL.io`, `CXL.cache`, `CXL.mem`)을 정의합니다.

### 왜 CXL이 필요한가?

기존 서버 아키텍처에서 CPU가 접근할 수 있는 메모리 용량은 소켓당 DIMM 슬롯 수에 의해 엄격히 제한됩니다. 현재 2소켓 서버의 최대 메모리는 수 TB 수준이지만, 대규모 언어 모델(LLM) 추론, 인메모리 데이터베이스, 실시간 분석 워크로드는 수십 TB 이상의 메모리 용량을 요구합니다.

기존 해결책들의 한계:
- **NUMA**: 소켓 간 메모리 접근 지연(~100ns) 발생, 소켓 수 제한 존재
- **NVMe over Fabric**: 블록 I/O 의미론으로 바이트 수준 접근 불가, 지연 큼
- **GPU HBM**: GPU에 종속적, 범용 CPU 접근 불가

CXL은 CPU가 로컬 DRAM에 접근하는 것과 거의 동일한 메모리 의미론(load/store 명령어)으로 외부 메모리 풀에 접근할 수 있게 하여 이 문제를 해결합니다.

---

## CXL의 세 가지 프로토콜

### CXL.io

PCIe의 TLP(Transaction Layer Packet) 기반 I/O 프로토콜입니다. 디바이스 초기화, 레지스터 접근, DMA 등 기존 PCIe 작업에 사용됩니다. 하위 호환성을 위해 모든 CXL 장치가 반드시 지원해야 합니다.

### CXL.cache

장치(가속기, 스마트 NIC 등)가 호스트 CPU의 캐시 계층에 직접 참여할 수 있게 해주는 프로토콜입니다. 장치가 호스트 메모리를 캐싱하면서 CPU 캐시와 완전한 코히런시(cache coherence)를 유지합니다.

MESI 프로토콜 계열의 메시지 기반 코히런시를 사용합니다:
- `D2H_Req`: 장치가 호스트에게 캐시 라인 소유권 요청
- `H2D_Rsp`: 호스트가 장치에게 응답 (데이터 + 상태)
- `H2D_Snoop`: 호스트가 장치 캐시를 무효화

### CXL.mem

호스트 CPU가 장치에 연결된 메모리(DRAM, HBM, PMEM 등)를 바이트 주소 지정(byte-addressable) 방식으로 접근하게 해주는 프로토콜입니다. 가장 혁신적인 부분으로, 메모리 용량 확장과 메모리 풀링의 핵심입니다.

```
CPU ──CXL.mem──▶ CXL Memory Device
     (load/store)   [DDR5 / HBM3 DRAM]
```

---

## CXL 버전별 발전 과정

| 버전 | 출시 | 주요 특징 | PCIe 기반 |
|------|------|-----------|-----------|
| 1.0/1.1 | 2019/2020 | Type 1/2/3 디바이스, 기본 CXL.io/cache/mem | PCIe 5.0 |
| 2.0 | 2020 | 메모리 풀링, 스위치 지원, Hot-plug | PCIe 5.0 |
| 3.0 | 2022 | 패브릭(Fabric) 지원, Back-Invalidation, 256 노드 | PCIe 6.0 |
| 3.1 | 2023 | 보안(IDE) 강화, 오류 처리 개선 | PCIe 6.0 |
| 4.0 | 2025 | 128GT/s, 더블 대역폭, AI 워크로드 최적화 | PCIe 7.0 |

---

## 실제 구현 예제 1: CXL 메모리 접근 시뮬레이션 (C)

아래 예제는 CXL 메모리 디바이스를 `/dev/dax` 혹은 `mmap`으로 매핑한 뒤 접근하는 패턴을 보여줍니다. 실제 CXL 하드웨어가 없다면 `memfd_create` + `DAX` 경로로 시뮬레이션할 수 있습니다.

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <fcntl.h>
#include <sys/mman.h>
#include <time.h>
#include <string.h>
#include <unistd.h>

#define CXL_MEM_SIZE   (1UL << 30)  // 1GB 시뮬레이션
#define CACHE_LINE_SIZE 64
#define ACCESS_COUNT    (1 << 20)   // 1M 접근

// CXL 메모리 디바이스를 mmap으로 연결
// 실제 환경: /dev/dax0.0 혹은 /dev/mem (CXL 메모리 영역)
static void *map_cxl_memory(size_t size) {
    // 시뮬레이션: 익명 mmap (실제는 /dev/dax 경로 사용)
    void *ptr = mmap(NULL, size,
                     PROT_READ | PROT_WRITE,
                     MAP_PRIVATE | MAP_ANONYMOUS | MAP_POPULATE,
                     -1, 0);
    if (ptr == MAP_FAILED) {
        perror("mmap failed");
        return NULL;
    }
    // MADV_SEQUENTIAL / MADV_RANDOM 힌트로 프리페처 제어
    madvise(ptr, size, MADV_RANDOM);
    return ptr;
}

// 순차 접근 대역폭 측정
static double measure_sequential_bandwidth(uint8_t *mem, size_t size) {
    struct timespec start, end;
    volatile uint64_t sum = 0;

    clock_gettime(CLOCK_MONOTONIC, &start);
    for (size_t i = 0; i < size; i += sizeof(uint64_t)) {
        sum += *(volatile uint64_t *)(mem + i);
    }
    clock_gettime(CLOCK_MONOTONIC, &end);

    double elapsed = (end.tv_sec - start.tv_sec) +
                     (end.tv_nsec - start.tv_nsec) / 1e9;
    double bw_gb = (size / (1024.0 * 1024.0 * 1024.0)) / elapsed;
    (void)sum;
    return bw_gb;
}

// 랜덤 접근 레이턴시 측정 (포인터 체이싱)
static double measure_random_latency(uint8_t *mem, size_t size) {
    // 포인터 체이싱 구조 초기화 (셔플된 연결 리스트)
    size_t n = size / CACHE_LINE_SIZE;
    size_t *indices = malloc(n * sizeof(size_t));
    for (size_t i = 0; i < n; i++) indices[i] = i;

    // Fisher-Yates 셔플
    for (size_t i = n - 1; i > 0; i--) {
        size_t j = rand() % (i + 1);
        size_t tmp = indices[i]; indices[i] = indices[j]; indices[j] = tmp;
    }

    // 포인터 체인 구축
    uintptr_t **chain = (uintptr_t **)mem;
    for (size_t i = 0; i < n - 1; i++) {
        uintptr_t *cur  = (uintptr_t *)(mem + indices[i] * CACHE_LINE_SIZE);
        uintptr_t *next = (uintptr_t *)(mem + indices[i + 1] * CACHE_LINE_SIZE);
        *cur = (uintptr_t)next;
    }
    // 마지막 → 첫 번째
    *(uintptr_t *)(mem + indices[n - 1] * CACHE_LINE_SIZE) =
        (uintptr_t)(mem + indices[0] * CACHE_LINE_SIZE);

    struct timespec start, end;
    volatile uintptr_t *ptr = (uintptr_t *)(mem + indices[0] * CACHE_LINE_SIZE);

    clock_gettime(CLOCK_MONOTONIC, &start);
    for (int i = 0; i < ACCESS_COUNT; i++) {
        ptr = (volatile uintptr_t *)(*ptr);
    }
    clock_gettime(CLOCK_MONOTONIC, &end);

    double elapsed = (end.tv_sec - start.tv_sec) +
                     (end.tv_nsec - start.tv_nsec) / 1e9;
    free(indices);
    (void)ptr;
    return (elapsed / ACCESS_COUNT) * 1e9;  // nanoseconds per access
}

int main(void) {
    printf("=== CXL 메모리 접근 패턴 벤치마크 ===\n\n");

    uint8_t *mem = map_cxl_memory(CXL_MEM_SIZE);
    if (!mem) return 1;

    // 메모리 초기화 (실제 쓰기를 통해 물리 페이지 할당 강제)
    memset(mem, 0xAA, CXL_MEM_SIZE);

    printf("[순차 접근 대역폭 측정]\n");
    double bw = measure_sequential_bandwidth(mem, CXL_MEM_SIZE);
    printf("  순차 읽기 대역폭: %.2f GB/s\n", bw);

    printf("\n[랜덤 접근 레이턴시 측정 (포인터 체이싱)]\n");
    double lat = measure_random_latency(mem, CXL_MEM_SIZE);
    printf("  랜덤 접근 레이턴시: %.1f ns\n", lat);
    printf("\n  ※ 실제 CXL 메모리: ~200-400ns (로컬 DRAM: ~80ns)\n");

    munmap(mem, CXL_MEM_SIZE);
    return 0;
}
```

**빌드 및 실행:**
```bash
gcc -O2 -o cxl_bench cxl_bench.c && ./cxl_bench
```

---

## 실제 구현 예제 2: NUMA-aware CXL 메모리 할당 (Python)

Linux에서는 `numactl` 및 `libnuma`를 통해 CXL 메모리 노드를 특정 NUMA 노드로 인식시키고 할당할 수 있습니다. 아래는 `ctypes`를 이용한 NUMA 메모리 할당 패턴입니다.

```python
import ctypes
import os
import time
import struct

# libnuma 로드 (CXL 메모리는 별도 NUMA 노드로 노출됨)
try:
    libnuma = ctypes.CDLL("libnuma.so.1", use_errno=True)
    NUMA_AVAILABLE = True
except OSError:
    NUMA_AVAILABLE = False
    print("[경고] libnuma 없음 — 시뮬레이션 모드로 실행")

def get_numa_topology():
    """NUMA 노드 정보 조회 (/sys/devices/system/node/)"""
    nodes = {}
    node_base = "/sys/devices/system/node"
    if not os.path.exists(node_base):
        return nodes

    for entry in os.listdir(node_base):
        if not entry.startswith("node"):
            continue
        node_id = int(entry[4:])
        meminfo_path = f"{node_base}/{entry}/meminfo"
        node_info = {"id": node_id, "total_mb": 0, "free_mb": 0, "type": "unknown"}

        if os.path.exists(meminfo_path):
            with open(meminfo_path) as f:
                for line in f:
                    if "MemTotal" in line:
                        node_info["total_mb"] = int(line.split()[3]) // 1024
                    elif "MemFree" in line:
                        node_info["free_mb"] = int(line.split()[3]) // 1024

        # CXL 메모리 노드 감지 (실제 환경에서는 /sys/bus/cxl/ 확인)
        cpu_list_path = f"{node_base}/{entry}/cpulist"
        if os.path.exists(cpu_list_path):
            with open(cpu_list_path) as f:
                cpu_list = f.read().strip()
            # CPU가 없는 NUMA 노드 = CXL 메모리 전용 노드
            node_info["type"] = "local-dram" if cpu_list else "cxl-memory"

        nodes[node_id] = node_info
    return nodes

def numa_alloc_on_node(size_bytes: int, node_id: int) -> ctypes.c_void_p:
    """특정 NUMA 노드(CXL 메모리 노드)에 메모리 할당"""
    if not NUMA_AVAILABLE:
        return ctypes.cast(
            ctypes.create_string_buffer(size_bytes),
            ctypes.c_void_p
        )

    libnuma.numa_alloc_onnode.restype = ctypes.c_void_p
    libnuma.numa_alloc_onnode.argtypes = [ctypes.c_size_t, ctypes.c_int]
    ptr = libnuma.numa_alloc_onnode(size_bytes, node_id)
    if not ptr:
        raise MemoryError(f"NUMA 노드 {node_id}에서 {size_bytes}바이트 할당 실패")
    return ptr

def benchmark_memory_node(node_id: int, size_mb: int = 256):
    """특정 NUMA 노드의 메모리 대역폭/레이턴시 측정"""
    size = size_mb * 1024 * 1024
    print(f"\n[NUMA 노드 {node_id} 벤치마크] 크기={size_mb}MB")

    # 메모리 할당
    start = time.perf_counter()
    if NUMA_AVAILABLE:
        ptr = numa_alloc_on_node(size, node_id)
        # ctypes array로 뷰 생성
        arr = (ctypes.c_uint8 * size).from_address(ptr)
    else:
        arr = (ctypes.c_uint8 * size)()
        ptr = None

    alloc_ms = (time.perf_counter() - start) * 1000
    print(f"  할당 시간: {alloc_ms:.1f} ms")

    # 순차 쓰기 대역폭
    start = time.perf_counter()
    for i in range(0, size, 4096):
        arr[i] = 0xFF
    write_time = time.perf_counter() - start
    write_bw = (size / (1024**3)) / write_time
    print(f"  순차 쓰기 대역폭: {write_bw:.2f} GB/s")

    # 메모리 해제
    if NUMA_AVAILABLE and ptr:
        libnuma.numa_free.argtypes = [ctypes.c_void_p, ctypes.c_size_t]
        libnuma.numa_free(ptr, size)

def main():
    print("=== CXL 메모리 NUMA 토폴로지 분석 ===\n")
    topology = get_numa_topology()

    if topology:
        print("NUMA 노드 목록:")
        for node_id, info in sorted(topology.items()):
            tag = "🔵 CXL" if info["type"] == "cxl-memory" else "🟢 로컬"
            print(f"  노드 {node_id} [{tag}]: "
                  f"총 {info['total_mb']}MB, 여유 {info['free_mb']}MB")
    else:
        print("NUMA 토폴로지를 읽을 수 없음 (루트 권한 또는 가상환경 필요)")
        print("시뮬레이션 모드로 계속...")
        topology = {0: {"type": "local-dram"}, 1: {"type": "cxl-memory"}}

    # 각 노드 벤치마크
    for node_id, info in sorted(topology.items()):
        benchmark_memory_node(node_id, size_mb=64)

if __name__ == "__main__":
    main()
```

---

## CXL 메모리 풀링 아키텍처

CXL 2.0부터 도입된 **메모리 풀링(Memory Pooling)**은 여러 서버가 하나의 대용량 메모리 풀을 공유하는 구조입니다.

```
┌──────────┐    ┌──────────┐    ┌──────────┐
│ 서버 A   │    │ 서버 B   │    │ 서버 C   │
│ (Host 0) │    │ (Host 1) │    │ (Host 2) │
└────┬─────┘    └────┬─────┘    └────┬─────┘
     │               │               │
     └───────────────┴───────────────┘
                     │  CXL.mem
              ┌──────▼───────┐
              │  CXL Switch  │
              └──────┬───────┘
            ┌────────┴────────┐
     ┌──────▼──────┐  ┌───────▼──────┐
     │ CXL MEM 0  │  │ CXL MEM 1   │
     │ (4TB DDR5)  │  │ (4TB HBM3)  │
     └─────────────┘  └─────────────┘
```

**Dynamic Capacity Device (DCD)**: CXL 3.0에서 도입된 개념으로, 메모리 풀의 일부 용량을 런타임에 특정 호스트에게 동적으로 할당/해제할 수 있습니다. 클라우드 환경에서 메모리 과할당(overcommit) 없이 메모리를 탄력적으로 관리할 수 있습니다.

---

## 주의사항 및 성능 최적화 팁

### 1. 레이턴시 특성 이해

| 메모리 종류 | 레이턴시 | 대역폭 |
|------------|---------|-------|
| L3 캐시 | 10-40 ns | ~TB/s |
| 로컬 DRAM | 70-100 ns | ~100 GB/s |
| CXL.mem (1홉) | 150-300 ns | ~50 GB/s |
| CXL.mem (스위치) | 300-500 ns | ~30 GB/s |
| NVMe (SSD) | 70-100 μs | ~7 GB/s |

CXL 메모리는 로컬 DRAM보다 2-4배 느리므로, **접근 패턴에 따라 tiered memory 전략**을 사용해야 합니다.

### 2. Linux 커널 tiered memory 설정

```bash
# CXL 메모리 노드를 fallback 노드로 설정 (커널 6.1+ 지원)
# DRAM 노드 0이 꽉 찼을 때 CXL 노드 1 사용
echo 1 > /sys/kernel/mm/numa/demotion_enabled

# 특정 프로세스를 CXL 메모리 노드에서 실행
numactl --membind=1 --cpubind=0 ./my_app

# 메모리 압박 시 자동 티어링 (Auto-NUMA)
echo 1 > /proc/sys/kernel/numa_balancing
```

### 3. 소프트웨어 Tiering 패턴

- **Hot data → 로컬 DRAM**: 자주 접근하는 데이터는 `mlock()`으로 로컬 DRAM에 고정
- **Cold data → CXL 메모리**: 아카이브 데이터, 대용량 모델 가중치, 콜드 캐시
- **Write-intensive → CXL 주의**: CXL.mem은 쓰기 증폭 가능성 존재, write buffer 활용

### 4. 운영 환경 고려사항

- **ECC 지원 필수**: CXL 메모리 디바이스는 반드시 ECC 메모리 사용 권장
- **전원 관리**: CXL 메모리 모듈은 PCIe 슬롯 전원 한계(75W) 주의
- **Hot-plug**: CXL 2.0부터 Hot-plug 지원하나, 커널 드라이버 안정성 확인 필요
- **보안**: CXL 3.1의 IDE(Integrity and Data Encryption) 기능 활성화 권장

---

## 참고 자료

- [CXL Consortium 공식 사이트](https://www.computeexpresslink.org/about-cxl)
- [CXL 4.0 White Paper (PDF)](https://computeexpresslink.org/wp-content/uploads/2025/11/CXL_4.0-White-Paper_FINAL.pdf)
- [Wikipedia: Compute Express Link](https://en.wikipedia.org/wiki/Compute_Express_Link)
- [TechPowerUp: CXL 4.0 명세 발표](https://www.techpowerup.com/343212/cxl-consortium-releases-the-compute-express-link-4-0-specification-increasing-speed-and-bandwidth)
