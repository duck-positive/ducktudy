---
layout: post
title: "ABI와 호출 규약(Calling Convention) 완전 정복: 컴파일러가 함수를 호출하는 모든 것"
date: 2026-12-29
categories: [cs, computer-science]
tags: [ABI, calling-convention, compiler, x86-64, System-V, assembly, stack-frame]
---

함수를 호출할 때 인자를 어디에 전달하고, 반환값을 어떻게 받으며, 스택은 누가 정리하는가? 이 모든 약속을 정의하는 것이 **호출 규약(Calling Convention)**과 **ABI(Application Binary Interface)**입니다. C와 Rust로 만든 라이브러리를 Python에서 쓸 수 있고, 서로 다른 컴파일러가 만든 코드가 함께 실행될 수 있는 것은 모두 ABI가 있기 때문입니다.

## 개념 설명: ABI와 호출 규약

**ABI(Application Binary Interface)**는 두 바이너리 모듈이 서로 상호작용하는 방법을 정의하는 저수준 인터페이스입니다. API(소스 코드 수준)와 달리, ABI는 기계어 수준에서의 약속입니다:

- 함수 인자를 어떤 레지스터/스택 위치에 전달하는가
- 반환값은 어디에 저장하는가
- 어떤 레지스터를 호출자/피호출자가 보존해야 하는가
- 스택 정렬(alignment)은 어떻게 하는가
- 이름 맹글링(name mangling)은 어떻게 하는가
- 예외 처리 방법

**호출 규약(Calling Convention)**은 ABI의 일부로, 특히 함수 호출 메커니즘에 집중합니다.

### 주요 호출 규약의 역사

| 규약 | 플랫폼 | 인자 전달 | 스택 정리 |
|------|--------|---------|---------|
| cdecl | x86 Linux/macOS | 스택 (오른쪽→왼쪽) | 호출자 |
| stdcall | x86 Windows | 스택 (오른쪽→왼쪽) | 피호출자 |
| fastcall | x86 Windows | ecx, edx + 스택 | 피호출자 |
| System V AMD64 | x86-64 Linux/macOS | rdi, rsi, rdx, rcx, r8, r9 | 호출자 |
| Microsoft x64 | x86-64 Windows | rcx, rdx, r8, r9 | 호출자 |

## 왜 중요한가?

호출 규약을 이해하면:

**1. FFI(Foreign Function Interface) 디버깅**: Python에서 C 함수를 ctypes로 호출할 때 인자 타입이 맞지 않으면 segfault가 발생합니다. ABI를 알면 올바른 타입 지정이 가능합니다.

**2. 어셈블리 최적화**: 핫 경로(hot path)에서 불필요한 레지스터 저장/복원을 제거할 수 있습니다.

**3. 디버깅과 역공학**: 바이너리 디버거(gdb, lldb)가 스택 프레임을 올바르게 풀어낼 수 있는 것은 ABI의 스택 프레임 레이아웃 덕분입니다.

**4. 언어 간 상호운용성**: Rust의 `extern "C"` 블록이나 Go의 `//go:linkname`은 모두 C ABI를 공통 분모로 사용합니다.

## x86-64 System V ABI 완전 분석

Linux, macOS, BSD에서 사용하는 System V AMD64 ABI를 중심으로 분석합니다.

### 정수/포인터 인자 전달 규칙

```
1번째 인자: rdi
2번째 인자: rsi
3번째 인자: rdx
4번째 인자: rcx
5번째 인자: r8
6번째 인자: r9
7번째 이후: 스택 (역순으로 push)
```

### 반환값 레지스터

```
정수/포인터: rax (상위 64비트가 필요하면 rax + rdx)
부동소수점: xmm0 (추가적으로 xmm1)
구조체 (≤16바이트): rax + rdx 또는 xmm0 + xmm1 조합
큰 구조체: 호출자가 메모리 할당 후 첫 번째 인자(rdi)로 주소 전달
```

### Caller-saved vs Callee-saved 레지스터

```
Caller-saved (Volatile, 호출 후 보장 없음):
  rax, rcx, rdx, rsi, rdi, r8, r9, r10, r11
  xmm0 ~ xmm7, xmm8 ~ xmm15

Callee-saved (Non-volatile, 함수 내에서 보존 필요):
  rbx, rbp, r12, r13, r14, r15
```

### C 코드와 어셈블리 대응 분석

```c
// 예제 1: 인자 전달 규칙
// add_three(a=1, b=2, c=3)
long add_three(long a, long b, long c) {
    return a + b + c;
}

int main() {
    long result = add_three(1, 2, 3);
    return 0;
}
```

이 코드를 `gcc -O0 -S`로 컴파일하면 (System V AMD64):

```asm
; main 함수의 호출 부분 (gcc -O0 출력 단순화)
main:
    push    rbp              ; 프레임 포인터 저장 (callee-saved)
    mov     rbp, rsp         ; 새 스택 프레임 설정

    mov     edi, 1           ; 1번째 인자: a = 1 → rdi
    mov     esi, 2           ; 2번째 인자: b = 2 → rsi
    mov     edx, 3           ; 3번째 인자: c = 3 → rdx
    call    add_three        ; 함수 호출
    ; 반환값은 rax에 있음

    xor     eax, eax         ; return 0
    pop     rbp              ; 프레임 포인터 복원
    ret

add_three:
    push    rbp
    mov     rbp, rsp
    ; 인자들은 이미 rdi, rsi, rdx에 있음
    ; (스택에 저장하는 것은 -O0의 보수적 동작)
    mov     QWORD PTR [rbp-8],  rdi   ; a 저장
    mov     QWORD PTR [rbp-16], rsi   ; b 저장
    mov     QWORD PTR [rbp-24], rdx   ; c 저장

    mov     rax, QWORD PTR [rbp-8]
    add     rax, QWORD PTR [rbp-16]
    add     rax, QWORD PTR [rbp-24]
    ; rax에 결과 → 반환값

    pop     rbp
    ret
```

### 스택 정렬 요구사항

x86-64 System V ABI는 `call` 명령어 직전에 스택이 **16바이트 정렬**되어야 한다고 요구합니다. `call`이 8바이트 반환 주소를 push하므로, 함수 진입 시 스택은 `rsp % 16 == 8`인 상태입니다.

```asm
; 스택 정렬 확인 예제
_start:
    sub     rsp, 8          ; 스택을 16바이트 정렬
    call    some_function   ; rsp가 16의 배수가 됨
    add     rsp, 8
```

SSE/AVX 명령어는 16/32바이트 정렬된 메모리를 요구하므로, 정렬이 맞지 않으면 segfault(`#GP`)가 발생합니다.

## 실용적인 예제: Python에서 C 함수 호출

```python
import ctypes
import ctypes.util

# C 표준 라이브러리 로드
libc = ctypes.CDLL(ctypes.util.find_library('c'))

# ABI에 맞게 인자/반환 타입을 명시해야 함
# printf 시그니처: int printf(const char *format, ...)
libc.printf.argtypes = [ctypes.c_char_p]
libc.printf.restype = ctypes.c_int

# abs 시그니처: int abs(int x)
libc.abs.argtypes = [ctypes.c_int]
libc.abs.restype = ctypes.c_int

result = libc.abs(ctypes.c_int(-42))
print(f"abs(-42) = {result}")  # 42

# 더 복잡한 예: 구조체 반환
class Point(ctypes.Structure):
    _fields_ = [("x", ctypes.c_double), ("y", ctypes.c_double)]

# C 함수를 직접 정의하는 경우
# (실제로는 공유 라이브러리에서 로드)
# void* 콜백 함수 타입 정의
COMPAREFUNC = ctypes.CFUNCTYPE(ctypes.c_int, ctypes.c_void_p, ctypes.c_void_p)

def compare_ints(a, b):
    """qsort에 전달할 비교 함수 (C ABI 준수)"""
    val_a = ctypes.cast(a, ctypes.POINTER(ctypes.c_int))[0]
    val_b = ctypes.cast(b, ctypes.POINTER(ctypes.c_int))[0]
    return val_a - val_b

# 배열 정렬 (libc의 qsort 사용)
arr = (ctypes.c_int * 5)(5, 2, 8, 1, 9)
compare_func = COMPAREFUNC(compare_ints)

libc.qsort.argtypes = [
    ctypes.c_void_p,  # 배열 포인터
    ctypes.c_size_t,  # 원소 수
    ctypes.c_size_t,  # 원소 크기
    COMPAREFUNC        # 비교 함수 포인터
]
libc.qsort(arr, 5, ctypes.sizeof(ctypes.c_int), compare_func)

print(f"정렬 결과: {list(arr)}")  # [1, 2, 5, 8, 9]
```

## C vs Rust FFI: ABI 불일치 함정

```rust
// Rust에서 C ABI를 사용하는 함수 선언
// 기본적으로 Rust의 ABI는 불안정하므로 반드시 extern "C"를 명시해야 함

#[no_mangle]
pub extern "C" fn rust_add(a: i64, b: i64) -> i64 {
    a + b
}

// 위험한 예: extern "C" 없이 C에서 호출하면 ABI 불일치
// pub fn rust_private_add(a: i64, b: i64) -> i64 { ... }
// → Rust의 내부 ABI는 버전마다 변경될 수 있음!

// 구조체 레이아웃도 명시해야 함
#[repr(C)]  // C 레이아웃 보장 (없으면 Rust가 임의 재배치 가능)
pub struct Point {
    pub x: f64,
    pub y: f64,
}

#[no_mangle]
pub extern "C" fn make_point(x: f64, y: f64) -> Point {
    Point { x, y }
}
```

```c
// C에서 Rust 함수 호출
extern long rust_add(long a, long b);

typedef struct {
    double x;
    double y;
} Point;

extern Point make_point(double x, double y);

int main() {
    long sum = rust_add(10, 20);  // → 30
    Point p = make_point(3.14, 2.71);
    return 0;
}
```

## Windows x64 ABI와 System V의 차이

```c
// 같은 코드가 플랫폼별로 다르게 컴파일됨
void example(int a, int b, int c, int d, int e) {
    // ...
}
```

| 위치 | System V AMD64 (Linux) | Microsoft x64 (Windows) |
|------|----------------------|------------------------|
| 1번째 인자 | rdi | rcx |
| 2번째 인자 | rsi | rdx |
| 3번째 인자 | rdx | r8 |
| 4번째 인자 | rcx | r9 |
| 5번째 인자 | r8 | 스택 |
| Shadow space | 없음 | 32바이트 예약 |
| 스택 정렬 | 16바이트 | 16바이트 |

**Shadow Space**: Windows x64 ABI는 호출자가 스택에 32바이트(레지스터 4개)의 Shadow Space를 예약해야 합니다. 이는 피호출자가 필요시 레지스터 인자를 저장할 수 있도록 하기 위함입니다.

## 주의사항과 팁

### 1. `volatile` vs Callee-saved
C의 `register` 키워드나 `__attribute__((regparm))` 같은 확장으로 기본 호출 규약을 변경할 수 있지만, 라이브러리 경계에서는 절대로 비표준 ABI를 사용하면 안 됩니다.

### 2. 스택 언와인딩(Stack Unwinding)
C++ 예외나 디버거의 스택 추적은 `.eh_frame`이나 `.debug_frame` DWARF 정보에 의존합니다. `-fomit-frame-pointer`로 최적화하면 디버깅이 어려워집니다. 프로덕션에서는 `-fno-omit-frame-pointer`를 고려하세요.

### 3. tail call 최적화와 ABI
Rust와 최신 GCC/LLVM은 꼬리 재귀(tail recursion)를 `jmp`로 최적화합니다. 이때 현재 함수의 스택 프레임을 재사용하므로, callee-saved 레지스터를 복원한 후 jump해야 합니다.

### 4. 가변 인자 함수(Variadic Functions)
`printf`처럼 가변 인자를 받는 함수는 고정 인자와 별도로 처리됩니다. System V ABI에서 가변 인자는 반드시 스택에 전달되며, `al` 레지스터에 사용된 SSE 레지스터 수를 저장해야 합니다.

```asm
; printf("Hello %d %f\n", 42, 3.14) 호출 시
mov     rdi, format_string    ; 1번째 인자 (포맷 문자열)
mov     esi, 42               ; 2번째 인자 (정수)
movsd   xmm0, [val_314]       ; 3번째 인자 (SSE 레지스터 사용)
mov     al, 1                 ; 사용한 SSE 레지스터 수 = 1
call    printf
```

## 참고 자료

- [System V ABI AMD64 공식 문서 (2022)](https://www.mat.uson.mx/~havillam/ca/Common/x86/2022%20System%20V%20ABI%20AMD64.pdf)
- [Calling Convention - CS61 Harvard 강의 노트](https://cs61.seas.harvard.edu/site/2018/Asm2)
- [System V ABI - OSDev Wiki](https://OSDev.org/System_V_ABI)
- [Calling convention - Wikipedia](https://en.wikipedia.org/wiki/Calling_convention)
