---
layout: post
title: "NAPI와 인터럽트 병합: Linux 고성능 네트워크 처리의 비밀"
date: 2026-12-18
categories: [cs, computer-science]
tags: [napi, linux, networking, kernel, interrupt-coalescing, performance, network-driver]
---

현대 서버는 초당 수백만 개의 패킷을 처리해야 한다. 10Gbps NIC에서 최소 크기(64바이트) 패킷이 쏟아지면 초당 약 1,490만 개의 인터럽트가 발생한다. CPU가 그 모든 인터럽트를 개별적으로 처리한다면, 커널은 인터럽트 핸들러를 오가는 컨텍스트 스위칭에 완전히 압도된다. NAPI(New API)와 인터럽트 병합(Interrupt Coalescing)은 이 문제를 해결하기 위해 Linux 2.6부터 도입된 핵심 메커니즘이다.

## 왜 필요한가: 전통적 인터럽트 방식의 한계

초기 Linux 네트워크 드라이버는 패킷이 도착할 때마다 하드웨어 인터럽트를 발생시켰다. NIC가 패킷을 수신하면 PCI IRQ를 올리고, CPU는 현재 실행을 멈추고 인터럽트 핸들러(ISR)로 점프한다. ISR에서 패킷을 꺼내 커널 네트워크 스택으로 전달한 뒤 다시 원래 작업으로 돌아온다.

이 방식은 트래픽이 적을 때 완벽하다. 패킷이 드문드문 오면 인터럽트가 최선이다. 문제는 고부하 상황이다:

- **인터럽트 폭풍(Interrupt Storm)**: 초당 수백만 인터럽트가 발생하면 CPU는 ISR 진입/퇴출에 모든 사이클을 소비하고, 실제 패킷 처리 비율(throughput)은 오히려 떨어진다.
- **캐시 오염**: ISR은 현재 CPU 컨텍스트를 완전히 덮어쓴다. 직전에 L1/L2 캐시에 올라있던 사용자 프로세스 데이터가 날아간다.
- **라이브락(Livelock)**: 최악의 경우 패킷이 너무 빠르게 들어와서 CPU가 절대로 ISR에서 벗어나지 못하는 상태가 된다. 사용자 공간 프로세스는 완전히 굶는다.

Donald Becker와 Jamal Hadi Salim이 개발한 NAPI는 이 문제를 "인터럽트 → 폴링" 전환 방식으로 해결한다.

## NAPI의 핵심 원리: Hybrid Interrupt-Polling

NAPI의 핵심 아이디어는 간단하다: **첫 번째 패킷은 인터럽트로 감지하고, 이후부터는 폴링으로 처리한다.**

### 동작 흐름

```
패킷 도착
   │
   ▼
하드웨어 인터럽트 발생
   │
   ▼
ISR: 인터럽트 비활성화 + napi_schedule() 호출
   │
   ▼
softirq (NET_RX_SOFTIRQ) 스케줄링
   │
   ▼
net_rx_action(): NAPI poll() 반복 호출
   │
   ├─ 패킷 있음 → 처리 계속 (budget 소진까지)
   │
   └─ 패킷 없음 → napi_complete_done() → 인터럽트 재활성화
```

핵심은 `budget`(예: 64개)이다. poll 함수는 한 번 호출될 때 최대 budget개의 패킷만 처리한다. 처리한 패킷 수가 budget보다 적으면 큐가 비었다는 뜻이므로 하드웨어 인터럽트를 다시 활성화하고 대기 모드로 전환한다. 처리한 패킷 수가 budget과 같으면 더 있을 가능성이 높으므로 softirq를 통해 다음 스케줄에 다시 호출된다.

## 코드 예제 1: NAPI 드라이버 스켈레톤 (C)

```c
#include <linux/netdevice.h>
#include <linux/etherdevice.h>

/* 드라이버 프라이빗 구조체 */
struct my_net_device {
    struct napi_struct napi;   /* NAPI 인스턴스 — 반드시 포함 */
    struct net_device *netdev;
    void __iomem *base_addr;
    spinlock_t lock;
};

/*
 * NAPI poll 함수: softirq 컨텍스트에서 호출된다.
 * @budget: 이번 호출에서 처리 가능한 최대 패킷 수
 * @return: 실제 처리한 패킷 수
 */
static int my_poll(struct napi_struct *napi, int budget)
{
    struct my_net_device *priv =
        container_of(napi, struct my_net_device, napi);
    int rx_count = 0;

    /* budget 한도 내에서 패킷을 연속 처리 */
    while (rx_count < budget) {
        struct sk_buff *skb;
        u32 status;

        /* RX 링 버퍼에서 패킷 꺼내기 */
        status = readl(priv->base_addr + RX_STATUS_REG);
        if (!(status & RX_PACKET_READY))
            break;  /* 큐 비어있음 */

        skb = receive_one_packet(priv);
        if (unlikely(!skb)) {
            priv->netdev->stats.rx_errors++;
            continue;
        }

        skb->protocol = eth_type_trans(skb, priv->netdev);
        /* GRO(Generic Receive Offload)를 통해 패킷 전달 */
        napi_gro_receive(napi, skb);
        priv->netdev->stats.rx_packets++;
        rx_count++;
    }

    /*
     * 처리 패킷이 budget보다 적으면 큐가 비었다:
     * NAPI를 완료 상태로 전환하고 하드웨어 인터럽트를 재활성화한다.
     * napi_complete_done()은 false를 반환할 수 있으므로 체크한다.
     */
    if (rx_count < budget) {
        if (napi_complete_done(napi, rx_count))
            enable_rx_interrupt(priv->base_addr);
    }

    return rx_count;
}

/* 하드웨어 인터럽트 핸들러 */
static irqreturn_t my_interrupt(int irq, void *dev_id)
{
    struct my_net_device *priv = dev_id;
    u32 irq_status = readl(priv->base_addr + IRQ_STATUS_REG);

    if (!(irq_status & RX_IRQ_MASK))
        return IRQ_NONE;  /* 우리 인터럽트가 아님 */

    /* 핵심: 즉시 인터럽트를 비활성화하고 폴링으로 전환 */
    disable_rx_interrupt(priv->base_addr);

    /* softirq 스케줄 — NAPI poll이 나중에 호출됨 */
    napi_schedule(&priv->napi);

    return IRQ_HANDLED;
}

static int my_open(struct net_device *netdev)
{
    struct my_net_device *priv = netdev_priv(netdev);

    /* NAPI 인스턴스 활성화 */
    napi_enable(&priv->napi);
    enable_rx_interrupt(priv->base_addr);
    netif_start_queue(netdev);
    return 0;
}

static int my_stop(struct net_device *netdev)
{
    struct my_net_device *priv = netdev_priv(netdev);

    netif_stop_queue(netdev);
    disable_rx_interrupt(priv->base_addr);
    napi_disable(&priv->napi);  /* poll이 완료될 때까지 대기 후 비활성화 */
    return 0;
}

static const struct net_device_ops my_netdev_ops = {
    .ndo_open  = my_open,
    .ndo_stop  = my_stop,
    .ndo_start_xmit = my_xmit,
};

static int my_probe(struct pci_dev *pdev, const struct pci_device_id *id)
{
    struct net_device *netdev;
    struct my_net_device *priv;

    netdev = alloc_etherdev(sizeof(*priv));
    if (!netdev)
        return -ENOMEM;

    priv = netdev_priv(netdev);
    priv->netdev = netdev;

    /*
     * NAPI 등록: NAPI_POLL_WEIGHT(64)는 기본 budget.
     * 최신 커널에서는 netif_napi_add_weight() 사용 권장.
     */
    netif_napi_add(netdev, &priv->napi, my_poll);
    netdev->netdev_ops = &my_netdev_ops;

    return register_netdev(netdev);
}
```

## 인터럽트 병합(Interrupt Coalescing): 하드웨어 수준의 최적화

NAPI가 소프트웨어 수준의 최적화라면, **인터럽트 병합**은 하드웨어 NIC 수준의 최적화다. NIC 펌웨어가 패킷마다 즉시 인터럽트를 올리는 대신, 일정 시간(usecs)이 지나거나 일정 패킷 수(frames)가 쌓일 때까지 기다린 후 인터럽트를 한 번에 올린다.

### 주요 파라미터

| 파라미터 | 설명 | 기본값 (예시) |
|----------|------|--------------|
| `rx-usecs` | RX 인터럽트 최소 간격 (마이크로초) | 50 |
| `rx-frames` | RX 인터럽트 최소 프레임 수 | 25 |
| `tx-usecs` | TX 완료 인터럽트 최소 간격 | 50 |
| `adaptive-rx` | 트래픽에 따라 자동 조정 | off |

**지연(usecs) vs 처리량(frames)**: 두 조건 중 먼저 만족되는 쪽이 인터럽트를 트리거한다. `rx-usecs=50, rx-frames=25`이면 "50μs가 지나거나 패킷 25개가 쌓이면 인터럽트"다.

## 코드 예제 2: ethtool로 인터럽트 병합 튜닝 및 모니터링

```bash
# 현재 설정 조회
$ ethtool -c eth0
Coalesce parameters for eth0:
Adaptive RX: off  TX: off
rx-usecs: 3
rx-frames: 0
tx-usecs: 50
tx-frames: 0

# 고처리량 서버 최적화: 지연 허용, 배치 크게
$ sudo ethtool -C eth0 \
    rx-usecs 50 \
    rx-frames 64 \
    tx-usecs 50 \
    tx-frames 64

# 저지연 서버 최적화: 인터럽트 병합 최소화
$ sudo ethtool -C eth0 \
    rx-usecs 10 \
    rx-frames 1 \
    tx-usecs 10

# 적응형 병합 활성화 (커널이 자동 조정)
$ sudo ethtool -C eth0 adaptive-rx on adaptive-tx on

# 소프트 IRQ 코얼러싱 (NAPI 수준, 커널 5.x+)
$ sudo sysctl -w net.core.gro_flush_timeout=2000  # 2ms
$ sudo sysctl -w net.core.napi_defer_hard_irqs=20  # 20회 빈 poll 후 IRQ 복원
```

```python
#!/usr/bin/env python3
"""NIC NAPI 성능 모니터링 스크립트"""
import time
import subprocess
from pathlib import Path

def read_nic_stats(iface: str) -> dict:
    """
    /proc/net/dev에서 NIC 통계 읽기
    필드 순서: bytes, packets, errs, drop, fifo, frame, compressed, multicast
    """
    with open('/proc/net/dev') as f:
        for line in f:
            if line.strip().startswith(iface + ':'):
                parts = line.split(':')[1].split()
                return {
                    'rx_bytes':   int(parts[0]),
                    'rx_packets': int(parts[1]),
                    'rx_errors':  int(parts[2]),
                    'rx_dropped': int(parts[3]),
                    'tx_bytes':   int(parts[8]),
                    'tx_packets': int(parts[9]),
                    'tx_errors':  int(parts[10]),
                }
    return {}

def read_softirq_stats() -> dict:
    """
    /proc/softirqs에서 NET_RX softirq 카운터 읽기
    NAPI poll 호출 횟수를 간접적으로 나타냄
    """
    result = {}
    with open('/proc/softirqs') as f:
        headers = None
        for line in f:
            parts = line.split()
            if parts[0] == 'CPU0':
                headers = parts
                continue
            if parts[0] == 'NET_RX:':
                result['net_rx_total'] = sum(int(x) for x in parts[1:])
            elif parts[0] == 'NET_TX:':
                result['net_tx_total'] = sum(int(x) for x in parts[1:])
    return result

def monitor_napi_efficiency(iface: str, interval: float = 1.0, samples: int = 10):
    """
    NAPI 효율 모니터링:
    패킷/초, IRQ/초, poll당 평균 패킷 수 계산
    """
    print(f"{'Time':>6} {'RX pps':>10} {'RX Mbps':>10} {'Drop/s':>8}")
    print("-" * 40)

    prev_stats = read_nic_stats(iface)
    prev_time = time.time()

    for _ in range(samples):
        time.sleep(interval)
        curr_stats = read_nic_stats(iface)
        curr_time = time.time()

        dt = curr_time - prev_time
        pps = (curr_stats['rx_packets'] - prev_stats['rx_packets']) / dt
        mbps = (curr_stats['rx_bytes'] - prev_stats['rx_bytes']) * 8 / 1e6 / dt
        drops = (curr_stats['rx_dropped'] - prev_stats['rx_dropped']) / dt

        print(f"{curr_time - prev_time:>6.1f}s "
              f"{pps:>10,.0f} "
              f"{mbps:>10.2f} "
              f"{drops:>8.1f}")

        prev_stats = curr_stats
        prev_time = curr_time

if __name__ == '__main__':
    monitor_napi_efficiency('eth0', interval=1.0, samples=10)
```

## 주의사항과 튜닝 팁

### 1. 지연(Latency) vs 처리량(Throughput) 트레이드오프

인터럽트 병합은 처리량을 높이지만 지연을 증가시킨다. `rx-usecs=50`은 최악의 경우 50μs의 추가 지연을 의미한다. HFT(고빈도 트레이딩)처럼 마이크로초가 중요한 환경에서는 `rx-usecs=0`으로 설정하거나 커널 bypass(DPDK, RDMA)를 고려해야 한다.

### 2. CPU 핀닝과 IRQ 어피니티

NIC의 IRQ를 특정 CPU 코어에 고정하면 캐시 효율이 올라간다:

```bash
# IRQ 번호 확인
$ cat /proc/interrupts | grep eth0

# IRQ를 CPU 2로 고정 (bitmask: 0x4 = CPU 2)
$ echo 4 > /proc/irq/32/smp_affinity

# RPS(Receive Packet Steering)로 소프트웨어 분산
$ echo ff > /sys/class/net/eth0/queues/rx-0/rps_cpus
```

### 3. 소프트 IRQ 디퍼럴 (Linux 5.11+)

`napi_defer_hard_irqs`와 `gro_flush_timeout` 조합으로 하드웨어 인터럽트 없이 더 오래 폴링할 수 있다:

```bash
# NAPI가 20회 연속 빈 poll을 수행한 후에야 하드 IRQ로 복귀
$ echo 20 | sudo tee /sys/class/net/eth0/napi_defer_hard_irqs
# GRO flush 타임아웃 2000ns (2μs)
$ echo 2000 | sudo tee /sys/class/net/eth0/gro_flush_timeout
```

### 4. 멀티큐 NIC와 RSS

현대 NIC는 여러 개의 RX 큐를 가진다. RSS(Receive Side Scaling)로 하드웨어가 패킷을 여러 큐에 분산하고, 각 큐마다 별도의 NAPI 인스턴스와 IRQ가 존재한다:

```bash
# RSS 큐 수 확인
$ ethtool -l eth0
Channel parameters for eth0:
Combined:  8  # 8개의 큐

# 큐 수 설정 (CPU 수에 맞춤)
$ sudo ethtool -L eth0 combined 8
```

### 5. busy_poll (Busy Polling)

소켓 옵션 `SO_BUSY_POLL`로 애플리케이션이 직접 NAPI를 폴링할 수 있다. softirq를 거치지 않아 추가 수십 마이크로초를 절약한다:

```c
int usecs = 50;  /* 50μs 동안 busy poll */
setsockopt(fd, SOL_SOCKET, SO_BUSY_POLL, &usecs, sizeof(usecs));
```

NAPI와 인터럽트 병합은 현대 고성능 네트워크 처리의 근간이다. Nginx, Redis, 고성능 메시지 브로커 등 "C10M" 수준의 연결을 처리하는 모든 시스템은 이 메커니즘 위에서 동작한다. 드라이버를 작성하거나 서버를 튜닝할 때 이 원리를 이해하면 성능 병목의 근본 원인을 훨씬 빠르게 찾을 수 있다.

## 참고 자료

- [Linux Kernel NAPI Documentation](https://docs.kernel.org/networking/napi.html)
- [Linux Kernel Networking — napi.rst](https://kernel.org/doc/Documentation/networking/napi.rst)
- [ethtool man page — Coalesce options](https://man7.org/linux/man-pages/man8/ethtool.8.html)
- [Scaling in the Linux Networking Stack](https://kernel.org/doc/html/latest/networking/scaling.html)
