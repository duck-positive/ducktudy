---
layout: post
title: "Flutter dart:ffi 심화: 네이티브 C 라이브러리 연동과 메모리 관리 완전 정복"
date: 2026-12-30
categories: [android, flutter]
tags: [flutter, dart, ffi, native, c-interop, memory-management, NativeCallable, ffigen]
---

Flutter 앱을 개발하다 보면 기존 C/C++ 라이브러리를 재활용하거나, JNI·Platform Channels로는 감당하기 어려운 고성능 네이티브 연산이 필요한 순간이 옵니다. `dart:ffi`(Foreign Function Interface)는 Dart 코드에서 C 함수를 **직접** 호출하고, C 수준의 메모리를 **직접** 조작할 수 있게 해주는 저수준 interop 레이어입니다. 이 글에서는 기본 개념부터 구조체 조작, `NativeCallable`을 이용한 콜백 처리, 메모리 안전 패턴까지 단계별로 살펴봅니다.

---

## 1. dart:ffi란 무엇인가

`dart:ffi`는 Dart SDK에 내장된 표준 라이브러리로, **공유 라이브러리(Dynamic Library)를 런타임에 로드**하고 그 안의 C 심볼(함수, 전역 변수)에 Dart 타입을 붙여 직접 호출하게 해줍니다. 중간 레이어 없이 C ABI(Application Binary Interface)로 직접 통신하므로 Platform Channels의 직렬화 비용이 없습니다.

### Platform Channels vs dart:ffi 비교

| 항목 | Platform Channels | dart:ffi |
|---|---|---|
| 통신 방식 | 메시지 직렬화(MessageCodec) | C ABI 직접 호출 |
| 오버헤드 | 직렬화/역직렬화 + 채널 큐 | 거의 없음 |
| 언어 지원 | Java, Kotlin, Swift, ObjC | C, C++, Rust, Go (C ABI 노출 가능) |
| 적합한 용도 | Flutter ↔ 플랫폼 UI/API 연동 | 고성능 연산, 기존 C 라이브러리 재사용 |
| 비동기 지원 | 기본 비동기 | 동기 호출 (별도 Isolate 필요) |

### dart:ffi가 필요한 대표 시나리오

- **이미지/비디오 처리**: libpng, libjpeg, FFmpeg 연동
- **암호화**: OpenSSL, libsodium의 고성능 함수 직접 호출
- **데이터 파싱**: MessagePack, Protobuf 네이티브 디코더
- **기계 학습 추론**: TensorFlow Lite C API, ONNX Runtime
- **기존 C/C++ 자산 재사용**: 수십만 라인의 레거시 C 코드

---

## 2. 프로젝트 설정

Flutter 3.10 이후 `dart pub global activate ffigen`으로 바인딩 자동 생성이 가능하지만, 여기서는 원리 이해를 위해 **수동 바인딩**부터 시작합니다.

### pubspec.yaml

```yaml
dependencies:
  flutter:
    sdk: flutter
  ffi: ^2.1.0          # package:ffi (Arena, StringUtf8Pointer 등 유틸리티)

dev_dependencies:
  ffigen: ^12.0.0       # 자동 바인딩 생성 (선택)
```

### C 소스 파일 준비 (android/app/src/main/cpp/native_math.c)

```c
#include <stdint.h>
#include <stdlib.h>
#include <string.h>

// 간단한 덧셈
int32_t add(int32_t a, int32_t b) {
    return a + b;
}

// 피보나치 (CPU 집약적 연산 시뮬레이션)
int64_t fibonacci(int32_t n) {
    if (n <= 1) return n;
    int64_t a = 0, b = 1;
    for (int32_t i = 2; i <= n; i++) {
        int64_t c = a + b;
        a = b;
        b = c;
    }
    return b;
}

// 구조체 조작 예제
typedef struct {
    double x;
    double y;
    double z;
} Vec3;

Vec3* vec3_new(double x, double y, double z) {
    Vec3* v = (Vec3*)malloc(sizeof(Vec3));
    v->x = x; v->y = y; v->z = z;
    return v;
}

double vec3_length(const Vec3* v) {
    return __builtin_sqrt(v->x * v->x + v->y * v->y + v->z * v->z);
}

void vec3_free(Vec3* v) {
    free(v);
}
```

### CMakeLists.txt (android/app/src/main/cpp/CMakeLists.txt)

```cmake
cmake_minimum_required(VERSION 3.18.1)
project("native_math")

add_library(native_math SHARED native_math.c)
target_link_libraries(native_math log)
```

`android/app/build.gradle`의 `android` 블록에 아래를 추가합니다:

```gradle
externalNativeBuild {
    cmake {
        path "src/main/cpp/CMakeLists.txt"
    }
}
```

---

## 3. 실제 구현 예제 1 — 기본 타입 호출

Dart에서 C 함수를 호출하는 과정은 크게 세 단계입니다.

1. **DynamicLibrary 열기**: 플랫폼별로 공유 라이브러리 로드
2. **함수 심볼 조회**: `NativeFunction` 타입으로 C 시그니처 명시
3. **Dart 함수로 변환**: `.asFunction()`으로 일반 Dart 함수처럼 사용

```dart
import 'dart:ffi';
import 'dart:io';

// C 함수 시그니처 타입 선언
// C: int32_t add(int32_t a, int32_t b)
typedef AddNative = Int32 Function(Int32 a, Int32 b);
typedef AddDart   = int   Function(int   a, int   b);

// C: int64_t fibonacci(int32_t n)
typedef FibNative = Int64 Function(Int32 n);
typedef FibDart   = int   Function(int   n);

class NativeMath {
  late final AddDart add;
  late final FibDart fibonacci;

  NativeMath() {
    final lib = _openLibrary();
    add       = lib.lookupFunction<AddNative, AddDart>('add');
    fibonacci = lib.lookupFunction<FibNative, FibDart>('fibonacci');
  }

  static DynamicLibrary _openLibrary() {
    if (Platform.isAndroid) {
      return DynamicLibrary.open('libnative_math.so');
    } else if (Platform.isIOS) {
      // iOS는 정적 링킹 → process 전체 심볼 공간에서 조회
      return DynamicLibrary.process();
    } else if (Platform.isMacOS) {
      return DynamicLibrary.open('libnative_math.dylib');
    } else if (Platform.isLinux) {
      return DynamicLibrary.open('libnative_math.so');
    } else if (Platform.isWindows) {
      return DynamicLibrary.open('native_math.dll');
    }
    throw UnsupportedError('지원되지 않는 플랫폼: ${Platform.operatingSystem}');
  }
}

// 사용 예
void main() {
  final math = NativeMath();

  print(math.add(3, 7));        // 10
  print(math.fibonacci(50));    // 12586269025
}
```

### Dart ↔ C 타입 대응표

| C 타입 | dart:ffi NativeType | Dart 값 타입 |
|---|---|---|
| `int32_t` / `int` | `Int32` | `int` |
| `int64_t` / `long` | `Int64` | `int` |
| `uint8_t` | `Uint8` | `int` |
| `double` | `Double` | `double` |
| `float` | `Float` | `double` |
| `bool` | `Bool` | `bool` |
| `void*` | `Pointer<Void>` | `Pointer<Void>` |
| `const char*` | `Pointer<Utf8>` | (변환 필요) |

---

## 4. 실제 구현 예제 2 — 구조체와 메모리 관리

C의 구조체를 Dart에서 다루려면 `Struct`를 상속한 클래스를 선언해야 합니다. 그리고 C에서 `malloc`으로 할당된 메모리는 반드시 `free`를 호출해야 하는데, 이때 `Arena`를 사용하면 스코프 기반으로 메모리를 자동 해제할 수 있습니다.

```dart
import 'dart:ffi';
import 'package:ffi/ffi.dart';  // Arena, StringUtf8Pointer

// C 구조체 미러링: @packed, @Array 어노테이션 활용 가능
final class Vec3 extends Struct {
  @Double()
  external double x;

  @Double()
  external double y;

  @Double()
  external double z;
}

// C 함수 시그니처
typedef Vec3NewNative    = Pointer<Vec3> Function(Double x, Double y, Double z);
typedef Vec3NewDart      = Pointer<Vec3> Function(double x, double y, double z);
typedef Vec3LengthNative = Double Function(Pointer<Vec3> v);
typedef Vec3LengthDart   = double Function(Pointer<Vec3> v);
typedef Vec3FreeNative   = Void Function(Pointer<Vec3> v);
typedef Vec3FreeDart     = void Function(Pointer<Vec3> v);

class Vec3Math {
  late final Vec3NewDart    _vec3New;
  late final Vec3LengthDart _vec3Length;
  late final Vec3FreeDart   _vec3Free;

  Vec3Math(DynamicLibrary lib) {
    _vec3New    = lib.lookupFunction<Vec3NewNative,    Vec3NewDart>('vec3_new');
    _vec3Length = lib.lookupFunction<Vec3LengthNative, Vec3LengthDart>('vec3_length');
    _vec3Free   = lib.lookupFunction<Vec3FreeNative,   Vec3FreeDart>('vec3_free');
  }

  /// 명시적 해제 패턴
  double lengthOf(double x, double y, double z) {
    final ptr = _vec3New(x, y, z);
    try {
      return _vec3Length(ptr);
    } finally {
      _vec3Free(ptr);  // 반드시 해제
    }
  }

  /// Arena를 이용한 자동 해제 패턴
  double lengthOfWithArena(double x, double y, double z) {
    // using()은 콜백이 끝나면 Arena를 자동으로 해제
    return using<double>((Arena arena) {
      // arena.allocate: Dart 측에서 직접 C 메모리 할당
      final ptr = arena<Vec3>();
      ptr.ref.x = x;
      ptr.ref.y = y;
      ptr.ref.z = z;
      return _vec3Length(ptr);
      // arena 스코프 종료 시 ptr 자동 free
    });
  }
}

// 문자열 처리 예제 (Utf8 변환)
String callCStringFunction(DynamicLibrary lib) {
  typedef GetVersionNative = Pointer<Utf8> Function();
  typedef GetVersionDart   = Pointer<Utf8> Function();

  final getVersion = lib.lookupFunction<GetVersionNative, GetVersionDart>('get_version');

  return using((arena) {
    final ptr = getVersion();
    return ptr.toDartString();  // package:ffi 제공 확장 메서드
  });
}
```

### Arena를 쓸 때와 직접 해제를 쓸 때

- **Arena**: Dart 측에서 `malloc`/`calloc`하는 경우 → `arena.allocate` 사용, 스코프 종료 시 자동 해제
- **직접 해제**: C 함수가 반환한 포인터(C 측 `malloc`) → `try/finally`로 반드시 `free` 호출. Arena는 C에서 할당된 메모리의 수명을 추적하지 않습니다.

---

## 5. NativeCallable — C에서 Dart로 역방향 콜백

Dart 3.0에서 정식 도입된 `NativeCallable<T>`을 사용하면 C 라이브러리가 등록된 콜백 함수 포인터를 호출할 때 Dart 코드가 실행됩니다.

```dart
import 'dart:ffi';

// C 콜백 시그니처: void progress_callback(int32_t progress)
typedef ProgressCallbackNative = Void Function(Int32 progress);
typedef ProgressCallbackDart   = void Function(int progress);

// C 함수: void process_data(const uint8_t* data, int32_t len,
//                            void (*callback)(int32_t progress))
typedef ProcessDataNative = Void Function(
  Pointer<Uint8> data,
  Int32 len,
  Pointer<NativeFunction<ProgressCallbackNative>> callback,
);
typedef ProcessDataDart = void Function(
  Pointer<Uint8> data,
  int len,
  Pointer<NativeFunction<ProgressCallbackNative>> callback,
);

void runWithCallback(DynamicLibrary lib, Pointer<Uint8> data, int len) {
  final processData =
      lib.lookupFunction<ProcessDataNative, ProcessDataDart>('process_data');

  // NativeCallable.listener: 콜백이 UI 스레드(Dart Isolate)에서 실행되도록 보장
  late final NativeCallable<ProgressCallbackNative> nativeCallback;

  nativeCallback = NativeCallable.listener(
    (int progress) {
      print('진행률: $progress%');
      if (progress == 100) {
        nativeCallback.close(); // 더 이상 호출 불필요 시 반드시 close
      }
    },
  );

  processData(data, len, nativeCallback.nativeFunction);
}
```

#### NativeCallable 종류

| 종류 | 실행 스레드 | 용도 |
|---|---|---|
| `NativeCallable.listener` | Dart Isolate 이벤트 큐 | UI 업데이트, Dart 객체 접근 |
| `NativeCallable.isolateLocal` | 호출 스레드와 동기 실행 | 동기 완료 콜백, 단순 변환 |

> `close()`를 호출하지 않으면 `NativeCallable`이 살아있는 동안 Isolate가 종료되지 않습니다.

---

## 6. CPU 집약적 작업은 Isolate로 분리

`dart:ffi` 호출은 **동기적**이고 호출한 스레드(보통 UI 스레드)를 블록합니다. 오래 걸리는 C 연산은 반드시 `Isolate.run`으로 분리해야 합니다.

```dart
import 'dart:ffi';
import 'dart:isolate';

Future<int> fibonacciAsync(int n) async {
  // Isolate.run: 별도 Isolate에서 실행 후 결과 반환
  return Isolate.run(() {
    // 주의: DynamicLibrary는 Isolate마다 새로 열어야 합니다.
    // Pointer는 Isolate 간 전달 불가 (다른 힙 주소 공간)
    final lib = DynamicLibrary.open('libnative_math.so');
    final fib = lib.lookupFunction<
      Int64 Function(Int32),
      int   Function(int)
    >('fibonacci');
    return fib(n);
  });
}

// 사용
void computeHeavy() async {
  final result = await fibonacciAsync(80);
  print('fib(80) = $result');  // 결과가 오면 UI 갱신
}
```

---

## 7. ffigen으로 바인딩 자동 생성

대규모 C 헤더를 수동으로 바인딩하는 것은 비현실적입니다. `ffigen`은 `.h` 파일을 파싱해 Dart 바인딩을 자동 생성해 줍니다.

```yaml
# ffigen.yaml
output: 'lib/src/native_bindings.dart'
name: 'NativeBindings'
description: 'Native math library bindings'

headers:
  entry-points:
    - 'android/app/src/main/cpp/native_math.h'
  include-directives:
    - '**native_math.h'

functions:
  include:
    - 'add'
    - 'fibonacci'
    - 'vec3_.*'

structs:
  include:
    - 'Vec3'
```

```bash
dart run ffigen --config ffigen.yaml
```

---

## 8. 주의사항과 실전 팁

### 메모리 안전

- C에서 반환된 포인터는 Dart GC가 관리하지 않습니다. `try/finally`로 `free`를 보장하세요.
- `Pointer.asTypedList()`로 C 배열을 `Uint8List` 등으로 뷰잉할 수 있지만, 원본 메모리 수명에 주의하세요. 포인터 해제 후 뷰를 사용하면 메모리 오류가 납니다.

### 플랫폼별 주의

- **iOS**: App Store는 동적 라이브러리 배포를 금지합니다. `DynamicLibrary.process()`로 정적 링크된 심볼을 조회하세요.
- **Android**: `minSdkVersion`에 따라 사용 가능한 C 라이브러리가 다릅니다. NDK 버전을 맞추세요.
- **Web**: dart:ffi는 웹(dart2js/dart2wasm)에서 지원되지 않습니다. 웹 대상은 별도 처리가 필요합니다.

### 타입 정확성

- `int`는 Dart에서 64비트이지만, C의 `int`는 보통 32비트(`Int32`)입니다. 타입 불일치는 조용한 오버플로를 유발합니다.
- Dart `bool`은 `Bool`(`uint8_t`), C `int`로 쓰인 불리언은 `Int32`로 명시해야 합니다.

### 성능 측정

```dart
// 벤치마크 결과 비교 예시
// Platform Channels 왕복: ~0.5~2ms (직렬화 포함)
// dart:ffi 직접 호출:    ~수십 나노초 (C ABI 오버헤드만 존재)
```

간단한 연산이라도 초당 수백만 번 호출하는 코드에서는 Platform Channels 대비 100배 이상의 차이가 날 수 있습니다.

---

## 마치며

`dart:ffi`는 Flutter 앱의 성능 한계를 극복하고 기존 C/C++ 자산을 활용하는 강력한 도구입니다. 핵심은 세 가지입니다.

1. **C 시그니처와 Dart 타입을 정확히 대응시킨다** — 타입 오류는 런타임 충돌로 나타납니다.
2. **메모리 소유권을 명확히 한다** — `Arena`와 `try/finally`로 누수를 방지하세요.
3. **블로킹 호출은 `Isolate.run`으로 분리한다** — UI 스레드를 보호해야 60fps를 유지할 수 있습니다.

## 참고 자료
- [Binding to native Android code using dart:ffi — Flutter 공식 문서](https://docs.flutter.dev/platform-integration/android/c-interop)
- [dart:ffi library — Dart API 레퍼런스](https://api.dart.dev/dart-ffi/dart-ffi-library.html)
- [Using FFI in a Flutter plugin — Google Codelab](https://codelabs.developers.google.com/codelabs/flutter-ffigen)
- [dart:ffi 가이드 — Flutter Interop](https://docs.flutter.dev/interop/dart-ffi)
