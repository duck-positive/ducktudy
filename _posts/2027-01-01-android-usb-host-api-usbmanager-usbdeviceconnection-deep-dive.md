---
layout: post
title: "Android USB Host API 심화: UsbManager·UsbDevice·UsbDeviceConnection으로 외부 하드웨어와 통신하기"
date: 2027-01-01
categories: [android]
tags: [android, usb, usbmanager, usbdevice, usbdeviceconnection, hardware, kotlin]
---

Android 앱이 USB 케이블로 연결된 외부 하드웨어 — 아두이노, 산업용 센서, 커스텀 임베디드 보드 — 와 직접 통신해야 할 때, 우리가 꺼내야 할 도구가 바로 **USB Host API**입니다. Bluetooth나 Wi-Fi가 아닌 유선 USB를 통해 기기 수준의 저수준 통신을 구현하는 방법을 단계별로 살펴봅니다.

## USB Host 모드란 무엇인가?

USB 통신에는 항상 **호스트(Host)**와 **디바이스(Device)** 역할이 존재합니다. 일반적인 PC에 스마트폰을 연결하면 PC가 호스트, 스마트폰이 디바이스입니다. Android 3.1(API 12)부터는 Android 기기 자체가 호스트 역할을 맡아 외부 USB 기기에 전원을 공급하고 열거(enumerate)할 수 있습니다. 이를 **USB Host 모드**라고 하며, `android.hardware.usb` 패키지의 API 집합으로 제어합니다.

### USB Host API 핵심 클래스

| 클래스 | 역할 |
|--------|------|
| `UsbManager` | 연결된 USB 기기 열거 및 권한 요청 |
| `UsbDevice` | 연결된 USB 기기를 나타냄; vendor ID, product ID, 인터페이스 목록 포함 |
| `UsbInterface` | 기기의 특정 기능 집합 (예: CDC 통신 인터페이스) |
| `UsbEndpoint` | 실제 데이터가 오가는 양방향 채널 (IN / OUT) |
| `UsbDeviceConnection` | 기기와의 실제 연결 객체; `bulkTransfer`, `controlTransfer` 수행 |
| `UsbRequest` | 비동기 전송을 위한 요청 객체 |

## 왜 USB Host API가 필요한가?

Bluetooth LE나 Wi-Fi Direct 같은 무선 기술이 발전했지만, 다음 시나리오에서는 유선 USB가 여전히 우위를 점합니다.

- **산업 현장**: 전파 간섭이 심한 환경에서 안정적인 유선 통신이 필수
- **프로토타이핑**: 아두이노, ESP32, STM32 같은 MCU와의 시리얼(CDC) 통신
- **고속 데이터 수집**: USB 3.0 SuperSpeed 환경에서 수백 Mbps 대역폭 활용
- **라이선스 동글**: USB 하드웨어 키(Sentinel, CodeMeter 등) 인식
- **POS 기기**: USB 연결 바코드 스캐너, 영수증 프린터 제어

## AndroidManifest.xml 설정

모든 USB Host 앱이 갖춰야 할 최소 선언입니다.

```xml
<!-- AndroidManifest.xml -->
<manifest ...>
    <!-- USB 호스트 기능이 없는 기기에서 앱 설치 차단 -->
    <uses-feature android:name="android.hardware.usb.host" />
    <uses-sdk android:minSdkVersion="12" />

    <application>
        <activity android:name=".MainActivity">
            <!-- USB 기기 연결 시 자동으로 앱 실행 -->
            <intent-filter>
                <action android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED" />
            </intent-filter>
            <meta-data
                android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED"
                android:resource="@xml/device_filter" />
        </activity>
    </application>
</manifest>
```

`res/xml/device_filter.xml`에 연결을 감지할 기기의 vendor/product ID를 선언합니다. 아두이노 Uno(vendor: 0x2341, product: 0x0043)를 예로 들면:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!-- Arduino Uno -->
    <usb-device vendor-id="9025" product-id="67" />
    <!-- 모든 USB 기기에 반응하려면 속성을 모두 생략 -->
</resources>
```

> **주의**: `vendor-id`와 `product-id`는 16진수가 아닌 **10진수**로 입력해야 합니다. `0x2341` → `9025`, `0x0043` → `67`.

## 실제 구현 예제 1: USB 기기 열거 및 권한 요청

아래 코드는 현재 연결된 모든 USB 기기를 열거하고, 특정 기기에 접근 권한을 요청하는 완전한 예제입니다.

```kotlin
import android.app.PendingIntent
import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.content.IntentFilter
import android.hardware.usb.UsbDevice
import android.hardware.usb.UsbManager
import android.os.Build
import android.util.Log

class UsbHostManager(private val context: Context) {

    private val ACTION_USB_PERMISSION = "com.example.usbhost.USB_PERMISSION"
    private val usbManager = context.getSystemService(Context.USB_SERVICE) as UsbManager

    private val permissionReceiver = object : BroadcastReceiver() {
        override fun onReceive(ctx: Context, intent: Intent) {
            if (ACTION_USB_PERMISSION != intent.action) return

            synchronized(this) {
                val device: UsbDevice? =
                    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU)
                        intent.getParcelableExtra(UsbManager.EXTRA_DEVICE, UsbDevice::class.java)
                    else
                        @Suppress("DEPRECATION")
                        intent.getParcelableExtra(UsbManager.EXTRA_DEVICE)

                val granted = intent.getBooleanExtra(UsbManager.EXTRA_PERMISSION_GRANTED, false)
                if (granted && device != null) {
                    Log.d("USB", "권한 획득: ${device.deviceName} (${device.vendorId}:${device.productId})")
                    openDeviceConnection(device)
                } else {
                    Log.w("USB", "권한 거부됨: $device")
                }
            }
        }
    }

    fun start() {
        val filter = IntentFilter(ACTION_USB_PERMISSION).apply {
            addAction(UsbManager.ACTION_USB_DEVICE_ATTACHED)
            addAction(UsbManager.ACTION_USB_DEVICE_DETACHED)
        }
        context.registerReceiver(permissionReceiver, filter, Context.RECEIVER_NOT_EXPORTED)
    }

    fun stop() {
        context.unregisterReceiver(permissionReceiver)
    }

    /** 연결된 모든 USB 기기 열거 후 권한 요청 */
    fun enumerateAndRequestPermission() {
        val deviceList = usbManager.deviceList
        if (deviceList.isEmpty()) {
            Log.i("USB", "연결된 USB 기기 없음")
            return
        }

        deviceList.values.forEach { device ->
            Log.i("USB", "발견: ${device.deviceName} | " +
                    "VID=0x${device.vendorId.toString(16).uppercase()} " +
                    "PID=0x${device.productId.toString(16).uppercase()} | " +
                    "인터페이스 수: ${device.interfaceCount}")

            if (!usbManager.hasPermission(device)) {
                val flags = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
                    PendingIntent.FLAG_IMMUTABLE else 0
                val permIntent = PendingIntent.getBroadcast(
                    context, 0, Intent(ACTION_USB_PERMISSION), flags
                )
                usbManager.requestPermission(device, permIntent)
            } else {
                openDeviceConnection(device)
            }
        }
    }

    private fun openDeviceConnection(device: UsbDevice) {
        // 다음 예제에서 구현
        Log.d("USB", "연결 시작: ${device.deviceName}")
    }
}
```

### 핵심 포인트

- Android 13(API 33)부터 `getParcelableExtra()`에 타입 인자를 명시해야 합니다.
- `registerReceiver` 시 Android 14(API 34) 이상에서는 `RECEIVER_NOT_EXPORTED` 플래그가 필요합니다.
- `PendingIntent.FLAG_IMMUTABLE`은 Android 12(API 31) 이상 필수입니다.

## 실제 구현 예제 2: Bulk Transfer로 데이터 읽기/쓰기

권한을 얻은 기기에 실제로 연결해 데이터를 주고받는 코드입니다. 여기서는 CDC(USB 시리얼) 인터페이스를 가진 아두이노와의 통신을 예로 듭니다.

```kotlin
import android.hardware.usb.*
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import java.nio.ByteBuffer

class UsbSerialCommunicator(
    private val usbManager: UsbManager,
    private val device: UsbDevice
) {
    private var connection: UsbDeviceConnection? = null
    private var inEndpoint: UsbEndpoint? = null
    private var outEndpoint: UsbEndpoint? = null

    companion object {
        private const val TIMEOUT_MS = 5000
        private const val BUFFER_SIZE = 64
    }

    /** 인터페이스 탐색 및 엔드포인트 설정 */
    fun connect(): Boolean {
        // CDC 데이터 인터페이스 탐색 (인터페이스 클래스 0x0A = CDC Data)
        var dataInterface: UsbInterface? = null
        for (i in 0 until device.interfaceCount) {
            val intf = device.getInterface(i)
            if (intf.interfaceClass == UsbConstants.USB_CLASS_CDC_DATA) {
                dataInterface = intf
                break
            }
        }

        // 없으면 첫 번째 인터페이스를 시도 (단순 벌크 전송 기기)
        if (dataInterface == null) {
            dataInterface = device.getInterface(0)
        }

        // 엔드포인트 분류: IN(읽기)과 OUT(쓰기)
        for (i in 0 until dataInterface.endpointCount) {
            val ep = dataInterface.getEndpoint(i)
            if (ep.type == UsbConstants.USB_ENDPOINT_XFER_BULK) {
                if (ep.direction == UsbConstants.USB_DIR_IN) inEndpoint = ep
                else outEndpoint = ep
            }
        }

        if (inEndpoint == null || outEndpoint == null) return false

        connection = usbManager.openDevice(device) ?: return false
        val claimed = connection!!.claimInterface(dataInterface, true)
        if (!claimed) {
            connection!!.close()
            return false
        }

        return true
    }

    /** 데이터 전송 (메인 스레드에서 호출 금지) */
    suspend fun sendData(data: ByteArray): Int = withContext(Dispatchers.IO) {
        val conn = connection ?: return@withContext -1
        val ep = outEndpoint ?: return@withContext -1
        conn.bulkTransfer(ep, data, data.size, TIMEOUT_MS)
    }

    /** 데이터 수신 (최대 BUFFER_SIZE 바이트) */
    suspend fun receiveData(): ByteArray? = withContext(Dispatchers.IO) {
        val conn = connection ?: return@withContext null
        val ep = inEndpoint ?: return@withContext null

        val buffer = ByteArray(BUFFER_SIZE)
        val bytesRead = conn.bulkTransfer(ep, buffer, buffer.size, TIMEOUT_MS)
        if (bytesRead > 0) buffer.copyOf(bytesRead) else null
    }

    /** UsbRequest를 사용한 비동기 수신 */
    suspend fun receiveDataAsync(): ByteArray? = withContext(Dispatchers.IO) {
        val conn = connection ?: return@withContext null
        val ep = inEndpoint ?: return@withContext null

        val request = UsbRequest().apply { initialize(conn, ep) }
        val buffer = ByteBuffer.allocate(BUFFER_SIZE)

        if (!request.queue(buffer)) return@withContext null

        val completed = conn.requestWait(TIMEOUT_MS.toLong())
        if (completed == request) {
            buffer.rewind()
            ByteArray(buffer.remaining()).also { buffer.get(it) }
        } else null
    }

    fun disconnect() {
        connection?.close()
        connection = null
    }
}

// 사용 예시 (Activity/ViewModel에서)
// lifecycleScope.launch {
//     val comm = UsbSerialCommunicator(usbManager, device)
//     if (comm.connect()) {
//         comm.sendData("AT\r\n".toByteArray())
//         val response = comm.receiveData()
//         Log.d("USB", "응답: ${response?.toString(Charsets.UTF_8)}")
//         comm.disconnect()
//     }
// }
```

### Bulk Transfer vs Control Transfer

| 전송 유형 | 용도 | API |
|-----------|------|-----|
| **Bulk Transfer** | 대용량 데이터 (파일, 시리얼 데이터) | `bulkTransfer()` |
| **Control Transfer** | 기기 설정, 명령 전달 (Endpoint 0 사용) | `controlTransfer()` |
| **Interrupt Transfer** | 주기적 소량 데이터 (HID 입력 등) | `UsbRequest`로 비동기 처리 |

## USB 디바이스 분리 감지

연결이 끊어질 때 리소스를 정리하지 않으면 앱이 비정상 종료됩니다.

```kotlin
val detachReceiver = object : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (UsbManager.ACTION_USB_DEVICE_DETACHED == intent.action) {
            val device: UsbDevice? =
                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU)
                    intent.getParcelableExtra(UsbManager.EXTRA_DEVICE, UsbDevice::class.java)
                else
                    @Suppress("DEPRECATION")
                    intent.getParcelableExtra(UsbManager.EXTRA_DEVICE)

            device?.let {
                Log.i("USB", "기기 분리됨: ${it.deviceName}")
                communicator.disconnect()
            }
        }
    }
}
```

## 주의사항 및 실전 팁

### 1. UI 스레드 블로킹 절대 금지
`bulkTransfer()`와 `controlTransfer()`는 동기 블로킹 호출입니다. 항상 `Dispatchers.IO` 코루틴 또는 별도 스레드에서 실행해야 합니다.

### 2. API 28 이전 bulkTransfer 16KB 제한
Android 9(API 28) 미만에서 `bulkTransfer()`의 `length` 파라미터가 16,384바이트 초과 시 자동으로 잘립니다. 대용량 전송 시 청크로 분할하세요.

```kotlin
suspend fun sendLargeData(data: ByteArray, chunkSize: Int = 16384): Boolean {
    var offset = 0
    while (offset < data.size) {
        val length = minOf(chunkSize, data.size - offset)
        val chunk = data.copyOfRange(offset, offset + length)
        if (sendData(chunk) < 0) return false
        offset += length
    }
    return true
}
```

### 3. claimInterface의 force 파라미터
`claimInterface(intf, force = true)`는 커널 드라이버가 이미 인터페이스를 점유하고 있을 때 강제로 탈취합니다. CDC-ACM 기기 등 커널이 `cdc_acm` 드라이버를 자동 로드하는 경우 `true`가 필요합니다.

### 4. PendingIntent 권한 요청은 한 번에 하나씩
여러 기기에 동시에 `requestPermission()`을 호출하면 PendingIntent가 덮어쓰여질 수 있습니다. 기기를 순서대로 처리하거나 각 기기마다 고유한 requestCode를 사용하세요.

### 5. USB 기기 탐색은 Manifest intent-filter로만 자동 동작
앱이 백그라운드에 있을 때는 `ACTION_USB_DEVICE_ATTACHED` 인텐트가 Manifest에 등록된 Activity만 깨울 수 있습니다. `BroadcastReceiver`로 동적 등록한 것은 앱이 포그라운드일 때만 동작합니다.

### 6. 비동기 전송(UsbRequest) 사용 시점
다중 엔드포인트를 동시에 폴링해야 하거나 단일 스레드에서 여러 방향의 데이터를 처리해야 할 때 `UsbRequest` + `requestWait()`을 사용하세요. 단순 시리얼 통신에는 동기식 `bulkTransfer()`가 더 코드가 간결합니다.

### 7. 하드웨어 지원 여부 확인
태블릿이나 저가형 단말에서는 USB Host가 지원되지 않을 수 있습니다. 런타임 확인이 중요합니다.

```kotlin
val hasUsbHost = packageManager.hasSystemFeature(PackageManager.FEATURE_USB_HOST)
if (!hasUsbHost) {
    Toast.makeText(this, "이 기기는 USB Host를 지원하지 않습니다.", Toast.LENGTH_LONG).show()
}
```

## 마치며

Android USB Host API는 러닝 커브가 있지만 일단 습득하면 강력한 하드웨어 연동 능력을 얻습니다. 핵심 흐름을 정리하면: **매니페스트 선언 → 기기 발견 → 권한 요청 → 인터페이스/엔드포인트 탐색 → Bulk Transfer → 리소스 해제**입니다. 코루틴과 결합하면 비동기 USB 통신도 선언적으로 깔끔하게 작성할 수 있습니다.

## 참고 자료
- [Android USB Host Overview — developer.android.com](https://developer.android.com/develop/connectivity/usb/host)
- [UsbDeviceConnection API Reference — developer.android.com](https://developer.android.com/reference/android/hardware/usb/UsbDeviceConnection)
- [USB Accessory Overview — developer.android.com](https://developer.android.com/develop/connectivity/usb/accessory)
