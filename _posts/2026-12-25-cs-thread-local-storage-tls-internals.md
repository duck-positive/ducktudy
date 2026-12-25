---
layout: post
title: "스레드 로컬 스토리지(Thread-Local Storage) 완전 정복: 스레드마다 고유한 변수를 갖는 메커니즘의 비밀"
date: 2026-12-25
categories: [cs, computer-science]
tags: [thread-local-storage, TLS, multithreading, ELF, pthreads, concurrency, os, compiler]
---

멀티스레드 프로그램을 작성하다 보면 "이 변수는 스레드마다 별도로 갖고 싶다"는 요구가 자주 생긴다. 가장 유명한 예시가 C 표준 라이브러리의 `errno`다. `errno`는 전역 변수처럼 보이지만, 실제로는 각 스레드가 독립적인 복사본을 갖는다. 이것이 가능한 이유가 바로 **스레드 로컬 스토리지(Thread-Local Storage, TLS)**다.

이 글에서는 TLS의 개념과 필요성에서 출발해 ELF 바이너리 내부 구조, 접근 모델 4가지, 그리고 실제 코드 예제까지 깊이 있게 살펴본다.

---

## TLS란 무엇인가?

TLS는 멀티스레드 환경에서 각 스레드가 독립적인 변수 인스턴스를 보유할 수 있게 하는 메커니즘이다.

- **전역 변수**: 모든 스레드가 공유, 경쟁 조건(race condition) 발생 가능
- **스택 변수(지역 변수)**: 각 스레드 스택에 고유하지만 함수 호출 범위로 제한
- **TLS 변수**: 전역처럼 선언하되, 스레드마다 독립적인 복사본 보유

```
스레드 1 → TLS 블록 → [errno=0] [buf=...] [counter=42]
스레드 2 → TLS 블록 → [errno=11] [buf=...] [counter=0]
스레드 3 → TLS 블록 → [errno=0] [buf=...] [counter=99]
```

---

## 왜 TLS가 필요한가?

### 문제 1: errno의 스레드 안전성

POSIX API는 오류를 `errno`라는 전역 변수로 보고한다. 단일 스레드 시절에는 문제없었지만, 멀티스레드 환경에서는 스레드 A가 `read()`를 호출하는 사이에 스레드 B가 `errno`를 덮어쓸 수 있다. TLS가 없었다면 모든 POSIX API를 스레드 안전하게 재설계해야 했을 것이다.

### 문제 2: 재진입성이 없는 함수들

`strtok()`, `gmtime()`, `rand()` 같은 함수들은 내부 정적 버퍼나 상태를 사용한다. 이런 함수들을 여러 스레드에서 동시에 호출하면 충돌이 발생한다. TLS를 사용하면 각 스레드가 독립적인 내부 상태를 가질 수 있다.

### 문제 3: 성능 카운터와 통계

Lock-free 성능 카운터를 구현할 때 TLS를 사용하면 각 스레드가 자신만의 카운터를 갱신하고, 나중에 집계(aggregate)하는 방식으로 경쟁 없이 고성능 카운팅이 가능하다.

---

## 언어/API 수준의 TLS 선언

### POSIX pthread API (C)

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

// TLS 키 생성
static pthread_key_t tls_key;

void destructor(void *data) {
    free(data);  // 스레드 종료 시 자동 호출
}

void *thread_func(void *arg) {
    // 첫 접근 시 초기화
    int *val = pthread_getspecific(tls_key);
    if (val == NULL) {
        val = malloc(sizeof(int));
        *val = (int)(long)arg;  // 스레드마다 다른 초기값
        pthread_setspecific(tls_key, val);
    }
    
    printf("Thread %d: TLS value = %d\n", (int)(long)arg, *val);
    (*val)++;  // 각 스레드의 값만 변경됨
    printf("Thread %d: After increment = %d\n", (int)(long)arg, *val);
    
    return NULL;
}

int main() {
    pthread_key_create(&tls_key, destructor);
    
    pthread_t t1, t2, t3;
    pthread_create(&t1, NULL, thread_func, (void*)1L);
    pthread_create(&t2, NULL, thread_func, (void*)2L);
    pthread_create(&t3, NULL, thread_func, (void*)3L);
    
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    pthread_join(t3, NULL);
    
    pthread_key_delete(tls_key);
    return 0;
}
// 출력 예시 (순서 가변):
// Thread 1: TLS value = 1, After increment = 2
// Thread 2: TLS value = 2, After increment = 3
// Thread 3: TLS value = 3, After increment = 4
```

`pthread_key_t` API는 범용적이지만 약간 번거롭다. C11부터는 더 간단한 방법이 생겼다.

### C11 / GCC `__thread` / C++11 `thread_local`

```cpp
#include <iostream>
#include <thread>

// thread_local 선언: 각 스레드가 독립적인 복사본을 가짐
thread_local int request_count = 0;
thread_local std::string last_error;

void handle_request(int thread_id, int n_requests) {
    for (int i = 0; i < n_requests; ++i) {
        ++request_count;        // 다른 스레드에 영향 없음
        last_error = "none";    // 다른 스레드에 영향 없음
    }
    std::cout << "Thread " << thread_id 
              << " processed " << request_count << " requests\n";
}

int main() {
    std::thread t1(handle_request, 1, 100);
    std::thread t2(handle_request, 2, 200);
    std::thread t3(handle_request, 3, 150);
    
    t1.join(); t2.join(); t3.join();
    
    // 메인 스레드의 TLS: 0 (handle_request를 호출하지 않았으므로)
    std::cout << "Main thread request_count: " << request_count << "\n";
    return 0;
}
// Thread 1 processed 100 requests
// Thread 2 processed 200 requests
// Thread 3 processed 150 requests
// Main thread request_count: 0
```

`thread_local` 키워드는 `__thread`의 C++ 표준 버전이다. 비 POD 타입(생성자/소멸자가 있는 클래스)에도 사용 가능하다는 점이 큰 장점이다.

---

## ELF 바이너리 내부 구조

### .tdata와 .tbss 섹션

TLS 변수는 일반 전역 변수(`__data`, `__bss`)와 다른 섹션에 저장된다.

| 섹션 | 내용 | 플래그 |
|------|------|--------|
| `.tdata` | 초기값이 있는 TLS 변수 | `SHF_ALLOC \| SHF_WRITE \| SHF_TLS` |
| `.tbss` | 초기값이 없는 TLS 변수 (0으로 초기화) | `SHF_ALLOC \| SHF_WRITE \| SHF_TLS \| SHF_MASKOS` |

```
$ readelf -S a.out | grep -E "tdata|tbss"
  [Nr] Name    Type  Addr    Off    Size  Flg
  [ 4] .tdata  PROGBITS  ...   TLS  0x08  WAT
  [ 5] .tbss   NOBITS    ...   TLS  0x04  WAT
```

심볼 타입도 일반 `STT_OBJECT`가 아닌 `STT_TLS`로 마킹된다.

### PT_TLS 프로그램 헤더

동적 링커(`ld.so`)는 `PT_TLS` 프로그램 헤더를 읽어 TLS 템플릿을 파악한다.

```
Elf64_Phdr {
    PT_TLS,
    p_offset: 위치,
    p_vaddr: 가상 주소,
    p_filesz: .tdata 크기 (초기값),
    p_memsz: .tdata + .tbss 크기 (전체),
    p_align: 정렬 요구사항
}
```

새 스레드가 생성될 때 동적 링커/libc는 이 템플릿을 복사해 각 스레드의 TLS 블록을 초기화한다.

### 스레드 포인터(Thread Pointer, TP)

각 스레드는 자신의 TLS 블록을 가리키는 **스레드 포인터**를 갖는다.

| 아키텍처 | 레지스터 | 설명 |
|----------|----------|------|
| x86-64 | `%fs` | FS 세그먼트 레지스터가 TLS 베이스 주소 보유 |
| AArch64 | `TPIDR_EL0` | 사용자 공간 스레드 ID 레지스터 |
| RISC-V | `tp` | Thread Pointer 전용 레지스터 |
| x86 (32비트) | `%gs` | GS 세그먼트 레지스터 |

x86-64에서 `thread_local int x`에 접근하는 어셈블리:

```asm
; thread_local int x = 42에 대한 접근
mov eax, DWORD PTR fs:offset_of_x
; 또는 Initial Executive 모델에서
mov rax, QWORD PTR fs:0  ; TCB 포인터
mov eax, [rax + offset_of_x]
```

### DTV (Dynamic Thread Vector)

동적으로 로드된 공유 라이브러리(dlopen)의 TLS를 처리하기 위해 **DTV**가 사용된다.

```
Thread Pointer (FS:0)
    ↓
TCB (Thread Control Block)
    ↓
DTV[0] = 현재 DTV 세대(generation)
DTV[1] = 메인 실행 파일의 TLS 블록 포인터
DTV[2] = libfoo.so의 TLS 블록 포인터
DTV[3] = libbar.so의 TLS 블록 포인터
...
```

---

## TLS 접근 모델 4가지

GCC와 Clang은 TLS 변수 접근 비용을 최적화하기 위해 4가지 모델을 제공한다.

### 1. General Dynamic (GD) — 가장 범용

- 모든 경우에 동작, 공유 라이브러리 간 TLS 접근 포함
- 가장 느림: `__tls_get_addr()` 함수 호출 필요
- 컴파일 시 `-ftls-model=global-dynamic`

```asm
; General Dynamic 접근 (x86-64)
leaq    tls_var@tlsgd(%rip), %rdi
call    __tls_get_addr@PLT
; rax = 현재 스레드에서 tls_var의 주소
```

### 2. Local Dynamic (LD)

- 같은 모듈 내 여러 TLS 변수를 한 번의 `__tls_get_addr()` 호출로 최적화
- GD보다 약간 빠름

### 3. Initial Executive (IE)

- 실행 파일이 시작될 때 존재하는 TLS만 사용 (dlopen으로 로드된 라이브러리 불가)
- GOT(Global Offset Table)를 통한 오프셋 조회
- 공유 라이브러리에서도 사용 가능하지만 dlopen 불가

```asm
; Initial Executive 접근
mov     tls_var@gottpoff(%rip), %rax
mov     %fs:(%rax), %eax  ; FS + 오프셋으로 직접 접근
```

### 4. Local Executive (LE) — 가장 빠름

- 메인 실행 파일 내 TLS만 접근 가능
- 컴파일 타임에 오프셋이 결정됨
- 함수 호출 없음, 단순 메모리 접근

```asm
; Local Executive 접근 (가장 빠름)
mov     %fs:tls_var@tpoff, %eax
; 단 한 개의 명령으로 TLS 접근!
```

| 모델 | 속도 | 사용 가능 범위 |
|------|------|----------------|
| General Dynamic | 느림 (함수 호출 2회) | 모든 경우 |
| Local Dynamic | 보통 (함수 호출 1회+) | 같은 모듈 |
| Initial Executive | 빠름 (GOT 조회) | 실행 시작 시 존재 |
| Local Executive | 매우 빠름 (직접 접근) | 메인 실행 파일 |

---

## Java, Go, Rust의 TLS 처리

### Java: ThreadLocal<T>

Java는 ELF TLS를 직접 사용하지 않고 `ThreadLocal<T>` 클래스로 추상화한다.

```java
ThreadLocal<SimpleDateFormat> dateFormat = ThreadLocal.withInitial(
    () -> new SimpleDateFormat("yyyy-MM-dd")
);

// 각 스레드가 독립적인 SimpleDateFormat 인스턴스를 가짐
String formatted = dateFormat.get().format(new Date());

// 사용 후 반드시 remove() 호출 (메모리 누수 방지)
dateFormat.remove();
```

내부적으로 `Thread` 객체가 `ThreadLocalMap`을 보유하고, `ThreadLocal` 인스턴스가 키 역할을 한다.

### Go: 고루틴과 goroutine-local storage

Go는 의도적으로 goroutine-local storage를 공식 지원하지 않는다. Go 팀은 "goroutine ID로 상태를 추적하면 코드가 복잡해진다"는 이유로 이를 반대한다. 대신 `context.Context`로 요청 범위 데이터를 전달하는 것을 권장한다.

### Rust: thread_local! 매크로

```rust
use std::cell::RefCell;

thread_local! {
    static BUFFER: RefCell<Vec<u8>> = RefCell::new(Vec::new());
    static COUNTER: std::cell::Cell<u64> = std::cell::Cell::new(0);
}

fn process() {
    BUFFER.with(|buf| {
        buf.borrow_mut().push(42);
        println!("Buffer size: {}", buf.borrow().len());
    });
    
    COUNTER.with(|c| {
        c.set(c.get() + 1);
        println!("Count: {}", c.get());
    });
}
```

---

## 주의사항과 성능 팁

### 메모리 누수 주의

스레드가 종료될 때 TLS 변수의 소멸자가 호출된다. `pthread_key_create()`의 두 번째 인자로 소멸자를 반드시 등록하자. Java의 `ThreadLocal`은 `WeakReference`를 사용하지만, `remove()`를 호출하지 않으면 스레드 풀 환경에서 메모리 누수가 발생할 수 있다.

### dlopen과 TLS

`dlopen()`으로 동적 로드된 공유 라이브러리의 TLS는 IE/LE 모델을 사용할 수 없다. GD 모델을 사용해야 하므로 성능이 떨어진다. 성능이 중요한 경우 정적 링킹을 고려하라.

### False Sharing 방지

TLS 변수를 여러 스레드가 집계할 때는 패딩을 추가해 캐시 라인 경계(보통 64바이트)를 맞춰 false sharing을 방지하라.

```cpp
struct alignas(64) ThreadCounter {
    uint64_t count = 0;
    // 나머지 56바이트는 패딩 역할
};
thread_local ThreadCounter local_counter;
```

---

## 정리

TLS는 단순한 편의 기능이 아니라 멀티스레드 프로그래밍의 핵심 메커니즘이다. `errno`부터 현대적인 고성능 서버의 per-thread 버퍼까지, TLS 없이는 스레드 안전한 코드를 작성하기가 훨씬 어렵다. ELF의 `.tdata`/`.tbss`→ PT_TLS → DTV → 스레드 포인터로 이어지는 구조를 이해하면, 왜 `thread_local` 변수 접근이 거의 비용이 없는지도 명확해진다.

## 참고 자료

- [GCC 공식 문서 - Thread-Local Storage](https://gcc.gnu.org/onlinedocs/gcc/Thread-Local.html)
- [Wikipedia - Thread-local storage](https://en.wikipedia.org/wiki/Thread-local_storage)
- [Android Bionic - ELF TLS 문서](https://android.googlesource.com/platform/bionic/+/HEAD/docs/elf-tls.md)
- [Fuchsia OS - TLS 내부 구조](https://fuchsia.dev/docs/development/kernel/threads/tls)
