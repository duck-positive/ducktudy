---
layout: post
title: "TCP 혼잡 제어 완전 정복: Tahoe·Reno·CUBIC·BBR 알고리즘의 원리와 구현"
date: 2026-12-28
categories: [cs, computer-science]
tags: [tcp, congestion-control, cubic, bbr, network, protocol, reno, tahoe, slow-start, bwe]
---

## 개요

TCP 혼잡 제어(Congestion Control)는 인터넷의 붕괴를 막는 핵심 메커니즘이다. 1986년 Van Jacobson이 혼잡 붕괴(congestion collapse) 현상을 발견하고 1988년 TCP Tahoe를 발표한 이후, 혼잡 제어 알고리즘은 계속 발전해 왔다. Reno, New Reno, BIC, CUBIC, 그리고 Google이 2016년 발표한 BBR(Bottleneck Bandwidth and Round-trip propagation time)까지, 각 알고리즘은 서로 다른 가정과 목표 아래 설계되었다.

오늘날 Linux 커널의 기본 혼잡 제어는 CUBIC(Linux 2.6.19 이후)이고, Google의 데이터센터와 YouTube 스트리밍 인프라는 BBRv3를 사용한다. 이 글에서는 각 알고리즘의 원리, 수학적 모델, 한계, 그리고 실제 구현까지 완전히 해부한다.

---

## 혼잡 제어란 무엇인가

### 혼잡의 정의

네트워크 혼잡은 라우터의 버퍼가 가득 차서 패킷을 버리기 시작하는 상태다. 모든 TCP 연결이 최대 속도로 전송하면 네트워크는 과부하에 빠진다. 혼잡 제어는 각 TCP 연결이 **자기 조절(self-regulation)**을 통해 네트워크 자원을 공정하게 나눠 쓰도록 한다.

### 핵심 변수

- **cwnd (Congestion Window)**: 송신자가 ACK 없이 보낼 수 있는 최대 바이트 수
- **ssthresh (Slow Start Threshold)**: Slow Start에서 Congestion Avoidance로 전환하는 임계값
- **RTT (Round-Trip Time)**: 패킷을 보내고 ACK를 받기까지의 왕복 시간
- **BDP (Bandwidth-Delay Product)**: 파이프에 "채울 수 있는" 데이터 양 = BW × RTT

실제 전송 속도 = min(cwnd, rwnd) / RTT   (rwnd: 수신자의 흐름 제어 창)

---

## 알고리즘 역사와 계보

```
1988 TCP Tahoe          → Slow Start + Congestion Avoidance + Fast Retransmit
1990 TCP Reno           → + Fast Recovery
1996 TCP New Reno       → Partial ACK 처리 개선
2004 BIC-TCP            → 이진 탐색으로 최적 cwnd 탐색
2006 CUBIC (RFC 9438)   → 3차 함수 기반, 시간 의존 업데이트
2016 BBR v1             → 모델 기반, 손실이 아닌 BW/RTT 직접 측정
2023 BBR v3 (Draft)     → 공정성 개선, 손실 신호 보조 활용
```

---

## TCP Tahoe와 Reno

### Slow Start

초기 cwnd = 1 MSS (또는 초기 창 10 MSS, RFC 6928). 각 ACK 수신 시 cwnd += 1 MSS → 한 RTT에 cwnd가 두 배가 된다(지수 증가).

```
cwnd가 ssthresh에 도달하면 → Congestion Avoidance 전환
```

### Congestion Avoidance

매 RTT마다 cwnd += 1 MSS (선형 증가, Additive Increase).

```
패킷 손실 감지(타임아웃):
  ssthresh = cwnd / 2
  cwnd = 1 MSS       (Tahoe)
  → Slow Start 재시작

3 중복 ACK(Reno):
  ssthresh = cwnd / 2
  cwnd = ssthresh    (Fast Recovery: cwnd를 반으로만 줄임)
  → Congestion Avoidance 재시작
```

**AIMD(Additive Increase Multiplicative Decrease)**: cwnd는 선형으로 늘고, 손실 시 절반으로 줄어드는 톱니파(sawtooth) 패턴을 그린다.

---

## CUBIC (RFC 9438)

### BIC-TCP의 문제

BIC-TCP는 현재 cwnd와 손실 직전 cwnd 사이를 이진 탐색으로 채운다. 고속(10Gbps) 광대역 환경에서 대역폭 활용도를 높이지만, 증가 함수가 불규칙해 공정성 문제가 발생한다.

### CUBIC의 핵심 아이디어

CUBIC은 cwnd를 **시간의 3차 함수**로 업데이트한다. ACK 수신 횟수가 아닌 **실제 경과 시간**을 기준으로 한다.

$$W(t) = C(t - K)^3 + W_{max}$$

- $W_{max}$: 손실 직전의 cwnd
- $K = \sqrt[3]{\frac{W_{max} \cdot \beta}{C}}$: 손실 이전 최대점에 다시 도달하는 데 걸리는 시간
- $C$: CUBIC 스케일링 상수 (Linux 기본값 0.4)
- $\beta$: 손실 시 감소 비율 (Linux 기본값 0.7, Reno는 0.5)

손실 직후에는 느리게 증가하다가 $W_{max}$ 근처에서 완만해지고, 이후 $W_{max}$를 넘어서면 다시 빠르게 증가한다.

---

## 구현 예제 1: CUBIC 시뮬레이터 (Python)

```python
import math
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt

class CubicCongestionControl:
    C = 0.4
    BETA = 0.7
    MSS = 1460  # bytes

    def __init__(self, rtt_ms=50.0, bandwidth_mbps=100.0):
        self.rtt = rtt_ms / 1000.0        # seconds
        self.bandwidth = bandwidth_mbps * 1e6 / 8  # bytes/s
        self.cwnd = 10 * self.MSS          # 초기 창
        self.ssthresh = float('inf')
        self.w_max = 0.0
        self.t_last_loss = 0.0
        self.time = 0.0
        self.history = []

    def _cubic_window(self, t):
        """손실 후 경과 시간 t에서의 CUBIC 목표 cwnd"""
        if self.w_max == 0:
            return self.cwnd
        K = (self.w_max * (1 - self.BETA) / self.C) ** (1/3)
        return self.C * (t - K) ** 3 + self.w_max

    def on_loss(self):
        """패킷 손실 이벤트"""
        self.w_max = self.cwnd
        self.ssthresh = max(self.cwnd * self.BETA, 2 * self.MSS)
        self.cwnd = self.ssthresh
        self.t_last_loss = self.time

    def on_ack(self):
        """ACK 수신: Slow Start 또는 Congestion Avoidance"""
        if self.cwnd < self.ssthresh:
            # Slow Start: 지수 증가
            self.cwnd += self.MSS
        else:
            # CUBIC Congestion Avoidance
            elapsed = self.time - self.t_last_loss
            w_cubic = self._cubic_window(elapsed)
            w_cubic_bytes = w_cubic * self.MSS

            if w_cubic_bytes > self.cwnd:
                # CUBIC 모드
                self.cwnd += (w_cubic_bytes - self.cwnd) / self.cwnd
            else:
                # TCP 친화 모드 (Reno보다 빠르지 않음)
                reno_inc = self.MSS * self.MSS / self.cwnd
                self.cwnd += reno_inc

    def simulate(self, seconds=5.0, loss_rate=0.001):
        """시뮬레이션 실행"""
        import random
        rtt_count = 0

        while self.time < seconds:
            self.time += self.rtt
            rtt_count += 1

            # 한 RTT에서 처리되는 ACK 수
            acks_per_rtt = max(1, int(self.cwnd / self.MSS))
            loss_occurred = False

            for _ in range(acks_per_rtt):
                if random.random() < loss_rate:
                    self.on_loss()
                    loss_occurred = True
                    break
                self.on_ack()

            self.history.append({
                'time': self.time,
                'cwnd': self.cwnd / self.MSS,  # MSS 단위
                'throughput': min(self.cwnd, self.bandwidth * self.rtt) / self.rtt / 1e6 * 8,
                'loss': loss_occurred
            })

        return self.history

def compare_cubic_vs_reno():
    fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(12, 8))

    # CUBIC 시뮬레이션
    cubic = CubicCongestionControl(rtt_ms=50, bandwidth_mbps=100)
    cubic_hist = cubic.simulate(seconds=10, loss_rate=0.0005)

    times = [h['time'] for h in cubic_hist]
    cwnds = [h['cwnd'] for h in cubic_hist]
    losses = [h['time'] for h in cubic_hist if h['loss']]

    ax1.plot(times, cwnds, 'b-', linewidth=1, label='CUBIC cwnd (MSS)')
    ax1.vlines(losses, 0, max(cwnds), colors='r', linestyles='--', alpha=0.5, label='Loss event')
    ax1.set_title('CUBIC TCP Congestion Window Over Time')
    ax1.set_xlabel('Time (s)')
    ax1.set_ylabel('cwnd (MSS)')
    ax1.legend()
    ax1.grid(True, alpha=0.3)

    # 처리량
    throughputs = [h['throughput'] for h in cubic_hist]
    ax2.plot(times, throughputs, 'g-', linewidth=1, label='Throughput (Mbps)')
    ax2.set_title('Throughput Over Time')
    ax2.set_xlabel('Time (s)')
    ax2.set_ylabel('Throughput (Mbps)')
    ax2.legend()
    ax2.grid(True, alpha=0.3)

    plt.tight_layout()
    plt.savefig('cubic_simulation.png', dpi=150, bbox_inches='tight')
    print("Plot saved to cubic_simulation.png")

    avg_throughput = sum(throughputs) / len(throughputs)
    print(f"Average throughput: {avg_throughput:.2f} Mbps")
    print(f"Loss events: {len(losses)}")

compare_cubic_vs_reno()
```

---

## BBR (Bottleneck Bandwidth and Round-trip Propagation time)

### CUBIC의 근본적 문제

CUBIC을 비롯한 손실 기반(loss-based) 알고리즘은 **패킷 손실을 혼잡의 신호**로 사용한다. 이는 두 가지 치명적 문제를 낳는다:

1. **버퍼 과포화(Bufferbloat)**: 오늘날 라우터 버퍼가 수백 MB에 달해, 버퍼가 가득 차기 전까지 손실이 발생하지 않는다. 이 경우 RTT가 수초로 폭등해도 cwnd는 계속 증가한다.

2. **무선 환경의 오인**: Wi-Fi에서 패킷 손실은 혼잡이 아닌 전파 간섭 때문인 경우가 많다. CUBIC은 이를 혼잡으로 오인해 불필요하게 cwnd를 줄인다.

### BBR의 핵심 아이디어

BBR은 손실 대신 **병목 대역폭(BtlBW)**과 **왕복 전파 지연(RTprop)**을 직접 측정해 모델 기반으로 최적 전송 속도를 결정한다.

**이상적 작동 조건**:
- 전송 속도 = BtlBW (병목 대역폭을 100% 활용)
- 큐 없음 → 추가 지연 = 0 → RTT ≈ RTprop

**BtlBW 측정**: 최근 10 RTT 동안의 최대 전송률 추정값 (Max-Filter)
```
BtlBW = max(delivered_bytes / interval) for last 10 RTT windows
```

**RTprop 측정**: 최근 10초 동안의 최소 RTT (Min-Filter)
```
RTprop = min(RTT) for last 10 seconds
```

### BBR 상태 머신

```
STARTUP
  cwnd를 지수적으로 증가 (pacing_gain = 2.89)
  BtlBW 증가가 멈추면 → DRAIN

DRAIN
  큐를 비우기 위해 전송률을 줄임 (pacing_gain = 1/2.89)
  inflight ≤ BDP가 되면 → PROBE_BW

PROBE_BW (대부분의 시간을 여기서 보냄)
  8-round 사이클:
    1라운드: 1.25 × BtlBW (대역폭 탐색)
    2라운드: 0.75 × BtlBW (큐 비움)
    3~8라운드: 1.0 × BtlBW (안정 유지)

PROBE_RTT
  10초마다 최소 4패킷(cwnd = 4)으로 200ms 동안 RTprop 재측정
  → PROBE_BW 복귀
```

---

## 구현 예제 2: BBR 핵심 로직 (C, Linux 커널 스타일)

```c
/* BBR의 핵심 측정 및 페이싱 계산 — 단순화 버전 */
#include <stdint.h>
#include <stdio.h>

#define CYCLE_LEN 8
#define BBR_UNIT (1 << 10)  /* 고정 소수점 1.0 = 1024 */

static const uint32_t pacing_gain_cycle[CYCLE_LEN] = {
    BBR_UNIT * 5 / 4,   /* 1.25: 대역폭 탐색 */
    BBR_UNIT * 3 / 4,   /* 0.75: 큐 비움 */
    BBR_UNIT,           /* 1.0 */
    BBR_UNIT,
    BBR_UNIT,
    BBR_UNIT,
    BBR_UNIT,
    BBR_UNIT,
};

typedef struct {
    uint64_t btl_bw;        /* 측정된 병목 대역폭 (bytes/sec) */
    uint32_t rtt_prop_us;   /* 측정된 최소 RTT (microseconds) */
    uint32_t pacing_gain;   /* 현재 페이싱 게인 (BBR_UNIT = 1.0) */
    uint32_t cwnd_gain;     /* 현재 cwnd 게인 */
    int      cycle_idx;     /* PROBE_BW 사이클 인덱스 */
    uint64_t cycle_start_us;/* 현재 사이클 시작 시각 */

    /* 측정 창 */
    uint64_t bw_window[10]; /* 최근 10 RTT의 최대 전달률 */
    uint32_t rtt_window[20];/* 최근 10초의 RTT 샘플 */
    int bw_idx, rtt_idx;

    /* 현재 상태 */
    enum { STARTUP, DRAIN, PROBE_BW, PROBE_RTT } mode;
} BBRState;

void bbr_init(BBRState *b) {
    b->btl_bw = 0;
    b->rtt_prop_us = UINT32_MAX;
    b->pacing_gain = BBR_UNIT * 2;  /* Startup: 2.0 */
    b->cwnd_gain   = BBR_UNIT * 2;
    b->cycle_idx   = 0;
    b->mode        = STARTUP;
    b->bw_idx = b->rtt_idx = 0;
}

/* 새 RTT 샘플 처리 */
void bbr_update_model(BBRState *b,
                      uint64_t delivered_bytes,
                      uint32_t interval_us,
                      uint32_t rtt_us,
                      uint64_t now_us)
{
    /* 순간 전달률 계산 */
    uint64_t bw = (interval_us > 0)
                  ? delivered_bytes * 1000000ULL / interval_us
                  : 0;

    /* Max-Filter: 최근 10 RTT 최대 BtlBW 추정 */
    b->bw_window[b->bw_idx % 10] = bw;
    b->bw_idx++;
    uint64_t max_bw = 0;
    for (int i = 0; i < 10; i++)
        if (b->bw_window[i] > max_bw) max_bw = b->bw_window[i];
    b->btl_bw = max_bw;

    /* Min-Filter: 최소 RTT 추정 */
    b->rtt_window[b->rtt_idx % 20] = rtt_us;
    b->rtt_idx++;
    uint32_t min_rtt = UINT32_MAX;
    for (int i = 0; i < 20; i++)
        if (b->rtt_window[i] > 0 && b->rtt_window[i] < min_rtt)
            min_rtt = b->rtt_window[i];
    b->rtt_prop_us = min_rtt;
}

/* 페이싱 속도 계산 (bytes/sec) */
uint64_t bbr_pacing_rate(const BBRState *b) {
    return (uint64_t)b->btl_bw * b->pacing_gain / BBR_UNIT;
}

/* cwnd 계산 (bytes) */
uint32_t bbr_cwnd(const BBRState *b, uint32_t mss) {
    /* BDP = BtlBW × RTprop */
    uint64_t bdp = (uint64_t)b->btl_bw * b->rtt_prop_us / 1000000ULL;
    uint64_t cwnd = bdp * b->cwnd_gain / BBR_UNIT;
    /* 최소 4 패킷 보장 */
    return (uint32_t)(cwnd < 4 * mss ? 4 * mss : cwnd);
}

/* PROBE_BW 사이클 전환 */
void bbr_advance_cycle(BBRState *b, uint64_t now_us) {
    uint64_t rtt_us = b->rtt_prop_us == UINT32_MAX ? 100000 : b->rtt_prop_us;
    if (now_us - b->cycle_start_us < rtt_us) return;

    b->cycle_idx = (b->cycle_idx + 1) % CYCLE_LEN;
    b->pacing_gain = pacing_gain_cycle[b->cycle_idx];
    b->cycle_start_us = now_us;
}

void demo_bbr() {
    BBRState b;
    bbr_init(&b);
    b.mode = PROBE_BW;
    b.pacing_gain = BBR_UNIT;
    b.cwnd_gain   = BBR_UNIT * 2;

    /* 100 Mbps, 50ms RTT 환경 시뮬레이션 */
    uint64_t btl_bw_bps  = 100ULL * 1000000 / 8; /* bytes/s */
    uint32_t rtt_us       = 50000;                /* 50ms */
    uint64_t now_us       = 0;
    uint32_t mss          = 1460;

    printf("%-8s %-15s %-12s %-10s\n",
           "RTT#", "BtlBW(Mbps)", "cwnd(KB)", "PacingRate(Mbps)");
    printf("%-8s %-15s %-12s %-10s\n",
           "----", "-----------", "--------", "----------------");

    for (int i = 0; i < 20; i++) {
        now_us += rtt_us;
        /* 가상 전달: BtlBW × RTT 바이트 */
        uint64_t delivered = btl_bw_bps * rtt_us / 1000000ULL;
        bbr_update_model(&b, delivered, rtt_us, rtt_us, now_us);
        bbr_advance_cycle(&b, now_us);

        uint64_t pacing = bbr_pacing_rate(&b);
        uint32_t cwnd   = bbr_cwnd(&b, mss);

        printf("%-8d %-15.2f %-12.1f %-10.2f\n",
               i + 1,
               (double)b.btl_bw * 8 / 1e6,
               (double)cwnd / 1024,
               (double)pacing * 8 / 1e6);
    }
}

int main(void) {
    demo_bbr();
    return 0;
}
```

---

## CUBIC vs BBR 비교

| 항목 | CUBIC | BBR |
|------|-------|-----|
| 혼잡 신호 | 패킷 손실 | BW/RTT 직접 측정 |
| Bufferbloat | 발생 가능 | 최소화 |
| 무선 환경 | 취약 (손실 오인) | 강건 |
| 공정성 (동일 알고리즘) | 우수 | 우수 |
| 공정성 (CUBIC vs BBR) | BBR이 불리할 수 있음 | 개선 중 (BBRv3) |
| 긴 뚱뚱한 파이프 (100Gbps) | 느린 수렴 | 빠른 수렴 |
| 얕은 버퍼 (데이터센터) | 과도한 감소 | 적합 |
| 구현 복잡도 | 중간 | 높음 |

---

## 주의사항과 팁

### 1. 혼잡 제어 알고리즘 변경 (Linux)

```bash
# 사용 가능한 알고리즘 확인
cat /proc/sys/net/ipv4/tcp_available_congestion_control

# 현재 알고리즘 확인
cat /proc/sys/net/ipv4/tcp_congestion_control

# BBR로 변경 (루트 필요)
sysctl -w net.ipv4.tcp_congestion_control=bbr
sysctl -w net.core.default_qdisc=fq   # BBR은 pacing을 위해 FQ 큐 필요

# 영구 적용
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
```

### 2. BBR의 공정성 문제

BBR과 CUBIC이 같은 병목을 공유할 때, BBR이 더 많은 대역폭을 가져갈 수 있다. 특히 긴 RTT 환경에서 두드러진다. IETF BBRv3 Draft는 이를 개선하기 위해 손실 신호를 보조적으로 활용하는 로직을 추가했다.

### 3. QUIC과 혼잡 제어

QUIC(HTTP/3)은 커널 TCP 스택 외부에서 혼잡 제어를 구현한다. 각 QUIC 라이브러리(quiche, ngtcp2 등)가 자체 혼잡 제어를 갖는다. Google의 QUIC은 BBRv3을 사용하며, 사용자 공간에서 나노초 단위 RTT 측정이 가능해 더 정확한 BtlBW 추정이 가능하다.

### 4. ECN (Explicit Congestion Notification)

ECN은 라우터가 패킷을 버리기 전에 혼잡을 미리 알리는 IP/TCP 확장이다. DCTCP(Data Center TCP)는 ECN 신호를 활용해 cwnd를 미세하게 조정, Bufferbloat 없이 낮은 지연을 달성한다.

```bash
# ECN 활성화
sysctl -w net.ipv4.tcp_ecn=1
```

### 5. 성능 측정 도구

```bash
# iperf3로 TCP 처리량 측정
iperf3 -c <server_ip> -t 30 -C bbr   # BBR 사용
iperf3 -c <server_ip> -t 30 -C cubic # CUBIC 사용

# ss로 현재 연결의 혼잡 상태 조회
ss -tin  # cwnd, ssthresh, RTT 등 출력

# tcpdump + Wireshark로 TCP 창 분석
tcpdump -i eth0 -w capture.pcap tcp
```

---

## 결론

TCP 혼잡 제어는 "어떻게 네트워크를 공정하게 나눠 쓸 것인가"라는 근본적인 질문에 대한 40년간의 답이다. CUBIC의 3차 함수 기반 증가는 고속 광대역 환경에서 대역폭 활용도를 극대화했고, BBR의 모델 기반 접근은 Bufferbloat 문제를 해결하고 무선 환경의 공정성을 개선했다. 각 알고리즘은 완벽하지 않으며, 환경(데이터센터, 광대역, 모바일, 위성)에 따라 최적의 선택이 달라진다. 네트워크 엔지니어라면 이 알고리즘들의 원리를 깊이 이해하고 상황에 맞게 적용해야 한다.

---

## 참고 자료

- [RFC 9438 — CUBIC for Fast and Long-Distance Networks (IETF)](https://www.rfc-editor.org/rfc/rfc9438)
- [BBR Congestion Control IETF Internet-Draft (BBRv3)](https://www.ietf.org/archive/id/draft-ietf-ccwg-bbr-05.html)
- [RFC 5681 — TCP Congestion Control (IETF)](https://www.rfc-editor.org/rfc/rfc5681)
- [BBR: Congestion-Based Congestion Control — Google Research (2016)](https://research.google/pubs/bbr-congestion-based-congestion-control-2/)
