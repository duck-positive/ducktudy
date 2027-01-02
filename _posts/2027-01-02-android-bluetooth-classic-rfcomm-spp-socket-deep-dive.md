---
layout: post
title: "Android Bluetooth Classic 심화: BluetoothAdapter, RFCOMM 소켓, SPP 프로파일로 기기 간 통신 완전 정복"
date: 2027-01-02
categories: [android]
tags: [android, bluetooth, rfcomm, spp, kotlin, coroutines, socket, networking]
---

안드로이드는 두 가지 방식의 블루투스를 지원한다. BLE(Bluetooth Low Energy)와 **Classic Bluetooth**다. BLE는 저전력 센서 데이터 수집에 강점이 있고, Classic Bluetooth는 **지속적인 스트리밍 데이터 전송**에 적합하다. 프린터, HC-05/HC-06 모듈, 차량 OBD-II 단말기, 일부 헤드셋처럼 RFCOMM 기반 Serial Port Profile(SPP)을 사용하는 기기와 통신할 때는 여전히 Classic Bluetooth API가 필수다.

이 글에서는 Android Classic Bluetooth의 내부 동작 원리부터 `BluetoothServerSocket` / `BluetoothSocket` 기반 서버·클라이언트 구현, 데이터 스트리밍, Kotlin Coroutine과의 통합, 그리고 실무에서 자주 만나는 함정까지 완전히 정복한다.

---

## 1. 왜 Classic Bluetooth인가?

### BLE와의 근본적 차이

| 구분 | Classic Bluetooth (BR/EDR) | BLE |
|---|---|---|
| 프로파일 | A2DP, HFP, SPP, HID, … | GATT 기반 커스텀 서비스 |
| 전송 속도 | 최대 3 Mbps (EDR) | 최대 2 Mbps (Bluetooth 5) |
| 레이턴시 | 수십 ms | 수 ms (커넥션 인터벌에 의존) |
| 채널 수 | 채널당 클라이언트 1개 (RFCOMM) | 특성(Characteristic) 기반 다중 |
| 주 용도 | 파일 전송, 오디오 스트리밍, 시리얼 통신 | 센서, 비콘, 저전력 알림 |

RFCOMM(Radio Frequency Communication)은 블루투스 위에서 TCP 소켓과 유사한 **스트림 지향 양방향 채널**을 제공한다. SPP(Serial Port Profile)는 RFCOMM 위에 올라오는 프로파일로, PC의 COM 포트처럼 작동한다. Android의 `BluetoothSocket` API는 이 RFCOMM 채널을 Java `InputStream`/`OutputStream`으로 추상화한다.

### 언제 Classic Bluetooth를 선택해야 하나?

- HC-05/HC-06 같은 **UART-to-Bluetooth 모듈**과 통신 (아두이노, 임베디드 시스템)
- OBD-II ELM327 단말기로 **차량 진단 데이터** 수집
- Bluetooth 프린터에 **ESC/POS 명령어** 전송
- 블루투스 **키보드, 마우스** (HID 프로파일)
- 두 Android 기기 간 **파일 전송** 또는 **게임 피어 투 피어**

---

## 2. 권한과 AndroidManifest 설정

Android 12(API 31)부터 블루투스 권한 체계가 완전히 바뀌었다.

```xml
<!-- AndroidManifest.xml -->

<!-- API 31 미만에서 필요 -->
<uses-permission android:name="android.permission.BLUETOOTH"
    android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN"
    android:maxSdkVersion="30" />

<!-- API 28 이하에서 기기 검색에 필요 -->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"
    android:maxSdkVersion="28"/>

<!-- API 29-30에서 검색에 필요 -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"
    android:maxSdkVersion="30" />

<!-- API 31+ 에서 필요한 새 권한 -->
<uses-permission android:name="android.permission.BLUETOOTH_SCAN"
    android:usesPermissionFlags="neverForLocation" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
<uses-permission android:name="android.permission.BLUETOOTH_ADVERTISE" />

<uses-feature android:name="android.hardware.bluetooth" android:required="true" />
```

런타임 권한 요청:

```kotlin
// Android 12+ 에서는 BLUETOOTH_CONNECT, BLUETOOTH_SCAN 런타임 요청 필수
private val btPermissionLauncher = registerForActivityResult(
    ActivityResultContracts.RequestMultiplePermissions()
) { permissions ->
    val allGranted = permissions.all { it.value }
    if (allGranted) initBluetooth() else showPermissionDeniedUI()
}

private fun requestBluetoothPermissions() {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
        btPermissionLauncher.launch(
            arrayOf(
                Manifest.permission.BLUETOOTH_SCAN,
                Manifest.permission.BLUETOOTH_CONNECT,
            )
        )
    } else {
        btPermissionLauncher.launch(
            arrayOf(Manifest.permission.ACCESS_FINE_LOCATION)
        )
    }
}
```

---

## 3. BluetoothAdapter 초기화와 기기 검색

```kotlin
class BluetoothRepository(private val context: Context) {

    private val bluetoothManager: BluetoothManager =
        context.getSystemService(BluetoothManager::class.java)

    val adapter: BluetoothAdapter? = bluetoothManager.adapter

    fun isSupported() = adapter != null
    fun isEnabled() = adapter?.isEnabled == true

    // 이미 페어링된 기기 목록
    @RequiresPermission(Manifest.permission.BLUETOOTH_CONNECT)
    fun getBondedDevices(): Set<BluetoothDevice> =
        adapter?.bondedDevices ?: emptySet()

    // 블루투스 활성화 요청 (사용자 동의 필요)
    fun requestEnable(launcher: ActivityResultLauncher<Intent>) {
        if (isSupported() && !isEnabled()) {
            launcher.launch(Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE))
        }
    }

    // 기기 검색 시작 (BroadcastReceiver로 결과 수신)
    @RequiresPermission(Manifest.permission.BLUETOOTH_SCAN)
    fun startDiscovery() = adapter?.startDiscovery()

    @RequiresPermission(Manifest.permission.BLUETOOTH_SCAN)
    fun cancelDiscovery() = adapter?.cancelDiscovery()
}
```

검색 결과는 `BroadcastReceiver`로 수신한다:

```kotlin
val discoveryReceiver = object : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        when (intent.action) {
            BluetoothDevice.ACTION_FOUND -> {
                val device: BluetoothDevice? =
                    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
                        intent.getParcelableExtra(
                            BluetoothDevice.EXTRA_DEVICE,
                            BluetoothDevice::class.java
                        )
                    } else {
                        @Suppress("DEPRECATION")
                        intent.getParcelableExtra(BluetoothDevice.EXTRA_DEVICE)
                    }
                val rssi = intent.getShortExtra(BluetoothDevice.EXTRA_RSSI, Short.MIN_VALUE)
                device?.let { onDeviceFound(it, rssi.toInt()) }
            }
            BluetoothAdapter.ACTION_DISCOVERY_FINISHED -> onDiscoveryFinished()
        }
    }
}

context.registerReceiver(discoveryReceiver, IntentFilter().apply {
    addAction(BluetoothDevice.ACTION_FOUND)
    addAction(BluetoothAdapter.ACTION_DISCOVERY_FINISHED)
})
```

---

## 4. 코드 예제 1 — RFCOMM 연결 관리자 (Kotlin Coroutine 통합)

서버와 클라이언트 모두를 하나의 `BluetoothConnectionManager`로 캡슐화한 실전 코드다.

```kotlin
import android.bluetooth.*
import android.util.Log
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*
import java.io.IOException
import java.io.InputStream
import java.io.OutputStream
import java.util.UUID

private const val TAG = "BtConnectionManager"

// SPP(Serial Port Profile) 표준 UUID
val SPP_UUID: UUID = UUID.fromString("00001101-0000-1000-8000-00805F9B34FB")

sealed class BtState {
    object Idle : BtState()
    data class Connecting(val device: BluetoothDevice) : BtState()
    data class Connected(val device: BluetoothDevice) : BtState()
    data class Error(val message: String) : BtState()
}

class BluetoothConnectionManager(
    private val adapter: BluetoothAdapter,
    private val scope: CoroutineScope,
    private val dispatcher: CoroutineDispatcher = Dispatchers.IO
) {
    private val _state = MutableStateFlow<BtState>(BtState.Idle)
    val state: StateFlow<BtState> = _state.asStateFlow()

    private val _incomingData = MutableSharedFlow<ByteArray>(extraBufferCapacity = 64)
    val incomingData: SharedFlow<ByteArray> = _incomingData.asSharedFlow()

    private var socket: BluetoothSocket? = null
    private var inputStream: InputStream? = null
    private var outputStream: OutputStream? = null
    private var serverSocket: BluetoothServerSocket? = null
    private var readJob: Job? = null

    // ─── 클라이언트: 원격 기기에 연결 ───────────────────────────────────
    @RequiresPermission(Manifest.permission.BLUETOOTH_CONNECT)
    fun connectToDevice(device: BluetoothDevice, uuid: UUID = SPP_UUID) {
        scope.launch(dispatcher) {
            _state.value = BtState.Connecting(device)
            adapter.cancelDiscovery()   // 탐색 중이면 연결 속도 저하 방지

            runCatching {
                val sock = device.createRfcommSocketToServiceRecord(uuid)
                sock.connect()          // 블로킹 콜 — IO 스레드에서 실행
                sock
            }.onSuccess { sock ->
                onSocketConnected(sock, device)
            }.onFailure { e ->
                Log.e(TAG, "Connection failed", e)
                _state.value = BtState.Error(e.message ?: "Connection failed")
            }
        }
    }

    // ─── 서버: 들어오는 연결 수락 ───────────────────────────────────────
    @RequiresPermission(Manifest.permission.BLUETOOTH_CONNECT)
    fun startServer(serviceName: String, uuid: UUID = SPP_UUID) {
        scope.launch(dispatcher) {
            runCatching {
                serverSocket = adapter.listenUsingRfcommWithServiceRecord(serviceName, uuid)
                Log.d(TAG, "Server socket opened, waiting for connection…")
                val sock = serverSocket!!.accept()   // 블로킹
                serverSocket?.close()                // 단일 클라이언트만 허용
                sock
            }.onSuccess { sock ->
                val remoteDevice = sock.remoteDevice
                onSocketConnected(sock, remoteDevice)
            }.onFailure { e ->
                Log.e(TAG, "Server accept failed", e)
                _state.value = BtState.Error(e.message ?: "Server accept failed")
            }
        }
    }

    // ─── 연결 성공 후 공통 처리 ─────────────────────────────────────────
    private fun onSocketConnected(sock: BluetoothSocket, device: BluetoothDevice) {
        socket = sock
        inputStream = sock.getInputStream()
        outputStream = sock.getOutputStream()
        _state.value = BtState.Connected(device)
        startReading()
    }

    // ─── 백그라운드 수신 루프 ───────────────────────────────────────────
    private fun startReading() {
        readJob = scope.launch(dispatcher) {
            val buffer = ByteArray(1024)
            while (isActive) {
                val bytesRead = runCatching { inputStream?.read(buffer) ?: -1 }
                    .getOrElse { e ->
                        if (isActive) {
                            Log.e(TAG, "Read error", e)
                            _state.value = BtState.Error("Read error: ${e.message}")
                        }
                        -1
                    }
                if (bytesRead == -1) break
                if (bytesRead > 0) {
                    _incomingData.emit(buffer.copyOf(bytesRead))
                }
            }
        }
    }

    // ─── 데이터 송신 ────────────────────────────────────────────────────
    suspend fun send(data: ByteArray): Result<Unit> = withContext(dispatcher) {
        runCatching {
            outputStream?.write(data) ?: throw IOException("Not connected")
            outputStream?.flush()
        }
    }

    // ─── 연결 종료 ──────────────────────────────────────────────────────
    fun disconnect() {
        readJob?.cancel()
        runCatching { socket?.close() }
        runCatching { serverSocket?.close() }
        socket = null
        inputStream = null
        outputStream = null
        _state.value = BtState.Idle
    }
}
```

### 사용 예시 (ViewModel)

```kotlin
class DeviceViewModel(
    private val manager: BluetoothConnectionManager
) : ViewModel() {

    val state = manager.state
    val receivedLines = manager.incomingData
        .map { bytes -> String(bytes, Charsets.UTF_8) }
        .shareIn(viewModelScope, SharingStarted.Eagerly, replay = 20)

    fun connect(device: BluetoothDevice) = manager.connectToDevice(device)

    fun sendCommand(command: String) {
        viewModelScope.launch {
            val data = (command + "\r\n").toByteArray(Charsets.UTF_8)
            manager.send(data).onFailure { e ->
                Log.e("DeviceViewModel", "Send failed", e)
            }
        }
    }

    override fun onCleared() {
        super.onCleared()
        manager.disconnect()
    }
}
```

---

## 5. 코드 예제 2 — 채팅 앱: 프로토콜 프레이밍과 Flow 연산자

실제 스트리밍 데이터는 **패킷 경계**가 모호하다. TCP처럼 `read()`가 원하는 만큼의 바이트를 한 번에 돌려주지 않을 수 있다. 간단한 **길이-값(LV) 프레이밍** 프로토콜로 이를 해결한다.

```
┌──────────────────────────────────────────────┐
│  [2 bytes: payload length (big-endian)] [payload bytes…] │
└──────────────────────────────────────────────┘
```

```kotlin
import java.io.DataInputStream
import java.io.DataOutputStream
import java.nio.ByteBuffer

class FramedBluetoothProtocol(private val socket: BluetoothSocket) {

    private val dataIn = DataInputStream(socket.getInputStream())
    private val dataOut = DataOutputStream(socket.getOutputStream())

    // ─── 프레임 수신 Flow ────────────────────────────────────────────
    fun receiveFrames(): Flow<ByteArray> = flow {
        while (true) {
            // 첫 2바이트 = 페이로드 길이
            val length = dataIn.readUnsignedShort()   // 블로킹
            if (length == 0 || length > 65535) continue

            val payload = ByteArray(length)
            dataIn.readFully(payload)                 // 정확히 length 바이트 읽기
            emit(payload)
        }
    }.catch { e ->
        if (e !is java.io.EOFException) throw e
        // EOF = 원격 기기가 연결을 닫았음
    }.flowOn(Dispatchers.IO)

    // ─── 프레임 송신 ─────────────────────────────────────────────────
    suspend fun sendFrame(payload: ByteArray) = withContext(Dispatchers.IO) {
        require(payload.size <= 65535) { "Payload too large" }
        dataOut.writeShort(payload.size)
        dataOut.write(payload)
        dataOut.flush()
    }

    // ─── 텍스트 편의 함수 ─────────────────────────────────────────────
    fun receiveTextFrames(): Flow<String> =
        receiveFrames().map { String(it, Charsets.UTF_8) }

    suspend fun sendText(text: String) =
        sendFrame(text.toByteArray(Charsets.UTF_8))
}
```

### Compose UI에서 채팅 목록과 연동

```kotlin
@Composable
fun ChatScreen(viewModel: ChatViewModel = hiltViewModel()) {
    val messages by viewModel.messages.collectAsStateWithLifecycle()
    val connectionState by viewModel.connectionState.collectAsStateWithLifecycle()
    var inputText by remember { mutableStateOf("") }

    Column(Modifier.fillMaxSize()) {
        // 연결 상태 표시
        AnimatedVisibility(visible = connectionState is BtState.Connected) {
            Text(
                text = "연결됨: ${(connectionState as? BtState.Connected)?.device?.name}",
                color = Color.Green,
                modifier = Modifier.padding(8.dp)
            )
        }

        // 채팅 목록
        LazyColumn(
            modifier = Modifier.weight(1f),
            reverseLayout = true
        ) {
            items(messages.reversed()) { msg ->
                ChatBubble(msg)
            }
        }

        // 입력창
        Row(Modifier.fillMaxWidth().padding(8.dp)) {
            TextField(
                value = inputText,
                onValueChange = { inputText = it },
                modifier = Modifier.weight(1f),
                placeholder = { Text("메시지 입력…") }
            )
            IconButton(onClick = {
                viewModel.sendMessage(inputText)
                inputText = ""
            }) {
                Icon(Icons.Default.Send, contentDescription = "전송")
            }
        }
    }
}
```

---

## 6. 내부 동작 원리

### RFCOMM 스택 계층

```
┌─────────────────────────────────┐
│   Application (BluetoothSocket) │  ← Android API
├─────────────────────────────────┤
│          RFCOMM Layer           │  ← 스트림 채널 다중화
├─────────────────────────────────┤
│            L2CAP Layer          │  ← 패킷 단편화/재조립
├─────────────────────────────────┤
│        Baseband / LMP           │  ← 물리 링크 제어
├─────────────────────────────────┤
│        Bluetooth Radio          │  ← 2.4GHz RF
└─────────────────────────────────┘
```

RFCOMM은 GSM 기술 명세 TS 07.10을 기반으로 하며, L2CAP 위에서 **다중화된 직렬 채널**을 제공한다. 각 RFCOMM 채널은 서버 소켓에 등록된 **UUID**로 식별된다. 클라이언트가 연결 시도 시 SDP(Service Discovery Protocol)가 UUID를 RFCOMM 채널 번호로 변환한다.

### UUID와 SDP

`listenUsingRfcommWithServiceRecord(name, uuid)`를 호출하면:
1. Android 블루투스 스택이 SDP 데이터베이스에 레코드를 등록한다.
2. 클라이언트가 `createRfcommSocketToServiceRecord(uuid)`로 연결 시도 시 SDP 조회가 일어난다.
3. SDP 응답으로 얻은 채널 번호로 RFCOMM 연결이 수립된다.

SPP 표준 UUID `00001101-0000-1000-8000-00805F9B34FB`는 Android 외부 기기(HC-05, ELM327 등)와의 호환을 위해 사용한다. 앱 내 P2P 통신에는 `UUID.randomUUID()`로 고유 UUID를 생성해 양쪽 코드에 하드코딩한다.

---

## 7. 주의사항과 실전 팁

### 팁 1: Discovery 취소 후 연결

`connect()` 전에 반드시 `adapter.cancelDiscovery()`를 호출해야 한다. 블루투스 탐색은 무선 자원을 독점하기 때문에 탐색 중 연결을 시도하면 **연결 속도가 수십 초 이상 지연**되거나 실패한다.

### 팁 2: Reflection 우회 (구형 기기 호환)

일부 구형 기기에서 `createRfcommSocketToServiceRecord()`가 `BluetoothSocketException`을 던지는 버그가 있다. 이때 Reflection으로 채널을 직접 지정하는 방법이 있지만, **API 변경으로 인한 깨짐 위험**이 있어 최신 기기에서는 권장하지 않는다. 항상 표준 API를 먼저 시도하고, 실패 시에만 대안을 고려한다.

### 팁 3: `accept()` 타임아웃

`serverSocket.accept()`는 기본적으로 무한 대기한다. 특정 시간 후 포기하려면 `accept(timeoutMs)`를 사용한다:

```kotlin
val socket = serverSocket.accept(30_000) // 30초 타임아웃
```

### 팁 4: 소켓 스레드 안전성

`BluetoothSocket`은 스레드 안전하다. 특히 `close()`는 어떤 스레드에서 호출해도 즉시 블로킹 중인 `read()`/`connect()`를 중단시킨다. Coroutine 취소 시 `close()` 연동을 활용하자:

```kotlin
val job = launch(Dispatchers.IO) {
    try {
        // 블로킹 소켓 작업
    } finally {
        socket.close() // 코루틴 취소 시 자동으로 호출됨
    }
}
```

### 팁 5: 스트림 버퍼와 MTU

`getMaxReceivePacketSize()`로 최대 수신 패킷 크기를 조회해 `read()` 버퍼 크기를 최적화한다:

```kotlin
val bufferSize = socket.maxReceivePacketSize.coerceAtLeast(1024)
val buffer = ByteArray(bufferSize)
```

RFCOMM MTU는 일반적으로 **990바이트** 수준이지만, 기기와 환경에 따라 다르다. 대용량 데이터는 청크 단위로 분할해 전송한다.

### 팁 6: 앱 포그라운드 유지

Android 8.0(Oreo)부터 백그라운드에서의 블루투스 작업이 제한될 수 있다. 지속적인 연결이 필요하다면 **Foreground Service**로 실행하고, `ServiceInfo.FOREGROUND_SERVICE_TYPE_CONNECTED_DEVICE`를 AndroidManifest에 선언해야 한다(Android 14+에서 필수).

```xml
<service
    android:name=".BluetoothService"
    android:foregroundServiceType="connectedDevice" />
```

### 팁 7: 페어링 흐름

`connect()` 시도 시 기기가 페어링되어 있지 않으면 Android 프레임워크가 자동으로 **페어링 다이얼로그**를 띄운다. 앱에서 별도로 처리할 필요는 없지만, `ACTION_BOND_STATE_CHANGED` 브로드캐스트로 페어링 상태 변화를 모니터링할 수 있다.

---

## 8. Compose 기반 기기 선택 UI

```kotlin
@Composable
fun DeviceScanScreen(
    bondedDevices: List<BluetoothDevice>,
    discoveredDevices: List<BluetoothDevice>,
    isScanning: Boolean,
    onScanToggle: () -> Unit,
    onDeviceSelected: (BluetoothDevice) -> Unit,
) {
    LazyColumn {
        item {
            Row(
                Modifier.fillMaxWidth().padding(16.dp),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text("블루투스 기기", style = MaterialTheme.typography.titleLarge)
                Button(onClick = onScanToggle) {
                    Text(if (isScanning) "검색 중지" else "기기 검색")
                }
            }
        }

        if (bondedDevices.isNotEmpty()) {
            item { SectionHeader("페어링된 기기") }
            items(bondedDevices) { device ->
                DeviceItem(device, onDeviceSelected)
            }
        }

        if (discoveredDevices.isNotEmpty()) {
            item { SectionHeader("주변 기기") }
            items(discoveredDevices) { device ->
                DeviceItem(device, onDeviceSelected)
            }
        }

        if (isScanning) {
            item {
                LinearProgressIndicator(Modifier.fillMaxWidth().padding(16.dp))
            }
        }
    }
}

@Composable
private fun DeviceItem(
    device: BluetoothDevice,
    onSelected: (BluetoothDevice) -> Unit
) {
    ListItem(
        headlineContent = { Text(device.name ?: "알 수 없는 기기") },
        supportingContent = { Text(device.address, style = MaterialTheme.typography.bodySmall) },
        leadingContent = { Icon(Icons.Default.Bluetooth, contentDescription = null) },
        modifier = Modifier.clickable { onSelected(device) }
    )
    HorizontalDivider()
}
```

---

## 9. 테스트 전략

Classic Bluetooth는 에뮬레이터에서 지원하지 않으므로 실기기 테스트가 필수다.

- **두 대의 실기기** 또는 HC-05/HC-06 모듈을 사용한 통합 테스트
- 비즈니스 로직(프로토콜 파싱, 프레이밍)은 `InputStream`/`OutputStream`을 `FakeInputStream`으로 대체해 **단위 테스트** 작성 가능
- `BluetoothSocket`을 인터페이스로 감싸면 Mock 테스트 가능:

```kotlin
interface BluetoothConnection {
    val isConnected: Boolean
    fun getInputStream(): InputStream
    fun getOutputStream(): OutputStream
    fun close()
}

class RealBluetoothConnection(private val socket: BluetoothSocket) : BluetoothConnection {
    override val isConnected get() = socket.isConnected
    override fun getInputStream() = socket.getInputStream()
    override fun getOutputStream() = socket.getOutputStream()
    override fun close() = socket.close()
}

class FakeBluetoothConnection(
    private val input: InputStream,
    private val output: OutputStream
) : BluetoothConnection {
    override val isConnected = true
    override fun getInputStream() = input
    override fun getOutputStream() = output
    override fun close() {}
}
```

---

## 마무리

Android Classic Bluetooth는 BLE에 비해 최신 자료가 적지만, 산업 현장의 수많은 기기와 여전히 RFCOMM/SPP로 통신한다. 핵심 요점을 정리하면:

1. **API 31+** 에서 `BLUETOOTH_CONNECT` / `BLUETOOTH_SCAN` 런타임 권한이 필수
2. `connect()` 전 반드시 **`cancelDiscovery()`** 호출
3. `accept()` / `connect()` / `read()`는 모두 **블로킹 콜** — Dispatchers.IO에서 실행
4. `close()`는 스레드 안전하며, 코루틴 취소 시 `finally` 블록에서 항상 호출
5. 스트리밍 데이터는 **프레이밍 프로토콜**로 경계를 명확히 구분
6. 백그라운드 운용 시 **Foreground Service** + `connectedDevice` 타입 선언 필수

## 참고 자료
- [Android Developers: Connect Bluetooth Devices](https://developer.android.com/develop/connectivity/bluetooth/connect-bluetooth-devices)
- [Android Developers: BluetoothSocket API Reference](https://developer.android.com/reference/android/bluetooth/BluetoothSocket)
- [Android Developers: Bluetooth Overview](https://developer.android.com/develop/connectivity/bluetooth)
