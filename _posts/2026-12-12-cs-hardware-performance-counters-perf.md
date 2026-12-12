---
layout: post
title: "Linux perf와 하드웨어 성능 카운터: CPU 내부를 들여다보는 법"
date: 2026-12-12
categories: [cs, computer-science]
tags: [perf, pmu, performance-counters, cpu-profiling, linux, hardware, optimization]
---

코드가 느린 이유를 찾을 때 대부분 `printf` 디버깅이나 `time` 명령어에 의존합니다. 하지만 진짜 병목이 L1 캐시 미스인지, 브랜치 예측 실패인지, 메모리 대역폭 포화인지를 알려면 **CPU 하드웨어 성능 카운터(Hardware Performance Counters)**가 필요합니다. Linux의 `perf` 도구는 이 카운터에 접근하는 가장 강력한 인터페이스입니다.

## 하드웨어 성능 모니터링 유닛(PMU)이란

현대 CPU에는 **PMU(Performance Monitoring Unit)**라는 전용 하드웨어 모듈이 내장되어 있습니다. PMU는 CPU 내부의 다양한 마이크로아키텍처 이벤트를 카운팅합니다:

- **클럭 사이클**: 실제 소비된 사이클 수
- **은퇴된 명령어(Retired Instructions)**: 실제로 완료된 명령어 수
- **캐시 미스**: L1/L2/L3 각 레벨별 미스 횟수
- **브랜치 예측 실패**: 잘못된 예측으로 파이프라인을 비운 횟수
- **TLB 미스**: 가상→물리 주소 변환 실패 횟수
- **스톨 사이클**: 메모리 대기로 인해 프론트엔드/백엔드가 멈춘 사이클

PMU의 카운터 레지스터 수는 CPU 모델마다 다르며 (Intel: 4~8개, AMD: 6개), 이보다 많은 이벤트를 동시에 측정할 때는 **멀티플렉싱(Multiplexing)**으로 시간 분할 측정합니다.

## IPC와 CPI: 성능의 핵심 지표

PMU 이벤트에서 가장 중요한 두 지표:

```
IPC (Instructions Per Cycle) = 명령어 수 / 사이클 수
CPI (Cycles Per Instruction) = 사이클 수 / 명령어 수 = 1 / IPC
```

**IPC 해석 가이드**:
- IPC > 2.0: 매우 좋음 (슈퍼스칼라 파이프라인 효율 활용)
- IPC ≈ 1.0: 보통
- IPC < 0.5: 메모리 바운드 또는 브랜치 예측 실패 가능성

## perf stat: 카운터 직접 읽기

가장 기본적인 사용법은 `perf stat`으로 명령어 실행 중의 하드웨어 이벤트를 측정하는 것입니다.

```bash
# 기본 통계 (cycles, instructions, cache-misses 등)
perf stat ./my_program

# 특정 이벤트 지정
perf stat -e cycles,instructions,cache-misses,branch-misses \
          -e L1-dcache-loads,L1-dcache-load-misses \
          ./my_program

# 반복 실행하여 평균 측정
perf stat --repeat 5 ./my_program

# 실행 중인 프로세스에 연결
perf stat -p <PID>

# 시스템 전체 측정 (1초간)
sudo perf stat -a sleep 1
```

**실제 출력 예시**:
```
 Performance counter stats for './matrix_multiply':

      3,842,156,234      cycles                    #    3.842 GHz
      1,124,890,100      instructions              #    0.29  insn per cycle
         42,836,781      cache-misses              #   38.2%  of cache refs
            891,234      branch-misses             #    0.8%  of branches
        112,034,567      L1-dcache-load-misses     #   22.4%  of all L1 dcache accesses

       1.000234567 seconds time elapsed

→ IPC 0.29 → 메모리 바운드! L1 캐시 미스율 22% → 접근 패턴 최적화 필요
```

## 메모리 접근 패턴에 따른 성능 차이 실험

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <string.h>

#define SIZE (64 * 1024 * 1024)  // 64MB — L3 캐시보다 큰 배열

// 순차 접근 (Cache-Friendly)
long sequential_sum(int *arr, int n) {
    long sum = 0;
    for (int i = 0; i < n; i++) {
        sum += arr[i];
    }
    return sum;
}

// 무작위 접근 (Cache-Unfriendly)
long random_sum(int *arr, int *indices, int n) {
    long sum = 0;
    for (int i = 0; i < n; i++) {
        sum += arr[indices[i]];  // TLB 미스 + 캐시 미스 발생
    }
    return sum;
}

// 스트라이드 접근 (부분적으로 캐시 비우호적)
long stride_sum(int *arr, int n, int stride) {
    long sum = 0;
    for (int i = 0; i < n; i += stride) {
        sum += arr[i % n];
    }
    return sum;
}

int main() {
    int n = SIZE / sizeof(int);
    int *arr = malloc(SIZE);
    int *indices = malloc(n * sizeof(int));

    // 배열 초기화
    for (int i = 0; i < n; i++) {
        arr[i] = i;
        indices[i] = i;
    }
    // 셔플로 무작위 순서 생성
    srand(42);
    for (int i = n - 1; i > 0; i--) {
        int j = rand() % (i + 1);
        int tmp = indices[i]; indices[i] = indices[j]; indices[j] = tmp;
    }

    struct timespec start, end;
    
    // 순차 접근
    clock_gettime(CLOCK_MONOTONIC, &start);
    long s1 = sequential_sum(arr, n);
    clock_gettime(CLOCK_MONOTONIC, &end);
    printf("순차 접근:   %ldms (sum=%ld)\n",
           (end.tv_sec - start.tv_sec) * 1000 +
           (end.tv_nsec - start.tv_nsec) / 1000000, s1);

    // 무작위 접근
    clock_gettime(CLOCK_MONOTONIC, &start);
    long s2 = random_sum(arr, indices, n);
    clock_gettime(CLOCK_MONOTONIC, &end);
    printf("무작위 접근: %ldms (sum=%ld)\n",
           (end.tv_sec - start.tv_sec) * 1000 +
           (end.tv_nsec - start.tv_nsec) / 1000000, s2);

    free(arr);
    free(indices);
    return 0;
}
```

**빌드 및 측정**:
```bash
gcc -O2 -o access_pattern access_pattern.c
perf stat -e cycles,instructions,cache-misses,L1-dcache-load-misses \
          ./access_pattern

# 순차 접근:   ~200ms
# 무작위 접근: ~2000ms (약 10배 느림)
# L1 캐시 미스: 순차 < 1%, 무작위 > 95%
```

## perf record + report: 핫스팟 식별

`perf stat`으로 문제를 발견했다면, `perf record`로 어떤 함수가 가장 많은 사이클을 소비하는지 샘플링합니다.

```bash
# 1. 샘플링 프로파일링 (기본: cycles 이벤트)
perf record -g ./my_program   # -g는 콜 그래프 활성화

# 2. 특정 이벤트로 샘플링 (캐시 미스 핫스팟 찾기)
perf record -e cache-misses -g ./my_program

# 3. 보고서 보기
perf report

# 4. 텍스트 출력 (CI 환경)
perf report --stdio --no-children | head -50

# 5. 소스 코드 레벨 분석 (디버그 심볼 필요)
perf annotate --stdio my_function
```

**perf record 출력 예시**:
```
# Overhead  Command      Symbol
# ........  ...........  ......
    42.35%  my_program   [.] random_sum
    28.12%  my_program   [.] malloc
    15.67%  my_program   [.] sequential_sum
     8.44%  [kernel]     [k] copy_user_enhanced_fast_string
```

## perf top: 실시간 모니터링

실행 중인 시스템의 핫스팟을 실시간으로 볼 수 있습니다.

```bash
# 전체 시스템의 CPU 사용 함수 실시간 표시 (htop의 함수 버전)
sudo perf top

# 특정 프로세스만 (MySQL 예시)
sudo perf top -p $(pgrep mysqld)

# 캐시 미스 이벤트 기준
sudo perf top -e cache-misses
```

## 주요 이벤트와 해석 가이드

```bash
perf list   # 사용 가능한 모든 이벤트 나열
```

| 이벤트 | 의미 | 높을 때 의심 |
|--------|------|-------------|
| `cache-misses` | LLC(L3) 캐시 미스 | 작업 세트가 L3보다 큼, 비효율 접근 패턴 |
| `L1-dcache-load-misses` | L1 데이터 캐시 미스 | 비순차 메모리 접근, 구조체 패딩 문제 |
| `branch-misses` | 브랜치 예측 실패 | 예측 불가능한 조건문 (무작위 분기) |
| `dTLB-load-misses` | 데이터 TLB 미스 | 대용량 메모리 무작위 접근 |
| `cpu-migrations` | CPU 코어 이동 | 스케줄러가 태스크를 다른 코어로 이동 |
| `context-switches` | 컨텍스트 스위치 | 과도한 I/O 대기, 슬리핑 |
| `page-faults` | 페이지 폴트 | 대용량 메모리 초기 접근 |

## 실전 최적화 워크플로우

```bash
# Step 1: 전체 통계로 문제 유형 파악
perf stat -e cycles,instructions,cache-misses,branch-misses ./slow_program

# Step 2: IPC 계산
# instructions / cycles > 1.5 → 연산 집약적 (좋음)
# instructions / cycles < 0.5 → 메모리/분기 바운드 (나쁨)

# Step 3: 세부 캐시 계층 분석
perf stat -e L1-dcache-load-misses,L2-dcache-load-misses,LLC-load-misses ./slow_program

# Step 4: 핫스팟 함수 찾기
perf record -g ./slow_program && perf report

# Step 5: 소스 레벨 분석
gcc -O2 -g -o slow_program slow_program.c   # 디버그 심볼 포함
perf record -e L1-dcache-load-misses -g ./slow_program
perf annotate --stdio

# Step 6: 개선 후 재측정 → 수치로 검증
```

## 주의사항과 실전 팁

**1. `perf_event_paranoid` 설정**
기본적으로 일반 사용자는 커널 이벤트에 접근할 수 없습니다:
```bash
# 현재 설정 확인
cat /proc/sys/kernel/perf_event_paranoid
# -1: 모든 접근 허용 (개발 환경)
#  0: 커널 이벤트 제외 모두 허용
#  1: 사용자 이벤트만 (기본값)
#  2: 루트만 사용 가능

# 임시 변경 (재부팅 시 초기화)
sudo sysctl kernel.perf_event_paranoid=0
```

**2. 멀티플렉싱 오차**
측정하려는 이벤트 수가 PMU 카운터 수보다 많으면 카운터가 시분할됩니다. `perf stat` 출력에서 `(80.00%)` 같은 표시가 오차를 나타냅니다. 중요한 이벤트는 별도로 측정하세요.

**3. 가상 환경의 한계**
Docker, VM, WSL에서는 하이퍼바이저가 PMU를 직접 노출하지 않아 많은 이벤트가 `<not supported>`로 표시됩니다. 정밀 측정은 베어메탈에서 하세요.

**4. 컴파일러 최적화와 함께**
`-O2` 이상의 최적화로 컴파일하면 함수가 인라인되거나 루프가 unroll되어 `perf report`의 함수 위치가 부정확해질 수 있습니다. 최적화된 바이너리의 측정값을 프로파일에 사용하되, 소스 분석 시에는 `-O0 -g`로도 비교하세요.

**5. Brendan Gregg의 10초 분석법**
```bash
# 빠른 시스템 전반 진단 (루트 필요)
perf stat -e cycles,instructions,cache-references,cache-misses,\
branch,branch-misses,task-clock,faults,minor-faults,cs,\
migrations -a sleep 10
```

하드웨어 성능 카운터는 소프트웨어 최적화의 출발점입니다. `perf`로 얻은 수치를 기반으로 알고리즘을 바꾸기 전에 **데이터 레이아웃을 캐시 친화적으로 개선**하는 것만으로도 수십 배의 성능 향상을 얻을 수 있습니다.

## 참고 자료
- [Linux perf 공식 튜토리얼](https://perf.wiki.kernel.org/index.php/Tutorial)
- [Brendan Gregg - Linux perf Examples](https://www.brendangregg.com/perf.html)
- [Intel 64 and IA-32 Architectures Developer's Manual Vol. 3B - Performance Monitoring](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- [SUSE Linux Enterprise - Hardware-based Performance Monitoring with Perf](https://documentation.suse.com/sles/html/SLES-all/cha-perf.html)
