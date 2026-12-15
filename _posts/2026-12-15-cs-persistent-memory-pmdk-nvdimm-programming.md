---
layout: post
title: "Persistent Memory(PM) 프로그래밍 완전 정복: DRAM과 SSD 사이의 혁명적 저장 계층과 PMDK"
date: 2026-12-15
categories: [cs, computer-science]
tags: [persistent-memory, pmdk, nvdimm, storage, systems-programming, c, performance]
---

## Persistent Memory란 무엇인가?

현대 컴퓨터의 메모리 계층 구조는 오랫동안 이분법으로 존재했다. **DRAM**은 빠르지만 휘발성이고, **SSD/HDD**는 영속적이지만 느리다. 이 두 계층 사이의 간극을 채우는 혁신적 기술이 바로 **Persistent Memory(PM)**, 혹은 **Storage Class Memory(SCM)**다.

```
메모리 계층 구조 (지연 시간 비교):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
L1 Cache:     ~1 ns     (256 KB)
L2 Cache:     ~4 ns     (1 MB)
L3 Cache:     ~10 ns    (8-32 MB)
DRAM:         ~60 ns    (수십 GB)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Persistent Memory (PM): ~300 ns (수백 GB ~ TB)   ← NEW
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
NVMe SSD:     ~100 μs   (수 TB)
SATA SSD:     ~500 μs   (수 TB)
HDD:          ~10 ms    (수십 TB)
```

Intel Optane DC Persistent Memory(DCPMM)는 이 계층의 대표 제품으로, DDR4 슬롯에 꽂히는 NVDIMM(Non-Volatile DIMM) 형태다. CPU는 PM을 **바이트 주소 지정 가능한 메모리**로 직접 접근할 수 있다. 이것이 SSD와의 근본적 차이다:

| 특성 | DRAM | PM (Optane) | NVMe SSD |
|---|---|---|---|
| 접근 단위 | 캐시라인 (64B) | 캐시라인 (64B) | 블록 (4KB+) |
| 읽기 지연 | ~60 ns | ~300 ns | ~100 μs |
| 쓰기 지연 | ~60 ns | ~100 ns (쓰기 최적화) | ~20 μs |
| 영속성 | ✗ | ✓ | ✓ |
| 용량/비용 | 높음/높음 | 중간/중간 | 낮음/낮음 |

> **참고**: Intel은 2022년 Optane 사업을 종료했으나, PM 프로그래밍 패턴과 PMDK는 DAX(Direct Access) 지원 NVMe SSD와 에뮬레이션 환경에서 여전히 유효하고 중요하다.

## 왜 PM 프로그래밍이 어려운가?

PM을 단순히 "빠른 SSD" 혹은 "영속적 RAM"으로 취급하면 안 된다. 세 가지 핵심 문제가 있다.

### 1. 쓰기 순서와 영속성 문제

CPU는 성능을 위해 쓰기 연산을 버퍼링하고 재배열한다:
- 프로세서 쓰기 버퍼(store buffer)
- CPU 캐시 (L1/L2/L3)
- 메모리 컨트롤러 쓰기 큐

DRAM은 전원이 없으면 모두 사라지므로 순서가 중요하지 않다. 하지만 PM에서는 전원 차단 시 캐시에 남아있는 데이터가 PM에 도달하지 못할 수 있다. **전원 장애 후에도 PM의 데이터는 일관성이 있어야 한다**.

### 2. 8바이트 이상의 원자성 없음

PM은 8바이트(64비트) 단위의 원자적 쓰기만 보장한다. 더 큰 데이터 구조를 업데이트하다 전원이 꺼지면 절반만 갱신된 상태가 PM에 남는다. **이를 처리할 별도의 트랜잭션 메커니즘이 필요하다**.

### 3. 포인터 무효화

PM 영역은 애플리케이션 재시작 시 다른 가상 주소에 매핑될 수 있다. DRAM 포인터를 PM에 저장하면 재시작 후 댕글링 포인터가 된다. **PM 내부에서는 오프셋 기반 상대 포인터를 사용해야 한다**.

## PMDK: Persistent Memory Development Kit

[PMDK(Persistent Memory Development Kit)](https://www.intel.com/content/www/us/en/developer/articles/technical/introduction-to-programming-with-persistent-memory-from-intel.html)는 이 세 가지 문제를 해결하는 오픈소스 라이브러리 모음이다. 현재는 pmem.io에서 커뮤니티가 관리한다.

### PMDK 핵심 라이브러리

| 라이브러리 | 역할 |
|---|---|
| `libpmem` | 저수준 PM 접근: flush, persist, mmap |
| `libpmemobj` | 트랜잭션, 가비지 컬렉션, PM 풀 관리 |
| `libpmemkv` | 키-값 저장소 (다양한 엔진 플러그인) |
| `libpmemlog` | 추가 전용 로그 |
| `libpmemblk` | 고정 크기 블록 배열 |

### DAX(Direct Access): PM의 핵심 경로

PM을 올바르게 사용하려면 **DAX 모드**가 필수다. PM을 DAX 지원 파일시스템(ext4-dax, xfs-dax)으로 포맷하면 mmap 호출 시 커널을 우회해 PM에 직접 접근한다:

```
일반 파일 I/O 경로:
  App → Syscall → Kernel VFS → Page Cache → Driver → PM
                        ↑ 블록 크기 복사, 2회 메모리 복사

DAX 직접 접근 경로:
  App → mmap → 직접 PM 주소 공간
                 ↑ 복사 없음, OS 페이지 캐시 없음
```

## 실제 구현 예제

### 예제 1: libpmemobj로 PM 기반 트랜잭션 연결 리스트 구현

```c
/*
 * pmem_linked_list.c
 * PM 기반 영속적 단방향 연결 리스트 — 전원 장애 안전
 *
 * 컴파일: gcc -o pmem_ll pmem_linked_list.c -lpmemobj -lpthread
 * 실행:   ./pmem_ll /mnt/pmem/mypool.obj
 */
#include <stdio.h>
#include <string.h>
#include <libpmemobj.h>

/* PM 풀 레이아웃 이름 (버전 관리용) */
#define LAYOUT_NAME "linked_list_v1"
#define POOL_SIZE   (64 * 1024 * 1024)  /* 64 MB */

/* PM 내부에서 오프셋 기반 포인터 사용 (TOID) */
POBJ_LAYOUT_BEGIN(linked_list);
POBJ_LAYOUT_TOID(linked_list, struct Node);
POBJ_LAYOUT_TOID(linked_list, struct Root);
POBJ_LAYOUT_END(linked_list);

struct Node {
    char data[64];
    TOID(struct Node) next;  /* PM 안전 포인터 — 오프셋 기반 */
};

struct Root {
    TOID(struct Node) head;
    size_t count;
};

/* 노드 삽입 — 트랜잭션으로 원자성 보장 */
int list_insert_front(PMEMobjpool *pop, const char *value) {
    TOID(struct Root) root = POBJ_ROOT(pop, struct Root);

    /*
     * TX_BEGIN/TX_END 블록: 내부의 모든 PM 쓰기가 원자적으로 커밋
     * 전원 장애 시 TX는 자동으로 롤백됨 (undo 로그 기반)
     */
    TX_BEGIN(pop) {
        /* 새 노드 PM 할당 — 트랜잭션 보호하에서 */
        TOID(struct Node) new_node = TX_ZNEW(struct Node);

        /*
         * TX_ADD: 이 필드를 undo 로그에 기록
         * 트랜잭션 실패 시 이전 값으로 복원됨
         */
        TX_ADD_FIELD(new_node, data);
        TX_ADD_FIELD(new_node, next);
        strncpy(D_RW(new_node)->data, value, 63);
        D_RW(new_node)->next = D_RO(root)->head;

        /* 루트 헤드 갱신도 트랜잭션 내에서 */
        TX_ADD_FIELD(root, head);
        TX_ADD_FIELD(root, count);
        D_RW(root)->head = new_node;
        D_RW(root)->count++;

    } TX_ONABORT {
        fprintf(stderr, "트랜잭션 중단 (전원 장애 또는 오류)\n");
        return -1;
    } TX_END

    return 0;
}

/* 리스트 출력 (읽기 전용, 트랜잭션 불필요) */
void list_print(PMEMobjpool *pop) {
    TOID(struct Root) root = POBJ_ROOT(pop, struct Root);
    TOID(struct Node) curr = D_RO(root)->head;

    printf("리스트 (%zu개 노드): ", D_RO(root)->count);
    while (!TOID_IS_NULL(curr)) {
        printf("[%s]", D_RO(curr)->data);
        curr = D_RO(curr)->next;
        if (!TOID_IS_NULL(curr)) printf(" → ");
    }
    printf("\n");
}

int main(int argc, char *argv[]) {
    if (argc < 2) {
        fprintf(stderr, "사용법: %s <pool_file>\n", argv[0]);
        return 1;
    }

    const char *path = argv[1];
    PMEMobjpool *pop;

    /* PM 풀 열기 또는 생성 */
    if (access(path, F_OK) != 0) {
        /* 첫 실행: PM 풀 파일 생성 */
        pop = pmemobj_create(path, LAYOUT_NAME, POOL_SIZE, 0666);
        if (!pop) {
            perror("pmemobj_create 실패");
            return 1;
        }
        printf("새 PM 풀 생성: %s\n", path);
    } else {
        /* 재시작: 기존 풀 열기 — 이전 데이터 그대로 복원 */
        pop = pmemobj_open(path, LAYOUT_NAME);
        if (!pop) {
            perror("pmemobj_open 실패");
            return 1;
        }
        printf("기존 PM 풀 열기: %s (이전 데이터 복원됨)\n", path);
    }

    list_print(pop);

    /* 데이터 삽입 */
    list_insert_front(pop, "세계");
    list_insert_front(pop, "안녕");
    list_insert_front(pop, "PM");

    list_print(pop);

    pmemobj_close(pop);
    return 0;
}
```

이 코드의 핵심은 `TX_BEGIN`/`TX_END` 블록이다. 내부에서 발생하는 모든 PM 쓰기는 먼저 undo 로그에 기록된다. 전원이 나가거나 프로세스가 비정상 종료되면, 다음 `pmemobj_open` 시 미완료 트랜잭션이 자동 롤백된다.

### 예제 2: libpmem으로 직접 PM flush/fence 제어

libpmemobj 없이 저수준으로 PM을 다루는 방법이다. 이를 통해 내부 메커니즘을 이해할 수 있다.

```c
/*
 * pmem_low_level.c
 * libpmem 저수준 API로 PM 직접 제어
 * 
 * PM 쓰기 영속성 보장 순서:
 *   1. Store(데이터를 PM 주소에 쓰기)
 *   2. CLWB/CLFLUSHOPT (캐시라인을 PM으로 flush)
 *   3. SFENCE (flush 완료 대기)
 *
 * 컴파일: gcc -o pmem_ll pmem_low_level.c -lpmem
 */
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <fcntl.h>
#include <libpmem.h>

#define PM_FILE "/mnt/pmem/lowlevel.dat"
#define PM_SIZE (1024 * 1024)  /* 1 MB */

/* 영속적 로그 엔트리 구조 */
typedef struct {
    uint64_t seq;       /* 순서 번호 (원자적 갱신용) */
    uint32_t len;       /* 데이터 길이 */
    uint32_t checksum;  /* 간단한 무결성 검증 */
    char data[256];     /* 실제 데이터 */
} __attribute__((packed)) LogEntry;

/* 간단한 체크섬 */
static uint32_t checksum32(const void *buf, size_t len) {
    const uint8_t *p = buf;
    uint32_t sum = 0;
    for (size_t i = 0; i < len; i++) sum += p[i];
    return sum;
}

/* PM에 로그 엔트리 append (전원 장애 안전) */
int pm_log_append(void *pmaddr, size_t offset,
                  const char *data, size_t datalen, uint64_t seq) {
    LogEntry *entry = (LogEntry *)((char *)pmaddr + offset);
    size_t entry_size = sizeof(LogEntry);

    if (datalen > sizeof(entry->data) - 1) {
        fprintf(stderr, "데이터가 너무 큼\n");
        return -1;
    }

    /*
     * PM 쓰기 순서 (전원 장애 안전성 보장):
     *
     * 방법 1: 비영속적 쓰기 → pmem_persist() (flush + fence)
     * → 가장 안전하고 단순
     */

    /* 체크섬 계산 (seq 포함) */
    uint32_t csum = checksum32(data, datalen) ^ (uint32_t)(seq & 0xFFFFFFFF);

    /* 1. 데이터 먼저 쓰기 (순서 중요!) */
    memcpy(entry->data, data, datalen);
    entry->data[datalen] = '\0';
    entry->len = (uint32_t)datalen;
    entry->checksum = csum;

    /*
     * 2. pmem_persist(): 아래 두 단계를 순서대로 수행
     *    a. CLWB (Cache Line Write Back): 수정된 캐시라인을 PM 미디어로 flush
     *    b. SFENCE: 모든 store가 PM에 도달할 때까지 대기
     *
     * 이 완료 후에야 seq를 쓴다 — seq는 "커밋 완료" 플래그
     */
    pmem_persist(entry->data, datalen + offsetof(LogEntry, data));
    pmem_persist(&entry->len, sizeof(entry->len) + sizeof(entry->checksum));

    /* 3. seq를 마지막으로 원자적으로 쓰기 (8바이트 원자성 보장) */
    entry->seq = seq;
    pmem_persist(&entry->seq, sizeof(entry->seq));

    return 0;
}

/* 복원 시 유효 엔트리 판별 */
int pm_log_validate(const LogEntry *entry) {
    if (entry->seq == 0) return 0;  /* 미초기화 */
    uint32_t expected = checksum32(entry->data, entry->len)
                      ^ (uint32_t)(entry->seq & 0xFFFFFFFF);
    return expected == entry->checksum;
}

int main(void) {
    int is_pmem;
    size_t mapped_len;

    /* DAX mmap: PM을 직접 메모리 주소 공간에 매핑 */
    void *pmaddr = pmem_map_file(PM_FILE, PM_SIZE,
                                 PMEM_FILE_CREATE, 0666,
                                 &mapped_len, &is_pmem);
    if (pmaddr == NULL) {
        perror("pmem_map_file 실패 (에뮬레이션 모드 시도)");
        return 1;
    }

    if (!is_pmem) {
        printf("경고: 일반 파일 에뮬레이션 모드 (PM 하드웨어 없음)\n");
        printf("PM 에뮬레이션: PMEM_IS_PMEM_FORCE=1 환경변수 설정 필요\n");
    } else {
        printf("PM 직접 접근 모드 (DAX)\n");
    }

    /* 로그 엔트리 3개 쓰기 */
    const char *messages[] = {
        "첫 번째 PM 로그 엔트리",
        "두 번째 로그 — 전원 장애 후에도 살아남음",
        "세 번째 로그 엔트리"
    };

    size_t offset = 0;
    for (int i = 0; i < 3; i++) {
        uint64_t seq = (uint64_t)(i + 1);
        int ret = pm_log_append(pmaddr, offset,
                                messages[i], strlen(messages[i]), seq);
        if (ret == 0) {
            printf("로그 #%lu 기록 완료\n", seq);
        }
        offset += sizeof(LogEntry);
    }

    /* 복원: PM에서 직접 읽기 (파일 열기 없이!) */
    printf("\n--- PM에서 직접 복원 ---\n");
    offset = 0;
    for (int i = 0; i < 3; i++) {
        LogEntry *entry = (LogEntry *)((char *)pmaddr + offset);
        if (pm_log_validate(entry)) {
            printf("seq=%lu: \"%s\"\n", entry->seq, entry->data);
        } else {
            printf("엔트리 #%d: 손상되었거나 비어있음\n", i);
        }
        offset += sizeof(LogEntry);
    }

    pmem_unmap(pmaddr, mapped_len);
    return 0;
}
```

## PM 프로그래밍의 핵심 패턴

### 1. 로그 기반 영속성 (Logging)

PM에서 가장 많이 쓰이는 패턴. 두 가지 방식이 있다:

- **Undo Logging**: 변경 전 값을 로그에 기록 → 실패 시 복원. libpmemobj의 기본 방식
- **Redo Logging**: 변경 후 값을 로그에 기록 → 성공 시 적용. 쓰기 증폭 적지만 복잡

### 2. Copy-on-Write (CoW)

데이터를 직접 수정하지 않고, 새 위치에 쓴 뒤 포인터만 원자적으로 교체한다. ZFS, BTRFS가 이 패턴을 사용하며, PM에서도 효과적이다.

### 3. 8바이트 원자적 업데이트

8바이트 이내의 상태 플래그는 직접 PM에 원자적으로 쓸 수 있다. seq 번호나 헤드 포인터처럼 "커밋 완료" 신호로 활용한다.

## 주의사항과 실전 팁

### 1. CPU 캐시가 PM의 적
PM은 CPU 캐시를 우회해야 영속적이다. `CLWB(Cache Line Write Back)` 명령으로 캐시라인을 플러시하고, `SFENCE`로 완료를 보장해야 한다. libpmem의 `pmem_persist()`가 이를 추상화한다.

### 2. NUMA 고려
PM은 특정 CPU 소켓에 연결되어 있다. 원격 소켓에서 접근하면 지연이 2-3배 증가한다. `numactl`로 프로세스를 PM이 연결된 소켓에 고정하라.

### 3. PM 에뮬레이션으로 개발 시작
실제 Optane 하드웨어 없이도 개발 가능하다:
```bash
# DRAM의 일부를 PM으로 에뮬레이션
sudo ndctl create-namespace --mode=fsdax --size=4G
# 또는 환경변수로 에뮬레이션
PMEM_IS_PMEM_FORCE=1 ./your_app /tmp/pmem_file
```

### 4. Write Amplification 최소화
PM의 쓰기 내구성은 NAND Flash보다 훨씬 높지만 무한하지 않다. 불필요한 flush를 최소화하고, 가능한 한 여러 쓰기를 배치(batch)한 뒤 한 번에 persist하라.

### 5. PM을 활용한 혁신적 아키텍처
- **PM-aware 데이터베이스**: PostgreSQL, RocksDB의 PM 최적화 버전은 WAL을 PM에 써서 I/O 오버헤드를 대폭 줄임
- **In-Memory 체크포인팅**: 머신러닝 훈련 중 PM에 체크포인트를 저장해 장애 복구 시간 단축
- **PM 기반 메시지 큐**: DRAM 큐와 달리 재시작 후에도 메시지 손실 없음

Persistent Memory는 소프트웨어 아키텍처를 근본적으로 재설계할 기회를 제공한다. 데이터가 "저장되어야 한다"는 것과 "빠르게 접근되어야 한다"는 것이 더 이상 상충하지 않는 세계가 열리고 있다.

## 참고 자료

- [Intel: Introduction to Programming with Persistent Memory](https://www.intel.com/content/www/us/en/developer/articles/technical/introduction-to-programming-with-persistent-memory-from-intel.html)
- [Programming Persistent Memory (Apress 도서)](https://link.springer.com/chapter/10.1007/978-1-4842-4932-1_1)
- [PMDK 공식 문서 (pmem.io)](https://pmem.io/pmdk/)
- [Intel Optane DC Persistent Memory 프로그래밍 모델 개요](https://www.intel.com/content/www/us/en/developer/topic-technology/persistent-memory/overview.html)
