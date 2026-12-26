---
layout: post
title: "LSM-Tree 완전 정복: RocksDB와 LevelDB를 떠받치는 로그 구조 병합 트리의 내부 원리"
date: 2026-12-26
categories: [cs, computer-science]
tags: [lsm-tree, rocksdb, leveldb, database, storage-engine, compaction, sstable, memtable]
---

## LSM-Tree란 무엇인가

LSM-Tree(Log-Structured Merge-Tree)는 1996년 Patrick O'Neil과 그의 동료들이 제안한 자료구조로, **쓰기 성능을 극대화하기 위해 설계된 디스크 기반 인덱스 구조**입니다. 현재 RocksDB, LevelDB, Apache Cassandra, HBase, InfluxDB, TiKV, ScyllaDB 등 현대의 거의 모든 고성능 데이터베이스 스토리지 엔진의 핵심으로 사용됩니다.

전통적인 B-Tree 기반 스토리지 엔진(PostgreSQL, MySQL InnoDB 등)과 근본적인 차이점은 **I/O 패턴**에 있습니다. B-Tree는 데이터를 제자리에 갱신(in-place update)하는데, 이는 대규모 쓰기 워크로드에서 랜덤 I/O를 발생시킵니다. 반면 LSM-Tree는 모든 쓰기를 **순차 I/O**로 변환하여 HDD에서 수십 배, SSD에서도 의미있는 성능 향상을 가져옵니다.

---

## 왜 LSM-Tree가 필요한가

### 랜덤 쓰기의 비용

전통적인 B-Tree 기반 스토리지에서 키-값 쌍을 갱신하면 다음이 발생합니다:

1. 페이지를 디스크에서 읽어 메모리에 적재
2. 메모리에서 해당 키를 수정
3. 수정된 페이지를 다시 디스크의 **동일한 위치**에 씀
4. WAL(Write-Ahead Log)에 로그 기록

이 과정에서 "동일한 위치에 쓰기"가 랜덤 I/O를 발생시킵니다. HDD에서 랜덤 I/O는 순차 I/O보다 100배 이상 느리고, NVMe SSD에서도 랜덤 소형 쓰기는 순차 대용량 쓰기에 비해 현저히 느립니다.

### LSM-Tree의 핵심 아이디어

LSM-Tree는 쓰기를 항상 **순차적으로 추가(append-only)**합니다:

- 갱신이 아니라 새로운 값을 항상 뒤에 추가
- 삭제도 "tombstone" 마커를 추가하는 방식
- 주기적인 **컴팩션(Compaction)**으로 오래된 데이터를 정리

트레이드오프는 읽기 성능의 복잡성과 **쓰기 증폭(Write Amplification)**입니다. 하나의 논리적 쓰기가 컴팩션 과정에서 여러 번의 물리적 쓰기로 이어질 수 있습니다.

---

## LSM-Tree의 구조

### 주요 컴포넌트

```
┌─────────────────────────────────────────────────┐
│                   쓰기 경로                       │
│                                                  │
│  Client Write → MemTable (메모리)                │
│                    │                             │
│                    ▼ (flush)                     │
│  Level 0: SSTable (SST 파일들)                   │
│                    │                             │
│                    ▼ (compaction)                │
│  Level 1: 더 큰 SSTable (sorted, non-overlapping)│
│                    │                             │
│                    ▼                             │
│  Level 2, 3, ...N: 점점 더 큰 레벨               │
└─────────────────────────────────────────────────┘
```

**MemTable**: 쓰기가 가장 먼저 도달하는 메모리 내 정렬된 자료구조(보통 Skip List 또는 AVL Tree). 일정 크기에 도달하면 Immutable MemTable이 되고, 백그라운드 스레드가 이를 Level 0 SSTable로 플러시합니다.

**SSTable (Sorted String Table)**: 디스크에 저장된 불변(immutable) 파일. 키가 정렬된 상태로 저장되며, 각 SSTable에는 블룸 필터와 인덱스 블록이 포함됩니다.

**WAL (Write-Ahead Log)**: 크래시 복구를 위해 MemTable의 모든 쓰기를 디스크에 미리 기록하는 순차 로그.

### Leveled Compaction vs Tiered Compaction

**Leveled Compaction (RocksDB 기본)**:
- 각 레벨의 SSTable이 겹치지 않음(non-overlapping key ranges)
- 읽기 성능이 좋음 (최악의 경우 레벨 수만큼 파일 접근)
- 쓰기 증폭이 더 높음 (약 10-30배)

**Tiered Compaction (LevelDB, Cassandra STCS)**:
- 같은 크기의 SSTable을 모아서 더 큰 SSTable로 병합
- 쓰기 증폭이 낮음
- 읽기 증폭이 높음 (더 많은 SSTable을 탐색해야 할 수 있음)

---

## 실제 구현 예제

### 예제 1: Python으로 간단한 LSM-Tree 구현

```python
import os
import json
import bisect
from pathlib import Path

class MemTable:
    """메모리 내 정렬된 키-값 저장소 (Skip List 대신 sorted list 사용)"""
    
    MAX_SIZE = 1024 * 1024  # 1MB
    
    def __init__(self):
        self._data = {}  # key -> value (None은 tombstone)
        self._size = 0
    
    def put(self, key: str, value: str):
        self._data[key] = value
        self._size += len(key) + len(value)
    
    def delete(self, key: str):
        self._data[key] = None  # tombstone
        self._size += len(key)
    
    def get(self, key: str):
        return self._data.get(key, "__NOT_FOUND__")
    
    def is_full(self) -> bool:
        return self._size >= self.MAX_SIZE
    
    def to_sorted_items(self):
        return sorted(self._data.items())


class SSTable:
    """디스크에 저장된 불변 정렬 파일"""
    
    def __init__(self, path: str):
        self.path = path
        self._index = {}  # bloom filter 대신 단순 인덱스
        self._load_index()
    
    def _load_index(self):
        if os.path.exists(self.path):
            with open(self.path, 'r') as f:
                for line in f:
                    entry = json.loads(line)
                    self._index[entry['key']] = entry.get('value')
    
    @classmethod
    def flush_memtable(cls, memtable: MemTable, path: str) -> 'SSTable':
        """MemTable을 SSTable로 플러시"""
        with open(path, 'w') as f:
            for key, value in memtable.to_sorted_items():
                f.write(json.dumps({'key': key, 'value': value}) + '\n')
        return cls(path)
    
    def get(self, key: str):
        if key not in self._index:
            return "__NOT_FOUND__"
        return self._index[key]  # None이면 삭제된 키


class SimpleLSMTree:
    """간단한 LSM-Tree 구현"""
    
    def __init__(self, data_dir: str):
        self.data_dir = Path(data_dir)
        self.data_dir.mkdir(exist_ok=True)
        self.memtable = MemTable()
        self.sstables = []  # 최신 순으로 정렬 (인덱스 0이 가장 최신)
        self._sstable_counter = 0
        self._load_existing_sstables()
    
    def _load_existing_sstables(self):
        for path in sorted(self.data_dir.glob("*.sst"), reverse=True):
            self.sstables.append(SSTable(str(path)))
    
    def put(self, key: str, value: str):
        self.memtable.put(key, value)
        if self.memtable.is_full():
            self._flush_memtable()
    
    def delete(self, key: str):
        self.memtable.delete(key)
    
    def get(self, key: str):
        # 1. MemTable 먼저 확인
        result = self.memtable.get(key)
        if result != "__NOT_FOUND__":
            return result  # None이면 삭제된 키
        
        # 2. SSTable을 최신 순으로 탐색
        for sst in self.sstables:
            result = sst.get(key)
            if result != "__NOT_FOUND__":
                return result
        
        return None  # 존재하지 않는 키
    
    def _flush_memtable(self):
        path = str(self.data_dir / f"{self._sstable_counter:06d}.sst")
        self._sstable_counter += 1
        new_sst = SSTable.flush_memtable(self.memtable, path)
        self.sstables.insert(0, new_sst)  # 최신 SSTable을 앞에 삽입
        self.memtable = MemTable()
        print(f"Flushed MemTable to {path}")


# 사용 예시
if __name__ == "__main__":
    import tempfile
    with tempfile.TemporaryDirectory() as tmpdir:
        lsm = SimpleLSMTree(tmpdir)
        
        lsm.put("alice", "25")
        lsm.put("bob", "30")
        lsm.put("charlie", "22")
        
        print(lsm.get("alice"))    # "25"
        
        lsm.put("alice", "26")    # 갱신
        print(lsm.get("alice"))    # "26" (MemTable에서)
        
        lsm.delete("bob")
        print(lsm.get("bob"))      # None (tombstone)
```

### 예제 2: RocksDB Java API로 고성능 쓰기 구현

```java
import org.rocksdb.*;
import java.nio.charset.StandardCharsets;

public class RocksDBExample {
    
    static {
        RocksDB.loadLibrary();
    }
    
    public static void main(String[] args) throws RocksDBException {
        String dbPath = "/tmp/rocksdb-example";
        
        // RocksDB 옵션 설정
        try (Options options = new Options()) {
            options.setCreateIfMissing(true)
                   // MemTable 크기: 64MB
                   .setWriteBufferSize(64 * 1024 * 1024L)
                   // 최대 MemTable 수 (쓰기 중단 방지)
                   .setMaxWriteBufferNumber(3)
                   // Level 0 → Level 1 컴팩션 트리거
                   .setLevel0FileNumCompactionTrigger(4)
                   // Level 1 최대 크기: 256MB
                   .setMaxBytesForLevelBase(256 * 1024 * 1024L)
                   // 블룸 필터 사용 (읽기 최적화)
                   .setTableFormatConfig(new BlockBasedTableConfig()
                       .setFilterPolicy(new BloomFilter(10)));
            
            try (RocksDB db = RocksDB.open(options, dbPath)) {
                
                // 개별 쓰기
                byte[] key = "user:1001".getBytes(StandardCharsets.UTF_8);
                byte[] value = "{\"name\":\"Alice\",\"age\":25}".getBytes(StandardCharsets.UTF_8);
                db.put(key, value);
                
                // 배치 쓰기 (WriteBatch): 원자적, 고성능
                try (WriteBatch batch = new WriteBatch();
                     WriteOptions writeOptions = new WriteOptions()) {
                    
                    // WAL 동기 쓰기 비활성화 (성능 향상, 내구성 약화)
                    writeOptions.setSync(false);
                    writeOptions.setDisableWAL(false);
                    
                    for (int i = 0; i < 10000; i++) {
                        byte[] k = ("user:" + i).getBytes();
                        byte[] v = ("{\"id\":" + i + "}").getBytes();
                        batch.put(k, v);
                    }
                    
                    db.write(writeOptions, batch);
                    System.out.println("10,000개 키 배치 쓰기 완료");
                }
                
                // 읽기
                byte[] result = db.get("user:1001".getBytes());
                System.out.println("읽기 결과: " + new String(result));
                
                // Range Scan (Iterator)
                try (ReadOptions readOptions = new ReadOptions();
                     RocksIterator iter = db.newIterator(readOptions)) {
                    
                    iter.seek("user:100".getBytes());
                    int count = 0;
                    while (iter.isValid() && count < 5) {
                        System.out.printf("키: %s, 값: %s%n",
                            new String(iter.key()),
                            new String(iter.value()));
                        iter.next();
                        count++;
                    }
                }
                
                // 컴팩션 수동 트리거 (운영 중 사용 주의)
                db.compactRange();
                System.out.println("수동 컴팩션 완료");
                
                // 통계 조회
                System.out.println(db.getProperty("rocksdb.stats"));
            }
        }
    }
}
```

---

## 읽기 경로의 최적화

### 블룸 필터(Bloom Filter)

각 SSTable에 블룸 필터를 붙여 "이 키가 이 파일에 없음"을 빠르게 판단합니다. false positive는 가능하지만 false negative는 없으므로, 블룸 필터가 "없다"고 하면 그 SSTable을 건너뛸 수 있습니다. RocksDB에서는 10-bit 블룸 필터를 기본으로 사용하면 ~1% false positive rate를 달성합니다.

### Block Cache

자주 읽히는 SSTable 블록을 LRU 캐시에 저장합니다. RocksDB는 기본 8MB의 블록 캐시를 사용하며, 프로덕션에서는 수 GB로 설정합니다.

### 압축(Compression)

각 레벨마다 다른 압축 알고리즘을 사용합니다:
- Level 0, 1: 압축 없음 또는 Snappy (빠른 컴팩션)
- Level 2+: Zstd 또는 LZ4 (공간 효율 우선)

---

## 주의사항과 운영 팁

### Write Amplification (쓰기 증폭)

Leveled Compaction에서 쓰기 증폭은 약 `L * 10`배입니다 (L = 레벨 수). 6레벨이면 최악의 경우 60배. SSD 수명과 직결되므로 모니터링이 필수입니다.

```
쓰기 증폭 = 실제 디스크 쓰기 바이트 / 논리적 쓰기 바이트
```

**완화 방법**: `level_compaction_dynamic_level_bytes = true` 옵션으로 레벨 크기를 동적으로 조정합니다.

### Space Amplification (공간 증폭)

삭제된 키의 tombstone과 갱신된 키의 이전 버전이 컴팩션 전까지 디스크를 점유합니다.

```
공간 증폭 = 실제 디스크 사용량 / 논리적 데이터 크기
```

### 핫스팟 키 패턴 주의

단조 증가하는 키(타임스탬프, 자동 증가 ID)는 모든 쓰기가 최신 SSTable의 같은 범위에 집중되어 Level 0 → Level 1 컴팩션이 병목이 됩니다. 키에 해시 프리픽스를 붙여 분산시키는 것이 효과적입니다.

### RocksDB 튜닝 체크리스트

| 파라미터 | 기본값 | 쓰기 최적화 |
|---------|--------|-----------|
| `write_buffer_size` | 64MB | 128~256MB |
| `max_write_buffer_number` | 2 | 4~6 |
| `max_background_jobs` | 2 | CPU 코어 수 / 2 |
| `compression_per_level` | Snappy | L0: none, L1+: LZ4 |
| `bloom_filter_bits` | 10 | 10 (기본값 유지) |

---

## 참고 자료

- [RocksDB GitHub 공식 저장소](https://github.com/facebook/rocksdb)
- [LevelDB GitHub 공식 저장소 (Google)](https://github.com/google/leveldb)
- [RocksDB 위키: 아키텍처 개요](https://github.com/facebook/rocksdb/wiki/RocksDB-Overview)
- [Pebble vs RocksDB 비교 (CockroachDB)](https://github.com/cockroachdb/pebble/blob/master/docs/rocksdb.md)
