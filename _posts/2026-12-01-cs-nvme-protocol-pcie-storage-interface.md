---
layout: post
title: "NVMe 프로토콜 심화: PCIe 위에서 작동하는 차세대 스토리지 인터페이스의 내부 구조"
date: 2026-12-01
categories: [cs, computer-science]
tags: [nvme, storage, pcie, ssd, io, hardware, protocol, queue]
---

## NVMe란 무엇인가?

NVMe(Non-Volatile Memory Express)는 PCIe(Peripheral Component Interconnect Express) 버스를 통해 솔리드 스테이트 드라이브(SSD)와 호스트 사이에 고성능 통신을 가능하게 하는 인터페이스 프로토콜입니다. 2011년 최초 버전이 발표된 이후 2024년 2.1 버전까지 발전하며 현대 스토리지 시스템의 사실상 표준으로 자리 잡았습니다.

NVMe가 등장하기 전에는 AHCI(Advanced Host Controller Interface)가 주류였습니다. AHCI는 HDD(하드 디스크 드라이브)를 위해 설계된 프로토콜로, 단일 명령 큐에 최대 32개의 명령만 처리할 수 있는 구조였습니다. 반면 NVMe는 최대 65,535개의 큐를 지원하고, 각 큐에 최대 65,535개의 명령을 담을 수 있습니다. 이는 멀티코어 시스템에서 각 CPU 코어가 독립적인 큐를 사용하도록 설계되었기 때문입니다.

## 왜 NVMe가 필요한가?

### SATA/AHCI의 병목 현상

전통적인 SATA(Serial ATA) 인터페이스와 AHCI 프로토콜은 HDD의 기계적 특성에 최적화되어 있습니다. SATA III의 최대 대역폭은 600MB/s이며, 큐 깊이(Queue Depth)는 최대 32로 제한됩니다.

현대 NVMe SSD는 순차 읽기 7,000MB/s, IOPS(초당 입출력 횟수) 100만 이상을 달성합니다. AHCI로는 이 성능을 절대 활용할 수 없습니다.

| 특성 | SATA/AHCI | NVMe |
|------|-----------|------|
| 최대 대역폭 | 600 MB/s | 7,000+ MB/s |
| 최대 큐 수 | 1 | 65,535 |
| 큐 깊이 | 32 | 65,535 |
| 레이턴시 | ~70μs | ~20μs |
| CPU 오버헤드 | 높음 | 낮음 |

### PCIe 직결의 이점

NVMe는 스토리지 장치가 PCIe 버스에 직접 연결됩니다:

```
CPU ←→ PCIe Root Complex ←→ NVMe SSD
```

SATA는 HBA(Host Bus Adapter)를 경유해야 하지만, NVMe는 메모리 맵드 I/O(MMIO)를 통해 호스트 소프트웨어가 SSD 컨트롤러와 직접 통신합니다. 이로 인해 레이턴시가 수십 마이크로초에서 수십 나노초로 감소합니다.

## NVMe 큐 아키텍처 — 핵심 메커니즘

NVMe의 성능 비결은 **Submission Queue(SQ)**와 **Completion Queue(CQ)**로 구성된 큐 쌍 아키텍처입니다.

```
┌──────────────────────────────────────┐
│          Host (CPU + Memory)          │
│                                       │
│  SQ (Submission Queue)                │
│  ┌────┬────┬────┬────┐               │
│  │CMD │CMD │CMD │CMD │  <-- 명령 삽입│
│  └────┴────┴────┴────┘               │
│       SQ Tail DB (Doorbell)           │
│                                       │
│  CQ (Completion Queue)                │
│  ┌────┬────┬────┬────┐               │
│  │CPL │CPL │    │    │  <-- 완료 항목│
│  └────┴────┴────┴────┘               │
└──────────────────────────────────────┘
              ↕ PCIe DMA
┌──────────────────────────────────────┐
│          NVMe SSD Controller          │
│  - 명령 가져오기 (DMA)                │
│  - 명령 처리 (읽기/쓰기)              │
│  - 완료 항목 쓰기                     │
│  - 호스트 인터럽트 발생 (MSI-X)       │
└──────────────────────────────────────┘
```

**동작 순서:**
1. 호스트가 SQ에 64바이트 명령을 기록합니다.
2. SQ Tail Doorbell 레지스터를 MMIO 쓰기로 업데이트합니다.
3. SSD 컨트롤러가 DMA로 명령을 가져옵니다.
4. 명령 처리 후 CQ에 16바이트 완료 항목을 씁니다.
5. MSI-X 인터럽트 또는 폴링으로 호스트가 완료를 감지합니다.
6. 호스트가 CQ Head Doorbell을 업데이트해 완료 슬롯을 반환합니다.

## 실제 구현 예제

### 예제 1: NVMe 큐 구조 시뮬레이션 (Python)

아래는 NVMe SQ/CQ의 동작을 파이썬으로 시뮬레이션한 예제입니다.

```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class NVMeCommand:
    opcode: int   # 명령 코드 (Read=0x02, Write=0x01)
    nsid: int     # Namespace ID
    cdw10: int    # LBA 하위 32비트
    cdw11: int    # LBA 상위 32비트
    cdw12: int    # 블록 수 - 1
    cid: int      # Command ID

@dataclass
class NVMeCompletion:
    sqhd: int     # SQ Head Pointer
    sqid: int     # SQ ID
    cid: int      # 완료된 Command ID
    phase: int    # Phase Bit
    status: int   # 상태 코드 (0=성공)

class NVMeQueue:
    """NVMe Submission Queue + Completion Queue 쌍 시뮬레이션"""

    QUEUE_DEPTH = 1024

    def __init__(self, qid: int):
        self.qid = qid
        self.sq: list[Optional[NVMeCommand]] = [None] * self.QUEUE_DEPTH
        self.cq: list[Optional[NVMeCompletion]] = [None] * self.QUEUE_DEPTH
        self.sq_head = 0
        self.sq_tail = 0
        self.cq_head = 0
        self.cq_tail = 0
        self.phase_bit = 1

    def submit(self, cmd: NVMeCommand) -> bool:
        next_tail = (self.sq_tail + 1) % self.QUEUE_DEPTH
        if next_tail == self.sq_head:
            print(f"[QID={self.qid}] SQ Full!")
            return False

        self.sq[self.sq_tail] = cmd
        self.sq_tail = next_tail
        # 실제 HW에서는 MMIO 쓰기로 Doorbell 레지스터 업데이트
        print(f"[QID={self.qid}] Submit opcode=0x{cmd.opcode:02x} CID={cmd.cid} LBA={cmd.cdw10}")
        self._controller_process()
        return True

    def _controller_process(self):
        """컨트롤러가 SQ를 소비하고 CQ에 완료 항목을 씀"""
        while self.sq_head != self.sq_tail:
            cmd = self.sq[self.sq_head]
            self.sq_head = (self.sq_head + 1) % self.QUEUE_DEPTH
            status = 0x0001 if cmd.opcode == 0xFF else 0x0000  # 0xFF=테스트 오류

            cpl = NVMeCompletion(
                sqhd=self.sq_head, sqid=self.qid,
                cid=cmd.cid, phase=self.phase_bit, status=status
            )
            self.cq[self.cq_tail] = cpl
            self.cq_tail = (self.cq_tail + 1) % self.QUEUE_DEPTH
            if self.cq_tail == 0:
                self.phase_bit ^= 1  # 큐 순환 시 위상 비트 반전

    def poll_completions(self) -> list[NVMeCompletion]:
        """호스트가 CQ를 폴링하여 완료 항목을 수집"""
        completions = []
        while self.cq[self.cq_head] and self.cq[self.cq_head].phase == self.phase_bit:
            cpl = self.cq[self.cq_head]
            self.cq[self.cq_head] = None
            self.cq_head = (self.cq_head + 1) % self.QUEUE_DEPTH
            completions.append(cpl)
            status_str = "OK" if cpl.status == 0 else f"ERROR(0x{cpl.status:04x})"
            print(f"[QID={self.qid}] Complete CID={cpl.cid} {status_str}")
        return completions

# --- 실행 ---
queue = NVMeQueue(qid=1)
queue.submit(NVMeCommand(opcode=0x02, nsid=1, cdw10=0, cdw11=0, cdw12=7, cid=1))
queue.submit(NVMeCommand(opcode=0x01, nsid=1, cdw10=1024, cdw11=0, cdw12=0, cid=2))
queue.submit(NVMeCommand(opcode=0xFF, nsid=1, cdw10=0, cdw11=0, cdw12=0, cid=3))
cpls = queue.poll_completions()
print(f"총 {len(cpls)}개 완료")
```

**출력:**
```
[QID=1] Submit opcode=0x02 CID=1 LBA=0
[QID=1] Submit opcode=0x01 CID=2 LBA=1024
[QID=1] Submit opcode=0xff CID=3 LBA=0
[QID=1] Complete CID=1 OK
[QID=1] Complete CID=2 OK
[QID=1] Complete CID=3 ERROR(0x0001)
총 3개 완료
```

### 예제 2: Linux에서 NVMe Identify 명령 발행 (C)

Linux 커널은 `/dev/nvme0` 디바이스 파일을 통해 NVMe Admin 명령을 ioctl로 직접 발행할 수 있습니다.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/ioctl.h>
#include <linux/nvme_ioctl.h>
#include <endian.h>

/* NVMe Identify Controller 응답 구조 (일부) */
struct nvme_id_ctrl {
    uint16_t vid;        /* PCI Vendor ID */
    uint16_t ssvid;      /* Subsystem Vendor ID */
    char     sn[20];     /* Serial Number */
    char     mn[40];     /* Model Number */
    char     fr[8];      /* Firmware Revision */
    uint8_t  mdts;       /* Maximum Data Transfer Size (2^n pages) */
    uint8_t  rsvd77[3];
    uint32_t ver;        /* NVMe Version (Major.Minor.Tertiary) */
    uint8_t  rsvd84[428];
};

static void print_version(uint32_t ver) {
    ver = le32toh(ver);
    printf("NVMe 버전: %d.%d.%d\n",
           (ver >> 16) & 0xFFFF, (ver >> 8) & 0xFF, ver & 0xFF);
}

int main(void) {
    int fd = open("/dev/nvme0", O_RDONLY);
    if (fd < 0) { perror("open /dev/nvme0"); return 1; }

    struct nvme_id_ctrl id = {0};
    struct nvme_admin_cmd cmd = {
        .opcode   = 0x06,                      /* Identify */
        .nsid     = 0,
        .addr     = (uint64_t)(uintptr_t)&id,
        .data_len = sizeof(id),
        .cdw10    = 0x01,                      /* CNS=1: Identify Controller */
    };

    if (ioctl(fd, NVME_IOCTL_ADMIN_CMD, &cmd)) {
        perror("ioctl"); close(fd); return 1;
    }

    char sn[21] = {0}, mn[41] = {0}, fr[9] = {0};
    memcpy(sn, id.sn, 20);
    memcpy(mn, id.mn, 40);
    memcpy(fr, id.fr, 8);

    printf("모델명    : %.40s\n", mn);
    printf("시리얼번호: %.20s\n", sn);
    printf("펌웨어    : %.8s\n", fr);
    printf("최대 전송 : %u KiB (MDTS=%u)\n",
           (1u << id.mdts) * 4, id.mdts);
    print_version(id.ver);

    close(fd);
    return 0;
}
```

빌드 및 실행 (root 권한 필요):
```bash
gcc -o nvme_id nvme_id.c && sudo ./nvme_id
# 또는 nvme-cli 사용:
sudo nvme id-ctrl /dev/nvme0
sudo nvme list
```

## NVMe 네임스페이스(Namespace)와 ZNS

NVMe는 단일 컨트롤러가 여러 **네임스페이스**를 노출할 수 있습니다. 각 네임스페이스는 독립적인 LBA 주소 공간을 가지며, `/dev/nvme0n1`, `/dev/nvme0n2`처럼 접근합니다.

**Zoned Namespaces (ZNS)**: NVMe 2.0부터 도입된 ZNS는 NAND Flash의 쓰기 순서 제약을 명시적으로 모델링합니다. 각 Zone은 순차 쓰기만 허용되며, 이를 통해 FTL(Flash Translation Layer) 오버헤드를 줄이고 쓰기 증폭(Write Amplification)을 최소화합니다.

## 폴링 모드 (I/O Polling)

인터럽트 기반 완료 감지는 컨텍스트 스위치 비용이 있습니다. NVMe는 **IOPOLL** 모드를 지원해 CQ를 CPU가 직접 폴링하게 합니다. Linux `io_uring`과 함께 사용하면 극한의 저레이턴시 I/O를 달성할 수 있습니다.

```c
struct io_uring_params params = {0};
params.flags = IORING_SETUP_IOPOLL;  /* NVMe 폴링 큐 활성화 */
io_uring_setup(QUEUE_DEPTH, &params);
```

## 주의사항과 팁

**1. 큐 수는 CPU 코어 수에 맞추기**  
큐 수가 코어보다 많으면 오히려 경합이 발생합니다. 코어당 하나의 큐 쌍이 일반적으로 최적입니다.

**2. NUMA 토폴로지 고려**  
NVMe SSD가 연결된 PCIe 슬롯과 가까운 NUMA 노드의 메모리를 DMA 버퍼로 사용하면 메모리 대역폭 낭비를 줄입니다.

**3. TRIM/Discard 활성화**  
삭제된 LBA를 컨트롤러에 알려주면 FTL이 쓰기 증폭을 줄여 수명과 성능 모두 개선됩니다:
```bash
sudo fstrim -v /
```

**4. Queue Depth 최적화**  
모든 workload에 최대 QD가 최선이 아닙니다. 순차 대용량 I/O는 낮은 QD에서도 충분하며, 랜덤 소용량 I/O는 높은 QD로 병렬성을 최대화해야 합니다.

**5. NVMe-oF (NVMe over Fabrics)**  
TCP, InfiniBand(RDMA), Fibre Channel 위에서 NVMe 프로토콜을 사용하는 NVMe-oF는 로컬 NVMe에 준하는 성능으로 원격 스토리지를 접근할 수 있게 합니다. 스토리지 분리(disaggregation) 아키텍처의 핵심 기술입니다.

## 참고 자료
- [NVMe Base Specification - NVM Express, Inc.](https://nvmexpress.org/specifications/)
- [NVMe 2.1 Release Notes](https://nvmexpress.org/wp-content/uploads/NVM-Express-Revision-2.1-Changes-09_05_24.pdf)
- [Linux NVMe Driver Source (GitHub)](https://github.com/torvalds/linux/tree/master/drivers/nvme)
- [NVMe Wikipedia](https://en.wikipedia.org/wiki/NVM_Express)
