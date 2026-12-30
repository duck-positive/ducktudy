---
layout: post
title: "Huge Pages와 Transparent Huge Pages(THP) 완전 정복: TLB 미스를 줄이는 Linux 메모리 관리"
date: 2026-12-30
categories: [cs, computer-science]
tags: [huge-pages, THP, TLB, Linux, memory-management, performance, mmap, madvise, kernel]
---

현대 x86-64 프로세서에서 기본 페이지 크기는 4KB다. 가상 주소를 물리 주소로 변환하는 TLB(Translation Lookaside Buffer)가 최근 변환 결과를 캐시하는데, 대용량 메모리를 다루는 프로세스에서는 TLB 미스가 성능 병목이 된다. **거대 페이지(Huge Pages)** 는 더 큰 페이지(x86-64에서 2MB 또는 1GB)를 사용해 TLB 엔트리 하나가 더 많은 메모리를 커버하도록 하는 기법이다.

## 개념 설명

### TLB와 페이지 테이블

x86-64에서 가상 주소 변환은 4단계 페이지 테이블(PML4 → PDPT → PD → PT)을 거친다. TLB는 이 변환 결과를 캐시하여 반복적인 메모리 접근을 빠르게 처리한다.

```
가상 주소 (48비트)
├── PML4 인덱스 (9비트)   → 1단계 테이블
├── PDPT  인덱스 (9비트)   → 2단계 테이블
├── PD    인덱스 (9비트)   → 3단계 테이블
├── PT    인덱스 (9비트)   → 4단계 테이블
└── 페이지 오프셋 (12비트) → 페이지 내 위치 (4KB)
```

TLB 미스 발생 시 최대 4번의 메모리 접근(페이지 테이블 워크)이 필요하다. 메인 메모리 접근 지연이 ~100ns라면, TLB 미스 1회당 ~400ns의 추가 비용이 발생한다.

### Huge Pages의 종류

| 종류 | 페이지 크기 | TLB 커버리지 (512엔트리 기준) | 사용 방법 |
|------|------------|------------------------------|---------|
| 기본 | 4 KB | 2 MB | 자동 |
| 2MB Huge Page | 2 MB | 1 GB | hugetlbfs 또는 THP |
| 1GB Huge Page | 1 GB | 512 GB | hugetlbfs (부팅 시 예약) |

2MB 거대 페이지를 사용하면 PD 단계까지만 테이블을 거치므로 (PT 단계 불필요), 페이지 테이블 워크도 단축된다.

### Linux의 두 가지 거대 페이지 메커니즘

**1. HugeTLB (정적 거대 페이지)**
- 커널 부팅 시 또는 런타임에 명시적으로 예약
- `hugetlbfs`를 통해 `mmap(MAP_HUGETLB)`로 사용
- 단편화 없음, 예측 가능한 성능

**2. THP (Transparent Huge Pages)**
- 애플리케이션 수정 없이 커널이 자동으로 연속 4KB 페이지를 2MB로 병합
- `khugepaged` 데몬이 백그라운드에서 페이지 병합 수행
- 편리하지만 지연(latency spike) 가능성 있음

## 왜 필요한가

**메모리 집약적 워크로드에서의 TLB 미스 비율:**

```
# perf를 사용한 TLB 미스 측정
$ perf stat -e dTLB-loads,dTLB-load-misses,iTLB-loads,iTLB-load-misses ./myapp

# 일반적인 출력 예시 (대용량 메모리 애플리케이션):
#  5,234,891,432  dTLB-loads
#    123,456,789  dTLB-load-misses  #  2.36% of all dTLB loads
# TLB 미스율 2%가 성능의 15-30% 저하를 유발 가능
```

**Huge Pages가 도움이 되는 대표 사례:**
- **Redis/Memcached**: 대용량 해시 테이블 (단, Redis는 THP 비권장 - 이유는 아래 설명)
- **JVM 힙**: `-XX:+UseTransparentHugePages`로 힙 메모리에 THP 적용
- **PostgreSQL**: `huge_pages = on` 설정으로 shared_buffers에 거대 페이지 사용
- **HPC/ML 워크로드**: 대규모 배열 반복 접근

## 실제 구현 예제

### 예제 1: C에서 mmap + madvise로 THP 명시 활용

```c
#include <sys/mman.h>
#include <stdio.h>
#include <string.h>
#include <time.h>
#include <stdlib.h>

#define MB (1024UL * 1024)
#define ARRAY_SIZE (512UL * MB)  // 512MB
#define STRIDE 64  // 캐시라인 크기 (바이트)

static long long get_ns() {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return (long long)ts.tv_sec * 1000000000LL + ts.tv_nsec;
}

static double benchmark_sequential(char* buf, size_t size) {
    // 모든 페이지를 순차 접근 (TLB 워크 측정)
    long long start = get_ns();
    volatile long sum = 0;
    for (size_t i = 0; i < size; i += STRIDE) {
        sum += buf[i];
    }
    long long elapsed = get_ns() - start;
    return (double)size / elapsed;  // GB/s
}

int main() {
    // --- 1. 일반 mmap (4KB 페이지) ---
    char* p_normal = mmap(NULL, ARRAY_SIZE,
                          PROT_READ | PROT_WRITE,
                          MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (p_normal == MAP_FAILED) { perror("mmap normal"); return 1; }
    // 페이지 폴트 발생 (4KB 단위로 물리 메모리 할당)
    memset(p_normal, 1, ARRAY_SIZE);
    printf("[4KB 기본]   처리량: %.2f GB/s\n",
           benchmark_sequential(p_normal, ARRAY_SIZE));
    munmap(p_normal, ARRAY_SIZE);

    // --- 2. THP 힌트 (madvise MADV_HUGEPAGE) ---
    char* p_thp = mmap(NULL, ARRAY_SIZE,
                       PROT_READ | PROT_WRITE,
                       MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (p_thp == MAP_FAILED) { perror("mmap thp"); return 1; }
    // 2MB 정렬 필요: 실제로는 posix_memalign 또는 2MB 정렬된 주소 사용
    madvise(p_thp, ARRAY_SIZE, MADV_HUGEPAGE);  // THP 사용 힌트
    memset(p_thp, 1, ARRAY_SIZE);
    // khugepaged가 백그라운드에서 2MB로 병합하므로 즉시 효과 없을 수 있음
    printf("[2MB THP]    처리량: %.2f GB/s\n",
           benchmark_sequential(p_thp, ARRAY_SIZE));

    // THP 사용 현황 확인
    printf("\n/proc/self/smaps에서 THP 사용 확인:\n");
    system("grep -A5 'VmRSS' /proc/self/status 2>/dev/null | head -3");
    system("awk '/AnonHugePages:/{sum+=$2} END{print \"AnonHugePages: \" sum \" kB\"}'"
           " /proc/self/smaps 2>/dev/null");

    munmap(p_thp, ARRAY_SIZE);

    // --- 3. HugeTLB (사전 예약 필요) ---
    char* p_huge = mmap(NULL, ARRAY_SIZE,
                        PROT_READ | PROT_WRITE,
                        MAP_PRIVATE | MAP_ANONYMOUS | MAP_HUGETLB, -1, 0);
    if (p_huge != MAP_FAILED) {
        memset(p_huge, 1, ARRAY_SIZE);
        printf("[2MB HugeTLB] 처리량: %.2f GB/s\n",
               benchmark_sequential(p_huge, ARRAY_SIZE));
        munmap(p_huge, ARRAY_SIZE);
    } else {
        printf("[HugeTLB] 사용 불가 - 먼저 예약 필요:\n");
        printf("  echo 256 > /proc/sys/vm/nr_hugepages\n");
    }

    return 0;
}
```

**컴파일 및 실행:**
```bash
gcc -O2 -o hugepages_bench hugepages_bench.c
# THP가 madvise 모드일 때:
echo madvise | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
./hugepages_bench
```

### 예제 2: Java에서 JVM 거대 페이지 활용 및 성능 측정

```java
import java.lang.management.*;
import java.util.Arrays;
import java.io.*;
import java.nio.file.*;

/**
 * JVM Huge Pages 벤치마크
 *
 * 실행 옵션 (Linux):
 *   java -XX:+UseTransparentHugePages \
 *        -Xmx2g -Xms2g \
 *        -XX:+AlwaysPreTouch \
 *        HugePagesJvmDemo
 *
 * HugeTLB (정적 거대 페이지) 사용 시:
 *   java -XX:+UseLargePages \
 *        -XX:LargePageSizeInBytes=2m \
 *        -Xmx2g -Xms2g \
 *        HugePagesJvmDemo
 */
public class HugePagesJvmDemo {

    private static final int SIZE = 64 * 1024 * 1024; // 64M 정수 (256MB)
    private static final int ITERATIONS = 20;

    public static void main(String[] args) throws Exception {
        // JVM 메모리 현황
        MemoryMXBean mem = ManagementFactory.getMemoryMXBean();
        System.out.println("힙 메모리: " + mem.getHeapMemoryUsage());
        printHugePagesInfo();

        // 대용량 배열 할당
        int[] array = new int[SIZE];
        Arrays.fill(array, 42);

        // 워밍업 (JIT 컴파일)
        for (int i = 0; i < 5; i++) sumArray(array);

        // 성능 측정: 순차 접근
        long totalNs = 0;
        for (int i = 0; i < ITERATIONS; i++) {
            long start = System.nanoTime();
            long sum = sumArray(array);
            totalNs += System.nanoTime() - start;
            if (i == 0) System.out.println("합계(검증): " + sum);
        }
        double avgMs = totalNs / (double) ITERATIONS / 1e6;
        double gbPerSec = (SIZE * 4L / 1e9) / (avgMs / 1000.0);
        System.out.printf("순차 접근: 평균 %.2f ms, 처리량 %.2f GB/s%n",
                          avgMs, gbPerSec);

        // THP 사용 현황 확인 (Linux)
        checkTHPUsage();
    }

    private static long sumArray(int[] a) {
        long s = 0;
        for (int v : a) s += v;
        return s;
    }

    private static void printHugePagesInfo() throws Exception {
        // /proc/meminfo에서 거대 페이지 정보 출력
        try {
            Files.lines(Path.of("/proc/meminfo"))
                 .filter(l -> l.startsWith("Huge") || l.startsWith("AnonHugePages"))
                 .forEach(System.out::println);
        } catch (Exception e) {
            System.out.println("(Linux 전용 기능)");
        }
    }

    private static void checkTHPUsage() throws Exception {
        try {
            // /proc/self/smaps에서 AnonHugePages 합산
            long totalThpKb = Files.lines(Path.of("/proc/self/smaps"))
                .filter(l -> l.startsWith("AnonHugePages:"))
                .mapToLong(l -> Long.parseLong(l.split("\\s+")[1]))
                .sum();
            System.out.printf("현재 프로세스 THP 사용: %d MB%n", totalThpKb / 1024);

            // THP 모드 확인
            String thpEnabled = Files.readString(
                Path.of("/sys/kernel/mm/transparent_hugepage/enabled")).trim();
            System.out.println("THP 모드: " + thpEnabled);
        } catch (Exception e) {
            System.out.println("(Linux 전용 기능)");
        }
    }
}
```

**JVM 거대 페이지 옵션 요약:**

```
-XX:+UseTransparentHugePages  → Linux THP 사용 (JDK 11+)
-XX:+UseLargePages            → HugeTLB 사용 (사전 예약 필요)
-XX:LargePageSizeInBytes=2m   → 2MB 거대 페이지 명시
-XX:+AlwaysPreTouch           → 시작 시 모든 힙 페이지 터치 (THP 병합 촉진)
```

## Linux에서 거대 페이지 설정

### HugeTLB 사전 예약

```bash
# 런타임 예약 (재부팅 후 초기화)
echo 512 | sudo tee /proc/sys/vm/nr_hugepages
# 또는 영구 설정
echo "vm.nr_hugepages = 512" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

# 현재 상태 확인
cat /proc/meminfo | grep -i huge
# HugePages_Total:     512
# HugePages_Free:      510
# Hugepagesize:       2048 kB

# 1GB 거대 페이지 (부팅 파라미터 필요)
# /etc/default/grub에 추가:
# GRUB_CMDLINE_LINUX="hugepagesz=1G hugepages=16"
```

### THP 모드 설정

```bash
# 모드 선택: always | madvise | never
echo madvise | sudo tee /sys/kernel/mm/transparent_hugepage/enabled

# defrag 설정: always | defer | defer+madvise | madvise | never
# 레이턴시 민감한 서비스 권장:
echo defer+madvise | sudo tee /sys/kernel/mm/transparent_hugepage/defrag

# khugepaged 설정 최적화
echo 1000 | sudo tee /sys/kernel/mm/transparent_hugepage/khugepaged/scan_sleep_millisecs
echo 64 | sudo tee /sys/kernel/mm/transparent_hugepage/khugepaged/pages_to_scan
```

## 주의사항/팁

### 1. Redis에서 THP 비권장 이유

Redis는 `fork()`로 자식 프로세스를 생성해 RDB 스냅샷/AOF 재작성을 수행한다. THP가 활성화되면 `fork()` 후 Copy-On-Write(CoW) 비용이 2MB 단위로 발생하여 메모리 사용량이 급등하고 지연이 발생한다.

```bash
# Redis 권장 설정
echo madvise | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
# 또는 redis.conf에서 직접 경고 억제:
# disable-thp yes  (Redis 7.0+)
```

### 2. khugepaged 지연(latency spike)

khugepaged가 메모리를 병합하는 순간 짧은 중단이 발생한다. 레이턴시 P99/P999를 모니터링할 때 주의:

```bash
# THP 병합 통계 모니터링
watch -n1 "cat /sys/kernel/mm/transparent_hugepage/khugepaged/pages_collapsed"
watch -n1 "grep AnonHugePages /proc/meminfo"
```

### 3. 메모리 단편화

오랫동안 실행된 시스템에서는 2MB 연속 블록 확보가 어렵다. `defrag=defer`를 사용하면 백그라운드에서 천천히 메모리를 압축한다.

```bash
# 수동 메모리 압축 (주의: 성능 영향)
echo 1 | sudo tee /proc/sys/vm/compact_memory
```

### 4. NUMA 환경에서의 고려사항

NUMA 시스템에서 거대 페이지는 특정 NUMA 노드에 할당된다. 멀리 떨어진 노드의 거대 페이지를 사용하면 오히려 성능이 저하될 수 있다:

```bash
# NUMA 노드별 거대 페이지 예약
echo 256 | sudo tee /sys/devices/system/node/node0/hugepages/hugepages-2048kB/nr_hugepages
echo 256 | sudo tee /sys/devices/system/node/node1/hugepages/hugepages-2048kB/nr_hugepages
```

### 5. 성능 프로파일링 체크리스트

```bash
# TLB 미스율 확인
perf stat -e dTLB-loads,dTLB-load-misses,iTLB-loads,iTLB-load-misses ./app

# 거대 페이지 사용률 확인
grep -E "AnonHugePages|ShmemHugePages|HugePages" /proc/meminfo

# 프로세스별 THP 사용량
grep AnonHugePages /proc/<pid>/smaps | awk '{sum+=$2} END{print sum/1024 " MB"}'

# khugepaged 활동 모니터링
cat /sys/kernel/mm/transparent_hugepage/khugepaged/pages_collapsed
cat /sys/kernel/mm/transparent_hugepage/khugepaged/full_scans
```

## 참고 자료
- [Transparent Hugepage Support - Linux Kernel 6.7](https://www.kernel.org/doc/html/v6.7/admin-guide/mm/transhuge.html)
- [Linux Huge Pages Documentation (docs.kernel.org)](https://docs.kernel.org/7.2/admin-guide/mm/transhuge.html)
- [HugeTLB Pages - kernel.org](https://www.kernel.org/doc/html/v6.7/admin-guide/mm/hugetlbpage.html)
- [Huge pages part 1-5 - LWN.net](https://lwn.net/Articles/374424/)
