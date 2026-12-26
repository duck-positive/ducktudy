---
layout: post
title: "io_uring 완전 정복: epoll을 넘어선 Linux 차세대 비동기 I/O 인터페이스의 내부 구조"
date: 2026-12-26
categories: [cs, computer-science]
tags: [io_uring, linux, async-io, kernel, liburing, epoll, syscall, ring-buffer]
---

## io_uring이란 무엇인가

io_uring은 2019년 Linux 5.1 커널에 Jens Axboe에 의해 도입된 **새로운 비동기 I/O(Asynchronous I/O) 인터페이스**입니다. 기존의 `aio`(POSIX AIO), `epoll`, `select`/`poll`이 가진 근본적인 한계를 극복하고, **시스템 콜 오버헤드를 최소화**하여 현대 고성능 I/O 집약적 애플리케이션의 요구를 충족시킵니다.

이름의 유래는 단순합니다. "io" = I/O, "uring" = 사용자 공간(user)과 커널이 공유하는 링 버퍼(ring buffer). 커널과 사용자 공간이 **공유 메모리 링 버퍼를 통해 통신**함으로써 시스템 콜 없이도 작업을 제출하고 완료를 수집할 수 있습니다.

Linux 5.19+ 기준으로 io_uring은 파일 I/O, 네트워크 소켓, 타이머, 프로세스 종료 대기 등 거의 모든 I/O 작업을 지원하며, `nginx`, `Tokio`(Rust 비동기 런타임), `libSQL`, `FoundationDB` 등에서 채택되고 있습니다.

---

## 왜 io_uring이 필요한가

### 기존 비동기 I/O 접근법의 한계

**1. POSIX AIO (`aio_read`, `aio_write`)**
- 시그널 기반 완료 통지로 오버헤드가 큼
- 버퍼드 I/O(buffered I/O)를 지원하지 않음 (Direct I/O만)
- 실제 비동기가 아닌 경우가 많음 (커널이 내부적으로 별도 스레드 사용)

**2. epoll + 논블로킹 소켓**
- 소켓 준비 여부만 알림, 실제 `read`/`write` 시스템 콜은 별도로 호출
- 고주파수 이벤트에서 `epoll_wait → read → epoll_ctl` 반복 사이클의 시스템 콜 비용

**3. Linux AIO (`io_submit`)**
- Direct I/O만 지원, 버퍼드 I/O나 소켓 불가
- `io_submit`/`io_getevents`의 각각의 시스템 콜 비용

### io_uring의 핵심 혁신

```
사용자 공간               커널 공간
┌─────────────────┐      ┌──────────────────┐
│  Submission     │      │                  │
│  Queue Ring(SQ) │─────▶│  SQ Ring 처리    │
│                 │      │  (커널이 읽음)    │
│  Completion     │      │                  │
│  Queue Ring(CQ) │◀─────│  CQ Ring 채움    │
│                 │      │  (커널이 씀)     │
└─────────────────┘      └──────────────────┘
     (공유 메모리 - mmap으로 매핑)
```

**공유 링 버퍼**: `mmap()`으로 커널과 사용자 공간이 같은 물리 메모리를 바라봅니다. 작업 제출 시 SQ Ring에 엔트리를 쓰기만 하면 되어 시스템 콜이 불필요합니다(SQPOLL 모드 시).

---

## io_uring의 세부 구조

### SQE (Submission Queue Entry)

사용자가 커널에 보내는 작업 요청 단위입니다:

```c
struct io_uring_sqe {
    __u8    opcode;         // IORING_OP_READ, IORING_OP_WRITE 등
    __u8    flags;
    __u16   ioprio;
    __s32   fd;             // 대상 파일 디스크립터
    union {
        __u64   off;        // 파일 오프셋
        __u64   addr2;
    };
    union {
        __u64   addr;       // 버퍼 주소
        __u64   splice_off_in;
    };
    __u32   len;            // 데이터 길이
    // ... 기타 필드
    __u64   user_data;      // 사용자 정의 태그 (CQE에서 그대로 반환)
};
```

### CQE (Completion Queue Entry)

커널이 작업 완료 후 사용자에게 반환하는 결과 단위입니다:

```c
struct io_uring_cqe {
    __u64   user_data;  // SQE의 user_data 그대로 반환
    __s32   res;        // 결과값 (바이트 수 또는 음수 errno)
    __u32   flags;
};
```

### 운영 모드

| 모드 | 설명 | 시스템 콜 필요 여부 |
|------|------|-------------------|
| **기본 모드** | `io_uring_enter()`로 제출 | 제출마다 syscall 1회 |
| **SQPOLL 모드** | 커널 스레드가 SQ Ring 폴링 | 거의 0 (CPU 비용 증가) |
| **Fixed Files** | FD를 미리 등록 | FD 변환 오버헤드 제거 |
| **Fixed Buffers** | 버퍼를 미리 등록 | 메모리 고정 오버헤드 제거 |

---

## 실제 구현 예제

### 예제 1: liburing을 사용한 파일 비동기 읽기 (C)

```c
#include <liburing.h>
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

#define QUEUE_DEPTH 32
#define BLOCK_SZ    4096

int read_file_async(const char *filename) {
    struct io_uring ring;
    struct io_uring_sqe *sqe;
    struct io_uring_cqe *cqe;
    char buf[BLOCK_SZ];
    int fd, ret;
    
    // io_uring 인스턴스 초기화 (큐 깊이: 32)
    ret = io_uring_queue_init(QUEUE_DEPTH, &ring, 0);
    if (ret < 0) {
        fprintf(stderr, "io_uring_queue_init 실패: %s\n", strerror(-ret));
        return -1;
    }
    
    // 파일 열기
    fd = open(filename, O_RDONLY);
    if (fd < 0) {
        perror("open");
        io_uring_queue_exit(&ring);
        return -1;
    }
    
    // SQE 가져오기
    sqe = io_uring_get_sqe(&ring);
    if (!sqe) {
        fprintf(stderr, "SQE 슬롯 없음\n");
        close(fd);
        io_uring_queue_exit(&ring);
        return -1;
    }
    
    // 읽기 작업 준비: fd에서 오프셋 0부터 BLOCK_SZ 바이트를 buf로
    io_uring_prep_read(sqe, fd, buf, BLOCK_SZ, 0);
    
    // user_data로 추적 ID 설정
    io_uring_sqe_set_data(sqe, (void *)1234UL);
    
    // SQ Ring에 제출 (io_uring_enter 시스템 콜)
    ret = io_uring_submit(&ring);
    if (ret < 0) {
        fprintf(stderr, "io_uring_submit 실패: %s\n", strerror(-ret));
        close(fd);
        io_uring_queue_exit(&ring);
        return -1;
    }
    
    printf("읽기 작업 제출 완료, 완료 대기 중...\n");
    
    // 완료 대기 (블로킹)
    ret = io_uring_wait_cqe(&ring, &cqe);
    if (ret < 0) {
        fprintf(stderr, "io_uring_wait_cqe 실패: %s\n", strerror(-ret));
        close(fd);
        io_uring_queue_exit(&ring);
        return -1;
    }
    
    // 결과 처리
    if (cqe->res < 0) {
        fprintf(stderr, "비동기 읽기 실패: %s\n", strerror(-cqe->res));
    } else {
        printf("읽기 완료: %d 바이트 (user_data=%lu)\n",
               cqe->res, (unsigned long)io_uring_cqe_get_data(cqe));
        printf("내용: %.100s\n", buf);
    }
    
    // CQE 슬롯 반환
    io_uring_cqe_seen(&ring, cqe);
    
    close(fd);
    io_uring_queue_exit(&ring);
    return 0;
}

int main() {
    return read_file_async("/etc/hostname");
}
```

**빌드**: `gcc -o io_uring_example io_uring_example.c -luring`

### 예제 2: Rust + tokio-uring으로 고성능 에코 서버

```rust
use tokio_uring::net::{TcpListener, TcpStream};
use std::net::SocketAddr;

async fn handle_client(stream: TcpStream) {
    let mut buf = vec![0u8; 4096];
    
    loop {
        // io_uring 기반 비동기 읽기
        let (result, owned_buf) = stream.read(buf).await;
        buf = owned_buf;
        
        match result {
            Ok(0) => {
                println!("클라이언트 연결 종료");
                return;
            }
            Ok(n) => {
                println!("수신: {} 바이트", n);
                
                // io_uring 기반 비동기 쓰기 (에코)
                let data = buf[..n].to_vec();
                let (write_result, _) = stream.write_all(data).await;
                
                if let Err(e) = write_result {
                    eprintln!("쓰기 오류: {}", e);
                    return;
                }
            }
            Err(e) => {
                eprintln!("읽기 오류: {}", e);
                return;
            }
        }
    }
}

fn main() {
    tokio_uring::start(async {
        let addr: SocketAddr = "127.0.0.1:8080".parse().unwrap();
        let listener = TcpListener::bind(addr).unwrap();
        println!("에코 서버 시작: {}", addr);
        
        loop {
            let (stream, peer_addr) = listener.accept().await.unwrap();
            println!("연결: {}", peer_addr);
            
            // io_uring 기반 태스크 스폰
            tokio_uring::spawn(async move {
                handle_client(stream).await;
            });
        }
    });
}
```

**Cargo.toml**:
```toml
[dependencies]
tokio-uring = "0.5"
```

---

## 핵심 최적화 기법

### 1. 링 연결(Linked Requests)

`IOSQE_IO_LINK` 플래그로 SQE들을 체인으로 연결하면, 이전 작업이 성공해야 다음 작업이 실행됩니다:

```c
// 쓰기 → fsync 체인: 쓰기 완료 후 자동으로 fsync 실행
sqe1 = io_uring_get_sqe(&ring);
io_uring_prep_write(sqe1, fd, buf, len, offset);
sqe1->flags |= IOSQE_IO_LINK;  // 다음 SQE와 연결

sqe2 = io_uring_get_sqe(&ring);
io_uring_prep_fsync(sqe2, fd, 0);  // 자동으로 sqe1 완료 후 실행

io_uring_submit(&ring);  // 두 작업을 한 번의 syscall로 제출
```

### 2. 고정 버퍼(Fixed Buffers)

버퍼를 미리 커널에 등록하면 매 I/O마다 발생하는 메모리 고정(pinning) 비용을 제거합니다:

```c
struct iovec iov = { .iov_base = buf, .iov_len = BLOCK_SZ };
io_uring_register_buffers(&ring, &iov, 1);

// 이후 io_uring_prep_read_fixed() 사용
io_uring_prep_read_fixed(sqe, fd, buf, BLOCK_SZ, 0, 0 /* 버퍼 인덱스 */);
```

### 3. SQPOLL 모드

```c
struct io_uring_params params = {
    .flags = IORING_SETUP_SQPOLL,
    .sq_thread_idle = 10000  // 10ms 후 슬립
};
io_uring_queue_init_params(QUEUE_DEPTH, &ring, &params);
// 이제 io_uring_submit() 호출 불필요!
```

SQPOLL 모드에서는 커널 스레드가 SQ Ring을 지속적으로 폴링하므로, 사용자 공간에서 SQE만 작성하면 시스템 콜 없이 작업이 처리됩니다.

---

## 주의사항과 운영 팁

### 커널 버전 요구사항

| 기능 | 최소 커널 버전 |
|------|--------------|
| 기본 io_uring | Linux 5.1 |
| SQPOLL | Linux 5.1 |
| 소켓 작업 | Linux 5.6 |
| `splice` 지원 | Linux 5.7 |
| 멀티샷 `accept` | Linux 5.19 |
| `io_uring_passthrough` (NVMe) | Linux 6.3 |

### 보안 고려사항

초기 io_uring에는 여러 권한 상승(privilege escalation) 취약점이 발견되었습니다. Android는 보안상 이유로 앱의 io_uring 사용을 기본 차단합니다. 프로덕션 환경에서는 `seccomp`와 결합하여 허용 작업을 제한하세요:

```bash
# io_uring 작업에 대한 감사 활성화
echo 1 > /proc/sys/kernel/io_uring_disabled  # 0=허용, 1=비활성화, 2=루트만
```

### 메모리 관리

`IORING_OP_PROVIDE_BUFFERS`로 풀 기반 버퍼 관리를 구현하면 고주파수 I/O에서 메모리 할당 오버헤드를 제거할 수 있습니다.

### 성능 비교 (참고 벤치마크)

| 접근법 | 초당 작업 (4KB 읽기) | CPU 사용률 |
|--------|-------------------|-----------|
| `read()` syscall | ~300K ops/s | 높음 |
| `epoll` + `read` | ~500K ops/s | 중간 |
| io_uring 기본 | ~1.2M ops/s | 낮음 |
| io_uring SQPOLL | ~2M ops/s | 최저 (커널 스레드) |

---

## 참고 자료

- [liburing 공식 GitHub (Jens Axboe)](https://github.com/axboe/liburing)
- [Lord of the io_uring — 커뮤니티 튜토리얼](https://unixism.net/lguide/)
- [io_uring(7) Linux 매뉴얼 페이지](https://man7.org/linux/man-pages/man7/io_uring.7.html)
- [tokio-uring: Rust 비동기 런타임용 io_uring 바인딩](https://github.com/tokio-rs/tokio-uring)
