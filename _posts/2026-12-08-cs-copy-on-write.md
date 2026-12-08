---
layout: post
title: "Copy-on-Write(CoW) 완전 정복: 운영체제 메모리 관리부터 함수형 자료구조까지"
date: 2026-12-08
categories: [cs, computer-science]
tags: [copy-on-write, cow, memory-management, fork, linux-kernel, persistent-data-structure, immutable]
---

Linux에서 `fork()` 시스템 콜을 호출하면 부모 프로세스의 메모리 전체를 복사한다고 알려져 있지만, 실제로는 그렇지 않다. 수백 MB의 메모리를 즉시 복사하는 대신 커널은 같은 물리 메모리 페이지를 공유하고, 어느 쪽이 쓰기를 시도할 때만 그 페이지를 복사한다. 이것이 **Copy-on-Write(CoW)** 이다. 운영체제 최적화에서 출발한 이 개념은 오늘날 함수형 프로그래밍, 영속 자료구조, Git 내부 구조에 이르기까지 소프트웨어 전반에 광범위하게 쓰인다.

## Copy-on-Write란 무엇인가

CoW는 자원 공유 최적화 기법이다. 여러 소비자가 같은 자원을 읽기만 할 때는 공유 포인터를 사용하고, 어느 쪽이 수정을 시도하는 순간 그 소비자만을 위한 별도 복사본을 만든다. 핵심 아이디어는 다음과 같다:

- **쓰기가 발생하기 전까지는 복사하지 않는다.**
- **읽기 전용이면 항상 공유한다.**
- **복사는 반드시 쓰기 시도 직전에 이루어진다.**

이를 통해 메모리와 시간을 절약하면서도, 각 소비자에게는 독립적인 복사본을 가진 것처럼 보이는 추상화를 제공한다.

## 왜 CoW가 필요한가

### fork()의 비효율 문제

초기 Unix에서 `fork()`는 부모 프로세스의 모든 메모리를 물리적으로 복사했다. 1MB 메모리를 쓰는 프로세스를 fork하면 즉시 2MB가 필요했고, fork 직후 `exec()`를 호출하면 (Unix 쉘의 일반적인 패턴) 복사한 메모리 대부분이 즉시 버려졌다.

CoW를 사용하면:
- fork 시 페이지 테이블 복사만 이루어진다 (매우 빠름).
- 부모와 자식은 같은 물리 페이지를 가리키되, 읽기 전용으로 마킹된다.
- 어느 쪽이 쓰기를 시도하면 페이지 폴트(page fault)가 발생하고, 그때 해당 페이지만 복사한다.

이는 `fork()` + `exec()` 패턴을 대폭 가속한다.

### 불변 자료구조와 함수형 프로그래밍

Clojure, Haskell, Scala 등 함수형 언어에서 모든 자료구조는 불변(immutable)이다. `map.put(key, value)`는 기존 맵을 수정하는 대신 새 맵을 반환한다. 하지만 1,000만 개의 항목이 있는 맵에서 하나를 변경할 때마다 전체를 복사한다면 O(n) 메모리가 필요할 것이다.

CoW와 구조적 공유(Structural Sharing)를 결합한 **영속 자료구조(Persistent Data Structure)** 는 이 문제를 O(log n) 공간으로 해결한다.

## Linux 커널에서의 CoW 메커니즘

### 페이지 테이블 수준의 CoW

```
fork() 이후 메모리 레이아웃:

부모 프로세스                    자식 프로세스
+------------------+            +------------------+
| 가상 주소 공간   |            | 가상 주소 공간   |
| VMA: 0x1000      |            | VMA: 0x1000      |
|   pte: 물리 P1   |--\     /---| pte: 물리 P1     |
|   flags: RO      |   \   /   |   flags: RO      |
+------------------+    \ /    +------------------+
                          V
                    +----------+
                    | 물리 페이지 P1 |
                    | ref_count=2  |
                    +----------+

자식이 0x1000에 쓰기 시도 → 페이지 폴트 발생
                    ↓
+------------------+            +------------------+
| 가상 주소 공간   |            | 가상 주소 공간   |
| VMA: 0x1000      |            | VMA: 0x1000      |
|   pte: 물리 P1   |            |   pte: 물리 P2   |  ← 새 페이지
|   flags: RW      |            |   flags: RW      |
+------------------+            +------------------+
        |                               |
   +----+----+                    +-----+----+
   | 물리 P1 |                    | 물리 P2  |
   | ref=1  |                    | ref=1   |
   +---------+                    +---------+
```

### C에서 CoW 동작 확인

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/mman.h>
#include <string.h>

#define PAGE_SIZE 4096
#define NUM_PAGES 1000

static void print_memory_usage(const char *label) {
    FILE *f = fopen("/proc/self/status", "r");
    char line[256];
    while (fgets(line, sizeof(line), f)) {
        if (strncmp(line, "VmRSS:", 6) == 0 ||
            strncmp(line, "VmPSS:", 6) == 0) {
            printf("[%s] %s", label, line);
        }
    }
    fclose(f);
}

int main(void) {
    // 큰 메모리 영역 할당 및 초기화
    char *data = mmap(NULL, PAGE_SIZE * NUM_PAGES,
                      PROT_READ | PROT_WRITE,
                      MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (data == MAP_FAILED) {
        perror("mmap");
        return 1;
    }

    // 페이지 초기화 (물리 메모리 할당 강제)
    memset(data, 'A', PAGE_SIZE * NUM_PAGES);
    printf("=== Before fork ===\n");
    print_memory_usage("parent");

    pid_t pid = fork();

    if (pid == 0) {
        // 자식 프로세스: fork 직후 메모리 사용량 확인
        printf("\n=== Child: after fork (before write) ===\n");
        print_memory_usage("child");

        // 첫 번째 페이지만 수정 → 해당 페이지만 CoW 발생
        data[0] = 'B';
        printf("\n=== Child: after writing ONE page ===\n");
        print_memory_usage("child");

        // 절반 수정
        memset(data, 'C', PAGE_SIZE * (NUM_PAGES / 2));
        printf("\n=== Child: after writing HALF pages ===\n");
        print_memory_usage("child");

        munmap(data, PAGE_SIZE * NUM_PAGES);
        exit(0);
    } else {
        // 부모 프로세스: 자식이 쓰는 동안 부모 메모리 변화 없음
        int status;
        waitpid(pid, &status, 0);
        printf("\n=== Parent: after child exit ===\n");
        print_memory_usage("parent");
        munmap(data, PAGE_SIZE * NUM_PAGES);
    }

    return 0;
}
```

이 프로그램을 실행하면 fork 직후 자식의 `VmRSS`가 부모와 거의 동일하게 보이지만, `VmPSS` (Proportional Set Size, CoW 공유 비율을 반영)는 훨씬 작다는 것을 확인할 수 있다.

### Dirty COW(CVE-2016-5195) 취약점

CoW 메커니즘의 경쟁 조건(race condition)을 악용한 유명한 커널 취약점이다. 읽기 전용 메모리 맵에 대한 CoW 처리 중 임시로 쓰기 권한이 생기는 순간을 노려 임의의 파일을 root 권한으로 덮어쓸 수 있었다. 2016년 발견되어 10년 이상 존재했던 버그로, CoW의 복잡성을 단적으로 보여준다.

## 함수형 자료구조에서의 CoW: 영속 트라이

다음은 Path Copying을 사용한 영속 이진 검색 트리의 Python 구현이다. 각 `insert` 작업은 새 루트를 반환하며, 변경된 경로의 노드만 복사하고 나머지는 공유한다.

```python
from __future__ import annotations
from dataclasses import dataclass
from typing import Optional, Any

@dataclass(frozen=True)  # 불변 노드: CoW 보장
class BSTNode:
    key: int
    value: Any
    left: Optional['BSTNode'] = None
    right: Optional['BSTNode'] = None

class PersistentBST:
    """
    영속 이진 검색 트리.
    모든 연산은 새 루트를 반환하며 이전 버전을 보존한다.
    구조적 공유를 통해 O(log n) 공간만 추가 소비한다.
    """
    
    def __init__(self, root: Optional[BSTNode] = None):
        self.root = root

    def insert(self, key: int, value: Any) -> 'PersistentBST':
        new_root = self._insert(self.root, key, value)
        return PersistentBST(new_root)

    def _insert(self, node: Optional[BSTNode], key: int, value: Any) -> BSTNode:
        if node is None:
            return BSTNode(key=key, value=value)
        
        if key < node.key:
            # 왼쪽 하위 트리만 새 노드로 교체 (경로 복사)
            new_left = self._insert(node.left, key, value)
            # dataclass(frozen=True)이므로 새 노드 생성 (기존 노드는 그대로)
            return BSTNode(
                key=node.key,
                value=node.value,
                left=new_left,
                right=node.right  # 오른쪽은 공유됨 (복사 없음)
            )
        elif key > node.key:
            new_right = self._insert(node.right, key, value)
            return BSTNode(
                key=node.key,
                value=node.value,
                left=node.left,   # 왼쪽은 공유됨
                right=new_right
            )
        else:
            # 키 동일: 값만 업데이트한 새 노드
            return BSTNode(
                key=key,
                value=value,
                left=node.left,
                right=node.right
            )

    def get(self, key: int) -> Optional[Any]:
        node = self.root
        while node:
            if key == node.key:
                return node.value
            node = node.left if key < node.key else node.right
        return None

    def to_sorted_list(self) -> list:
        result = []
        def inorder(node):
            if node:
                inorder(node.left)
                result.append((node.key, node.value))
                inorder(node.right)
        inorder(self.root)
        return result


# CoW 버전 관리 예시
if __name__ == "__main__":
    import sys
    
    t0 = PersistentBST()
    t1 = t0.insert(10, "ten")
    t2 = t1.insert(5, "five")
    t3 = t2.insert(15, "fifteen")
    t4 = t3.insert(7, "seven")
    
    # 모든 버전이 독립적으로 접근 가능
    print(f"t2: {t2.to_sorted_list()}")  # [(5, 'five'), (10, 'ten')]
    print(f"t4: {t4.to_sorted_list()}")  # [(5,'five'),(7,'seven'),(10,'ten'),(15,'fifteen')]
    
    # 구조적 공유 확인: t4의 오른쪽 하위 트리는 t3와 동일한 객체
    print(f"공유 확인: {t4.root.right is t3.root.right}")  # True
    
    # 메모리 효율: 4회 삽입 → 4개 경로만 복사 (O(log n) = 약 2개씩)
    nodes_in_t4 = sum(1 for _ in t4.to_sorted_list())
    print(f"총 노드 수: {nodes_in_t4}")
```

## Git의 CoW 활용

Git의 내부 객체 모델도 CoW 개념을 사용한다:

- 모든 파일 내용은 불변 `blob` 객체로 저장된다.
- 디렉토리 구조는 불변 `tree` 객체로 표현된다.
- 커밋은 `tree`를 가리키는 불변 `commit` 객체이다.

파일 하나를 수정하면 해당 파일의 `blob`과 그것을 포함하는 `tree` 객체들만 새로 생성되며, 나머지 모든 객체는 그대로 공유된다. 이는 순수한 경로 복사(Path Copying) CoW이다.

## 프로그래밍 언어의 CoW 최적화

### Python의 문자열

Python에서 문자열은 불변이기 때문에, 같은 리터럴 문자열은 인터닝(interning)을 통해 같은 객체를 가리킨다:

```python
a = "hello"
b = "hello"
print(a is b)  # True (동일 객체 공유)

# 수정 시 새 객체 생성
c = a + " world"
print(a is c)  # False
```

### Rust의 Clone-on-Write (`Cow<'_, T>`)

Rust 표준 라이브러리의 `Cow<'_, T>` 타입은 명시적인 CoW를 제공한다:

```rust
use std::borrow::Cow;

fn process_name(name: &str) -> Cow<str> {
    if name.contains(' ') {
        // 수정이 필요한 경우에만 String으로 변환 (소유권 획득)
        Cow::Owned(name.replace(' ', "_"))
    } else {
        // 수정 불필요 → 빌림으로 공유 (할당 없음)
        Cow::Borrowed(name)
    }
}

fn main() {
    let name1 = "hello_world";
    let name2 = "hello world";
    
    let r1 = process_name(name1);
    let r2 = process_name(name2);
    
    // r1은 Borrowed (원본 슬라이스 공유, 할당 없음)
    // r2는 Owned (새 String 할당)
    println!("{} {}", r1, r2);
}
```

## 주의사항과 팁

**페이지 폴트 비용**
CoW는 쓰기 첫 발생 시 페이지 폴트 오버헤드를 발생시킨다. 쓰기 집약적 워크로드에서는 오히려 성능이 떨어질 수 있다. Redis 같은 시스템은 `fork()` + CoW로 RDB 스냅샷을 만들지만, 이 기간 동안 메모리 쓰기 패턴이 많다면 메모리 사용량이 급격히 늘어날 수 있다.

**스레드 안전성**
참조 카운트 기반 CoW를 멀티스레드 환경에서 사용할 때는 카운터 증감을 원자적(atomic)으로 처리해야 한다. `std::shared_ptr`의 참조 카운트는 thread-safe하지만, 가리키는 객체 자체는 아니다.

**CoW와 NUMA**
NUMA(Non-Uniform Memory Access) 아키텍처에서 CoW로 복사된 페이지는 최초 접근 노드에 할당된다. fork() 후 자식이 다른 NUMA 노드에서 실행되면 메모리 접근 지연이 증가할 수 있다.

**madvise(MADV_WIPEONFORK)**
Linux 4.14+에서 제공하는 `madvise(MADV_WIPEONFORK)` 플래그를 사용하면 fork() 시 해당 메모리 영역을 자식 프로세스에서 0으로 초기화한다. 비밀 키 같은 보안 데이터가 자식으로 누출되는 것을 방지한다.

## 참고 자료

- [Copy-on-write - Wikipedia](https://en.wikipedia.org/wiki/Copy-on-write)
- [Linux Kernel Documentation: Page Tables](https://docs.kernel.org/mm/page_tables.html)
- [Rust std::borrow::Cow documentation](https://doc.rust-lang.org/std/borrow/enum.Cow.html)
- [Persistent data structures - Wikipedia](https://en.wikipedia.org/wiki/Persistent_data_structure)
