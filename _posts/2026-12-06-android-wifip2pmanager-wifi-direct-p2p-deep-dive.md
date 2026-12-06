---
layout: post
title: "Android Wi-Fi Direct 심화: WifiP2pManager로 P2P 무선 통신 완전 구현하기"
date: 2026-12-06
categories: [android]
tags: [android, wifi-direct, wifip2pmanager, p2p, kotlin, networking, connectivity]
---

Wi-Fi Direct(Wi-Fi P2P)는 Wi-Fi 액세스 포인트 없이 두 Android 기기 간에 직접 고속 무선 연결을 수립하는 기술입니다. Bluetooth보다 훨씬 빠른 전송 속도(최대 250Mbps)와 BLE보다 긴 도달 거리(최대 200m)를 제공하면서도, 별도의 인프라가 필요 없다는 장점이 있습니다. 파일 공유, 멀티플레이어 게임, 화면 미러링 등 다양한 로컬 통신 시나리오에서 Wi-Fi Direct는 최적의 선택이 될 수 있습니다.

## Wi-Fi Direct란 무엇인가

Wi-Fi Direct는 Wi-Fi Alliance가 정의한 표준으로, Android에서는 `android.net.wifi.p2p` 패키지를 통해 접근합니다. 연결이 수립되면 두 기기 중 하나가 **Group Owner(GO)**가 되어 소프트웨어 액세스 포인트 역할을 하고, 나머지 기기가 클라이언트가 됩니다. Group Owner의 IP 주소는 항상 `192.168.49.1`로 고정되어 있어 클라이언트 측에서 서버 주소를 쉽게 알 수 있습니다.

Wi-Fi Direct를 활용하면 다음이 가능합니다:

- 인터넷 연결 없이 로컬 기기 간 대용량 파일 전송
- 사설 네트워크를 통한 멀티플레이어 게임
- IoT 기기와 직접 통신하는 앱 개발
- 오프라인 환경에서의 데이터 동기화

## 왜 Wi-Fi Direct인가

| 기술 | 속도 | 거리 | 인프라 필요 | 연결 수립 시간 |
|---|---|---|---|---|
| Bluetooth Classic | ~3 Mbps | ~10m | 불필요 | 수 초 |
| BLE | ~1 Mbps | ~50m | 불필요 | 수백ms |
| Wi-Fi Direct | ~250 Mbps | ~200m | 불필요 | 수 초 |
| Wi-Fi (AP 경유) | ~1 Gbps | ~50m | 필요 | 즉시 |

Wi-Fi Direct는 대용량 파일 전송이나 실시간 스트리밍처럼 높은 대역폭이 필요하지만 인터넷 인프라에 의존할 수 없는 상황에서 독보적인 선택입니다.

## 권한 설정

Android 버전에 따라 필요한 권한이 다릅니다. `AndroidManifest.xml`에 다음을 추가합니다:

```xml
<uses-feature android:name="android.hardware.wifi.direct" android:required="true" />

<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />

<!-- Android 13 (API 33) 이상 -->
<uses-permission android:name="android.permission.NEARBY_WIFI_DEVICES" />
```

Android 13 이상에서는 `NEARBY_WIFI_DEVICES` 권한을 런타임에 요청해야 합니다. `usesPermissionFlags="neverForLocation"` 속성을 함께 선언하면 위치 권한 없이도 Wi-Fi Direct를 사용할 수 있습니다.

## 핵심 구성 요소 이해

Wi-Fi Direct 구현은 세 가지 핵심 컴포넌트로 이루어집니다:

1. **WifiP2pManager**: Wi-Fi P2P 프레임워크와 통신하는 메인 API
2. **WifiP2pManager.Channel**: 앱과 Wi-Fi P2P 프레임워크 사이의 통신 채널
3. **BroadcastReceiver**: P2P 상태 변경 이벤트 수신

## 실제 구현 예제 1: 피어 탐색과 연결

다음은 Wi-Fi Direct의 초기화부터 피어 탐색, 연결 수립까지의 전체 흐름을 Kotlin으로 구현한 예제입니다:

```kotlin
class WifiDirectManager(private val context: Context) {

    private val wifiP2pManager: WifiP2pManager by lazy {
        context.getSystemService(Context.WIFI_P2P_SERVICE) as WifiP2pManager
    }

    private lateinit var channel: WifiP2pManager.Channel
    private var receiver: BroadcastReceiver? = null

    private val intentFilter = IntentFilter().apply {
        addAction(WifiP2pManager.WIFI_P2P_STATE_CHANGED_ACTION)
        addAction(WifiP2pManager.WIFI_P2P_PEERS_CHANGED_ACTION)
        addAction(WifiP2pManager.WIFI_P2P_CONNECTION_CHANGED_ACTION)
        addAction(WifiP2pManager.WIFI_P2P_THIS_DEVICE_CHANGED_ACTION)
    }

    fun initialize(onPeersDiscovered: (List<WifiP2pDevice>) -> Unit,
                   onConnected: (WifiP2pInfo) -> Unit) {
        channel = wifiP2pManager.initialize(context, Looper.getMainLooper(), null)

        receiver = object : BroadcastReceiver() {
            override fun onReceive(context: Context, intent: Intent) {
                when (intent.action) {
                    WifiP2pManager.WIFI_P2P_STATE_CHANGED_ACTION -> {
                        val state = intent.getIntExtra(
                            WifiP2pManager.EXTRA_WIFI_STATE, -1
                        )
                        val isEnabled = state == WifiP2pManager.WIFI_P2P_STATE_ENABLED
                        if (!isEnabled) Log.w("WifiDirect", "Wi-Fi P2P is disabled")
                    }

                    WifiP2pManager.WIFI_P2P_PEERS_CHANGED_ACTION -> {
                        wifiP2pManager.requestPeers(channel) { peerList ->
                            onPeersDiscovered(peerList.deviceList.toList())
                        }
                    }

                    WifiP2pManager.WIFI_P2P_CONNECTION_CHANGED_ACTION -> {
                        val networkInfo = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
                            intent.getParcelableExtra(
                                WifiP2pManager.EXTRA_NETWORK_INFO, NetworkInfo::class.java
                            )
                        } else {
                            @Suppress("DEPRECATION")
                            intent.getParcelableExtra(WifiP2pManager.EXTRA_NETWORK_INFO)
                        }

                        if (networkInfo?.isConnected == true) {
                            wifiP2pManager.requestConnectionInfo(channel) { info ->
                                onConnected(info)
                            }
                        }
                    }
                }
            }
        }
    }

    fun register() {
        context.registerReceiver(receiver, intentFilter)
    }

    fun unregister() {
        receiver?.let { context.unregisterReceiver(it) }
    }

    fun discoverPeers(onSuccess: () -> Unit, onFailure: (Int) -> Unit) {
        wifiP2pManager.discoverPeers(channel, object : WifiP2pManager.ActionListener {
            override fun onSuccess() = onSuccess()
            override fun onFailure(reason: Int) = onFailure(reason)
        })
    }

    fun connect(device: WifiP2pDevice, onSuccess: () -> Unit, onFailure: (Int) -> Unit) {
        val config = WifiP2pConfig().apply {
            deviceAddress = device.deviceAddress
            wps.setup = WpsInfo.PBC  // Push Button Configuration
        }

        wifiP2pManager.connect(channel, config, object : WifiP2pManager.ActionListener {
            override fun onSuccess() = onSuccess()
            override fun onFailure(reason: Int) = onFailure(reason)
        })
    }

    fun disconnect() {
        wifiP2pManager.removeGroup(channel, object : WifiP2pManager.ActionListener {
            override fun onSuccess() = Log.d("WifiDirect", "Disconnected")
            override fun onFailure(reason: Int) = Log.e("WifiDirect", "Disconnect failed: $reason")
        })
    }
}
```

Activity에서의 사용 예시:

```kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var wifiDirectManager: WifiDirectManager

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        wifiDirectManager = WifiDirectManager(this)
        wifiDirectManager.initialize(
            onPeersDiscovered = { peers ->
                // 발견된 기기 목록 UI 업데이트
                updatePeerList(peers)
            },
            onConnected = { info ->
                if (info.isGroupOwner) {
                    // 이 기기가 Group Owner → 서버 소켓 열기
                    startServer()
                } else {
                    // 클라이언트 → Group Owner(192.168.49.1)에 연결
                    connectToServer(info.groupOwnerAddress.hostAddress)
                }
            }
        )

        // 권한 확인 후 탐색 시작
        requestPermissionsAndDiscover()
    }

    override fun onResume() {
        super.onResume()
        wifiDirectManager.register()
    }

    override fun onPause() {
        super.onPause()
        wifiDirectManager.unregister()
    }

    private fun requestPermissionsAndDiscover() {
        val permission = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            Manifest.permission.NEARBY_WIFI_DEVICES
        } else {
            Manifest.permission.ACCESS_FINE_LOCATION
        }

        if (ContextCompat.checkSelfPermission(this, permission) == PackageManager.PERMISSION_GRANTED) {
            wifiDirectManager.discoverPeers(
                onSuccess = { Log.d("WifiDirect", "Discovery started") },
                onFailure = { Log.e("WifiDirect", "Discovery failed: $it") }
            )
        } else {
            ActivityCompat.requestPermissions(this, arrayOf(permission), REQUEST_PERMISSION)
        }
    }
}
```

## 실제 구현 예제 2: 소켓을 이용한 데이터 전송

Wi-Fi Direct 연결이 수립된 후 실제 데이터를 전송하려면 소켓 통신을 사용합니다. Group Owner는 서버 소켓을, 클라이언트는 일반 소켓을 엽니다:

```kotlin
// Group Owner(서버) 측 — 별도 스레드에서 실행
class FileTransferServer(private val port: Int = 8988) {

    suspend fun waitForFile(outputDir: File): File? = withContext(Dispatchers.IO) {
        ServerSocket(port).use { serverSocket ->
            Log.d("WifiDirect", "서버 대기 중: port=$port")
            serverSocket.accept().use { client ->
                Log.d("WifiDirect", "클라이언트 연결: ${client.inetAddress}")

                val inputStream = client.getInputStream()
                val outputFile = File(outputDir, "received_${System.currentTimeMillis()}.bin")

                FileOutputStream(outputFile).use { fos ->
                    val buffer = ByteArray(8192)
                    var bytesRead: Int
                    var totalBytes = 0L

                    while (inputStream.read(buffer).also { bytesRead = it } != -1) {
                        fos.write(buffer, 0, bytesRead)
                        totalBytes += bytesRead
                    }

                    Log.d("WifiDirect", "수신 완료: ${totalBytes}bytes → ${outputFile.path}")
                }
                outputFile
            }
        }
    }
}

// 클라이언트 측 — Group Owner IP는 항상 192.168.49.1
class FileTransferClient(
    private val serverAddress: String,
    private val port: Int = 8988
) {
    suspend fun sendFile(file: File): Boolean = withContext(Dispatchers.IO) {
        try {
            Socket().use { socket ->
                // 연결 타임아웃 5초 설정
                socket.connect(InetSocketAddress(serverAddress, port), 5000)

                val outputStream = socket.getOutputStream()
                FileInputStream(file).use { fis ->
                    val buffer = ByteArray(8192)
                    var bytesRead: Int
                    var totalSent = 0L

                    while (fis.read(buffer).also { bytesRead = it } != -1) {
                        outputStream.write(buffer, 0, bytesRead)
                        totalSent += bytesRead
                    }

                    outputStream.flush()
                    Log.d("WifiDirect", "전송 완료: ${totalSent}bytes")
                }
                true
            }
        } catch (e: Exception) {
            Log.e("WifiDirect", "전송 실패: ${e.message}")
            false
        }
    }
}

// 사용 예시 (Activity/ViewModel에서)
fun handleConnection(info: WifiP2pInfo, fileToSend: File, outputDir: File) {
    lifecycleScope.launch {
        if (info.isGroupOwner) {
            val server = FileTransferServer()
            val receivedFile = server.waitForFile(outputDir)
            receivedFile?.let { showToast("파일 수신 완료: ${it.name}") }
        } else {
            val client = FileTransferClient(info.groupOwnerAddress.hostAddress!!)
            val success = client.sendFile(fileToSend)
            if (success) showToast("파일 전송 완료")
        }
    }
}
```

## 주의사항과 팁

### 1. Group Owner 선택권 활용

기본적으로 Group Owner는 협상(negotiation)으로 결정되지만, `WifiP2pConfig`의 `groupOwnerIntent` 값(0~15)으로 의도를 표현할 수 있습니다. 15가 가장 강한 Group Owner 의향이고, 0이 가장 낮습니다:

```kotlin
val config = WifiP2pConfig().apply {
    deviceAddress = device.deviceAddress
    groupOwnerIntent = 15  // 이 기기가 Group Owner가 되길 강하게 원함
    wps.setup = WpsInfo.PBC
}
```

서버 역할을 고정하고 싶은 기기(예: TV, 스마트 허브)에서는 항상 높은 값을 설정하세요.

### 2. Android 10 이상의 MAC 주소 무작위화

Android 10(API 29)부터 Wi-Fi P2P 탐색 중 MAC 주소가 무작위화됩니다. 따라서 `device.deviceAddress`를 기기를 영구 식별하는 용도로 사용해서는 안 됩니다. 대신 연결 후 소켓 통신에서 별도의 기기 ID를 교환하세요.

### 3. 배터리 절약: 탐색 중지 타이밍

`discoverPeers()`는 계속 활성화되어 있으면 배터리를 크게 소모합니다. 연결이 수립된 후에는 반드시 `stopPeerDiscovery()`를 호출하세요:

```kotlin
wifiP2pManager.connect(channel, config, object : WifiP2pManager.ActionListener {
    override fun onSuccess() {
        // 연결 시도 성공 → 탐색 중지
        wifiP2pManager.stopPeerDiscovery(channel, null)
    }
    override fun onFailure(reason: Int) { /* 처리 */ }
})
```

### 4. 연결 해제와 그룹 삭제

앱 종료 시 반드시 `removeGroup()`을 호출해 Wi-Fi P2P 그룹을 명시적으로 해제해야 합니다. 그렇지 않으면 연결이 오랫동안 유지되어 다른 연결을 방해하고 배터리를 소모합니다.

### 5. 에뮬레이터 미지원

Wi-Fi Direct는 실제 하드웨어가 필요합니다. 에뮬레이터에서는 테스트할 수 없으므로, 반드시 두 대의 실물 Android 기기로 테스트하세요.

### 6. 실패 코드 디버깅

`ActionListener.onFailure(int reason)` 콜백에서 받는 실패 코드는 세 가지입니다:
- `ERROR (0)`: 내부 오류
- `P2P_UNSUPPORTED (1)`: 현재 기기가 Wi-Fi P2P를 지원하지 않음
- `BUSY (2)`: 프레임워크가 다른 요청 처리 중 (재시도 필요)

```kotlin
override fun onFailure(reason: Int) {
    val message = when (reason) {
        WifiP2pManager.ERROR -> "내부 오류"
        WifiP2pManager.P2P_UNSUPPORTED -> "Wi-Fi Direct 미지원 기기"
        WifiP2pManager.BUSY -> "프레임워크 사용 중 (잠시 후 재시도)"
        else -> "알 수 없는 오류: $reason"
    }
    Log.e("WifiDirect", "실패: $message")
}
```

## 마무리

Android Wi-Fi Direct는 `WifiP2pManager`와 `BroadcastReceiver`를 중심으로 동작하는 강력한 로컬 P2P 통신 수단입니다. 초기 설정과 권한 처리가 까다롭지만, 한번 연결이 수립되면 소켓 프로그래밍으로 간단히 대용량 데이터를 주고받을 수 있습니다. 특히 Android 13 이후의 `NEARBY_WIFI_DEVICES` 권한과 MAC 무작위화 변경 사항을 반드시 숙지하고, 실제 기기에서 충분히 테스트하는 것이 중요합니다.

## 참고 자료
- [Android 공식 가이드 - Wi-Fi Direct로 P2P 연결 만들기](https://developer.android.com/develop/connectivity/wifi/wifi-direct)
- [WifiP2pManager API 레퍼런스](https://developer.android.com/reference/kotlin/android/net/wifi/p2p/WifiP2pManager)
- [Wi-Fi P2P 개요 (android.net.wifi.p2p 패키지)](https://developer.android.com/develop/connectivity/wifi/wifip2p)
- [Wi-Fi Direct 아키텍처 (AOSP)](https://source.android.com/docs/core/connect/wifi-direct)
