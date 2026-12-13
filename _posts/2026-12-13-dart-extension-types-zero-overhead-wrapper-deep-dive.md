---
layout: post
title: "Dart Extension Types 심화: 제로 오버헤드 타입 래퍼로 Flutter 도메인 모델의 안전성과 표현력 높이기"
date: 2026-12-13
categories: [android, flutter]
tags: [dart, flutter, extension-types, type-safety, domain-modeling, dart3]
---

Dart 3.3(Flutter 3.19)에서 도입된 **Extension Types**는 기존 타입을 감싸는 새로운 정적 타입을 정의하되, 런타임 오버헤드가 전혀 없는 "제로 비용 래퍼(zero-cost wrapper)"입니다. 컴파일 타임에만 존재하는 타입이므로, 메모리 할당이나 추가 간접 참조 없이 타입 안전성을 확보할 수 있습니다. 이 글에서는 Extension Types의 개념부터 Flutter 실무에서의 활용 패턴, 그리고 기존 접근법과의 차이점까지 심층적으로 살펴봅니다.

---

## 1. 개념 설명: Extension Types란 무엇인가

### 기존 Wrapper 클래스의 문제

Flutter/Dart 개발에서 도메인 모델의 타입 안전성을 높이기 위해 흔히 wrapper 클래스를 사용합니다. 예를 들어 `UserId`와 `ProductId`는 모두 `int`이지만, 이 둘을 혼용하면 버그가 발생합니다. 그래서 개발자들은 다음처럼 클래스를 정의하곤 합니다:

```dart
class UserId {
  final int value;
  const UserId(this.value);

  @override
  bool operator ==(Object other) =>
      other is UserId && other.value == value;

  @override
  int get hashCode => value.hashCode;

  @override
  String toString() => 'UserId($value)';
}

class ProductId {
  final int value;
  const ProductId(this.value);
  // ... 반복적인 보일러플레이트
}
```

이 방식의 문제는 세 가지입니다.

첫째, **런타임 비용**이 있습니다. 힙(heap)에 별도 객체가 할당되고, 가비지 컬렉터의 대상이 됩니다. 수백만 개의 `UserId` 객체를 처리하는 시나리오라면 무시할 수 없는 오버헤드입니다.

둘째, **보일러플레이트**가 많습니다. `==`, `hashCode`, `toString`을 모든 wrapper마다 반복해야 합니다.

셋째, **확장의 한계**가 있습니다. 기반 타입(`int`)의 비교, 산술 연산 등을 활용하고 싶으면 delegate 패턴을 추가로 구현해야 합니다.

### Extension Types의 등장

Dart 3.3은 이 문제를 근본적으로 해결하는 `extension type` 선언을 도입했습니다:

```dart
extension type UserId(int value) {}
extension type ProductId(int value) {}
```

단 두 줄로 완전히 별개의 타입 두 개를 선언했습니다. 런타임에 `UserId`는 그냥 `int`이지만, 컴파일러는 이 둘을 엄격히 구분합니다. 객체 할당도, 추가 메모리도 없습니다.

```dart
void processOrder(UserId userId, ProductId productId) {
  print('User: ${userId.value}, Product: ${productId.value}');
}

void main() {
  final userId = UserId(42);
  final productId = ProductId(42);

  processOrder(userId, productId);    // OK
  // processOrder(productId, userId); // 컴파일 에러!
}
```

---

## 2. 왜 필요한가: Extension Types가 해결하는 실제 문제들

### 2-1. 원시 집착(Primitive Obsession) 안티패턴 탈출

대부분의 Flutter 앱에서 API 응답을 처리할 때 다음처럼 원시 타입을 그대로 전달합니다:

```dart
// 위험한 패턴: 어떤 int가 userId이고 어떤 int가 postId인지 불명확
Future<void> likePost(int userId, int postId) async { ... }

// 실수하기 쉬운 호출
await likePost(postId, userId); // 인자 순서 뒤바꿔도 컴파일 에러 없음
```

Extension Types를 도입하면 이런 실수를 컴파일 타임에 차단합니다.

### 2-2. 단위(Unit)가 있는 숫자 타입

물리적 단위를 갖는 값들은 혼합하면 치명적 버그를 낳습니다. 역사적으로 단위 혼동으로 인해 화성 탐사선이 추락하는 사고도 있었습니다. Extension Types는 이런 실수를 원천 차단합니다.

### 2-3. 검증된 값(Validated Value)

이메일, URL, 전화번호처럼 형식 검증이 필요한 문자열을 타입 시스템으로 표현할 수 있습니다. 함수 시그니처만 봐도 "이미 검증된 이메일"임을 알 수 있습니다.

---

## 3. 실제 구현 예제

### 예제 1: Flutter 앱의 도메인 ID 타입과 검증된 값 타입

다음은 실제 Flutter 앱에서 사용할 수 있는 종합적인 도메인 모델 예제입니다:

```dart
import 'package:flutter/material.dart';

// ============================================================
// 도메인 ID 타입들: 제로 오버헤드 타입 안전성
// ============================================================

extension type const UserId(int value) {
  static const anonymous = UserId(0);
  bool get isAnonymous => value == 0;
  bool get isValid => value > 0;
}

extension type const PostId(int value) {
  bool get isValid => value > 0;
}

// ============================================================
// 검증된 값 타입: 생성 시 유효성 보장
// ============================================================

extension type Email._(String _value) {
  // Named constructor로 외부 직접 생성 차단
  static Email? tryParse(String input) {
    final regex = RegExp(r'^[^@\s]+@[^@\s]+\.[^@\s]+$');
    if (!regex.hasMatch(input)) return null;
    return Email._(input);
  }

  String get domain => _value.split('@').last;
  String get localPart => _value.split('@').first;
  String get value => _value;

  @override
  String toString() => _value;
}

extension type Url._(String _value) {
  static Url? tryParse(String input) {
    try {
      final uri = Uri.parse(input);
      if (uri.scheme != 'https' && uri.scheme != 'http') return null;
      return Url._(input);
    } catch (_) {
      return null;
    }
  }

  Uri get uri => Uri.parse(_value);
  String get value => _value;
}

// ============================================================
// Repository 패턴에서의 활용
// ============================================================

class UserRepository {
  // Email이 유효함을 타입으로 보장
  Future<UserId?> findUserByEmail(Email email) async {
    // 이미 검증된 email이므로 추가 검증 불필요
    // API 호출 시뮬레이션
    await Future.delayed(const Duration(milliseconds: 100));
    return email.domain == 'example.com' ? const UserId(42) : null;
  }

  Future<void> followUser(UserId follower, UserId following) async {
    // 타입이 같으므로 같은 UserId 타입이어야 함
    // ProductId 등을 넘기면 컴파일 에러
    if (follower.value == following.value) {
      throw ArgumentError('자기 자신을 팔로우할 수 없습니다');
    }
    await Future.delayed(const Duration(milliseconds: 50));
  }
}

// ============================================================
// Flutter 위젯에서의 활용
// ============================================================

class UserProfileWidget extends StatelessWidget {
  final UserId userId;
  final Email email;

  const UserProfileWidget({
    super.key,
    required this.userId,
    required this.email,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text('ID: ${userId.value}',
                style: Theme.of(context).textTheme.titleMedium),
            Text('이메일: ${email.value}',
                style: Theme.of(context).textTheme.bodyMedium),
            Text('도메인: ${email.domain}',
                style: Theme.of(context).textTheme.bodySmall),
            if (userId.isAnonymous)
              const Chip(label: Text('비로그인 사용자')),
          ],
        ),
      ),
    );
  }
}

// 사용 예
void main() {
  final email = Email.tryParse('user@example.com');
  if (email == null) {
    print('유효하지 않은 이메일');
    return;
  }

  // email이 null이 아님 → 유효한 Email 타입 보장
  print('도메인: ${email.domain}');   // example.com
  print('로컬파트: ${email.localPart}'); // user

  const userId = UserId(42);
  print('유효한 ID: ${userId.isValid}'); // true
  print('익명: ${userId.isAnonymous}');  // false
}
```

### 예제 2: implements 절을 활용한 단위 타입과 연산

`implements` 절을 활용하면 기반 타입의 연산자와 메서드를 그대로 사용할 수 있으면서도 타입 안전성을 유지합니다:

```dart
import 'dart:math' as math;

// ============================================================
// 단위가 있는 숫자 타입 (implements로 double 연산 활용)
// ============================================================

extension type Celsius(double _value) implements double {
  static const absoluteZero = Celsius(-273.15);
  static const freezing = Celsius(0.0);
  static const boiling = Celsius(100.0);
  static const bodyTemp = Celsius(37.0);

  // 커스텀 연산자
  Celsius operator +(Celsius other) => Celsius(_value + other._value);
  Celsius operator -(Celsius other) => Celsius(_value - other._value);
  Celsius operator *(double factor) => Celsius(_value * factor);

  // 단위 변환
  Fahrenheit toFahrenheit() => Fahrenheit(_value * 9.0 / 5.0 + 32.0);
  Kelvin toKelvin() => Kelvin(_value + 273.15);

  // 비즈니스 로직
  bool get isFreezing => _value <= 0.0;
  bool get isBoiling => _value >= 100.0;
  bool get isBodyTemperature => (_value - 37.0).abs() < 1.0;

  String get formatted => '${_value.toStringAsFixed(1)}°C';
}

extension type Fahrenheit(double _value) implements double {
  Celsius toCelsius() => Celsius((_value - 32.0) * 5.0 / 9.0);
  String get formatted => '${_value.toStringAsFixed(1)}°F';
}

extension type Kelvin(double _value) implements double {
  static const absoluteZero = Kelvin(0.0);
  Celsius toCelsius() => Celsius(_value - 273.15);
  bool get isAbsoluteZero => _value == 0.0;
  String get formatted => '${_value.toStringAsFixed(2)}K';
}

// ============================================================
// Pixels와 Dp: Flutter 레이아웃 단위 타입
// ============================================================

extension type Dp(double value) implements double {
  Px toPx(double devicePixelRatio) => Px(value * devicePixelRatio);

  Dp operator +(Dp other) => Dp(value + other.value);
  Dp operator -(Dp other) => Dp(value - other.value);
  Dp operator *(double factor) => Dp(value * factor);

  /// 흔히 사용되는 Material Design 간격
  static const xs = Dp(4.0);
  static const sm = Dp(8.0);
  static const md = Dp(16.0);
  static const lg = Dp(24.0);
  static const xl = Dp(32.0);
}

extension type Px(double value) implements double {
  Dp toDp(double devicePixelRatio) => Dp(value / devicePixelRatio);
}

// ============================================================
// 실제 사용 예
// ============================================================

void temperatureDemo() {
  final outdoor = Celsius(-5.0);
  final indoor = Celsius(22.0);

  // implements double 덕분에 double 연산 가능
  final diff = indoor - outdoor;          // Celsius 타입 반환
  final average = Celsius((indoor + outdoor) / 2); // double 나눗셈 활용

  print('실외: ${outdoor.formatted}');    // -5.0°C
  print('실내: ${indoor.formatted}');    // 22.0°C
  print('차이: ${diff.formatted}');      // 27.0°C
  print('평균: ${average.formatted}');   // 8.5°C
  print('실외 영하: ${outdoor.isFreezing}'); // true

  // 단위 변환
  final inFahrenheit = outdoor.toFahrenheit();
  print('화씨: ${inFahrenheit.formatted}'); // 23.0°F

  final backToCelsius = inFahrenheit.toCelsius();
  print('다시 섭씨: ${backToCelsius.formatted}'); // -5.0°C
}

void layoutDemo() {
  const padding = Dp.md;         // 16dp
  const margin = Dp.lg;          // 24dp
  const totalSpacing = Dp.md + Dp.lg; // 타입 에러: Dp + Dp → Dp 가능

  // 직접 연산
  const cardPadding = Dp(12.0);
  const buttonHeight = Dp(48.0);
  final totalHeight = cardPadding * 2 + buttonHeight; // Dp 타입

  print('카드 패딩: $cardPadding dp');
  print('버튼 높이: $buttonHeight dp');
  print('총 높이: $totalHeight dp');
}
```

---

## 4. Extension Type vs 기존 패턴 비교

### Class Wrapper와의 성능 비교

```dart
// 클래스 래퍼: 힙 할당 발생
class ClassUserId {
  final int value;
  const ClassUserId(this.value);
}

// Extension Type: 힙 할당 없음
extension type ExtUserId(int value) {}

void performanceBenchmark() {
  // 100만 개의 ID를 생성하는 시나리오
  final sw = Stopwatch()..start();

  // Extension Type: int와 동일한 비용
  final extIds = List.generate(1000000, (i) => ExtUserId(i));
  print('Extension Type: ${sw.elapsedMilliseconds}ms');

  sw.reset();

  // Class Wrapper: 힙 할당 + GC 압박
  final classIds = List.generate(1000000, (i) => ClassUserId(i));
  print('Class Wrapper: ${sw.elapsedMilliseconds}ms');

  // 실제 벤치마크에서 Extension Type이 훨씬 빠름
}
```

| 비교 항목 | Extension Type | Class Wrapper | Extension Method |
|----------|---------------|---------------|-----------------|
| 런타임 비용 | 없음 (제로 비용) | 힙 할당 발생 | 없음 |
| 타입 안전성 | 컴파일 타임 | 런타임 포함 | N/A (별도 타입 아님) |
| `is` 체크 | 표현 타입 기준 | 정확한 타입 | N/A |
| 상속 가능 여부 | 불가 | 가능 | N/A |
| `implements` | 가능 | 가능 | N/A |
| const 지원 | 가능 | 가능 | N/A |
| 메모리 풋프린트 | 표현 타입과 동일 | 추가 오브젝트 헤더 | N/A |

---

## 5. 주의사항과 팁

### 주의사항 1: `is` 연산자의 의미 변화

Extension Types는 컴파일 타임 타입이므로, `is` 연산자 결과가 직관적이지 않을 수 있습니다:

```dart
extension type UserId(int value) {}

void main() {
  final id = UserId(1);

  print(id is UserId); // true
  print(id is int);    // true (표현 타입이 int이므로)

  // implements 없이도 int 비교 가능
  // 주의: 아래처럼 int를 UserId로 implicit 변환은 불가
  // UserId id2 = 42; // 컴파일 에러
}
```

### 주의사항 2: 표현 타입이 nullable일 때

```dart
extension type MaybeId(int? value) {
  bool get hasValue => value != null;
}

// implements nullable 표현 타입은 주의 필요
extension type NullableEmail(String? _value) implements String? {
  bool get isEmpty => _value == null || _value!.isEmpty;
}
```

### 주의사항 3: 직렬화(Serialization) 처리

Extension Types는 별도 타입이므로 `json_serializable` 같은 라이브러리와 함께 사용할 때 주의가 필요합니다:

```dart
// Freezed 또는 json_serializable과 함께 사용할 때
// extension type은 직접 @JsonKey 등을 붙일 수 없으므로
// converter 패턴을 활용

class UserIdConverter implements JsonConverter<UserId, int> {
  const UserIdConverter();

  @override
  UserId fromJson(int json) => UserId(json);

  @override
  int toJson(UserId object) => object.value;
}

@JsonSerializable()
@UserIdConverter()
class UserProfile {
  final UserId id;
  final String name;

  const UserProfile({required this.id, required this.name});

  factory UserProfile.fromJson(Map<String, dynamic> json) =>
      _$UserProfileFromJson(json);

  Map<String, dynamic> toJson() => _$UserProfileToJson(this);
}
```

### 팁 1: const Extension Type 활용

Extension Types는 `const` 생성자를 완전히 지원합니다. 미리 정의된 상수값을 활용하세요:

```dart
extension type const HttpStatus(int code) {
  static const ok = HttpStatus(200);
  static const notFound = HttpStatus(404);
  static const internalError = HttpStatus(500);

  bool get isSuccess => code >= 200 && code < 300;
  bool get isClientError => code >= 400 && code < 500;
  bool get isServerError => code >= 500;
}

void handleResponse(HttpStatus status) {
  if (status.isSuccess) {
    print('성공: ${status.code}');
  } else if (status == HttpStatus.notFound) {
    print('리소스를 찾을 수 없습니다');
  }
}
```

### 팁 2: Named Constructor로 팩토리 패턴 구현

```dart
extension type Duration._(int _microseconds) implements Comparable<Duration> {
  Duration.fromSeconds(int seconds) : this._(seconds * 1000000);
  Duration.fromMilliseconds(int ms) : this._(ms * 1000);
  Duration.fromMinutes(int minutes) : this._(minutes * 60 * 1000000);

  int get inSeconds => _microseconds ~/ 1000000;
  int get inMilliseconds => _microseconds ~/ 1000;
  int get inMinutes => _microseconds ~/ (60 * 1000000);

  @override
  int compareTo(Duration other) =>
      _microseconds.compareTo(other._microseconds);

  Duration operator +(Duration other) =>
      Duration._(_microseconds + other._microseconds);
}
```

### 팁 3: Flutter Riverpod/Provider와 함께 사용

Extension Types는 Riverpod의 Provider와 조합할 때 특히 강력합니다:

```dart
// Provider에서 타입 안전한 상태 관리
final currentUserIdProvider = StateProvider<UserId?>((ref) => null);

final userEmailProvider = Provider.family<AsyncValue<Email?>, UserId>(
  (ref, userId) {
    // userId가 UserId 타입으로 보장됨
    return ref.watch(userRepositoryProvider).getEmail(userId);
  },
);

// Consumer 위젯에서 활용
class LoginAwareWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final userId = ref.watch(currentUserIdProvider);

    if (userId == null || userId.isAnonymous) {
      return const LoginPromptWidget();
    }

    return UserDashboard(userId: userId);
  }
}
```

---

## 마치며

Dart Extension Types는 단순한 문법 설탕이 아니라, Flutter 앱의 도메인 모델 설계 방식을 근본적으로 개선하는 도구입니다. 제로 비용이라는 성능 이점에 더해 컴파일 타임 타입 안전성을 제공하여, 런타임 버그를 개발 단계에서 차단합니다.

특히 대규모 Flutter 앱에서 `UserId`, `ProductId`, `OrderId`처럼 의미론적으로 다른 ID 타입들을 구분하거나, `Celsius`/`Fahrenheit`처럼 단위가 다른 숫자를 혼동하지 않도록 하거나, `Email`/`Url`처럼 검증이 필요한 문자열 타입을 명시적으로 표현할 때 Extension Types는 가장 우아하고 효율적인 해결책입니다.

다음 Flutter 프로젝트에서 `primitive obsession` 안티패턴을 발견했을 때, Extension Types를 먼저 고려해보세요.

## 참고 자료
- [Dart 공식 문서: Extension types](https://dart.dev/language/extension-types)
- [Dart 3.3 릴리즈 노트: Extension Types, JavaScript Interop and More](https://dart.dev/blog/dart-3-3)
- [inline_result 패키지: Extension Type 활용 사례](https://pub.dev/packages/inline_result)
- [Dart 언어 GitHub: Extension Types 설계 문서](https://github.com/dart-lang/language/blob/master/working/extension_structs/overview.md)
