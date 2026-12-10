---
layout: post
title: "WAL(쓰기 선행 로그) 완전 정복: PostgreSQL과 SQLite가 충돌 복구를 보장하는 방법"
date: 2026-12-10
categories: [cs, computer-science]
tags: [database, wal, write-ahead-logging, postgresql, sqlite, crash-recovery, acid, durability]
---

데이터베이스 시스템에서 "쓰기 선행 로그(Write-Ahead Logging, WAL)"는 가장 중요한 내부 메커니즘 중 하나입니다. 서버가 갑자기 꺼지거나 프로세스가 비정상 종료되더라도 데이터가 손실되지 않고 복구되는 마법 같은 일이 가능한 이유가 바로 WAL 덕분입니다. PostgreSQL, SQLite, MySQL InnoDB 등 주요 데이터베이스가 모두 WAL 또는 그 변형을 사용합니다.

## WAL이란 무엇인가?

WAL의 핵심 원칙은 단 하나입니다:

> **실제 데이터 파일을 수정하기 전에, 반드시 로그 파일에 먼저 기록한다.**

"쓰기 선행(Write-Ahead)"이라는 이름이 바로 여기서 왔습니다. 데이터 페이지가 디스크에 반영되기 전에, 해당 변경 사항을 설명하는 로그 레코드가 먼저 안전하게 저장되어야 합니다.

### WAL 이전의 세계: 섀도 페이지(Shadow Paging)

WAL이 등장하기 전에는 **섀도 페이지(Shadow Paging)** 방식을 많이 사용했습니다. 데이터를 수정할 때 원본 페이지는 그대로 두고 새 페이지(섀도)에 쓴 다음, 커밋 시점에 포인터를 바꾸는 방식입니다. 하지만 이 방식은:

- 디스크 조각화(fragmentation)가 심해짐
- 커밋할 때 여러 블록의 포인터를 원자적으로 바꾸기 어려움
- 가비지 컬렉션(이전 버전 정리)이 복잡

이런 단점 때문에 WAL이 사실상 표준이 되었습니다.

### WAL의 구조

WAL은 순차 쓰기(sequential write)로 이루어진 append-only 파일입니다. 각 로그 레코드(Log Record)는 보통 다음 정보를 포함합니다:

```
[ LSN | 트랜잭션 ID | 레코드 타입 | 이전 값(UNDO) | 이후 값(REDO) | 이전 LSN ]
```

- **LSN(Log Sequence Number)**: 로그에서의 위치를 단조 증가 번호로 나타냄
- **트랜잭션 ID**: 어느 트랜잭션이 발생시킨 변경인지
- **레코드 타입**: BEGIN, COMMIT, ABORT, UPDATE, INSERT, DELETE 등
- **이전 값(Before Image)**: UNDO 복구에 사용 (트랜잭션 롤백 시)
- **이후 값(After Image)**: REDO 복구에 사용 (충돌 후 재적용 시)
- **이전 LSN(PrevLSN)**: 같은 트랜잭션의 이전 로그 레코드를 연결하는 체인

## 왜 WAL이 필요한가?

### ACID의 D: 지속성(Durability) 보장

ACID 트랜잭션의 **D(Durability)**는 "커밋된 트랜잭션은 시스템 장애 후에도 반드시 살아남아야 한다"는 의미입니다. 현대 운영체제와 하드웨어에는 여러 단계의 버퍼가 있습니다:

```
애플리케이션
   → DB 버퍼 풀 (RAM)
     → OS 페이지 캐시 (RAM)
       → 디스크 쓰기 캐시 (HDD/SSD 내부 DRAM)
         → 플래터/플래시 셀 (실제 영속 저장)
```

전원이 꺼지거나 커널이 패닉하면, 중간 버퍼의 내용은 모두 사라집니다. WAL 로그를 디스크에 `fsync()`로 강제 플러시함으로써, 커밋 시점에 반드시 로그만큼은 살아남도록 보장합니다.

### 쓰기 성능 최적화

데이터 파일을 직접 수정하면 **랜덤 쓰기**가 발생합니다. 테이블 여기저기, 인덱스 B-트리 여기저기에 흩어진 위치를 갱신해야 하기 때문입니다. 반면 WAL은 항상 순차(sequential) 쓰기입니다. HDD에서는 헤드 이동이 없어 수십 배 빠르고, SSD에서도 순차 쓰기가 랜덤 쓰기보다 유리합니다.

### 체크포인트와 지연 플러시

WAL 덕분에 실제 데이터 파일(힙 파일, 인덱스 파일)의 변경은 즉시 디스크에 반영할 필요가 없습니다. 이 작업을 **체크포인트(Checkpoint)**라는 주기적 작업으로 미룰 수 있습니다:

```
커밋 → WAL 플러시 (즉시, fsync) → 응답
                        ↓
              [나중에 체크포인트]
                        ↓
             더티 페이지 → 데이터 파일 반영
```

체크포인트 이전 WAL은 복구에 더 이상 필요하지 않으므로 삭제(또는 아카이빙)할 수 있습니다.

## PostgreSQL의 WAL 구현

PostgreSQL의 WAL은 `pg_wal/` 디렉토리에 고정 크기(기본 16MB) 세그먼트 파일로 저장됩니다. 각 파일명은 `000000010000000000000001` 같은 24자리 16진수로, 타임라인 번호 + LSN 위치를 인코딩합니다.

### 복구 절차 (ARIES 알고리즘 기반)

PostgreSQL의 충돌 복구는 IBM 연구소의 **ARIES(Algorithm for Recovery and Isolation Exploiting Semantics)** 알고리즘을 따릅니다. 세 단계로 구성됩니다:

```
1. 분석(Analysis) 단계
   - 마지막 체크포인트부터 WAL 끝까지 스캔
   - 충돌 시점에 활성 트랜잭션과 더티 페이지 목록 파악

2. REDO 단계
   - 분석에서 찾은 더티 페이지의 가장 오래된 LSN부터
   - WAL 끝까지 모든 변경을 순서대로 재적용
   - 커밋/롤백 여부 불문하고 모두 재적용

3. UNDO 단계
   - REDO 후 커밋되지 않은 트랜잭션의 변경을
   - 역순으로 되돌림 (각 레코드의 PrevLSN 체인 사용)
```

### 실제 WAL 레코드 확인하기

```sql
-- PostgreSQL에서 WAL 레코드 디코딩 (pg_waldump 사용)
-- 터미널에서:
-- pg_waldump -p /var/lib/postgresql/data/pg_wal \
--            -s 0/1500000 -e 0/2000000

-- SQL로 현재 LSN 위치 확인
SELECT pg_current_wal_lsn();
-- 결과: 0/15EF028

-- 마지막 체크포인트 LSN 확인
SELECT checkpoint_lsn FROM pg_control_checkpoint();

-- WAL 플러시 위치 확인
SELECT pg_current_wal_flush_lsn();

-- INSERT 후 LSN 변화 관찰
CREATE TABLE wal_test (id serial, val text);
SELECT pg_current_wal_lsn() AS before_insert;
INSERT INTO wal_test VALUES (DEFAULT, 'hello WAL');
SELECT pg_current_wal_lsn() AS after_insert;
-- 두 번째 LSN이 더 큰 값 → 로그가 기록됨을 확인
```

### WAL 레벨과 복제

PostgreSQL은 WAL 레벨을 세 단계로 조정할 수 있습니다:

```sql
-- postgresql.conf 설정
-- wal_level = minimal   -- 최소 (복구만 가능)
-- wal_level = replica   -- 기본값 (스트리밍 복제 지원)
-- wal_level = logical   -- 논리적 복제·CDC 지원

-- 현재 설정 확인
SHOW wal_level;

-- WAL 관련 주요 파라미터
SHOW wal_buffers;           -- WAL 버퍼 크기 (기본 64KB~16MB)
SHOW wal_writer_delay;      -- WAL 라이터 주기 (기본 200ms)
SHOW synchronous_commit;    -- 동기 커밋 여부 (off로 하면 성능↑, 내구성↓)
SHOW checkpoint_completion_target;  -- 체크포인트 완료 목표 비율
```

## SQLite의 WAL 모드

SQLite는 2010년에 기존 **롤백 저널(Rollback Journal)** 방식을 보완하는 **WAL 모드**를 추가했습니다.

### 롤백 저널 vs WAL 모드

```
롤백 저널 (기본):
  수정 전 → 원본 데이터 페이지를 .db-journal에 복사
  수정 → .db 파일에 직접 수정
  커밋 → 저널 삭제
  충돌 복구 → 저널에서 원본 복원

WAL 모드:
  수정 전 → 아무것도 하지 않음
  수정 → 변경 내용을 -wal 파일에 추가
  커밋 → WAL 파일의 커밋 프레임 기록
  읽기 → WAL 먼저 확인, 없으면 메인 DB에서 읽음
  체크포인트 → WAL 내용을 메인 DB로 반영
```

### SQLite WAL 모드 사용법

```python
import sqlite3
import os

def demonstrate_sqlite_wal():
    db_path = "test_wal.db"
    
    # WAL 모드 활성화
    conn = sqlite3.connect(db_path)
    conn.execute("PRAGMA journal_mode=WAL;")
    conn.execute("PRAGMA synchronous=NORMAL;")  # WAL에서는 FULL 대신 NORMAL로도 충분
    
    result = conn.execute("PRAGMA journal_mode;").fetchone()
    print(f"Journal mode: {result[0]}")  # wal
    
    # WAL 파일 확인 (test_wal.db-wal 이 생성됨)
    conn.execute("CREATE TABLE IF NOT EXISTS events (id INTEGER PRIMARY KEY, msg TEXT)")
    conn.commit()
    
    # 여러 트랜잭션
    for i in range(100):
        conn.execute("INSERT INTO events (msg) VALUES (?)", (f"event_{i}",))
    conn.commit()
    
    # WAL 파일 크기 확인
    wal_path = db_path + "-wal"
    if os.path.exists(wal_path):
        print(f"WAL file size: {os.path.getsize(wal_path)} bytes")
    
    # WAL 체크포인트 수동 실행
    result = conn.execute("PRAGMA wal_checkpoint(FULL);").fetchone()
    print(f"Checkpoint: busy={result[0]}, log={result[1]}, checkpointed={result[2]}")
    
    # 체크포인트 후 WAL 파일 크기
    if os.path.exists(wal_path):
        print(f"WAL file size after checkpoint: {os.path.getsize(wal_path)} bytes")
    
    conn.close()

demonstrate_sqlite_wal()
```

### WAL 모드의 동시성 이점

SQLite WAL 모드의 가장 큰 장점은 **읽기-쓰기 동시성**입니다:

```python
import sqlite3
import threading
import time

def reader(db_path, thread_id):
    conn = sqlite3.connect(db_path)
    conn.execute("PRAGMA journal_mode=WAL;")
    for _ in range(5):
        rows = conn.execute("SELECT COUNT(*) FROM events").fetchone()
        print(f"Reader {thread_id}: count = {rows[0]}")
        time.sleep(0.1)
    conn.close()

def writer(db_path):
    conn = sqlite3.connect(db_path)
    conn.execute("PRAGMA journal_mode=WAL;")
    for i in range(10):
        conn.execute("INSERT INTO events (msg) VALUES (?)", (f"new_{i}",))
        conn.commit()
        time.sleep(0.05)
    conn.close()

# WAL 모드: 읽기와 쓰기가 동시에 가능 (롤백 저널에서는 불가)
db = "concurrent_test.db"
conn = sqlite3.connect(db)
conn.execute("PRAGMA journal_mode=WAL;")
conn.execute("CREATE TABLE IF NOT EXISTS events (id INTEGER PRIMARY KEY, msg TEXT)")
conn.commit()
conn.close()

threads = [
    threading.Thread(target=reader, args=(db, 1)),
    threading.Thread(target=reader, args=(db, 2)),
    threading.Thread(target=writer, args=(db,)),
]
for t in threads:
    t.start()
for t in threads:
    t.join()
```

롤백 저널 모드에서는 쓰기 중 읽기가 블록되지만, WAL 모드에서는 **읽기 트랜잭션이 체크포인트 시점의 스냅샷을 보면서** 쓰기와 동시에 진행됩니다.

## MySQL InnoDB의 리두 로그

MySQL InnoDB 역시 WAL을 사용하며, 이를 **리두 로그(Redo Log)**라고 부릅니다. `ib_logfile0`, `ib_logfile1`이 그 파일입니다 (MySQL 8.0.30부터는 `#ib_redo0` 형태로 변경).

```sql
-- InnoDB 리두 로그 상태 확인
SHOW ENGINE INNODB STATUS\G
-- LOG 섹션에서:
-- Log sequence number  (현재 LSN)
-- Log flushed up to   (디스크에 플러시된 LSN)
-- Last checkpoint at  (마지막 체크포인트 LSN)

-- 리두 로그 크기 설정 (MySQL 8.0.30+)
-- innodb_redo_log_capacity = 100MB  (기본값)
```

## 주의사항과 성능 튜닝 팁

### 1. fsync()의 중요성

`synchronous_commit = off` (PostgreSQL) 또는 `PRAGMA synchronous=OFF` (SQLite) 설정은 WAL 플러시를 비동기로 만들어 처리량을 2~5배 올릴 수 있지만, **충돌 시 최근 몇 ms 내 커밋이 소실될 수 있습니다**. 금융 데이터나 중요 거래에는 절대 사용하지 마세요.

### 2. WAL 파일 무한 증가 주의

체크포인트가 제때 실행되지 않으면 WAL 파일이 계속 커집니다. PostgreSQL에서는 `max_wal_size` 파라미터로 제한하고, SQLite에서는 `wal_autocheckpoint` 프라그마로 자동 체크포인트 임계값을 설정합니다.

```sql
-- PostgreSQL
ALTER SYSTEM SET max_wal_size = '4GB';
ALTER SYSTEM SET min_wal_size = '80MB';
SELECT pg_reload_conf();

-- SQLite
PRAGMA wal_autocheckpoint = 1000;  -- 1000 페이지마다 자동 체크포인트
```

### 3. WAL 아카이빙으로 PITR 구현

PostgreSQL에서 WAL 파일을 외부 저장소에 보관하면 **특정 시점 복구(Point-in-Time Recovery, PITR)**가 가능합니다:

```bash
# postgresql.conf
archive_mode = on
archive_command = 'cp %p /mnt/wal-archive/%f'

# 복구 시 recovery.conf (또는 postgresql.conf)
restore_command = 'cp /mnt/wal-archive/%f %p'
recovery_target_time = '2026-12-10 14:30:00'
```

이렇게 하면 "12월 10일 오후 2시 30분 직전"으로 데이터베이스를 되돌릴 수 있습니다.

### 4. 체크포인트 너무 자주 하지 말기

체크포인트는 많은 더티 페이지를 디스크에 씁니다. `checkpoint_completion_target = 0.9`로 설정하면 체크포인트 간격(`checkpoint_timeout`)의 90% 시간에 걸쳐 천천히 쓰도록 하여 I/O 스파이크를 완화합니다.

## 정리

WAL은 데이터베이스의 내구성과 성능을 동시에 달성하는 핵심 메커니즘입니다. "로그 먼저, 데이터 나중"이라는 단순한 원칙 위에 충돌 복구, 복제, PITR, 동시성 제어 등 수많은 기능이 구축됩니다. WAL의 동작 원리를 이해하면 데이터베이스 성능 튜닝과 운영 장애 대응 모두에서 훨씬 깊은 통찰을 얻을 수 있습니다.

## 참고 자료
- [PostgreSQL WAL 공식 문서](https://www.postgresql.org/docs/current/wal-intro.html)
- [SQLite WAL 모드 공식 문서](https://www.sqlite.org/wal.html)
- [ARIES 논문 (Mohan et al., 1992)](https://cs.stanford.edu/people/chrismre/cs345/rl/aries.pdf)
- [MySQL InnoDB Redo Log 공식 문서](https://dev.mysql.com/doc/refman/8.0/en/innodb-redo-log.html)
