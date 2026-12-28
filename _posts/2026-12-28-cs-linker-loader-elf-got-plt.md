---
layout: post
title: "링커와 로더 완전 정복: ELF 형식·GOT·PLT로 이해하는 실행 파일의 탄생과 실행"
date: 2026-12-28
categories: [cs, computer-science]
tags: [linker, loader, elf, got, plt, dynamic-linking, symbol-resolution, relocation, shared-library]
---

## 개요

C 프로그램을 `gcc -o hello hello.c`로 컴파일하면 실행 파일이 만들어진다. `printf`를 호출하는 코드는 어떻게 glibc의 함수를 찾아가는가? 두 개의 `.o` 파일을 함께 링크할 때 각 파일의 심볼은 어떻게 하나로 합쳐지는가? 공유 라이브러리(`.so`)를 사용하면 왜 실행 파일이 작아지는가?

이 모든 질문의 답은 **링커(Linker)**와 **로더(Loader)**에 있다. 이 글에서는 ELF(Executable and Linkable Format) 파일 구조, 심볼 해결(symbol resolution), 재배치(relocation), GOT(Global Offset Table), PLT(Procedure Linkage Table), 그리고 동적 링킹의 지연 바인딩(lazy binding)까지 단계적으로 해부한다.

---

## 빌드 파이프라인 전체 그림

```
소스 파일(.c)
    │  전처리기(cpp)
    ▼
전처리된 소스(.i)
    │  컴파일러(cc1)
    ▼
어셈블리(.s)
    │  어셈블러(as)
    ▼
오브젝트 파일(.o)  ←─── 여러 개
    │  링커(ld)
    ▼
실행 파일 / 공유 라이브러리(.so)
    │  로더(execve + ld-linux.so)
    ▼
프로세스 (메모리에 적재 후 실행)
```

링커는 빌드 타임에 동작한다. 로더는 실행 타임에 OS가 프로세스를 시작할 때 동작한다.

---

## ELF 파일 구조

ELF는 Linux·Unix 계열 시스템의 표준 바이너리 형식이다. 하나의 ELF 파일은 세 가지 용도로 사용된다:

1. **재배치 가능 오브젝트(relocatable object)**: `as`가 생성하는 `.o` 파일
2. **실행 파일(executable)**: `ld`가 생성하는 최종 실행 파일
3. **공유 오브젝트(shared object)**: `.so` 파일, 런타임에 동적 로드

### ELF 헤더

```
typedef struct {
    unsigned char e_ident[16]; /* 매직 넘버 \x7fELF + 아키텍처 등 */
    uint16_t      e_type;      /* ET_EXEC, ET_DYN, ET_REL */
    uint16_t      e_machine;   /* EM_X86_64 등 */
    uint32_t      e_version;
    uint64_t      e_entry;     /* 진입점(main이 아님! _start) */
    uint64_t      e_phoff;     /* 프로그램 헤더 테이블 오프셋 */
    uint64_t      e_shoff;     /* 섹션 헤더 테이블 오프셋 */
    ...
} Elf64_Ehdr;
```

### 주요 섹션

| 섹션 | 내용 |
|------|------|
| `.text` | 실행 코드 |
| `.rodata` | 읽기 전용 데이터(문자열 리터럴 등) |
| `.data` | 초기화된 전역 변수 |
| `.bss` | 초기화되지 않은 전역 변수 (파일에 공간 없음) |
| `.symtab` | 심볼 테이블 |
| `.strtab` | 심볼 이름 문자열 |
| `.rel.text` / `.rela.text` | 코드 섹션 재배치 엔트리 |
| `.got` | 전역 오프셋 테이블 |
| `.plt` | 프로시저 링키지 테이블 |
| `.dynamic` | 동적 링커가 필요한 메타데이터 |

---

## 심볼 해결 (Symbol Resolution)

링커가 여러 `.o` 파일을 묶을 때 가장 먼저 하는 일이 **심볼 해결**이다.

### 심볼의 종류

- **정의된 심볼(defined symbol)**: 해당 `.o`에 실제 코드/데이터가 있는 심볼
- **미정의 심볼(undefined symbol)**: 다른 `.o`나 라이브러리에서 가져와야 하는 심볼 (`extern`)
- **약한 심볼(weak symbol)**: 중복 정의가 허용되는 심볼 (`__attribute__((weak))`)

### 링커의 심볼 해결 규칙

1. 같은 이름의 강한 심볼(strong symbol)이 둘 이상이면 링크 오류
2. 강한 심볼이 하나이고 나머지가 약한 심볼이면 강한 심볼 선택
3. 모두 약한 심볼이면 임의로 하나 선택

```c
/* a.c */
int x = 10;          /* 강한 심볼 */
void foo(void);      /* 미정의 심볼 */

/* b.c */
int x = 20;          /* 오류: 강한 심볼 중복 */

/* c.c */
__attribute__((weak)) int x = 0;  /* 약한 심볼: a.c의 x가 선택됨 */
```

---

## 재배치 (Relocation)

컴파일러는 `.o`를 생성할 때 **상대 주소 0**을 기준으로 코드를 작성한다. 최종 실행 파일에서 각 섹션이 어느 주소에 배치될지는 링커만 안다. 링커는 재배치 엔트리를 보고 주소를 패치한다.

```
Elf64_Rela {
    uint64_t r_offset;  /* 패치할 위치 (섹션 내 오프셋) */
    uint64_t r_info;    /* 심볼 인덱스 + 재배치 타입 */
    int64_t  r_addend;  /* 더할 상수 */
};
```

예: `call printf`는 어셈블리에서 `e8 00 00 00 00`(call 0x0)으로 컴파일된다. `r_offset`이 그 위치를 가리키고 타입이 `R_X86_64_PLT32`이면, 링커는 PLT 슬롯 주소 - (현재 위치 + 4)를 계산해 패치한다.

---

## 구현 예제 1: 간단한 ELF 파서

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <elf.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/mman.h>
#include <sys/stat.h>

void print_symbols(const char *path) {
    int fd = open(path, O_RDONLY);
    if (fd < 0) { perror("open"); return; }

    struct stat st;
    fstat(fd, &st);
    uint8_t *base = mmap(NULL, st.st_size, PROT_READ, MAP_PRIVATE, fd, 0);
    close(fd);
    if (base == MAP_FAILED) { perror("mmap"); return; }

    Elf64_Ehdr *ehdr = (Elf64_Ehdr *)base;
    if (memcmp(ehdr->e_ident, ELFMAG, SELFMAG) != 0) {
        fprintf(stderr, "Not an ELF file\n");
        goto done;
    }

    Elf64_Shdr *shdrs = (Elf64_Shdr *)(base + ehdr->e_shoff);
    /* 섹션 이름 문자열 테이블 */
    const char *shstrtab =
        (const char *)(base + shdrs[ehdr->e_shstrndx].sh_offset);

    Elf64_Shdr *symtab_hdr = NULL, *strtab_hdr = NULL;
    for (int i = 0; i < ehdr->e_shnum; i++) {
        const char *name = shstrtab + shdrs[i].sh_name;
        if (strcmp(name, ".symtab") == 0) symtab_hdr = &shdrs[i];
        if (strcmp(name, ".strtab") == 0) strtab_hdr = &shdrs[i];
    }

    if (!symtab_hdr || !strtab_hdr) {
        printf("No symbol table (stripped binary)\n");
        goto done;
    }

    Elf64_Sym *syms  = (Elf64_Sym *)(base + symtab_hdr->sh_offset);
    const char *strs = (const char *)(base + strtab_hdr->sh_offset);
    int n = symtab_hdr->sh_size / sizeof(Elf64_Sym);

    printf("%-40s %-10s %s\n", "Name", "Value", "Type");
    printf("%-40s %-10s %s\n", "----", "-----", "----");
    for (int i = 0; i < n; i++) {
        if (syms[i].st_name == 0) continue;
        const char *type;
        switch (ELF64_ST_TYPE(syms[i].st_info)) {
            case STT_FUNC:   type = "FUNC";   break;
            case STT_OBJECT: type = "OBJECT"; break;
            case STT_NOTYPE: type = "NOTYPE"; break;
            default:         type = "OTHER";  break;
        }
        printf("%-40s 0x%08llx %s\n",
               strs + syms[i].st_name,
               (unsigned long long)syms[i].st_value,
               type);
    }
done:
    munmap(base, st.st_size);
}

int main(int argc, char *argv[]) {
    if (argc < 2) { fprintf(stderr, "Usage: %s <elf-file>\n", argv[0]); return 1; }
    print_symbols(argv[1]);
    return 0;
}
```

빌드 및 실행:
```bash
gcc -o elf_parser elf_parser.c
./elf_parser /usr/bin/ls
```

---

## 동적 링킹: GOT와 PLT의 작동 원리

정적 링킹은 모든 심볼을 하나의 실행 파일에 포함한다. 동적 링킹은 공유 라이브러리의 심볼을 **실행 시점**에 해결한다.

### GOT (Global Offset Table)

`.got` 섹션은 전역 변수, 함수 포인터를 위한 주소 배열이다. 위치 독립 코드(PIC: Position-Independent Code)에서 모든 외부 주소 참조는 GOT를 경유한다. GOT 자체의 오프셋은 컴파일 타임에 알 수 있지만, GOT에 담긴 실제 주소는 로더가 채운다.

```
# PIC에서 전역 변수 접근
lea    rax, [rip+0x200b4e]  # GOT 항목의 주소 (컴파일 타임 계산 가능)
mov    rax, [rax]            # GOT에서 실제 주소 로드
mov    eax, [rax]            # 실제 변수 접근
```

### PLT (Procedure Linkage Table)

함수 호출은 PLT를 통한다. 각 외부 함수마다 PLT 스텁(stub)이 생성된다:

```asm
printf@plt:
    jmp    QWORD PTR [rip+0x200b32]  ; GOT[printf] 엔트리로 점프
    push   0x0                        ; 첫 호출: 심볼 인덱스 푸시
    jmp    .plt_start                 ; 동적 링커 호출

.plt_start:
    push   QWORD PTR [rip+0x200b22]  ; GOT[1]: link_map
    jmp    QWORD PTR [rip+0x200b24]  ; GOT[2]: _dl_runtime_resolve
```

### 지연 바인딩 (Lazy Binding)

첫 `printf` 호출 시:
1. `printf@plt` 진입 → GOT[printf]가 아직 플레이스홀더(push+jmp)를 가리킴
2. `_dl_runtime_resolve` 호출
3. 동적 링커가 `printf`의 실제 주소를 찾아 GOT[printf]에 기록
4. `printf` 실행

두 번째 호출부터는 GOT[printf]가 실제 주소를 가리키므로 바로 점프한다.

```
  첫 번째 호출:
  call printf@plt → PLT 스텁 → _dl_runtime_resolve → GOT 갱신 → printf

  두 번째 이후:
  call printf@plt → PLT 스텁 → GOT[printf] → printf  (바로)
```

---

## 구현 예제 2: PLT/GOT 엔트리 조사 (Python)

```python
#!/usr/bin/env python3
"""
주어진 ELF 실행 파일의 PLT 함수 목록과 GOT 주소를 출력한다.
pyelftools 필요: pip install pyelftools
"""
import sys
from elftools.elf.elffile import ELFFile
from elftools.elf.sections import SymbolTableSection
from elftools.elf.relocation import RelocationSection

def analyze_plt_got(path):
    with open(path, 'rb') as f:
        elf = ELFFile(f)
        arch = elf.get_machine_arch()
        print(f"Architecture: {arch}")

        # .plt 섹션 주소
        plt = elf.get_section_by_name('.plt')
        got_plt = elf.get_section_by_name('.got.plt') or \
                  elf.get_section_by_name('.got')

        # 동적 심볼 테이블
        dynsym = elf.get_section_by_name('.dynsym')
        if not isinstance(dynsym, SymbolTableSection):
            print("No .dynsym found"); return

        # 재배치 섹션 (.rela.plt 또는 .rel.plt)
        rela_plt = elf.get_section_by_name('.rela.plt') or \
                   elf.get_section_by_name('.rel.plt')
        if not isinstance(rela_plt, RelocationSection):
            print("No .rela.plt found"); return

        print(f"\n{'Function':<30} {'GOT address':<18} {'PLT index'}")
        print(f"{'-'*30} {'-'*18} {'-'*10}")

        for i, reloc in enumerate(rela_plt.iter_relocations()):
            sym_idx = reloc['r_info_sym']
            sym = dynsym.get_symbol(sym_idx)
            name = sym.name if sym else f"<unknown:{sym_idx}>"
            got_addr = reloc['r_offset']
            plt_addr = plt['sh_addr'] + 0x10 * (i + 1) if plt else 0
            print(f"{name:<30} 0x{got_addr:<16x}  {i} (PLT@0x{plt_addr:x})")

if __name__ == '__main__':
    if len(sys.argv) < 2:
        print(f"Usage: {sys.argv[0]} <elf-binary>")
        sys.exit(1)
    analyze_plt_got(sys.argv[1])
```

```bash
$ python3 analyze_plt_got.py /bin/ls
Architecture: x64
Function                       GOT address        PLT index
------------------------------ ------------------ ----------
__cxa_atexit                   0x601018           0 (PLT@0x400480)
getenv                         0x601020           1 (PLT@0x400490)
printf                         0x601028           2 (PLT@0x4004a0)
...
```

---

## RELRO와 보안 강화

PLT/GOT는 보안 취약점의 대상이 되기도 한다. GOT Overwrite 공격은 GOT 항목을 덮어써 임의 코드를 실행한다.

**RELRO(RELocation Read-Only)**:
- **Partial RELRO** (기본값): `.got`는 쓰기 가능, `.got.plt`만 로드 직후 읽기 전용으로 전환
- **Full RELRO**: 로드 시 모든 심볼을 즉시 해결(eager binding)하고 `.got.plt`까지 읽기 전용

```bash
gcc -Wl,-z,relro,-z,now -o secure_prog prog.c   # Full RELRO
checksec --file=secure_prog   # RELRO: Full
```

Full RELRO는 프로그램 시작 시간이 약간 증가하지만, GOT Overwrite 공격을 완전히 방어한다.

---

## 주의사항과 팁

### 1. 심볼 가시성 제어
모든 심볼이 외부에 노출되면 공유 라이브러리 간 충돌과 성능 저하가 발생한다. `__attribute__((visibility("hidden")))`이나 링커 버전 스크립트로 필요한 심볼만 공개한다.

```c
__attribute__((visibility("default")))  // 외부 공개 (기본값)
__attribute__((visibility("hidden")))   // 같은 .so 내에서만 사용
```

### 2. RPATH vs RUNPATH
동적 링커가 `.so`를 찾는 순서: `LD_PRELOAD` → `RPATH` → `LD_LIBRARY_PATH` → `RUNPATH` → `/etc/ld.so.cache` → 기본 경로. RPATH는 보안상 RUNPATH로 대체 추세다.

### 3. `objdump`로 PLT/GOT 직접 조사

```bash
# PLT 디스어셈블
objdump -d -j .plt ./my_binary

# GOT 내용 확인
objdump -s -j .got.plt ./my_binary

# 동적 의존성 확인
ldd ./my_binary

# 재배치 엔트리 출력
readelf -r ./my_binary
```

### 4. 공유 라이브러리 버전 관리
`.so` 파일명 관례: `libfoo.so.1.2.3` → `libfoo.so.1` (soname) → `libfoo.so` (링크 타임 이름). `ldconfig`가 soname 심볼릭 링크를 관리한다.

---

## 결론

링커와 로더는 소프트웨어 시스템의 가장 근본적인 "접착제"다. ELF 형식의 섹션 구조, 심볼 해결, 재배치 과정을 이해하면 `undefined reference` 오류, 충돌하는 심볼, 성능 저하를 유발하는 과도한 동적 의존성 문제를 체계적으로 진단할 수 있다. GOT와 PLT의 지연 바인딩 메커니즘은 공유 라이브러리 생태계의 핵심이지만, RELRO와 같은 보안 기법과 반드시 함께 이해해야 한다.

---

## 참고 자료

- [System V AMD64 ABI 명세 — refspecs.linuxfoundation.org](https://refspecs.linuxfoundation.org/elf/x86_64-abi-0.99.pdf)
- [Oracle Solaris Linker and Libraries Guide — docs.oracle.com](https://docs.oracle.com/cd/E19253-01/817-1984/)
- [How to execute an object file: Part 3 (PLT/GOT 심화) — Cloudflare Blog](https://blog.cloudflare.com/how-to-execute-an-object-file-part-3/)
- [Linkers and Loaders (Book) — John R. Levine](https://linker.iecc.com/)
