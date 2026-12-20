---
layout: post
title: "직렬화 가능 스냅샷 격리(SSI) 완전 정복: PostgreSQL이 완전한 직렬성을 달성하는 방법"
date: 2026-12-20
categories: [cs, computer-science]
tags: [database, concurrency, isolation, postgresql, transactions, mvcc]
---

## 개념 설명: 스냅샷 격리의 한계와 SSI의 등장

데이터베이스 트랜잭션 격리 수준을 다루다 보면 "완전한 직렬성(Serializability)"과 "높은 성능" 사이에서 오랫동안 선택을 강요받았다. 전통적인 직렬성 구현 방식인 **2단계 잠금(2PL, Two-Phase Locking)**은 이론적으로 완벽하지만, 읽기 작업에서도 잠금을 획득하기 때문에 처리량이 크게 떨어진다.

이 문제를 해결하기 위해 등장한 것이 **스냅샷 격리(SI, Snapshot Isolation)**다. SI에서 각 트랜잭션은 시작 시점의 데이터베이스 스냅샷을 보며, 다른 트랜잭션과 읽기/쓰기 충돌이 발생하지 않는다. 덕분에 읽기 작업은 완전히 잠금 없이 진행된다. PostgreSQL, Oracle, MySQL InnoDB가 모두 이 방식을 사용한다.

하지만 SI는 완전한 직렬성을 보장하지 못한다. 대표적인 이상 현상이 **쓰기 왜곡(Write Skew)**이다. 두 트랜잭션 T1, T2가 각각 서로의 쓰기를 읽지 않고 겹치는 조건에 기반해 쓰기를 하면, 결과가 어떤 직렬 순서로도 도달할 수 없는 상태가 된다.

```sql
-- Write Skew 시나리오: 의사 당직 시스템
-- 규칙: 최소 1명의 의사가 당직이어야 함
-- 초기 상태: Alice(당직=true), Bob(당직=true)

-- T1 (Alice가 당직 해제 시도)
BEGIN;
SELECT COUNT(*) FROM doctors WHERE on_call = true;  -- 결과: 2
UPDATE doctors SET on_call = false WHERE name = 'Alice';
COMMIT;

-- T2 (Bob이 당직 해제 시도, T1과 동시에 실행)
BEGIN;
SELECT COUNT(*) FROM doctors WHERE on_call = true;  -- 결과: 2 (스냅샷)
UPDATE doctors SET on_call = false WHERE name = 'Bob';
COMMIT;

-- 최종 상태: 당직 의사 0명 — 규칙 위반!
-- SI에서는 이를 막지 못함
```

**직렬화 가능 스냅샷 격리(SSI, Serializable Snapshot Isolation)**는 2008년 Cahill, Röhm, Fekete의 SIGMOD 논문에서 제안되었으며, PostgreSQL 9.1에서 처음 구현되었다. SSI는 SI 위에서 동작하면서 직렬성 이상을 탐지해 차단하는 추가 메커니즘을 제공한다. 성능 저하는 최소화하면서 완전한 직렬성을 달성하는 것이 핵심 목표다.

---

## 왜 SSI가 필요한가: 의존성 그래프와 위험 구조

SSI의 핵심 이론은 **직렬성 이론(Serializability Theory)**에서 비롯된다. 트랜잭션들 사이의 충돌을 방향 있는 그래프로 표현할 때, **직렬화 불가능한 스케줄은 반드시 사이클을 포함**한다.

SI 환경에서 발생할 수 있는 충돌 관계는 세 종류다:

| 충돌 유형 | 방향 | 의미 |
|----------|------|------|
| **ww-dependency** | T1 → T2 | T1이 쓴 뒤 T2가 덮어씀 |
| **wr-dependency** | T1 → T2 | T1이 쓴 데이터를 T2가 읽음 |
| **rw-antidependency** | T1 → T2 | T1이 읽은 버전 이후를 T2가 씀 |

특히 **rw-안티디펜던시(rw-antidependency)**가 핵심이다. T1이 어떤 데이터를 읽었는데, 이후 T2가 그 데이터의 새 버전을 커밋한 경우, T1은 T2가 쓴 내용을 볼 수 없었으므로 의존성이 T1→T2 방향으로 형성된다.

Fekete et al.의 연구에서 증명된 중요한 정리가 있다:

> **SI에서 발생하는 모든 직렬성 이상(anomaly)은 트랜잭션 의존성 그래프에서 연속된 두 개의 rw-안티디펜던시 엣지를 포함하는 사이클을 가진다.**

이 연속된 두 rw 엣지를 **위험 구조(Dangerous Structure)**라 부른다. T1 →(rw) T2 →(rw) T3이면서 T3이 T1과 사이클을 형성할 때 위험 구조가 된다.

SSI는 이 위험 구조를 감지하면 관련 트랜잭션 중 하나를 중단(abort)시킨다. 블록킹 없이, 충돌 가능성이 있는 트랜잭션을 사후에 감지해 롤백하는 **낙관적(optimistic) 직렬성 검사** 방식이다.

---

## 실제 구현 예제

### 예제 1: PostgreSQL SSI로 Write Skew 방지

앞서의 의사 당직 시나리오를 SSI 격리 수준으로 해결해 보자.

```sql
-- PostgreSQL에서 SSI 활성화
-- postgresql.conf: default_transaction_isolation = 'serializable'
-- 또는 각 세션에서 명시적으로 설정

-- 세션 1 (psql 세션 A)
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SELECT COUNT(*) FROM doctors WHERE on_call = true;  -- 2
UPDATE doctors SET on_call = false WHERE name = 'Alice';
-- 아직 커밋 대기

-- 세션 2 (psql 세션 B, 동시에 실행)
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SELECT COUNT(*) FROM doctors WHERE on_call = true;  -- 2 (스냅샷)
UPDATE doctors SET on_call = false WHERE name = 'Bob';
COMMIT;  -- 성공

-- 세션 1 (커밋 시도)
COMMIT;
-- ERROR: could not serialize access due to read/write dependencies among transactions
-- DETAIL: Processes T1, T2 ... (SSI가 위험 구조 감지 후 T1을 abort)

-- 애플리케이션은 직렬화 실패(SQLSTATE 40001)를 처리해야 함
-- psycopg2 예시:
```

```python
import psycopg2
from psycopg2 import OperationalError
import time

def update_on_call_with_retry(conn, doctor_name, retries=5):
    """직렬화 실패 시 재시도하는 패턴"""
    for attempt in range(retries):
        try:
            with conn.cursor() as cur:
                cur.execute("BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE")

                # 최소 1명 당직 조건 확인
                cur.execute("SELECT COUNT(*) FROM doctors WHERE on_call = true")
                on_call_count = cur.fetchone()[0]

                if on_call_count <= 1:
                    conn.rollback()
                    raise Exception(f"Cannot take {doctor_name} off call: only 1 doctor on duty")

                cur.execute(
                    "UPDATE doctors SET on_call = false WHERE name = %s",
                    (doctor_name,)
                )
                conn.commit()
                return True

        except OperationalError as e:
            # SQLSTATE 40001: 직렬화 실패
            if e.pgcode == '40001':
                conn.rollback()
                backoff = (2 ** attempt) * 0.1  # 지수 백오프
                print(f"Serialization failure, retrying in {backoff:.1f}s... (attempt {attempt+1})")
                time.sleep(backoff)
            else:
                raise

    raise Exception(f"Failed to update after {retries} retries")


# SIREAD 잠금 모니터링
def check_predicate_locks(conn):
    """현재 SIREAD(predicate) 잠금 상태 확인"""
    with conn.cursor() as cur:
        cur.execute("""
            SELECT pid, transactionid, locktype, relation::regclass, mode
            FROM pg_locks
            WHERE locktype = 'relation' AND mode = 'SIReadLock'
        """)
        locks = cur.fetchall()
        for pid, txid, ltype, relation, mode in locks:
            print(f"PID {pid} | TxID {txid} | Table {relation} | {mode}")
```

### 예제 2: SSI 성능 튜닝 및 pg_stat_activity 모니터링

SSI는 SIREAD 잠금을 통해 rw-안티디펜던시를 추적한다. 이 잠금은 데이터를 블록하지 않고, 충돌 가능성을 기록하는 용도로만 사용된다.

```sql
-- max_pred_locks_per_transaction 확인 (기본값: 64)
SHOW max_pred_locks_per_transaction;

-- 집계 잠금 현황 확인
SELECT
    locktype,
    mode,
    granted,
    COUNT(*) AS lock_count
FROM pg_locks
GROUP BY locktype, mode, granted
ORDER BY lock_count DESC;

-- SSI 관련 통계 (pg_stat_database)
SELECT
    datname,
    conflicts,          -- 충돌로 인한 취소
    deadlocks,          -- 데드락
    temp_files,
    blk_read_time,
    blk_write_time
FROM pg_stat_database
WHERE datname = current_database();

-- 직렬화 실패 추적을 위한 pg_stat_activity 활용
SELECT
    pid,
    state,
    query_start,
    left(query, 80) AS query_snippet,
    wait_event_type,
    wait_event
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY query_start;
```

**SSI 최적화 팁:**

```python
# SSI 성능 최적화 - 트랜잭션 범위 최소화
class SSIAwareRepository:
    def __init__(self, pool):
        self.pool = pool

    def transfer_funds(self, from_account: int, to_account: int, amount: float):
        """
        자금 이체: SSI에서 안전하게 처리하는 패턴
        핵심: 트랜잭션을 짧게 유지, 불필요한 읽기 최소화
        """
        MAX_RETRIES = 3

        for attempt in range(MAX_RETRIES):
            with self.pool.getconn() as conn:
                try:
                    conn.set_isolation_level(
                        psycopg2.extensions.ISOLATION_LEVEL_SERIALIZABLE
                    )
                    cur = conn.cursor()

                    # 필요한 데이터만 읽음 (SIREAD 잠금 범위 최소화)
                    cur.execute(
                        "SELECT balance FROM accounts WHERE id = %s FOR NO KEY UPDATE",
                        (from_account,)
                    )
                    from_balance = cur.fetchone()[0]

                    if from_balance < amount:
                        conn.rollback()
                        raise ValueError("Insufficient funds")

                    # 두 계좌 업데이트
                    cur.execute(
                        "UPDATE accounts SET balance = balance - %s WHERE id = %s",
                        (amount, from_account)
                    )
                    cur.execute(
                        "UPDATE accounts SET balance = balance + %s WHERE id = %s",
                        (amount, to_account)
                    )
                    conn.commit()
                    return True

                except psycopg2.extensions.TransactionRollbackError as e:
                    conn.rollback()
                    if attempt == MAX_RETRIES - 1:
                        raise
                    time.sleep(0.05 * (2 ** attempt))

        return False
```

---

## 주의사항 및 팁

**1. 직렬화 실패는 반드시 처리해야 한다**
SSI 격리 수준에서는 `SQLSTATE 40001` 오류가 발생할 수 있다. 모든 쓰기 트랜잭션은 이 오류를 처리하고 재시도하는 로직을 갖춰야 한다. 재시도 없이 단순 실패로 처리하면 데이터 일관성 문제가 발생한다.

**2. 읽기 전용 트랜잭션은 `SET TRANSACTION READ ONLY` 활용**
읽기 전용으로 명시적으로 선언하면 SSI는 해당 트랜잭션에 SIREAD 잠금을 걸지 않아 오버헤드를 줄인다.

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY DEFERRABLE;
-- DEFERRABLE: 직렬성이 보장될 때까지 트랜잭션 시작을 지연
-- 완전한 직렬점을 보장하므로 롤백 없음, 단 약간의 지연 발생
SELECT * FROM large_reporting_table;
COMMIT;
```

**3. SIREAD 잠금 집계에 주의**
트랜잭션이 많은 행을 읽으면 `max_pred_locks_per_transaction` 한도에 도달해 테이블 전체 잠금으로 에스컬레이션될 수 있다. 필요한 데이터만 정확히 읽는 것이 중요하다.

**4. SI와 SSI를 혼용하지 말 것**
동일 데이터베이스에서 일부 세션은 `REPEATABLE READ`, 일부는 `SERIALIZABLE`을 사용하면 SSI 보장이 깨질 수 있다. SSI를 사용하려면 모든 쓰기 트랜잭션이 `SERIALIZABLE`을 사용해야 한다.

**5. 오류 메시지 해석**
```
ERROR: could not serialize access due to read/write dependencies among transactions
DETAIL: Processes T1, T2 and T3 were deadlocked on lock resources
HINT: The transaction might succeed if retried.
```
이 오류는 데드락이 아닌 직렬성 위반으로, `HINT`에서 안내하듯 재시도하면 성공한다.

---

## 참고 자료

- [PostgreSQL Wiki: SSI](https://wiki.postgresql.org/wiki/SSI)
- [Serializable Snapshot Isolation in PostgreSQL (VLDB 2012)](https://arxiv.org/abs/1208.4179)
- [The Internals of PostgreSQL — Chapter 5.9: SSI](https://www.interdb.jp/pg/pgsql05/09.html)
- [Jepsen Analysis: PostgreSQL 12.3](https://jepsen.io/analyses/postgresql-12.3)
