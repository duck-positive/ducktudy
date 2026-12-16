---
layout: post
title: "디버거 내부 구조 완전 정복: ptrace, DWARF, 소프트웨어 중단점"
date: 2026-12-16
categories: [cs, computer-science]
tags: [debugger, ptrace, dwarf, breakpoint, gdb, linux, systems-programming]
---

GDB나 LLDB를 사용할 때 `break main`, `next`, `print x` 같은 명령을 아무렇지 않게 치지만, 그 뒤에서 운영체제와 CPU 사이에 얼마나 정교한 메커니즘이 작동하는지 아는 개발자는 많지 않습니다. 이 글에서는 디버거가 실제로 어떻게 동작하는지를 Linux `ptrace` 시스템 콜, x86 소프트웨어 중단점(INT3 명령), 하드웨어 중단점(DR 레지스터), 그리고 DWARF 디버깅 정보 형식까지 계층별로 파헤칩니다.

## 1. 왜 디버거 내부 구조를 알아야 하는가

디버거는 개발자의 가장 강력한 도구입니다. 그러나 "블랙박스"로만 쓰다 보면 다음과 같은 상황에서 막히게 됩니다.

- 최적화된 릴리즈 빌드에서 중단점이 작동하지 않는 이유
- 멀티스레드 프로그램에서 중단점 조건이 엉뚱한 스레드를 멈추는 이유
- 임베디드 시스템이나 커널 디버깅에서 하드웨어 중단점이 필요한 이유
- Valgrind, Sanitizer, Coverage 도구가 왜 디버거와 충돌하는지

내부를 알면 이런 문제를 훨씬 빠르게 진단하고, 나아가 자신만의 디버거나 트레이서를 직접 만들 수 있습니다.

## 2. ptrace: 디버거의 뼈대

Linux에서 모든 디버거의 핵심은 `ptrace(2)` 시스템 콜입니다. ptrace는 한 프로세스(tracer)가 다른 프로세스(tracee)의 실행을 관찰·제어하고, 그 메모리와 레지스터를 읽고 쓸 수 있게 해 줍니다.

```c
#include <sys/ptrace.h>
long ptrace(enum __ptrace_request request, pid_t pid,
            void *addr, void *data);
```

주요 request 값은 다음과 같습니다.

| Request | 의미 |
|---|---|
| `PTRACE_TRACEME` | 현재 프로세스가 추적되길 원함을 선언 |
| `PTRACE_ATTACH` | 실행 중인 프로세스에 붙음 |
| `PTRACE_PEEKTEXT` | tracee의 메모리를 word 단위로 읽기 |
| `PTRACE_POKETEXT` | tracee의 메모리를 word 단위로 쓰기 |
| `PTRACE_GETREGS` | tracee의 범용 레지스터 전체를 읽기 |
| `PTRACE_SETREGS` | tracee의 레지스터를 수정 |
| `PTRACE_SINGLESTEP` | tracee를 명령어 하나만 실행하고 멈춤 |
| `PTRACE_CONT` | tracee의 실행 재개 |

### 최소 tracer 구현

다음 C 코드는 자식 프로세스를 fork한 뒤, 그 프로세스가 실행하는 모든 시스템 콜 번호를 출력하는 최소 tracer입니다.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/ptrace.h>
#include <sys/wait.h>
#include <sys/user.h>  /* struct user_regs_struct */

int main(void) {
    pid_t child = fork();
    if (child == 0) {
        /* 자식: 추적 허용 후 ls 실행 */
        ptrace(PTRACE_TRACEME, 0, NULL, NULL);
        execlp("ls", "ls", NULL);
        return 1;
    }

    /* 부모: tracer */
    int status;
    while (1) {
        wait(&status);
        if (WIFEXITED(status)) break;

        struct user_regs_struct regs;
        ptrace(PTRACE_GETREGS, child, NULL, &regs);
        /* rax에 syscall 번호가 들어 있음 (x86_64) */
        printf("syscall: %lld\n", (long long)regs.orig_rax);

        /* 다음 syscall 진입/탈출까지 계속 실행 */
        ptrace(PTRACE_SYSCALL, child, NULL, NULL);
    }
    return 0;
}
```

이 프로그램을 실행하면 `ls`가 호출하는 open, read, write, close 등의 시스템 콜 번호가 순서대로 출력됩니다.

## 3. 소프트웨어 중단점: INT3 트릭

GDB에서 `break foo`를 입력하면 무슨 일이 일어날까요? 디버거는 `foo` 함수의 첫 번째 명령어를 `0xCC` (x86의 INT3 명령어)로 덮어씁니다. INT3은 CPU에 "디버그 예외를 발생시켜라"는 1바이트 명령으로, 운영체제는 이를 SIGTRAP 시그널로 tracee에게 전달합니다. tracer는 이 신호를 받아 실행을 멈추고 사용자에게 프롬프트를 돌려줍니다.

```
원본 명령어 (5바이트 call):
  48 B8 .. .. .. .. .. .. .. ..    ; movabs rax, <addr>

중단점 삽입 후:
  CC B8 .. .. .. .. .. .. .. ..    ; 첫 바이트만 0xCC로 교체
```

실행이 멈추면 디버거는 원본 바이트를 복원하고, RIP(명령어 포인터)를 한 바이트 뒤로 되돌린 뒤(`PTRACE_SETREGS`), 사용자가 `continue`를 입력할 때 원본 명령어를 실행합니다.

### 중단점 구현 예제 (Python)

```python
import ctypes
import os
import signal
import struct
from ctypes import c_long

PTRACE_TRACEME  = 0
PTRACE_PEEKTEXT = 1
PTRACE_POKETEXT = 4
PTRACE_CONT     = 7
PTRACE_GETREGS  = 12
PTRACE_SETREGS  = 13

libc = ctypes.CDLL("libc.so.6", use_errno=True)

class user_regs_struct(ctypes.Structure):
    _fields_ = [
        ("r15", ctypes.c_ulonglong), ("r14", ctypes.c_ulonglong),
        ("r13", ctypes.c_ulonglong), ("r12", ctypes.c_ulonglong),
        ("rbp", ctypes.c_ulonglong), ("rbx", ctypes.c_ulonglong),
        ("r11", ctypes.c_ulonglong), ("r10", ctypes.c_ulonglong),
        ("r9",  ctypes.c_ulonglong), ("r8",  ctypes.c_ulonglong),
        ("rax", ctypes.c_ulonglong), ("rcx", ctypes.c_ulonglong),
        ("rdx", ctypes.c_ulonglong), ("rsi", ctypes.c_ulonglong),
        ("rdi", ctypes.c_ulonglong), ("orig_rax", ctypes.c_ulonglong),
        ("rip", ctypes.c_ulonglong), ("cs",  ctypes.c_ulonglong),
        ("eflags", ctypes.c_ulonglong), ("rsp", ctypes.c_ulonglong),
        ("ss",  ctypes.c_ulonglong), ("fs_base", ctypes.c_ulonglong),
        ("gs_base", ctypes.c_ulonglong), ("ds", ctypes.c_ulonglong),
        ("es",  ctypes.c_ulonglong), ("fs",  ctypes.c_ulonglong),
        ("gs",  ctypes.c_ulonglong),
    ]

def set_breakpoint(pid: int, addr: int) -> int:
    """addr 위치에 INT3을 삽입하고, 원본 바이트를 반환."""
    orig = libc.ptrace(PTRACE_PEEKTEXT, pid, ctypes.c_void_p(addr), None)
    # 첫 바이트를 0xCC로 교체
    trap = (orig & ~0xFF) | 0xCC
    libc.ptrace(PTRACE_POKETEXT, pid, ctypes.c_void_p(addr), ctypes.c_void_p(trap))
    return orig

def remove_breakpoint(pid: int, addr: int, orig: int):
    """INT3을 원본 명령어로 복원."""
    libc.ptrace(PTRACE_POKETEXT, pid, ctypes.c_void_p(addr), ctypes.c_void_p(orig))

def get_rip(pid: int) -> int:
    regs = user_regs_struct()
    libc.ptrace(PTRACE_GETREGS, pid, None, ctypes.byref(regs))
    return regs.rip
```

## 4. 하드웨어 중단점: DR 레지스터

소프트웨어 중단점은 메모리의 명령어를 수정하므로, 읽기 전용 메모리나 커널 코드에는 사용할 수 없습니다. x86 CPU는 이를 위해 8개의 디버그 레지스터(DR0–DR7)를 제공합니다.

- **DR0–DR3**: 최대 4개의 감시 주소
- **DR6**: 어떤 중단점이 발생했는지 상태 플래그
- **DR7**: 각 중단점의 타입(실행/쓰기/읽쓰기)과 크기 조건

DR 레지스터를 사용하면 주소에 접근만 해도 (쓰기, 읽기, 실행 선택 가능) 중단점을 걸 수 있습니다. 이것이 Watchpoint(변수 값이 바뀔 때 멈추는 기능)의 원리입니다.

```
DR7 비트 구조 (일부):
  Bit 0: DR0 로컬 활성화
  Bit 2: DR1 로컬 활성화
  Bits 16-17: DR0 조건 (00=실행, 01=쓰기, 11=읽기/쓰기)
  Bits 18-19: DR0 크기 (00=1바이트, 01=2바이트, 11=4바이트)
```

## 5. DWARF: 소스 코드와 기계어를 연결하는 다리

중단점에서 실행이 멈췄을 때 GDB가 "main.c:42에서 멈췄습니다"라고 알려주려면, 기계어 주소를 소스 파일과 줄 번호로 역매핑해야 합니다. 이 정보를 담고 있는 것이 **DWARF**(Debugging With Attributed Record Formats) 형식입니다.

DWARF는 ELF 바이너리 안의 여러 섹션에 저장됩니다.

| 섹션 | 내용 |
|---|---|
| `.debug_info` | DIE(Debugging Information Entry) 트리: 함수, 변수, 타입 정보 |
| `.debug_line` | 주소 → (파일, 줄 번호) 매핑 테이블 |
| `.debug_frame` | 함수 콜 스택 풀기(unwinding) 규칙 |
| `.debug_str` | 긴 문자열 리터럴 풀 |
| `.debug_loc` | 변수의 생존 범위와 위치 표현식 |

```bash
# DWARF 정보 덤프 (binutils 사용)
$ readelf --debug-dump=line ./my_program | head -40

# 또는 pyelftools 사용
$ python3 -c "
from elftools.elf.elffile import ELFFile
with open('./my_program', 'rb') as f:
    elf = ELFFile(f)
    if elf.has_dwarf_info():
        dwarf = elf.get_dwarf_info()
        for cu in dwarf.iter_CUs():
            lineprog = dwarf.line_program_for_CU(cu)
            for entry in lineprog.get_entries():
                if entry.state and not entry.state.end_sequence:
                    print(f'  addr=0x{entry.state.address:x} '
                          f'line={entry.state.line}')
"
```

`.debug_line` 섹션은 간단한 상태 기계(state machine)로 압축됩니다. 명령어 하나씩 주소와 줄 번호의 증분(delta)을 기록하므로, 전체 테이블을 명시적으로 저장하는 것보다 훨씬 작습니다.

## 6. 전체 흐름 정리

1. **컴파일** 단계에서 `-g` 플래그를 주면 컴파일러가 DWARF 정보를 ELF에 삽입합니다.
2. **디버거 시작**: GDB는 `fork() + PTRACE_TRACEME + exec()`로 tracee를 시작하거나, 실행 중인 프로세스에 `PTRACE_ATTACH`합니다.
3. **중단점 설정**: `break main` → `.debug_info`에서 `main` 심볼의 주소 조회 → 해당 주소의 첫 바이트를 `0xCC`로 교체.
4. **중단점 발동**: CPU가 `0xCC`를 실행 → SIGTRAP 발생 → 커널이 tracer에게 알림.
5. **상태 표시**: GDB는 `PTRACE_GETREGS`로 RIP를 읽고, `.debug_line`으로 소스 위치를 표시합니다.
6. **실행 재개**: 원본 바이트 복원 + RIP 조정 + `PTRACE_CONT`.

## 7. 주의사항과 팁

**최적화 빌드와 디버깅**: `-O2` 이상의 최적화를 적용하면 컴파일러가 함수를 인라인하거나 변수를 레지스터로 옮깁니다. DWARF의 `.debug_loc` 섹션이 변수의 현재 위치를 추적하지만, 최적화가 심하면 "값을 사용할 수 없음"이 표시됩니다.

**멀티스레드**: ptrace는 스레드 ID(TID) 단위로 동작합니다. GDB는 `PTRACE_ATTACH`를 각 스레드에 개별적으로 호출해야 하며, 중단점 발동 시 어떤 스레드를 멈출지 선택하는 로직이 필요합니다.

**ASLR(주소 공간 배치 무작위화)**: 공유 라이브러리의 로드 주소가 매 실행마다 달라집니다. GDB는 `r_debug` 구조체를 통해 동적 링커에서 실제 로드 주소를 얻어, DWARF에 기록된 오프셋에 더합니다.

**strace vs GDB**: `strace`도 ptrace를 사용하지만 `PTRACE_SYSCALL` 모드로만 동작합니다. GDB와 strace를 동시에 같은 프로세스에 붙일 수는 없습니다(하나의 tracer만 허용).

## 참고 자료

- [Linux ptrace.h (kernel source)](https://github.com/torvalds/linux/blob/master/include/uapi/linux/ptrace.h)
- [pyelftools: Python DWARF/ELF 파서](https://github.com/eliben/pyelftools)
