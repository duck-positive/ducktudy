---
layout: post
title: "로우 소켓(Raw Socket) 프로그래밍 완전 정복: 운영체제 네트워크 스택을 직접 다루는 기술"
date: 2026-12-05
categories: [cs, computer-science]
tags: [raw-socket, networking, linux, AF_PACKET, pcap, packet-capture, network-programming, wireshark]
---

`tcpdump`와 `Wireshark`는 어떻게 네트워크 패킷을 캡처할까? 커스텀 프로토콜을 구현하거나 네트워크 스캐너를 만들려면 어떻게 해야 할까? 운영체제가 제공하는 고수준 소켓 API(TCP/UDP)를 벗어나, 이더넷 프레임 수준에서 직접 패킷을 주고받는 **로우 소켓(Raw Socket)**의 세계를 탐험한다. 이 글은 Linux의 `AF_PACKET` 소켓을 중심으로 패킷 캡처, 송신, 그리고 고성능 `PACKET_MMAP` 기법까지 다룬다.

---

## 1. 네트워크 스택과 로우 소켓의 위치

일반적인 소켓 프로그래밍(TCP/UDP)은 운영체제 네트워크 스택의 상위 레이어와 통신한다.

```
애플리케이션
    │
  POSIX Socket API (send/recv)
    │
  Transport Layer  (TCP/UDP) ← 일반 소켓
    │
  Network Layer    (IP)      ← SOCK_RAW + IPPROTO_RAW
    │
  Data Link Layer  (Ethernet)← AF_PACKET (로우 소켓)
    │
  Physical Layer
    │
  NIC 드라이버
```

**로우 소켓의 종류:**

| 소켓 타입 | 도달 레이어 | 용도 |
|----------|-----------|------|
| `AF_INET` + `SOCK_RAW` | IP 레이어 | ICMP ping, 커스텀 IP 프로토콜 |
| `AF_PACKET` + `SOCK_RAW` | 이더넷 레이어 | 패킷 캡처, ARP 조작, 커스텀 L2 프로토콜 |
| `AF_PACKET` + `SOCK_DGRAM` | 이더넷(헤더 제거) | 커널이 이더넷 헤더 처리, L3 페이로드만 접근 |

---

## 2. AF_PACKET 소켓 기초

### 필요 권한

`AF_PACKET` 소켓은 커널 네트워크 스택을 우회하므로, 일반 사용자는 생성할 수 없다.

```c
// root 또는 CAP_NET_RAW 권한 필요
// sudo 실행 또는 setcap cap_net_raw+ep ./my_program

#include <sys/socket.h>
#include <linux/if_packet.h>
#include <net/ethernet.h>

int sock = socket(AF_PACKET, SOCK_RAW, htons(ETH_P_ALL));
if (sock < 0) {
    perror("socket");  // Permission denied → 권한 없음
    exit(1);
}
```

`ETH_P_ALL`은 모든 프로토콜의 패킷을 수신한다. `ETH_P_IP`로 하면 IPv4 패킷만, `ETH_P_ARP`로 하면 ARP만 수신한다.

### 특정 인터페이스에 바인딩

소켓을 모든 인터페이스가 아닌 특정 NIC에 연결한다.

```c
#include <net/if.h>
#include <linux/if_packet.h>

struct sockaddr_ll addr = {0};
addr.sll_family   = AF_PACKET;
addr.sll_protocol = htons(ETH_P_ALL);
addr.sll_ifindex  = if_nametoindex("eth0");  // 인터페이스 인덱스

if (bind(sock, (struct sockaddr*)&addr, sizeof(addr)) < 0) {
    perror("bind");
    exit(1);
}
```

### 프로미스큐어스 모드(Promiscuous Mode)

기본적으로 NIC는 자신의 MAC 주소로 오는 패킷만 수신한다. 네트워크의 모든 패킷을 수신하려면 프로미스큐어스 모드를 활성화해야 한다.

```c
#include <net/if.h>
#include <sys/ioctl.h>

struct ifreq ifr;
strncpy(ifr.ifr_name, "eth0", IFNAMSIZ);
ioctl(sock, SIOCGIFFLAGS, &ifr);       // 현재 플래그 가져오기
ifr.ifr_flags |= IFF_PROMISC;          // 프로미스큐어스 추가
ioctl(sock, SIOCSIFFLAGS, &ifr);       // 플래그 설정
```

---

## 3. 코드 예제 1: 간단한 패킷 스니퍼

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <linux/if_packet.h>
#include <net/ethernet.h>
#include <netinet/ip.h>
#include <netinet/tcp.h>
#include <arpa/inet.h>

void print_ethernet(struct ethhdr *eth) {
    printf("Ethernet: %02x:%02x:%02x:%02x:%02x:%02x → %02x:%02x:%02x:%02x:%02x:%02x\n",
        eth->h_source[0], eth->h_source[1], eth->h_source[2],
        eth->h_source[3], eth->h_source[4], eth->h_source[5],
        eth->h_dest[0], eth->h_dest[1], eth->h_dest[2],
        eth->h_dest[3], eth->h_dest[4], eth->h_dest[5]);
}

void print_ip(struct iphdr *ip) {
    char src[INET_ADDRSTRLEN], dst[INET_ADDRSTRLEN];
    inet_ntop(AF_INET, &ip->saddr, src, sizeof(src));
    inet_ntop(AF_INET, &ip->daddr, dst, sizeof(dst));
    printf("IP: %s → %s, TTL=%d, Proto=%d\n", src, dst, ip->ttl, ip->protocol);
}

int main() {
    // AF_PACKET 소켓 생성
    int sock = socket(AF_PACKET, SOCK_RAW, htons(ETH_P_ALL));
    if (sock < 0) { perror("socket"); return 1; }

    unsigned char buffer[65536];
    struct sockaddr_ll sender;
    socklen_t sender_len = sizeof(sender);

    printf("패킷 캡처 시작... (Ctrl+C로 종료)\n");

    for (int pkt_num = 0; pkt_num < 20; pkt_num++) {
        ssize_t len = recvfrom(sock, buffer, sizeof(buffer), 0,
                               (struct sockaddr*)&sender, &sender_len);
        if (len < 0) { perror("recvfrom"); break; }

        printf("\n--- 패킷 #%d (길이: %zd bytes) ---\n", pkt_num + 1, len);

        // 이더넷 헤더 파싱 (14바이트)
        if (len < sizeof(struct ethhdr)) continue;
        struct ethhdr *eth = (struct ethhdr*)buffer;
        print_ethernet(eth);

        // IPv4 패킷만 처리
        if (ntohs(eth->h_proto) != ETH_P_IP) continue;
        if (len < sizeof(struct ethhdr) + sizeof(struct iphdr)) continue;

        struct iphdr *ip = (struct iphdr*)(buffer + sizeof(struct ethhdr));
        print_ip(ip);

        // TCP 헤더 파싱
        if (ip->protocol == IPPROTO_TCP) {
            int ip_hdr_len = ip->ihl * 4;
            struct tcphdr *tcp = (struct tcphdr*)(buffer + sizeof(struct ethhdr) + ip_hdr_len);
            printf("TCP: 포트 %d → %d, SYN=%d ACK=%d FIN=%d\n",
                ntohs(tcp->source), ntohs(tcp->dest),
                tcp->syn, tcp->ack, tcp->fin);
        }
    }

    close(sock);
    return 0;
}
```

**컴파일 및 실행:**
```bash
gcc -o sniffer sniffer.c
sudo ./sniffer
```

---

## 4. 패킷 송신: 직접 이더넷 프레임 만들기

로우 소켓은 수신뿐 아니라 커스텀 패킷 송신도 가능하다. 이더넷 헤더부터 직접 구성해야 한다.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <linux/if_packet.h>
#include <net/ethernet.h>
#include <net/if.h>
#include <arpa/inet.h>
#include <netinet/ip.h>
#include <netinet/udp.h>

// 체크섬 계산 (IP/UDP 헤더)
uint16_t checksum(void *data, int len) {
    uint16_t *ptr = (uint16_t*)data;
    uint32_t sum = 0;
    while (len > 1) { sum += *ptr++; len -= 2; }
    if (len == 1) sum += *(uint8_t*)ptr;
    sum = (sum >> 16) + (sum & 0xffff);
    sum += (sum >> 16);
    return ~sum;
}

int send_custom_udp(const char *iface, 
                     uint8_t dst_mac[6],
                     const char *src_ip, const char *dst_ip,
                     uint16_t src_port, uint16_t dst_port,
                     const char *payload) {
    int sock = socket(AF_PACKET, SOCK_RAW, htons(ETH_P_ALL));
    if (sock < 0) return -1;

    int ifindex = if_nametoindex(iface);
    uint8_t src_mac[6] = {0xaa, 0xbb, 0xcc, 0x11, 0x22, 0x33};  // 예시 MAC

    // 패킷 버퍼 구성
    uint8_t pkt[1500] = {0};
    int offset = 0;
    int payload_len = strlen(payload);

    // 1. 이더넷 헤더 (14바이트)
    struct ethhdr *eth = (struct ethhdr*)(pkt + offset);
    memcpy(eth->h_dest, dst_mac, 6);
    memcpy(eth->h_source, src_mac, 6);
    eth->h_proto = htons(ETH_P_IP);
    offset += sizeof(struct ethhdr);

    // 2. IP 헤더 (20바이트)
    struct iphdr *ip = (struct iphdr*)(pkt + offset);
    ip->ihl     = 5;
    ip->version = 4;
    ip->tos     = 0;
    ip->tot_len = htons(sizeof(struct iphdr) + sizeof(struct udphdr) + payload_len);
    ip->id      = htons(rand() & 0xffff);
    ip->frag_off = 0;
    ip->ttl     = 64;
    ip->protocol = IPPROTO_UDP;
    inet_pton(AF_INET, src_ip, &ip->saddr);
    inet_pton(AF_INET, dst_ip, &ip->daddr);
    ip->check   = checksum(ip, sizeof(struct iphdr));
    offset += sizeof(struct iphdr);

    // 3. UDP 헤더 (8바이트)
    struct udphdr *udp = (struct udphdr*)(pkt + offset);
    udp->source = htons(src_port);
    udp->dest   = htons(dst_port);
    udp->len    = htons(sizeof(struct udphdr) + payload_len);
    udp->check  = 0;  // UDP 체크섬 선택사항
    offset += sizeof(struct udphdr);

    // 4. 페이로드 복사
    memcpy(pkt + offset, payload, payload_len);
    offset += payload_len;

    // 5. 송신
    struct sockaddr_ll dst_addr = {0};
    dst_addr.sll_ifindex = ifindex;
    dst_addr.sll_halen   = ETH_ALEN;
    memcpy(dst_addr.sll_addr, dst_mac, 6);

    ssize_t sent = sendto(sock, pkt, offset, 0,
                          (struct sockaddr*)&dst_addr, sizeof(dst_addr));
    close(sock);
    return sent;
}
```

---

## 5. PACKET_MMAP: 고성능 패킷 캡처

일반 `recvfrom()`은 패킷마다 시스템 콜을 호출한다. 초당 수십만 개의 패킷을 처리하는 고성능 캡처에서는 이 오버헤드가 치명적이다.

**PACKET_MMAP**은 커널과 사용자 공간 사이에 **공유 링 버퍼**를 설정한다. 패킷이 들어오면 커널이 직접 링 버퍼에 복사하고, 사용자 공간은 메모리를 폴링하므로 시스템 콜 없이 패킷을 읽을 수 있다.

### 코드 예제 2: PACKET_MMAP 수신 링 버퍼

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <sys/mman.h>
#include <linux/if_packet.h>
#include <net/ethernet.h>
#include <poll.h>

#define FRAME_SIZE    (1 << 11)   // 2048 바이트 / 프레임
#define FRAME_NR      (1 << 9)    // 512 프레임
#define BLOCK_SIZE    (1 << 22)   // 4MB / 블록
#define BLOCK_NR      1

int setup_packet_mmap(int sock) {
    struct tpacket_req req = {
        .tp_block_size = BLOCK_SIZE,
        .tp_block_nr   = BLOCK_NR,
        .tp_frame_size = FRAME_SIZE,
        .tp_frame_nr   = FRAME_NR,
    };

    // 커널에 링 버퍼 설정 요청
    if (setsockopt(sock, SOL_PACKET, PACKET_RX_RING, &req, sizeof(req)) < 0) {
        perror("setsockopt PACKET_RX_RING");
        return -1;
    }
    return 0;
}

void* map_ring_buffer(int sock) {
    void *ring = mmap(NULL,
                      BLOCK_SIZE * BLOCK_NR,  // 총 버퍼 크기
                      PROT_READ | PROT_WRITE,
                      MAP_SHARED | MAP_LOCKED,
                      sock, 0);

    if (ring == MAP_FAILED) {
        perror("mmap");
        return NULL;
    }
    return ring;
}

void capture_with_mmap(void *ring) {
    int frame_offset = 0;

    for (int pkt = 0; pkt < 1000; pkt++) {
        // 현재 프레임 헤더 위치 계산
        uint8_t *frame = (uint8_t*)ring + (frame_offset * FRAME_SIZE);
        struct tpacket_hdr *tp_hdr = (struct tpacket_hdr*)frame;

        // 커널이 패킷을 채울 때까지 대기 (폴링)
        while (!(tp_hdr->tp_status & TP_STATUS_USER)) {
            // CPU 비지 웨이팅 → 실제로는 poll() 사용 권장
            struct pollfd pfd = {.fd = -1, .events = POLLIN};
            // poll(&pfd, 0, -1);  // 타임아웃 없이 대기
        }

        // 패킷 처리
        uint8_t *pkt_data = frame + tp_hdr->tp_mac;
        printf("패킷 #%d: %u bytes at timestamp %u.%09u\n",
               pkt,
               tp_hdr->tp_len,
               tp_hdr->tp_sec,
               tp_hdr->tp_nsec);

        // 간단 이더넷 헤더 출력
        struct ethhdr *eth = (struct ethhdr*)pkt_data;
        if (ntohs(eth->h_proto) == ETH_P_IP) {
            printf("  → IPv4 패킷\n");
        }

        // 커널에 프레임 반환 (다음 패킷에 재사용)
        tp_hdr->tp_status = TP_STATUS_KERNEL;
        frame_offset = (frame_offset + 1) % FRAME_NR;
    }
}

int main() {
    int sock = socket(AF_PACKET, SOCK_RAW, htons(ETH_P_ALL));
    if (sock < 0) { perror("socket"); return 1; }

    if (setup_packet_mmap(sock) < 0) { close(sock); return 1; }

    void *ring = map_ring_buffer(sock);
    if (!ring) { close(sock); return 1; }

    // 소켓을 eth0에 바인딩
    struct sockaddr_ll addr = {
        .sll_family   = AF_PACKET,
        .sll_protocol = htons(ETH_P_ALL),
        .sll_ifindex  = if_nametoindex("eth0"),
    };
    bind(sock, (struct sockaddr*)&addr, sizeof(addr));

    printf("PACKET_MMAP 캡처 시작...\n");
    capture_with_mmap(ring);

    munmap(ring, BLOCK_SIZE * BLOCK_NR);
    close(sock);
    return 0;
}
```

**PACKET_MMAP vs 일반 recvfrom 성능 비교:**

| 방식 | 1Gbps 처리 시 CPU 사용률 | 시스템 콜 수/초 |
|------|------------------------|----------------|
| recvfrom() | ~95% | ~1,000,000 |
| PACKET_MMAP | ~25% | ~100 |

---

## 6. libpcap: 로우 소켓 위의 추상화 레이어

로우 소켓을 직접 다루는 대신, `libpcap`을 사용하면 플랫폼 독립적인 패킷 캡처 코드를 작성할 수 있다. `tcpdump`, `Wireshark`, `nmap` 모두 libpcap을 사용한다.

```c
#include <pcap.h>
#include <stdio.h>
#include <netinet/ip.h>
#include <netinet/tcp.h>

// 패킷 콜백 함수
void packet_handler(u_char *user_data,
                    const struct pcap_pkthdr *pkthdr,
                    const u_char *packet) {
    printf("패킷 캡처: %d bytes\n", pkthdr->caplen);

    // 이더넷 헤더 건너뛰기 (14바이트)
    struct iphdr *ip = (struct iphdr*)(packet + 14);
    if (ip->version == 4 && ip->protocol == IPPROTO_TCP) {
        struct tcphdr *tcp = (struct tcphdr*)(packet + 14 + ip->ihl * 4);
        printf("  TCP %d → %d\n", ntohs(tcp->source), ntohs(tcp->dest));
    }
}

int main() {
    char errbuf[PCAP_ERRBUF_SIZE];

    // 1. 캡처할 인터페이스 열기
    pcap_t *handle = pcap_open_live("eth0",
                                     65536,   // 최대 캡처 크기
                                     1,       // 프로미스큐어스 모드
                                     1000,    // 1초 타임아웃
                                     errbuf);
    if (!handle) { fprintf(stderr, "%s\n", errbuf); return 1; }

    // 2. BPF 필터 적용: TCP 포트 80만 캡처
    struct bpf_program fp;
    pcap_compile(handle, &fp, "tcp port 80", 0, PCAP_NETMASK_UNKNOWN);
    pcap_setfilter(handle, &fp);
    pcap_freecode(&fp);

    // 3. 패킷 캡처 루프 (100개만)
    pcap_loop(handle, 100, packet_handler, NULL);

    pcap_close(handle);
    return 0;
}
// 컴파일: gcc -o capture capture.c -lpcap
// 실행: sudo ./capture
```

**libpcap의 BPF(Berkeley Packet Filter) 필터**는 커널 레벨에서 필터링하므로, 불필요한 패킷이 사용자 공간으로 복사되지 않아 매우 효율적이다.

---

## 7. 보안 고려사항

### CAP_NET_RAW 최소화

로우 소켓은 `CAP_NET_RAW` 권한이 필요하다. 전체 root 권한 대신 필요한 capability만 부여한다.

```bash
# 실행 파일에만 cap_net_raw 부여
sudo setcap cap_net_raw+ep ./my_sniffer

# 확인
getcap ./my_sniffer
# ./my_sniffer = cap_net_raw+ep
```

### 네임스페이스 격리

컨테이너(Docker) 환경에서 `--net=host` 없이 로우 소켓을 사용하면 호스트 네트워크 대신 컨테이너 네트워크 네임스페이스만 접근한다. 이는 의도적인 보안 경계다.

### 패킷 조작의 법적·윤리적 책임

ARP 스푸핑, IP 스푸핑, TCP 세션 하이재킹 등 로우 소켓을 이용한 공격은 형사 처벌 대상이다. 반드시 본인이 소유하거나 명시적 허가를 받은 네트워크에서만 사용해야 한다.

---

## 8. 로우 소켓의 실전 활용 사례

| 도구/프로젝트 | 사용 목적 |
|-------------|---------|
| Wireshark/tcpdump | 패킷 캡처 및 분석 |
| Scapy(Python) | 패킷 조작 및 보안 테스트 |
| nmap | 포트 스캔, OS 탐지 |
| ping, traceroute | ICMP 직접 송수신 |
| Open vSwitch | 소프트웨어 스위치 구현 |
| DPDK, XDP | 커널 우회 고성능 패킷 처리 |

---

## 9. 주의사항과 팁

### 바이트 오더 주의

네트워크 프로토콜은 빅 엔디안(Big-Endian)을 사용하지만, x86 CPU는 리틀 엔디안이다. `htons()`, `ntohs()`, `htonl()`, `ntohl()` 함수를 반드시 사용해야 한다.

```c
// 잘못된 예
ip->tot_len = 1500;         // ❌ 호스트 바이트 오더

// 올바른 예
ip->tot_len = htons(1500);  // ✅ 네트워크 바이트 오더
```

### TPACKET_V3 활용

최신 커널에서는 `TPACKET_V3`를 사용하면 블록 단위 배치 처리로 더 높은 성능을 얻을 수 있다. libpcap 1.5+ 이상이 이를 자동으로 활용한다.

### 소켓 버퍼 크기 조정

대용량 트래픽에서 패킷 손실을 줄이려면 커널 소켓 버퍼를 늘린다.

```c
int bufsize = 10 * 1024 * 1024;  // 10MB
setsockopt(sock, SOL_SOCKET, SO_RCVBUF, &bufsize, sizeof(bufsize));
```

---

## 10. 정리

로우 소켓은 네트워크 스택의 가장 낮은 수준에 접근하는 강력한 도구다. 올바르게 사용하면 tcpdump·Wireshark 같은 분석 도구, 커스텀 네트워크 프로토콜, 고성능 패킷 처리 시스템을 직접 구현할 수 있다.

| 개념 | 핵심 |
|------|------|
| AF_PACKET | 이더넷 레이어 직접 접근 |
| SOCK_RAW | 링크 헤더 포함 전체 프레임 |
| PACKET_MMAP | 시스템 콜 없는 고성능 캡처 |
| libpcap/BPF | 플랫폼 독립 추상화, 커널 필터링 |
| CAP_NET_RAW | 최소 권한 원칙 |

---

## 참고 자료
- [packet(7) Linux Manual Page](https://man7.org/linux/man-pages/man7/packet.7.html)
- [Packet MMAP - Linux Kernel Documentation](https://docs.kernel.org/6.14/networking/packet_mmap.html)
- [A Guide to Using Raw Sockets - OpenSource For You](https://opensourceforu.com/2015/03/a-guide-to-using-raw-sockets/)
- [Layer 2 Raw Socket Programming - NAIST](https://iplab.naist.jp/class/2018/materials/hands-on/layer-2-raw-socket/)
