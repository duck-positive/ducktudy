---
layout: post
title: "Android Nearby Connections API 심화: Wi-Fi·Bluetooth를 통합한 오프라인 P2P 통신 완전 정복"
date: 2026-12-07
categories: [android]
tags: [android, nearby-connections, p2p, bluetooth, wifi, kotlin, google-play-services]
---

Google Nearby Connections API는 Wi-Fi, Bluetooth Classic, BLE, Wi-Fi Direct를 하나의 통합 인터페이스로 추상화한 고수준 P2P 통신 API입니다. 인터넷 연결 없이도 같은 공간에 있는 여러 Android 기기가 서로를 발견하고, 연결하며, 데이터를 교환할 수 있게 해줍니다. 이 글에서는 API의 핵심 개념부터 실제 구현, 권한 처리, 주의사항까지 심층적으로 살펴봅니다.

## 개념 설명

### Nearby Connections API란?

기존의 Bluetooth API, BLE API, Wi-Fi Direct API를 직접 사용하면 기기 발견, 페어링, 연결 관리, 최적 전송 채널 선택 등을 모두 직접 구현해야 했습니다. 코드 복잡도가 높고 기기 호환성 문제가 잦았습니다. Nearby Connections API는 이 모든 복잡성을 내부적으로 처리하며, 개발자는 비즈니스 로직에만 집중할 수 있습니다.

API의 동작 흐름은 크게 세 단계로 나뉩니다:

1. **광고(Advertising)**: 한쪽 기기가 자신을 발견 가능한 상태로 만듭니다.
2. **탐색(Discovery)**: 다른 기기가 광고 중인 기기를 찾습니다.
3. **연결 & 페이로드 전송(Connection & Payload)**: 발견한 기기와 연결을 맺고 데이터를 교환합니다.

### ConnectionsStrategy: 토폴로지 선택

API를 시작하기 전에 반드시 연결 전략(Strategy)을 선택해야 합니다. 세 가지 전략이 있으며, 한번 설정한 전략은 세션 내에서 변경할 수 없습니다.

| 전략 | 설명 | 적합한 사용 사례 |
|------|------|----------------|
| `P2P_CLUSTER` | N:N 완전 연결 메시(Mesh) | 보드게임, 파티 앱 |
| `P2P_STAR` | 1:N Hub-Spoke | 파일 공유, 프레젠테이션 제어 |
| `P2P_POINT_TO_POINT` | 1:1 직접 연결 (최고 대역폭) | 대용량 파일 직접 전송 |

- **P2P_CLUSTER**: 모든 기기가 동시에 광고하고 탐색하여 서로 연결됩니다. N:N 완전 연결이 가능하지만 대역폭은 세 가지 중 가장 낮습니다.
- **P2P_STAR**: 하나의 호스트 기기가 광고하고 나머지 기기들이 연결됩니다. 호스트 기기에 부하가 집중됩니다.
- **P2P_POINT_TO_POINT**: 두 기기 간 가장 빠른 대역폭의 1:1 연결을 제공합니다.

### Payload 타입

Nearby Connections API는 세 가지 Payload 타입을 지원합니다:

- **BYTES**: 소용량 데이터(최대 약 1MB). 직렬화된 JSON, 짧은 명령어, 상태 동기화 메시지 등에 사용합니다.
- **FILE**: 대용량 파일 전송. API가 내부적으로 청크(Chunk) 단위로 분할 전송하며, `PayloadTransferUpdate`로 진행 상황을 추적할 수 있습니다.
- **STREAM**: `InputStream`을 통한 실시간 스트리밍 데이터 전송. 오디오·비디오 등 연속적인 데이터에 사용합니다.

---

## 왜 필요한가?

Nearby Connections API가 주목받는 대표적인 사용 사례를 살펴봅니다.

**1. 오프라인 멀티플레이어 게임**: 인터넷 연결 없이도 같은 공간에 있는 플레이어들이 P2P_CLUSTER 전략으로 실시간 게임 상태를 공유할 수 있습니다.

**2. 대용량 파일 직접 전송**: 사진, 동영상 등을 클라우드 서버를 거치지 않고 기기 간에 직접 고속으로 전송합니다. P2P_POINT_TO_POINT 전략과 FILE Payload를 조합하면 Wi-Fi Direct 수준의 속도를 얻을 수 있습니다.

**3. 협업 기반 기기 제어**: P2P_STAR 전략으로 하나의 허브 기기에 여러 클라이언트가 연결되어 IoT 센서 데이터 집계, 멀티스크린 프레젠테이션 제어 등을 구현할 수 있습니다.

**4. 비상 통신(재난 대응)**: 인터넷 인프라가 없는 상황에서도 Nearby Connections를 통해 근거리 메시 네트워크를 형성하여 메시지를 릴레이 전달할 수 있습니다.

Bluetooth Classic이나 BLE로 직접 구현하는 것에 비해 Nearby Connections API는 다음 이점을 제공합니다:

- 별도 페어링 과정 불필요
- 연결 가능성에 따라 Wi-Fi Direct, BLE, Bluetooth Classic을 자동으로 선택
- 완전 암호화된 채널
- 단순화된 콜백 기반 인터페이스

---

## 실제 구현 예제

### 사전 준비: 의존성 및 권한 설정

`build.gradle.kts`에 의존성을 추가합니다:

```kotlin
dependencies {
    implementation("com.google.android.gms:play-services-nearby:19.3.0")
}
```

`AndroidManifest.xml`에 필요한 권한을 선언합니다. Android 버전마다 필요한 권한이 다르므로 주의해야 합니다:

```xml
<!-- 공통 권한 -->
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.BLUETOOTH"
    android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN"
    android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.CHANGE_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

<!-- Android 12+ (API 31+) 필수 -->
<uses-permission android:name="android.permission.BLUETOOTH_ADVERTISE" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
<uses-permission android:name="android.permission.BLUETOOTH_SCAN"
    android:usesPermissionFlags="neverForLocation" />

<!-- Android 13+ (API 33+) 근거리 Wi-Fi 권한 -->
<uses-permission android:name="android.permission.NEARBY_WIFI_DEVICES"
    android:usesPermissionFlags="neverForLocation" />
```

### 예제 1: Advertiser (서버 역할 — P2P_STAR 허브 기기)

허브 역할을 하는 기기가 자신을 광고하고, 연결 요청을 수락하여 메시지를 모든 클라이언트에게 브로드캐스트하는 전체 구현입니다:

```kotlin
class NearbyAdvertiser(
    private val context: Context,
    private val serviceId: String = "com.example.myapp.nearby",
    private val localEndpointName: String = Build.MODEL
) {
    private val connectionsClient = Nearby.getConnectionsClient(context)
    private val connectedEndpoints = mutableSetOf<String>()

    private val connectionLifecycleCallback = object : ConnectionLifecycleCallback() {
        override fun onConnectionInitiated(endpointId: String, info: ConnectionInfo) {
            // authenticationDigits: 양쪽 기기에서 동일한 짧은 코드 — MITM 방지 UI에 활용
            Log.d(TAG, "onConnectionInitiated: $endpointId | token=${info.authenticationDigits}")
            connectionsClient.acceptConnection(endpointId, payloadCallback)
        }

        override fun onConnectionResult(endpointId: String, result: ConnectionResolution) {
            when (result.status.statusCode) {
                ConnectionsStatusCodes.STATUS_OK -> {
                    connectedEndpoints.add(endpointId)
                    Log.d(TAG, "Connected: $endpointId | total=${connectedEndpoints.size}")
                }
                ConnectionsStatusCodes.STATUS_CONNECTION_REJECTED ->
                    Log.w(TAG, "Rejected by $endpointId")
                ConnectionsStatusCodes.STATUS_ERROR ->
                    Log.e(TAG, "Error connecting to $endpointId")
            }
        }

        override fun onDisconnected(endpointId: String) {
            connectedEndpoints.remove(endpointId)
            Log.d(TAG, "Disconnected: $endpointId")
        }
    }

    private val payloadCallback = object : PayloadCallback() {
        override fun onPayloadReceived(endpointId: String, payload: Payload) {
            if (payload.type == Payload.Type.BYTES) {
                val message = payload.asBytes()?.toString(Charsets.UTF_8) ?: return
                Log.d(TAG, "[$endpointId] $message")
            }
        }

        override fun onPayloadTransferUpdate(endpointId: String, update: PayloadTransferUpdate) {
            if (update.status == PayloadTransferUpdate.Status.SUCCESS) {
                Log.d(TAG, "Transfer complete: payloadId=${update.payloadId}")
            }
        }
    }

    fun startAdvertising() {
        val options = AdvertisingOptions.Builder()
            .setStrategy(Strategy.P2P_STAR)
            .build()

        connectionsClient.startAdvertising(
            localEndpointName, serviceId, connectionLifecycleCallback, options
        ).addOnSuccessListener {
            Log.d(TAG, "Advertising started")
        }.addOnFailureListener { e ->
            Log.e(TAG, "Advertising failed: ${e.message}")
        }
    }

    /** 연결된 모든 기기에 메시지 브로드캐스트 */
    fun broadcast(message: String) {
        val payload = Payload.fromBytes(message.toByteArray(Charsets.UTF_8))
        connectedEndpoints.forEach { connectionsClient.sendPayload(it, payload) }
    }

    fun stopAll() {
        connectionsClient.stopAllEndpoints()
        connectedEndpoints.clear()
    }

    companion object { private const val TAG = "NearbyAdvertiser" }
}
```

### 예제 2: Discoverer (클라이언트 역할) + File Payload 전송

다른 기기를 탐색하고, 연결 후 대용량 파일을 전송하면서 진행률을 추적하는 완전한 구현입니다:

```kotlin
class NearbyDiscoverer(
    private val context: Context,
    private val serviceId: String = "com.example.myapp.nearby",
    private val localEndpointName: String = Build.MODEL,
    private val onProgressUpdate: (payloadId: Long, progress: Int) -> Unit = { _, _ -> }
) {
    private val connectionsClient = Nearby.getConnectionsClient(context)
    private var connectedEndpointId: String? = null

    private val endpointDiscoveryCallback = object : EndpointDiscoveryCallback() {
        override fun onEndpointFound(endpointId: String, info: DiscoveredEndpointInfo) {
            Log.d(TAG, "Found: $endpointId (${info.endpointName})")
            connectionsClient.requestConnection(
                localEndpointName, endpointId, connectionLifecycleCallback
            ).addOnFailureListener { e ->
                Log.e(TAG, "requestConnection failed: ${e.message}")
            }
        }

        override fun onEndpointLost(endpointId: String) {
            Log.d(TAG, "Lost: $endpointId")
        }
    }

    private val connectionLifecycleCallback = object : ConnectionLifecycleCallback() {
        override fun onConnectionInitiated(endpointId: String, info: ConnectionInfo) {
            connectionsClient.acceptConnection(endpointId, payloadCallback)
        }

        override fun onConnectionResult(endpointId: String, result: ConnectionResolution) {
            if (result.status.isSuccess) {
                connectedEndpointId = endpointId
                connectionsClient.stopDiscovery()  // 연결 후 탐색 중단으로 배터리 절약
                Log.d(TAG, "Connected to $endpointId")
            }
        }

        override fun onDisconnected(endpointId: String) {
            connectedEndpointId = null
        }
    }

    private val payloadCallback = object : PayloadCallback() {
        override fun onPayloadReceived(endpointId: String, payload: Payload) {
            Log.d(TAG, "Payload received: type=${payload.type}, id=${payload.id}")
        }

        override fun onPayloadTransferUpdate(endpointId: String, update: PayloadTransferUpdate) {
            val total = update.totalBytes
            if (total > 0) {
                val progress = ((update.bytesTransferred.toDouble() / total) * 100).toInt()
                onProgressUpdate(update.payloadId, progress)
            }
            if (update.status == PayloadTransferUpdate.Status.SUCCESS) {
                Log.d(TAG, "File transfer complete: id=${update.payloadId}")
            }
        }
    }

    fun startDiscovery() {
        val options = DiscoveryOptions.Builder()
            .setStrategy(Strategy.P2P_STAR)
            .build()

        connectionsClient.startDiscovery(serviceId, endpointDiscoveryCallback, options)
            .addOnSuccessListener { Log.d(TAG, "Discovery started") }
            .addOnFailureListener { e -> Log.e(TAG, "Discovery failed: ${e.message}") }
    }

    /** ContentResolver Uri → ParcelFileDescriptor → FILE Payload 전송 */
    fun sendFile(uri: Uri) {
        val endpointId = connectedEndpointId ?: return
        val pfd = context.contentResolver.openFileDescriptor(uri, "r") ?: return
        val payload = Payload.fromFile(pfd)
        connectionsClient.sendPayload(endpointId, payload)
            .addOnSuccessListener { Log.d(TAG, "File payload queued: id=${payload.id}") }
            .addOnFailureListener { e -> Log.e(TAG, "File send error: ${e.message}") }
    }

    fun disconnect() {
        connectedEndpointId?.let { connectionsClient.disconnectFromEndpoint(it) }
    }

    companion object { private const val TAG = "NearbyDiscoverer" }
}
```

---

## 주의사항 및 팁

### 1. Android 버전별 런타임 권한 처리

Android 12(API 31)부터 Bluetooth 권한 체계가 완전히 변경되었습니다. `BLUETOOTH_ADVERTISE`, `BLUETOOTH_CONNECT`, `BLUETOOTH_SCAN`을 런타임에 요청해야 하며, Android 13(API 33)부터는 `NEARBY_WIFI_DEVICES`도 필요합니다. 버전별 분기 처리는 다음과 같이 구현합니다:

```kotlin
fun requiredPermissions(): Array<String> = buildList {
    add(Manifest.permission.ACCESS_FINE_LOCATION)
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
        add(Manifest.permission.BLUETOOTH_ADVERTISE)
        add(Manifest.permission.BLUETOOTH_CONNECT)
        add(Manifest.permission.BLUETOOTH_SCAN)
    }
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
        add(Manifest.permission.NEARBY_WIFI_DEVICES)
    }
}.toTypedArray()
```

### 2. 리소스 정리 (배터리 누수 방지)

Activity/Fragment가 종료되거나 더 이상 연결이 필요 없을 때 반드시 `stopAllEndpoints()` 또는 개별 `stopAdvertising()` / `stopDiscovery()`를 호출해야 합니다. 그렇지 않으면 Bluetooth와 Wi-Fi 라디오가 계속 활성 상태를 유지하여 심각한 배터리 소모를 일으킵니다. `Lifecycle.addObserver`를 활용하면 자동으로 정리할 수 있습니다.

### 3. 인증 토큰(authenticationDigits) 활용

`onConnectionInitiated` 콜백에서 `ConnectionInfo.authenticationDigits`는 연결을 시도하는 양쪽 기기에서 **동일한** 짧은 숫자 코드를 반환합니다. 이를 화면에 표시하여 사용자가 양쪽 코드가 일치하는지 확인하게 하면 중간자 공격(MITM)을 방지하는 인증 UI를 쉽게 구현할 수 있습니다. 보안이 중요한 앱이라면 반드시 활용하세요.

### 4. Payload.FILE의 Uri 처리

`Payload.fromFile()`은 `java.io.File` 또는 `android.os.ParcelFileDescriptor`를 받습니다. Android 10(API 29)부터 Scoped Storage가 적용되어 `java.io.File`로 직접 외부 저장소 파일에 접근하기 어렵습니다. `ContentResolver.openFileDescriptor(uri, "r")`로 `ParcelFileDescriptor`를 획득하여 `Payload.fromFile(pfd)`에 전달하는 방식을 사용하세요.

### 5. 동시 연결 개수 한계

`P2P_STAR` 전략에서 허브 기기의 동시 연결 개수는 Wi-Fi Direct Group Owner 한계인 최대 8개 내외로 기기 하드웨어에 따라 다릅니다. 대규모 멀티플레이어가 필요하다면 여러 허브를 계층 구조로 구성하는 패턴을 고려하세요.

### 6. 백그라운드 동작 제한

Android 8(API 26) 이상에서 앱이 백그라운드 상태가 되면 Nearby Connections의 광고/탐색이 제한될 수 있습니다. 연결 유지가 필요한 경우 `ForegroundService`로 감싸야 하며, 사용자에게 알림(Notification)을 통해 서비스가 실행 중임을 명확히 알려야 합니다.

### 7. 에러 코드 처리

`ConnectionsStatusCodes`에 정의된 에러 코드를 확인하세요. 주요 에러:
- `STATUS_BLUETOOTH_ERROR`: 블루투스 하드웨어 문제
- `STATUS_CONNECTION_REJECTED`: 상대방 기기가 연결 거부
- `STATUS_ENDPOINT_IO_ERROR`: 페이로드 전송 중 I/O 오류
- `STATUS_OUT_OF_ORDER_API_CALL`: API 호출 순서 위반 (광고 없이 연결 요청 등)

---

Nearby Connections API는 한 줄의 추상화로 Wi-Fi, Bluetooth, BLE의 복잡성을 감추면서도 충분한 제어권을 제공합니다. 오프라인 협업 도구나 근거리 데이터 공유 기능을 구현할 때 직접적인 하드웨어 API 대신 Nearby Connections를 먼저 검토해 보세요.

## 참고 자료
- [Nearby Connections API Overview — Google Developers](https://developers.google.com/nearby/connections/overview)
- [Nearby Connections Android Get Started — Google Developers](https://developers.google.com/nearby/connections/android/get-started)
- [NearbyConnectionsWalkieTalkie Sample — GitHub](https://github.com/android/connectivity-samples/tree/main/NearbyConnectionsWalkieTalkie)
- [Android Connectivity Samples — GitHub](https://github.com/android/connectivity-samples)
