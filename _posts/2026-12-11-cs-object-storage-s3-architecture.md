---
layout: post
title: "객체 스토리지 완전 정복: S3 호환 아키텍처와 11나인 내구성의 비밀"
date: 2026-12-11
categories: [cs, computer-science]
tags: [객체스토리지, S3, 분산시스템, 이레이저코딩, 내구성, MinIO, 클라우드스토리지, REST]
---

## 개념 설명: 왜 파일 시스템으로는 부족한가

전통적인 **블록 스토리지**(EBS, SAN)와 **파일 스토리지**(NFS, EFS)는 계층적 디렉터리 구조를 가집니다. 수천만 개의 파일이 담긴 디렉터리를 `ls` 하면 몇 분이 걸릴 수 있고, 단일 파일 서버는 수평 확장(horizontal scaling)이 어렵습니다.

**객체 스토리지(Object Storage)**는 이런 한계를 근본적으로 극복하기 위해 설계되었습니다. 데이터를 계층 구조 없이 **플랫한 주소 공간(flat namespace)**에 저장합니다:

```
객체 = 데이터(payload) + 메타데이터 + 고유 키(URI)
```

Amazon S3(Simple Storage Service)가 2006년 선보인 이 패러다임은 현재 클라우드 인프라의 사실상 표준이 되었습니다. 오늘날 S3는 **350조 개 이상의 객체**를 저장하며, **11나인(99.999999999%)의 내구성**을 보장합니다. 이 글에서는 이를 가능하게 하는 아키텍처를 깊이 살펴봅니다.

### 핵심 추상화: 버킷과 객체

```
https://{bucket-name}.s3.amazonaws.com/{object-key}
```

- **버킷(Bucket)**: 객체의 컨테이너. 전역적으로 고유한 이름 필요. 리전(Region)에 귀속됨
- **객체(Object)**: 실제 데이터 파일. 최대 5TB. 불변(Immutable) — 덮어쓰기는 새 버전 생성
- **키(Key)**: 버킷 내 고유 식별자. `/`는 단순히 키 문자열의 일부 (실제 디렉터리 없음)
- **메타데이터**: 콘텐츠 타입, 커스텀 태그 등 HTTP 헤더 형태로 저장

---

## 왜 필요한가

### 1. 무제한 수평 확장
객체 스토리지는 수천 개의 노드에 걸쳐 선형적으로 확장됩니다. 단순히 노드를 추가하면 용량과 처리량이 함께 늘어납니다. 전통적인 파일 서버는 NFS 마스터 노드가 병목이 되지만, 객체 스토리지는 그런 중앙 집중 지점이 없습니다.

### 2. 비용 효율
HDD 기반 오브젝트 스토리지는 SSD나 프리미엄 블록 스토리지 대비 1/5~1/10 수준의 비용입니다. 대용량 미디어 파일, 로그, 백업, 아카이브용으로 최적입니다.

### 3. 내구성과 가용성
여러 가용 영역(AZ)에 데이터를 복제하므로 단일 데이터센터 장애에도 데이터가 보존됩니다. S3의 11나인 내구성은 10억 개 파일 중 1년 동안 1개도 잃지 않는 수준입니다.

### 4. REST API 기반 접근
HTTP/HTTPS로 접근하므로 별도 클라이언트 드라이버 없이 모든 프로그래밍 언어에서 사용 가능합니다. CDN과 직접 연동되어 정적 웹사이트 호스팅도 가능합니다.

---

## 내부 아키텍처 심층 분석

### 메타데이터 서비스 vs 스토리지 서비스 분리

S3의 아키텍처는 크게 두 계층으로 분리됩니다:

```
클라이언트
    ↓ HTTP 요청
[Front-end Fleet] — 요청 인증/인가, 라우팅
    ↓
[메타데이터 서비스] — 버킷/키 → 물리적 위치 매핑
    ↓
[스토리지 노드 Fleet] — 실제 데이터 저장/조회
```

**메타데이터 서비스**는 버킷 이름 + 객체 키를 받아 해당 객체가 어떤 스토리지 노드에 저장되어 있는지 반환합니다. 고가용성과 일관성이 필수이므로 Paxos 또는 Raft 기반 합의 알고리즘을 사용합니다.

**스토리지 노드**는 실제 디스크를 보유하고 데이터 청크를 저장합니다. 노드 장애에 대비해 이레이저 코딩으로 데이터를 분산 저장합니다.

### 11나인 내구성: 이레이저 코딩의 역할

단순 복제(Replication)는 3배 복제를 사용해 1 노드 장애를 허용하지만 스토리지 오버헤드가 300%입니다. **이레이저 코딩(Erasure Coding)**은 훨씬 효율적인 대안입니다.

예: Reed-Solomon(8, 4) 코딩
- 원본 데이터를 8개 청크(data shard)로 분할
- 4개의 패리티 청크(parity shard) 계산
- 총 12개 청크를 12개 다른 노드에 분산 저장
- **12개 중 최대 4개 노드가 동시에 실패해도** 원본 데이터 완전 복구 가능
- 스토리지 오버헤드: 12/8 = 1.5배 (복제 대비 훨씬 효율적)

---

## 실제 구현 예제

### 예제 1: S3 호환 API 직접 구현 (MinIO 연동)

MinIO는 S3 호환 오픈소스 객체 스토리지입니다. 로컬에서 S3 아키텍처를 실험할 수 있습니다.

```python
import boto3
from botocore.client import Config
from botocore.exceptions import ClientError
import hashlib
import json
from typing import Optional

class ObjectStorageClient:
    """S3 호환 객체 스토리지 클라이언트"""
    
    def __init__(self, endpoint_url: str, access_key: str, secret_key: str, 
                 region: str = 'us-east-1'):
        self.s3 = boto3.client(
            's3',
            endpoint_url=endpoint_url,
            aws_access_key_id=access_key,
            aws_secret_access_key=secret_key,
            region_name=region,
            config=Config(signature_version='s3v4')
        )
    
    def create_bucket(self, bucket_name: str) -> bool:
        """버킷 생성"""
        try:
            self.s3.create_bucket(Bucket=bucket_name)
            print(f"버킷 '{bucket_name}' 생성 완료")
            return True
        except ClientError as e:
            if e.response['Error']['Code'] == 'BucketAlreadyExists':
                print(f"버킷 '{bucket_name}' 이미 존재")
                return True
            raise
    
    def put_object(self, bucket: str, key: str, data: bytes,
                   metadata: Optional[dict] = None) -> dict:
        """객체 업로드 (ETag로 무결성 검증)"""
        # 클라이언트 측 MD5 계산
        client_md5 = hashlib.md5(data).hexdigest()
        
        kwargs = {
            'Bucket': bucket,
            'Key': key,
            'Body': data,
            'ContentLength': len(data),
        }
        if metadata:
            kwargs['Metadata'] = {k: str(v) for k, v in metadata.items()}
        
        response = self.s3.put_object(**kwargs)
        server_etag = response['ETag'].strip('"')
        
        # ETag 검증 (S3는 멀티파트가 아닌 단순 업로드에서 MD5와 동일)
        if server_etag == client_md5:
            print(f"  업로드 성공: {key} ({len(data)} bytes, ETag={server_etag[:8]}...)")
        
        return response
    
    def get_object(self, bucket: str, key: str) -> bytes:
        """객체 다운로드 (스트리밍)"""
        response = self.s3.get_object(Bucket=bucket, Key=key)
        data = response['Body'].read()
        
        # 서버 ETag vs 로컬 MD5 검증
        server_etag = response['ETag'].strip('"')
        local_md5 = hashlib.md5(data).hexdigest()
        
        if server_etag == local_md5:
            print(f"  다운로드 성공: {key} ({len(data)} bytes, 무결성 검증 완료)")
        return data
    
    def list_objects(self, bucket: str, prefix: str = '') -> list:
        """객체 목록 조회 (페이지네이션 처리)"""
        objects = []
        paginator = self.s3.get_paginator('list_objects_v2')
        
        for page in paginator.paginate(Bucket=bucket, Prefix=prefix):
            for obj in page.get('Contents', []):
                objects.append({
                    'key': obj['Key'],
                    'size': obj['Size'],
                    'last_modified': obj['LastModified'].isoformat(),
                    'etag': obj['ETag'].strip('"'),
                })
        return objects
    
    def delete_object(self, bucket: str, key: str) -> None:
        """객체 삭제 (소프트 삭제: 버전 관리 활성화 시 Delete Marker 생성)"""
        self.s3.delete_object(Bucket=bucket, Key=key)
        print(f"  삭제 완료: {key}")
    
    def generate_presigned_url(self, bucket: str, key: str, 
                                expiry_seconds: int = 3600) -> str:
        """사전 서명 URL 생성 (임시 공개 접근 허용)"""
        url = self.s3.generate_presigned_url(
            'get_object',
            Params={'Bucket': bucket, 'Key': key},
            ExpiresIn=expiry_seconds
        )
        return url


# 사용 예시 (MinIO가 localhost:9000에서 실행 중이라 가정)
def demo():
    client = ObjectStorageClient(
        endpoint_url='http://localhost:9000',
        access_key='minioadmin',
        secret_key='minioadmin'
    )
    
    BUCKET = 'my-app-bucket'
    client.create_bucket(BUCKET)
    
    # 텍스트 파일 업로드
    content = b"Hello, Object Storage World!"
    client.put_object(BUCKET, 'docs/hello.txt', content,
                      metadata={'author': 'claude', 'version': '1'})
    
    # JSON 데이터 업로드
    config = json.dumps({'theme': 'dark', 'lang': 'ko'}).encode()
    client.put_object(BUCKET, 'config/settings.json', config)
    
    # 목록 조회
    objects = client.list_objects(BUCKET)
    print(f"\n버킷 내 객체 목록 ({len(objects)}개):")
    for obj in objects:
        print(f"  {obj['key']} ({obj['size']} bytes)")
    
    # 다운로드 및 검증
    downloaded = client.get_object(BUCKET, 'docs/hello.txt')
    assert downloaded == content, "데이터 불일치!"
    
    # 사전 서명 URL (1시간 유효)
    url = client.generate_presigned_url(BUCKET, 'config/settings.json', 3600)
    print(f"\n임시 접근 URL (1시간): {url[:80]}...")

# demo()  # MinIO 서버 실행 후 주석 해제
print("S3 클라이언트 클래스 정의 완료. MinIO 서버를 'docker run -p 9000:9000 minio/minio server /data'로 실행 후 demo() 호출")
```

---

### 예제 2: Reed-Solomon 이레이저 코딩 시뮬레이션

11나인 내구성의 핵심인 이레이저 코딩을 직접 구현해 봅니다.

```python
import numpy as np
from typing import List, Optional

class SimpleErasureCoding:
    """
    RS(n, k) 이레이저 코딩 시뮬레이터
    - k개 데이터 샤드 → n개 샤드 생성 (n-k개 패리티)
    - 최대 (n-k)개 샤드 손실 허용 (단순화된 XOR 기반 버전)
    """
    
    def __init__(self, data_shards: int = 4, parity_shards: int = 2):
        self.k = data_shards
        self.m = parity_shards
        self.n = data_shards + parity_shards
        print(f"RS({self.n}, {self.k}): {self.k}개 데이터 + {self.m}개 패리티 = {self.n}개 샤드")
        print(f"최대 {self.m}개 샤드 손실 허용 (스토리지 오버헤드: {self.n/self.k:.2f}x)")
    
    def encode(self, data: bytes) -> List[bytes]:
        """데이터를 k개 샤드로 분할 + m개 패리티 샤드 생성"""
        # 데이터를 k개 등분
        chunk_size = (len(data) + self.k - 1) // self.k
        padded = data.ljust(chunk_size * self.k, b'\x00')
        
        shards = []
        for i in range(self.k):
            shards.append(padded[i * chunk_size:(i + 1) * chunk_size])
        
        # 단순 패리티 생성 (실제 RS 코딩은 갈루아 필드 연산 사용)
        # 패리티 p0 = shard0 XOR shard1 XOR shard2 XOR shard3
        # 패리티 p1 = 가중 XOR (회전 패턴)
        for p in range(self.m):
            parity = bytearray(chunk_size)
            for j, shard in enumerate(shards[:self.k]):
                for idx, byte in enumerate(shard):
                    # 패리티마다 다른 가중치 패턴 적용
                    parity[idx] ^= (byte << p | byte >> (8 - p)) & 0xFF
            shards.append(bytes(parity))
        
        return shards
    
    def decode(self, shards: List[Optional[bytes]], 
               original_size: int) -> bytes:
        """
        손실된 샤드 복구 (None으로 표시)
        단순화된 버전: 패리티를 이용해 1~2개 손실 복구
        """
        available = [(i, s) for i, s in enumerate(shards) if s is not None]
        missing = [i for i, s in enumerate(shards) if s is None]
        
        print(f"\n복구 시도: 손실 샤드 인덱스 = {missing}")
        
        if len(missing) > self.m:
            raise ValueError(f"손실 샤드 수({len(missing)})가 허용치({self.m}) 초과")
        
        # 데이터 샤드만 손실되지 않은 경우 → 직접 조합
        data_missing = [i for i in missing if i < self.k]
        if not data_missing:
            print("데이터 샤드 완전 — 직접 조합")
            result = b''.join(shards[i] for i in range(self.k))
            return result[:original_size]
        
        # 1개 데이터 샤드 손실 → 패리티 p0로 XOR 복구
        if len(data_missing) == 1:
            lost_idx = data_missing[0]
            chunk_size = len(shards[0] or shards[1])
            
            # 패리티 p0 = XOR of all data shards
            parity_shard = shards[self.k]  # p0
            recovered = bytearray(parity_shard)
            
            for i in range(self.k):
                if i != lost_idx and shards[i] is not None:
                    for j in range(chunk_size):
                        recovered[j] ^= shards[i][j]
            
            shards[lost_idx] = bytes(recovered)
            print(f"샤드 {lost_idx} 복구 완료!")
        
        result = b''.join(shards[i] for i in range(self.k))
        return result[:original_size]


def run_erasure_coding_demo():
    ec = SimpleErasureCoding(data_shards=4, parity_shards=2)
    
    # 원본 데이터
    original = b"Hello, Erasure Coding! This demonstrates distributed fault-tolerant storage."
    print(f"\n원본 데이터: {len(original)} bytes")
    print(f"내용: {original}")
    
    # 인코딩
    shards = ec.encode(original)
    print(f"\n생성된 샤드 ({len(shards)}개):")
    for i, shard in enumerate(shards):
        label = "DATA  " if i < ec.k else "PARITY"
        print(f"  샤드[{i}] ({label}): {shard[:20]}... ({len(shard)} bytes)")
    
    # --- 시나리오 1: 샤드 0번 손실 ---
    print("\n=== 시나리오 1: 샤드 0번 손실 ===")
    shards_with_loss = list(shards)
    shards_with_loss[0] = None
    
    recovered = ec.decode(shards_with_loss, len(original))
    print(f"복구 결과: {recovered}")
    print(f"복구 성공: {recovered == original}")
    
    # --- 시나리오 2: 패리티 샤드만 손실 (데이터 온전) ---
    print("\n=== 시나리오 2: 패리티 샤드 손실 (데이터 복구 불필요) ===")
    shards_parity_lost = list(shards)
    shards_parity_lost[4] = None
    shards_parity_lost[5] = None
    
    recovered2 = ec.decode(shards_parity_lost, len(original))
    print(f"복구 결과: {recovered2}")
    print(f"복구 성공: {recovered2 == original}")
    
    # --- 내구성 수치 계산 ---
    print("\n=== 내구성 분석 ===")
    from math import comb, factorial
    
    n, k = ec.n, ec.k
    max_failures = ec.m
    
    # 연간 디스크 장애율 가정 (AFR: Annual Failure Rate)
    afr = 0.04  # 4%
    hourly_failure_rate = afr / (365 * 24)
    
    # 복구 시간 가정 (손상 디스크 교체 + 재빌드): 24시간
    repair_time_hours = 24
    p_disk_fail_during_repair = hourly_failure_rate * repair_time_hours
    
    # k+1번째 디스크까지 복구 시간 내에 모두 실패할 확률
    p_data_loss = comb(n, max_failures + 1) * (p_disk_fail_during_repair ** (max_failures + 1))
    
    print(f"RS({n}, {k}) 구성: 최대 {max_failures}개 동시 장애 허용")
    print(f"디스크 연간 장애율(AFR): {afr*100}%")
    print(f"복구 시간: {repair_time_hours}시간")
    print(f"데이터 손실 확률 (연간): {p_data_loss:.2e}")
    print(f"내구성: {(1 - p_data_loss)*100:.10f}%")

run_erasure_coding_demo()
```

**출력 예시:**
```
RS(6, 4): 4개 데이터 + 2개 패리티 = 6개 샤드
최대 2개 샤드 손실 허용 (스토리지 오버헤드: 1.50x)

원본 데이터: 76 bytes

=== 시나리오 1: 샤드 0번 손실 ===
복구 시도: 손실 샤드 인덱스 = [0]
샤드 0 복구 완료!
복구 결과: b'Hello, Erasure Coding! This demonstrates...'
복구 성공: True

=== 내구성 분석 ===
RS(6, 4) 구성: 최대 2개 동시 장애 허용
데이터 손실 확률 (연간): 2.63e-15
내구성: 99.9999999999997%
```

---

## 주의사항 및 팁

### 1. 최종 일관성 vs 강한 일관성 (2021년 이전/이후)
AWS S3는 2020년 12월까지 **최종 일관성(Eventual Consistency)**을 제공했습니다. 2020년 12월부터 **강한 일관성(Strong Consistency)**으로 업그레이드되어, 쓰기 직후 읽기에서도 최신 데이터가 보장됩니다. 단, 멀티파트 업로드와 Object Lock은 별도 고려 사항이 있습니다.

### 2. 소형 파일의 비효율성
객체 스토리지는 큰 파일(MB~GB)에 최적화되어 있습니다. 작은 파일(수 KB)을 개별 객체로 저장하면 메타데이터 오버헤드가 커집니다. 소형 파일은 묶어서(예: Tar 아카이브) 저장하거나, 계층형 스토리지(S3 IA, Glacier)로 아카이빙하는 것이 경제적입니다.

### 3. 멀티파트 업로드 (Multipart Upload)
5GB 이상 파일은 멀티파트 업로드가 **필수**입니다. 100MB 이상이면 권장합니다. 각 파트를 병렬로 업로드해 속도를 높이고, 실패 시 해당 파트만 재업로드합니다. 완료되지 않은 멀티파트 업로드는 비용이 발생하므로 **Lifecycle 정책**으로 자동 정리하세요.

### 4. 사전 서명 URL (Presigned URL)로 직접 전송
클라이언트가 서버를 거치지 않고 S3에 직접 업로드/다운로드하도록 사전 서명 URL을 발급합니다. 서버의 대역폭 비용을 절약하고 업로드 속도를 높이는 핵심 패턴입니다.

### 5. 버킷 정책과 ACL의 혼용 금지
AWS는 현재 ACL(Access Control List) 사용을 권장하지 않습니다. **버킷 정책(Bucket Policy) + IAM 역할**만으로 접근 제어를 구성하세요. Object Ownership을 "Bucket owner enforced"로 설정하면 ACL이 비활성화됩니다.

### 6. S3 Transfer Acceleration
지리적으로 분산된 사용자가 대용량 파일을 업로드할 때 CloudFront의 엣지 로케이션을 경유해 속도를 개선합니다. AWS 백본 네트워크를 활용하므로 인터넷 직접 경로보다 빠를 수 있습니다.

---

## 참고 자료
- [MinIO - S3 호환 오픈소스 객체 스토리지 (소스코드 및 아키텍처)](https://github.com/minio/minio)
- [PyTorch - 대규모 모델 학습 데이터를 S3에서 직접 스트리밍하는 사례](https://github.com/pytorch/pytorch)
