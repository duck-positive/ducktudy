---
layout: post
title: "FUSE(Filesystem in Userspace) 심화: 사용자 공간에서 커스텀 파일 시스템 구현하기"
date: 2026-12-01
categories: [cs, computer-science]
tags: [fuse, filesystem, linux, kernel, vfs, libfuse, userspace, storage]
---

## FUSE란 무엇인가?

FUSE(Filesystem in Userspace)는 비특권 사용자(non-root)가 커널 코드를 수정하지 않고 커스텀 파일 시스템을 구현할 수 있도록 하는 Linux 커널 메커니즘입니다. 2001년 오리지널 구현이 등장했으며, 2005년 Linux 커널 2.6.14에 메인라인으로 병합되었습니다.

FUSE를 사용하면 다음과 같은 것을 파일 시스템으로 마운트할 수 있습니다:
- **SSHFS**: 원격 SSH 서버를 로컬 디렉토리처럼 마운트
- **S3FS**: AWS S3 버킷을 파일 시스템으로 마운트
- **EncFS**: 암호화 파일 시스템
- **MergerFS**: 여러 디렉토리를 하나로 합치는 union 파일 시스템
- **Gitfs**: Git 저장소를 파일 시스템으로 마운트

## 왜 FUSE가 필요한가?

### 커널 모듈 개발의 어려움

전통적인 파일 시스템(ext4, XFS, Btrfs)은 커널 모듈로 구현됩니다. 커널 코드는 버그 하나가 시스템 전체를 다운시킬 수 있고(커널 패닉), 개발과 디버깅이 복잡합니다. FUSE는 이 위험을 사용자 공간으로 격리합니다.

### 빠른 프로토타이핑

Python, Go, Rust 등 고수준 언어로 파일 시스템 로직을 구현할 수 있어, 개발 속도가 훨씬 빠릅니다.

### 사용 사례

| 사용 사례 | 예시 |
|-----------|------|
| 클라우드 스토리지 연동 | S3FS, GCS FUSE |
| 가상 파일 시스템 | /proc, /sys 유사 커스텀 뷰 |
| 암호화 | EncFS, GoCryptFS |
| 버전 관리 | Gitfs |
| 네트워크 파일 시스템 | SSHFS, Ceph FUSE |

## FUSE 아키텍처 — 내부 동작 원리

FUSE는 세 계층으로 구성됩니다:

```
┌─────────────────────────────────────────┐
│          User Application               │
│   open("/mnt/myfuse/file.txt", ...)     │
└───────────────────┬─────────────────────┘
                    │ 시스템 콜
                    ▼
┌─────────────────────────────────────────┐
│          Linux Kernel (VFS Layer)        │
│   vfs_open() → fuse_open()              │
└───────────────────┬─────────────────────┘
                    │ /dev/fuse 를 통한 큐
                    ▼
┌─────────────────────────────────────────┐
│         FUSE Kernel Module               │
│   5개 큐: background, pending,           │
│          processing, forget, interrupt   │
│   요청 직렬화(serialize)                 │
└───────────────────┬─────────────────────┘
                    │ read/write /dev/fuse
                    ▼
┌─────────────────────────────────────────┐
│       User-space FUSE Daemon             │
│   libfuse + fuse_operations 콜백         │
│   실제 파일 시스템 로직 실행              │
└─────────────────────────────────────────┘
```

**요청 처리 흐름:**

1. 사용자 프로그램이 `open("/mnt/myfuse/hello.txt")` 시스템 콜 호출
2. VFS가 마운트 포인트를 확인하고 FUSE 커널 모듈로 디스패치
3. FUSE 커널 모듈이 요청을 직렬화하여 `/dev/fuse` 큐에 삽입
4. 사용자 공간 FUSE 데몬이 `read(/dev/fuse)`로 요청을 꺼냄
5. 데몬이 `fuse_operations.open` 콜백을 실행하여 결과를 계산
6. 데몬이 `write(/dev/fuse)`로 응답을 커널에 반환
7. 커널이 원래 시스템 콜에 결과를 반환

이 과정에서 **커널-사용자 공간 컨텍스트 스위치**가 최소 2번(요청 꺼내기, 응답 반환) 발생합니다. 이것이 FUSE의 주요 오버헤드입니다.

### FUSE 커널 모듈의 5개 큐

```
background queue  - 비동기 요청 (writeback, readahead)
pending queue     - 처리 대기 중인 동기 요청
processing queue  - 데몬이 가져간 요청
forget queue      - inode 참조 해제 요청 (배치 처리)
interrupt queue   - 중단된 요청
```

## 실제 구현 예제

### 예제 1: 메모리 파일 시스템 (Python + pyfuse3)

Python의 `pyfuse3` 라이브러리를 사용해 모든 파일을 메모리에 저장하는 간단한 파일 시스템을 구현합니다.

```python
#!/usr/bin/env python3
"""
메모리 파일 시스템 구현 (pyfuse3 사용)
설치: pip install pyfuse3
사용: python memfs.py /mnt/memfs
"""
import pyfuse3
import pyfuse3_asyncio
import asyncio
import os
import stat
import errno
import time
from dataclasses import dataclass, field
from typing import Optional

pyfuse3_asyncio.enable()

ROOT_INODE = pyfuse3.ROOT_INODE

@dataclass
class INode:
    mode: int
    uid: int
    gid: int
    size: int = 0
    atime_ns: int = field(default_factory=lambda: time.time_ns())
    mtime_ns: int = field(default_factory=lambda: time.time_ns())
    ctime_ns: int = field(default_factory=lambda: time.time_ns())
    data: bytes = b""          # 파일 내용
    children: dict = field(default_factory=dict)  # 디렉토리 항목 {name: inode_id}
    link_count: int = 1

class MemoryFS(pyfuse3.Operations):

    def __init__(self):
        super().__init__()
        self._inodes: dict[int, INode] = {}
        self._next_inode = ROOT_INODE + 1

        # 루트 디렉토리 inode 생성
        root = INode(
            mode=stat.S_IFDIR | 0o755,
            uid=os.getuid(), gid=os.getgid(),
            link_count=2
        )
        self._inodes[ROOT_INODE] = root

    def _new_inode(self, mode: int) -> int:
        inode_id = self._next_inode
        self._next_inode += 1
        self._inodes[inode_id] = INode(
            mode=mode, uid=os.getuid(), gid=os.getgid()
        )
        return inode_id

    def _inode_to_attrs(self, inode_id: int) -> pyfuse3.EntryAttributes:
        node = self._inodes[inode_id]
        attrs = pyfuse3.EntryAttributes()
        attrs.st_ino    = inode_id
        attrs.st_mode   = node.mode
        attrs.st_nlink  = node.link_count
        attrs.st_uid    = node.uid
        attrs.st_gid    = node.gid
        attrs.st_size   = len(node.data) if stat.S_ISREG(node.mode) else 4096
        attrs.st_atime_ns = node.atime_ns
        attrs.st_mtime_ns = node.mtime_ns
        attrs.st_ctime_ns = node.ctime_ns
        return attrs

    async def getattr(self, inode: int, ctx=None):
        if inode not in self._inodes:
            raise pyfuse3.FUSEError(errno.ENOENT)
        return self._inode_to_attrs(inode)

    async def lookup(self, parent_inode: int, name: bytes, ctx=None):
        name_str = name.decode()
        parent = self._inodes.get(parent_inode)
        if not parent or name_str not in parent.children:
            raise pyfuse3.FUSEError(errno.ENOENT)
        child_id = parent.children[name_str]
        entry = pyfuse3.EntryAttributes()
        entry.st_ino = child_id
        # ... (실제로는 _inode_to_attrs 사용)
        return self._inode_to_attrs(child_id)

    async def readdir(self, inode: int, start_id: int, token):
        node = self._inodes.get(inode)
        if not node or not stat.S_ISDIR(node.mode):
            raise pyfuse3.FUSEError(errno.ENOTDIR)

        entries = [(".", inode), ("..", inode)] + \
                  [(name, cid) for name, cid in node.children.items()]

        for idx, (name, child_id) in enumerate(entries):
            if idx < start_id:
                continue
            attrs = self._inode_to_attrs(child_id)
            if not pyfuse3.readdir_reply(token, name.encode(), attrs, idx + 1):
                break

    async def mkdir(self, parent_inode: int, name: bytes, mode: int, ctx):
        name_str = name.decode()
        parent = self._inodes[parent_inode]
        if name_str in parent.children:
            raise pyfuse3.FUSEError(errno.EEXIST)

        new_id = self._new_inode(stat.S_IFDIR | (mode & 0o777))
        self._inodes[new_id].link_count = 2
        parent.children[name_str] = new_id
        parent.link_count += 1

        return self._inode_to_attrs(new_id)

    async def create(self, parent_inode: int, name: bytes, mode: int, flags: int, ctx):
        name_str = name.decode()
        parent = self._inodes[parent_inode]
        if name_str in parent.children:
            raise pyfuse3.FUSEError(errno.EEXIST)

        new_id = self._new_inode(stat.S_IFREG | (mode & 0o777))
        parent.children[name_str] = new_id
        fi = pyfuse3.FileInfo(fh=new_id)
        return (fi, self._inode_to_attrs(new_id))

    async def read(self, fh: int, off: int, size: int):
        node = self._inodes.get(fh)
        if not node:
            raise pyfuse3.FUSEError(errno.EBADF)
        return node.data[off:off + size]

    async def write(self, fh: int, off: int, buf: bytes):
        node = self._inodes.get(fh)
        if not node:
            raise pyfuse3.FUSEError(errno.EBADF)
        data = bytearray(node.data)
        end = off + len(buf)
        if end > len(data):
            data.extend(b'\x00' * (end - len(data)))
        data[off:end] = buf
        node.data = bytes(data)
        node.mtime_ns = time.time_ns()
        return len(buf)

    async def unlink(self, parent_inode: int, name: bytes, ctx):
        name_str = name.decode()
        parent = self._inodes[parent_inode]
        if name_str not in parent.children:
            raise pyfuse3.FUSEError(errno.ENOENT)
        child_id = parent.children.pop(name_str)
        self._inodes[child_id].link_count -= 1
        if self._inodes[child_id].link_count == 0:
            del self._inodes[child_id]

def main():
    import sys
    if len(sys.argv) != 2:
        print(f"사용법: {sys.argv[0]} <마운트포인트>")
        sys.exit(1)

    mountpoint = sys.argv[1]
    os.makedirs(mountpoint, exist_ok=True)

    fuse_options = set(pyfuse3.default_options)
    fuse_options.add("fsname=memoryfs")

    fs = MemoryFS()
    pyfuse3.init(fs, mountpoint, fuse_options)

    try:
        asyncio.run(pyfuse3.main())
    finally:
        pyfuse3.close(unmount=True)

if __name__ == "__main__":
    main()
```

테스트:
```bash
pip install pyfuse3
mkdir /tmp/memfs
python memfs.py /tmp/memfs &

# 파일 시스템 테스트
echo "Hello FUSE!" > /tmp/memfs/hello.txt
cat /tmp/memfs/hello.txt
ls -la /tmp/memfs/

# 언마운트
fusermount -u /tmp/memfs
```

### 예제 2: 고성능 FUSE 구현 (C + libfuse)

Python은 편리하지만 성능이 중요한 경우 C + libfuse를 직접 사용합니다. 아래는 단일 파일을 노출하는 최소 구현입니다.

```c
/*
 * 단일 읽기 전용 파일을 노출하는 최소 FUSE 파일 시스템 (C)
 * 빌드: gcc -o hello_fuse hello_fuse.c $(pkg-config fuse3 --cflags --libs)
 * 사용: ./hello_fuse <마운트포인트>
 */
#define FUSE_USE_VERSION 35
#include <fuse3/fuse.h>
#include <stdio.h>
#include <string.h>
#include <errno.h>
#include <stddef.h>
#include <assert.h>

static const char *hello_path = "/hello.txt";
static const char *hello_content = "Hello from FUSE!\n컨텐츠는 메모리에서 제공됩니다.\n";

static int hello_getattr(const char *path, struct stat *stbuf,
                         struct fuse_file_info *fi)
{
    memset(stbuf, 0, sizeof(*stbuf));

    if (strcmp(path, "/") == 0) {
        stbuf->st_mode  = S_IFDIR | 0755;
        stbuf->st_nlink = 2;
        return 0;
    }
    if (strcmp(path, hello_path) == 0) {
        stbuf->st_mode  = S_IFREG | 0444;  /* 읽기 전용 */
        stbuf->st_nlink = 1;
        stbuf->st_size  = strlen(hello_content);
        return 0;
    }
    return -ENOENT;
}

static int hello_readdir(const char *path, void *buf, fuse_fill_dir_t filler,
                         off_t offset, struct fuse_file_info *fi,
                         enum fuse_readdir_flags flags)
{
    if (strcmp(path, "/") != 0)
        return -ENOENT;

    filler(buf, ".",        NULL, 0, 0);
    filler(buf, "..",       NULL, 0, 0);
    filler(buf, "hello.txt", NULL, 0, 0);
    return 0;
}

static int hello_open(const char *path, struct fuse_file_info *fi)
{
    if (strcmp(path, hello_path) != 0)
        return -ENOENT;
    if ((fi->flags & O_ACCMODE) != O_RDONLY)
        return -EACCES;  /* 쓰기 접근 거부 */
    return 0;
}

static int hello_read(const char *path, char *buf, size_t size,
                      off_t offset, struct fuse_file_info *fi)
{
    if (strcmp(path, hello_path) != 0)
        return -ENOENT;

    size_t content_len = strlen(hello_content);
    if (offset >= (off_t)content_len)
        return 0;  /* EOF */

    if (offset + size > content_len)
        size = content_len - offset;

    memcpy(buf, hello_content + offset, size);
    return size;
}

/* fuse_operations 구조체: VFS 콜백 등록 */
static const struct fuse_operations hello_ops = {
    .getattr  = hello_getattr,
    .readdir  = hello_readdir,
    .open     = hello_open,
    .read     = hello_read,
};

int main(int argc, char *argv[])
{
    return fuse_main(argc, argv, &hello_ops, NULL);
}
```

**빌드 및 테스트:**
```bash
# 빌드
gcc -o hello_fuse hello_fuse.c $(pkg-config fuse3 --cflags --libs)

# 마운트 (포그라운드 실행, 디버그 출력)
mkdir /tmp/myfuse
./hello_fuse -f /tmp/myfuse &

# 테스트
ls /tmp/myfuse          # hello.txt 파일 확인
cat /tmp/myfuse/hello.txt

# 언마운트
fusermount3 -u /tmp/myfuse
```

## libfuse의 멀티스레드 모드와 성능

libfuse는 기본적으로 멀티스레드로 요청을 처리합니다. 단일 스레드 모드(`-s` 옵션)는 경쟁 조건을 걱정하지 않아도 되지만 성능이 낮습니다.

**성능 최적화 옵션:**

```bash
# 대용량 읽기를 위한 옵션
./myfs /mnt/point -o max_read=131072 -o max_write=131072

# splice를 활용한 zero-copy (커널 4.x+)
./myfs /mnt/point -o splice_read -o splice_write -o splice_move

# 비동기 읽기 허용 (readahead 지원)
./myfs /mnt/point -o async_read
```

**RFUSE (2024년 연구)**: USENIX FAST '24에서 발표된 RFUSE는 커널-사용자 공간 통신에 링 버퍼(ring buffer)를 사용해 기존 FUSE의 컨텍스트 스위치 오버헤드를 대폭 줄였습니다. 고성능 NVMe SSD와 함께 사용 시 커널 파일 시스템에 준하는 처리량을 달성했습니다.

## FUSE의 주요 성능 특성

```
일반적인 I/O 경로 비교:

Kernel FS:
  syscall → VFS → 파일시스템 → 블록 드라이버
  컨텍스트 스위치: 1회

FUSE:
  syscall → VFS → FUSE 모듈 → /dev/fuse → 사용자 데몬
           → /dev/fuse → FUSE 모듈 → VFS → 반환
  컨텍스트 스위치: 최소 2회 (요청 + 응답)
  메모리 복사: 최소 2회 (커널↔사용자)
```

이 오버헤드 때문에 FUSE는 대량의 소용량 I/O 작업에서 커널 파일 시스템보다 2~10배 느릴 수 있습니다. 대용량 순차 I/O에서는 그 차이가 줄어듭니다.

## 주의사항과 팁

**1. FUSE 데몬 충돌 처리**  
FUSE 데몬이 충돌하면 마운트 포인트가 `Transport endpoint is not connected` 오류로 접근 불가 상태가 됩니다. `fusermount -u` 또는 `umount -l`(lazy unmount)로 정리해야 합니다.

**2. 데드락 주의**  
FUSE 데몬이 자신의 마운트 포인트 아래 파일에 접근하면 데드락이 발생합니다. 로그 파일 등을 마운트 포인트 외부에 두세요.

**3. `allow_other` 옵션**  
기본적으로 마운트한 사용자만 FUSE 파일 시스템에 접근할 수 있습니다. `/etc/fuse.conf`에 `user_allow_other`를 설정하고 `-o allow_other` 옵션을 사용하면 다른 사용자도 접근할 수 있습니다.

**4. `writeback_cache` 활용**  
소용량 쓰기 성능을 개선하려면 `-o writeback_cache` 옵션을 활성화하세요. 커널이 쓰기를 버퍼링한 후 일괄 전송합니다.

**5. FUSE vs 커널 모듈 선택 기준**
- 프로토타이핑, 클라우드 연동, 보안 샌드박싱 → FUSE
- 최고 성능이 요구되는 프로덕션 스토리지 → 커널 파일 시스템
- 중간 성능과 유연성 → RFUSE 또는 io_uring 기반 최적화 FUSE

## 참고 자료
- [libfuse GitHub Repository](https://github.com/libfuse/libfuse)
- [FUSE - Linux Kernel Documentation](https://www.kernel.org/doc/html/latest/filesystems/fuse.html)
- [RFUSE: Modernizing FUSE - USENIX FAST 2024](https://www.usenix.org/conference/fast24/presentation/cho)
- [Filesystem in Userspace - Wikipedia](https://en.wikipedia.org/wiki/Filesystem_in_Userspace)
