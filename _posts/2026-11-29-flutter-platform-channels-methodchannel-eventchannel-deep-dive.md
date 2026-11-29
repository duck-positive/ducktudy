---
layout: post
title: "Flutter Platform Channels 심화: MethodChannel·EventChannel·BasicMessageChannel로 네이티브 통신 완전 정복"
date: 2026-11-29
categories: [android, flutter]
tags: [flutter, platform-channels, methodchannel, eventchannel, basicmessagechannel, kotlin, dart, android, native]
---

Flutter는 단일 코드베이스로 iOS와 Android를 동시에 지원하지만, 플랫폼 고유의 API(카메라, 블루투스, 센서 등)에 접근하려면 반드시 네이티브 코드와 통신해야 합니다. Flutter는 이를 위해 **Platform Channels**라는 메시지 패싱 메커니즘을 제공합니다. 이 글에서는 세 가지 채널 타입을 깊이 있게 살펴보고, 실전에서 바로 쓸 수 있는 구현 패턴을 소개합니다.

---

## 1. Platform Channels란 무엇인가

Platform Channels는 Flutter의 Dart 레이어와 네이티브(Android: Kotlin/Java, iOS: Swift/Objective-C) 레이어 사이의 **비동기 메시지 버스**입니다. 메시지는 직렬화(코덱)를 거쳐 플랫폼 경계를 넘으며, 기본적으로 **StandardMessageCodec**이 사용됩니다. 이 코덱은 `bool`, `int`, `double`, `String`, `Uint8List`, `List`, `Map` 타입을 지원합니다.

Flutter가 제공하는 채널 타입은 세 가지입니다:

| 채널 타입 | 통신 방향 | 대표 사용 사례 |
|---|---|---|
| **MethodChannel** | 양방향 (요청-응답) | 일회성 API 호출 (파일 열기, 권한 확인 등) |
| **EventChannel** | 네이티브 → Dart (스트림) | 센서 데이터, 위치 업데이트, 배터리 변화 |
| **BasicMessageChannel** | 양방향 (임의 메시지) | 커스텀 프로토콜, 직렬화 형식 직접 제어 |

---

## 2. 왜 Platform Channels가 필요한가

Flutter의 렌더링 엔진(Skia/Impeller)은 완전히 자체적으로 UI를 그리기 때문에 플랫폼 뷰 컴포넌트를 직접 사용하지 않습니다. 하지만 아래와 같은 경우에는 반드시 네이티브 레이어와 연결해야 합니다:

- **블루투스 BLE**: Android `BluetoothLeScanner`, iOS `CBCentralManager`
- **NFC**: `android.nfc.NfcAdapter`
- **카메라 RAW 스트림**: 하드웨어 직접 접근
- **백그라운드 서비스**: Android `WorkManager` 또는 `Foreground Service`
- **플랫폼 고유 알림**: 각 OS의 고유 알림 채널 설정

외부 패키지(pub.dev)가 대부분의 사례를 커버하지만, 사내 SDK 연동, 레거시 네이티브 모듈 재사용, 성능 임계 작업 등에서는 직접 구현이 필요합니다.

---

## 3. MethodChannel 심화 구현

MethodChannel은 가장 흔히 쓰이는 채널입니다. Dart에서 메서드를 호출하면 네이티브가 처리하고 결과를 반환하는 **요청-응답 패턴**입니다.

### 3-1. Dart 측 구현

```dart
import 'package:flutter/services.dart';

class DeviceInfoService {
  static const _channel = MethodChannel('com.example.app/device_info');

  /// 네이티브에서 배터리 잔량(%)을 가져옵니다.
  Future<int> getBatteryLevel() async {
    try {
      final int level = await _channel.invokeMethod<int>('getBatteryLevel') ?? -1;
      return level;
    } on PlatformException catch (e) {
      // 네이티브에서 발생한 예외를 PlatformException으로 수신
      debugPrint('getBatteryLevel 실패: ${e.code} - ${e.message}');
      return -1;
    } on MissingPluginException {
      // 채널이 등록되지 않은 경우 (예: 웹/데스크톱 플랫폼)
      debugPrint('채널이 지원되지 않는 플랫폼입니다.');
      return -1;
    }
  }

  /// 클립보드에 텍스트를 복사하고 성공 여부를 반환합니다.
  Future<bool> copyToClipboard(String text) async {
    try {
      final bool result = await _channel.invokeMethod<bool>(
        'copyToClipboard',
        {'text': text},  // Map으로 인자 전달
      ) ?? false;
      return result;
    } on PlatformException {
      return false;
    }
  }
}
```

### 3-2. Android(Kotlin) 측 구현

```kotlin
// MainActivity.kt
import android.content.ClipData
import android.content.ClipboardManager
import android.content.Context
import android.os.BatteryManager
import android.os.Build
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.plugin.common.MethodChannel

class MainActivity : FlutterActivity() {

    private val CHANNEL = "com.example.app/device_info"

    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)

        MethodChannel(
            flutterEngine.dartExecutor.binaryMessenger,
            CHANNEL
        ).setMethodCallHandler { call, result ->
            when (call.method) {
                "getBatteryLevel" -> {
                    val level = getBatteryLevel()
                    if (level != -1) {
                        result.success(level)
                    } else {
                        // 에러 코드, 메시지, 세부 정보 전달 가능
                        result.error(
                            "UNAVAILABLE",
                            "배터리 잔량을 가져올 수 없습니다.",
                            null
                        )
                    }
                }
                "copyToClipboard" -> {
                    val text = call.argument<String>("text") ?: ""
                    val clipboard = getSystemService(Context.CLIPBOARD_SERVICE) as ClipboardManager
                    val clip = ClipData.newPlainText("flutter_clip", text)
                    clipboard.setPrimaryClip(clip)
                    result.success(true)
                }
                else -> result.notImplemented()  // 처리 불가한 메서드
            }
        }
    }

    private fun getBatteryLevel(): Int {
        return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
            val batteryManager = getSystemService(Context.BATTERY_SERVICE) as BatteryManager
            batteryManager.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY)
        } else {
            -1
        }
    }
}
```

**핵심 포인트**: 네이티브의 `result` 객체는 반드시 `success()`, `error()`, `notImplemented()` 중 하나를 **정확히 한 번** 호출해야 합니다. 여러 번 호출하거나 아예 호출하지 않으면 Dart 측에서 타임아웃 없이 무한 대기합니다.

---

## 4. EventChannel 심화 구현

EventChannel은 네이티브에서 Dart로 **연속 데이터 스트림**을 보낼 때 사용합니다. 가속도계, GPS, 소켓 연결 상태 등 지속적으로 변화하는 데이터에 적합합니다.

### 4-1. Dart 측 구현

```dart
import 'package:flutter/services.dart';

class AccelerometerService {
  static const _eventChannel = EventChannel('com.example.app/accelerometer');

  /// 가속도계 데이터 스트림 (x, y, z 값 Map으로 수신)
  Stream<Map<String, double>> get accelerometerStream {
    return _eventChannel
        .receiveBroadcastStream()  // 브로드캐스트 스트림 생성
        .map((dynamic event) {
          final map = Map<String, dynamic>.from(event as Map);
          return {
            'x': (map['x'] as num).toDouble(),
            'y': (map['y'] as num).toDouble(),
            'z': (map['z'] as num).toDouble(),
          };
        });
  }
}

// 위젯에서 사용
class AccelerometerWidget extends StatelessWidget {
  final _service = AccelerometerService();

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<Map<String, double>>(
      stream: _service.accelerometerStream,
      builder: (context, snapshot) {
        if (snapshot.hasError) {
          return Text('오류: ${snapshot.error}');
        }
        if (!snapshot.hasData) {
          return const CircularProgressIndicator();
        }
        final data = snapshot.data!;
        return Column(
          children: [
            Text('X: ${data['x']!.toStringAsFixed(3)}'),
            Text('Y: ${data['y']!.toStringAsFixed(3)}'),
            Text('Z: ${data['z']!.toStringAsFixed(3)}'),
          ],
        );
      },
    );
  }
}
```

### 4-2. Android(Kotlin) 측 EventChannel 구현

```kotlin
import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import android.content.Context
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.plugin.common.EventChannel

class MainActivity : FlutterActivity() {

    private val EVENT_CHANNEL = "com.example.app/accelerometer"
    private var sensorEventSink: EventChannel.EventSink? = null
    private lateinit var sensorManager: SensorManager
    private var accelerometerSensor: Sensor? = null

    private val sensorListener = object : SensorEventListener {
        override fun onSensorChanged(event: SensorEvent) {
            // UI 스레드 보장 없음 — runOnUiThread 필요 없음 (채널이 처리)
            sensorEventSink?.success(mapOf(
                "x" to event.values[0].toDouble(),
                "y" to event.values[1].toDouble(),
                "z" to event.values[2].toDouble()
            ))
        }

        override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}
    }

    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)

        sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
        accelerometerSensor = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)

        EventChannel(
            flutterEngine.dartExecutor.binaryMessenger,
            EVENT_CHANNEL
        ).setStreamHandler(object : EventChannel.StreamHandler {

            override fun onListen(arguments: Any?, events: EventChannel.EventSink) {
                // Dart가 스트림을 구독하기 시작할 때 호출
                sensorEventSink = events
                accelerometerSensor?.let {
                    sensorManager.registerListener(
                        sensorListener,
                        it,
                        SensorManager.SENSOR_DELAY_NORMAL
                    )
                } ?: events.error("SENSOR_UNAVAILABLE", "가속도계가 없습니다.", null)
            }

            override fun onCancel(arguments: Any?) {
                // Dart가 스트림 구독을 취소할 때 호출 (리소스 해제 필수!)
                sensorManager.unregisterListener(sensorListener)
                sensorEventSink = null
            }
        })
    }
}
```

**리소스 누수 주의**: `onCancel`에서 센서 리스너를 반드시 해제해야 합니다. Dart에서 `StreamSubscription.cancel()`을 호출하면 `onCancel`이 트리거됩니다. Widget이 dispose될 때 구독을 취소하는 것을 잊지 마세요.

---

## 5. BasicMessageChannel 활용

BasicMessageChannel은 커스텀 코덱을 사용하거나, 네이티브가 먼저 Dart에 메시지를 보내야 할 때 유용합니다. `StringCodec`, `JSONMessageCodec`, `BinaryCodec`, `StandardMessageCodec` 중 선택할 수 있습니다.

```dart
// Dart 측: JSON 메시지를 주고받는 채널
final _channel = BasicMessageChannel<Object?>(
  'com.example.app/json_channel',
  const JSONMessageCodec(),
);

// 네이티브로 메시지 전송 후 응답 수신
Future<void> sendToNative() async {
  final reply = await _channel.send({
    'action': 'fetchConfig',
    'userId': 'user_123',
  });
  print('응답: $reply');
}

// 네이티브에서 오는 메시지 수신 (역방향)
void setupHandler() {
  _channel.setMessageHandler((message) async {
    if (message is Map && message['event'] == 'deeplink') {
      // 딥링크 처리 등
      final url = message['url'] as String;
      handleDeepLink(url);
    }
    return null; // 응답 없음
  });
}
```

---

## 6. 주의사항 및 실전 팁

### 채널 이름 규칙
채널 이름은 **역방향 도메인** 형태(`com.company.app/channel_name`)를 사용하세요. 외부 패키지와 충돌을 방지하기 위해 패키지명을 접두어로 붙이는 것이 필수입니다.

### UI 스레드 주의
Android에서 채널 핸들러는 **메인(UI) 스레드**에서 실행됩니다. 무거운 작업을 핸들러 안에서 직접 수행하면 ANR(Application Not Responding)이 발생합니다. `Dispatchers.IO`로 Coroutine을 사용하거나 별도 스레드로 오프로드하세요:

```kotlin
// Kotlin Coroutine으로 무거운 작업 처리
MethodChannel(...).setMethodCallHandler { call, result ->
    if (call.method == "heavyTask") {
        CoroutineScope(Dispatchers.IO).launch {
            val data = performHeavyWork()  // 백그라운드에서 실행
            withContext(Dispatchers.Main) {
                result.success(data)  // 반드시 메인 스레드에서 result 호출
            }
        }
    }
}
```

### 타입 안전성
채널을 통해 전달되는 타입은 런타임에 결정됩니다. Dart에서 `invokeMethod<T>`로 타입을 명시하고, 네이티브에서도 `call.argument<T>("key")`로 타입을 체크하세요. 타입 불일치는 `PlatformException`이 아닌 null 반환 또는 `ClassCastException`으로 나타날 수 있습니다.

### 멀티플 플랫폼 지원
웹이나 데스크톱을 함께 지원한다면 `MissingPluginException`을 반드시 처리하고, `kIsWeb` 또는 `Platform.isAndroid` 조건문으로 채널 호출을 가드하세요.

### 채널 등록 시점
`configureFlutterEngine`은 앱 시작 시 한 번만 호출됩니다. 채널 핸들러는 엔진이 살아있는 동안 유지되므로, `Activity`가 재생성되어도 채널은 유효합니다. 단, `FlutterActivity`가 아닌 `FlutterFragment`를 사용할 때는 생명주기 관리에 주의하세요.

---

## 7. 아키텍처 패턴: Repository로 채널 추상화

Platform Channel 호출을 직접 Widget에서 수행하면 테스트가 어려워집니다. Repository 패턴으로 추상화하면 Mock을 주입할 수 있어 단위 테스트가 가능합니다:

```dart
// 추상 인터페이스
abstract class DeviceRepository {
  Future<int> getBatteryLevel();
  Stream<Map<String, double>> get accelerometerStream;
}

// 실제 구현 (MethodChannel + EventChannel 사용)
class NativeDeviceRepository implements DeviceRepository {
  final _methodChannel = const MethodChannel('com.example.app/device_info');
  final _eventChannel = const EventChannel('com.example.app/accelerometer');

  @override
  Future<int> getBatteryLevel() async {
    return await _methodChannel.invokeMethod<int>('getBatteryLevel') ?? -1;
  }

  @override
  Stream<Map<String, double>> get accelerometerStream {
    return _eventChannel
        .receiveBroadcastStream()
        .map((e) => Map<String, double>.from(e as Map));
  }
}

// 테스트용 Mock 구현
class MockDeviceRepository implements DeviceRepository {
  @override
  Future<int> getBatteryLevel() async => 85;

  @override
  Stream<Map<String, double>> get accelerometerStream =>
      Stream.periodic(const Duration(milliseconds: 100),
          (_) => {'x': 0.1, 'y': 9.8, 'z': 0.3});
}
```

---

## 마무리

Platform Channels는 Flutter의 "한 번 작성, 어디서나 실행"과 "플랫폼 최적 성능" 사이의 균형을 맞추는 핵심 메커니즘입니다. MethodChannel로 일회성 API 호출을, EventChannel로 실시간 스트림을, BasicMessageChannel로 커스텀 프로토콜을 처리하는 조합을 익히면 어떤 네이티브 기능도 Flutter 앱에 통합할 수 있습니다. Repository 패턴으로 채널을 감싸 테스트 가능한 구조를 유지하고, 항상 리소스 해제와 에러 처리를 꼼꼼히 챙기세요.

## 참고 자료
- [Flutter Platform Channels 공식 문서](https://docs.flutter.dev/platform-integration/platform-channels)
- [EventChannel API 레퍼런스](https://api.flutter.dev/flutter/services/EventChannel-class.html)
- [Flutter Platform Channels 블로그 포스트](https://flutter.dev/blog/flutter-platform-channels)
- [Using Flutter's MethodChannel to invoke Kotlin code on Android - LogRocket](https://blog.logrocket.com/using-flutters-methodchannel-invoke-kotlin-code-android)
