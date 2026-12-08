---
layout: post
title: "Flutter Supabase SDK 완전 가이드 — 인증·실시간 구독·Row Level Security 통합"
date: 2026-12-08
categories: [android, flutter]
tags: [flutter, supabase, dart, realtime, rls, authentication, database, storage]
---

Firebase를 대체할 오픈소스 BaaS(Backend as a Service)로 주목받고 있는 **Supabase**는 PostgreSQL을 기반으로 인증, 실시간 데이터베이스, 스토리지, 엣지 함수를 한 번에 제공합니다. Flutter 개발자라면 `supabase_flutter` 패키지 하나로 이 모든 기능을 타입 안전하게 사용할 수 있습니다. 이번 글에서는 SDK 초기화부터 인증, Postgres 변경 구독(Realtime), Row Level Security(RLS) 연동까지 프로덕션 수준의 패턴을 단계별로 살펴봅니다.

---

## 왜 Supabase인가?

Firebase와 비교했을 때 Supabase가 갖는 핵심 장점은 세 가지입니다.

1. **관계형 쿼리**: PostgreSQL을 그대로 사용하므로 JOIN, CTE, 윈도우 함수 등 SQL의 모든 표현력을 활용할 수 있습니다.
2. **오픈소스 / 셀프 호스팅 가능**: 벤더 락인이 없고, 필요 시 자체 서버에 배포할 수 있습니다.
3. **Row Level Security**: 데이터베이스 레벨에서 행(row) 단위 접근 제어를 선언적으로 정의합니다. 프론트엔드에서 보안 규칙을 직접 작성하는 Firestore 방식보다 훨씬 강력하고 중앙화됩니다.

---

## 프로젝트 설정

### 의존성 추가

```yaml
dependencies:
  supabase_flutter: ^2.18.4
```

### SDK 초기화

앱 진입점에서 `Supabase.initialize()`를 호출합니다. `anonKey`는 공개 키이므로 `AndroidManifest.xml`이나 `.env`에 평문으로 넣어도 되지만, 비밀 정보를 담은 `service_role` 키는 절대로 클라이언트에 포함하지 마세요.

```dart
// main.dart
import 'package:flutter/material.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  await Supabase.initialize(
    url: const String.fromEnvironment('SUPABASE_URL'),
    anonKey: const String.fromEnvironment('SUPABASE_ANON_KEY'),
    // 디버그 빌드에서만 로그 출력
    debug: kDebugMode,
  );

  runApp(const MyApp());
}

// 전역 접근을 위한 헬퍼 — 생략 가능
final supabase = Supabase.instance.client;
```

`--dart-define` 또는 `--dart-define-from-file` 옵션으로 환경 변수를 주입하면 CI/CD 파이프라인에서도 안전하게 키를 관리할 수 있습니다.

---

## 인증 구현

### 이메일 / 비밀번호 회원가입 및 로그인

```dart
import 'package:supabase_flutter/supabase_flutter.dart';

class AuthService {
  final _client = Supabase.instance.client;

  /// 회원가입 후 이메일 인증 링크가 전송됩니다.
  Future<AuthResponse> signUp({
    required String email,
    required String password,
  }) =>
      _client.auth.signUp(email: email, password: password);

  /// 로그인 성공 시 세션이 자동으로 로컬 스토리지에 저장됩니다.
  Future<AuthResponse> signIn({
    required String email,
    required String password,
  }) =>
      _client.auth.signInWithPassword(email: email, password: password);

  Future<void> signOut() => _client.auth.signOut();

  /// 현재 사용자 세션 스트림 — null이면 미인증 상태
  Stream<AuthState> get authStateChanges => _client.auth.onAuthStateChange;
}
```

`onAuthStateChange` 스트림을 `StreamBuilder`나 Riverpod의 `StreamProvider`에 연결하면 로그인/로그아웃 상태 변화에 반응하는 UI를 선언적으로 구성할 수 있습니다.

```dart
// Riverpod 예시
final authStateProvider = StreamProvider<AuthState>((ref) {
  return Supabase.instance.client.auth.onAuthStateChange;
});
```

### Google / Apple OAuth

```dart
await _client.auth.signInWithOAuth(
  OAuthProvider.google,
  redirectTo: kIsWeb ? null : 'io.supabase.yourapp://login-callback',
);
```

딥 링크 처리는 `app_links` 패키지와 함께 사용하면 iOS / Android 양쪽에서 일관되게 동작합니다.

---

## 실시간 데이터 구독 (Realtime)

Supabase Realtime은 PostgreSQL의 `REPLICA IDENTITY`와 `wal_level = logical` 설정을 활용해 테이블 변경을 WebSocket으로 클라이언트에 푸시합니다. `INSERT`, `UPDATE`, `DELETE` 이벤트 모두 구독할 수 있습니다.

### Postgres Changes 구독 패턴

```dart
import 'package:flutter/material.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

class MessageListPage extends StatefulWidget {
  const MessageListPage({super.key});

  @override
  State<MessageListPage> createState() => _MessageListPageState();
}

class _MessageListPageState extends State<MessageListPage> {
  final _client = Supabase.instance.client;
  final List<Map<String, dynamic>> _messages = [];
  late final RealtimeChannel _channel;

  @override
  void initState() {
    super.initState();
    _fetchInitialMessages();
    _subscribeToMessages();
  }

  Future<void> _fetchInitialMessages() async {
    final data = await _client
        .from('messages')
        .select()
        .order('created_at')
        .limit(50);
    if (mounted) setState(() => _messages.addAll(data));
  }

  void _subscribeToMessages() {
    _channel = _client
        .channel('public:messages')
        .onPostgresChanges(
          event: PostgresChangeEvent.insert,
          schema: 'public',
          table: 'messages',
          callback: (payload) {
            if (mounted) {
              setState(() => _messages.add(payload.newRecord));
            }
          },
        )
        .subscribe((status, [error]) {
          if (error != null) {
            debugPrint('Realtime 구독 오류: $error');
          }
        });
  }

  @override
  void dispose() {
    // 채널 구독 해제는 반드시 dispose에서 처리합니다.
    _client.removeChannel(_channel);
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('실시간 메시지')),
      body: ListView.builder(
        itemCount: _messages.length,
        itemBuilder: (context, index) {
          final msg = _messages[index];
          return ListTile(
            title: Text(msg['content'] as String),
            subtitle: Text(msg['created_at'] as String),
          );
        },
      ),
    );
  }
}
```

**중요**: `dispose()`에서 `removeChannel()`을 호출하지 않으면 위젯이 사라진 후에도 WebSocket 연결이 유지되어 메모리 누수와 불필요한 네트워크 사용이 발생합니다.

---

## Row Level Security (RLS) 연동

RLS는 Supabase가 Firebase보다 훨씬 강력한 보안 모델을 제공하는 핵심 기능입니다. 테이블에 RLS를 활성화하면 정책(Policy)이 없는 한 어떤 클라이언트도 행에 접근할 수 없습니다.

### 대표 정책 패턴

```sql
-- 1. 테이블 RLS 활성화
ALTER TABLE messages ENABLE ROW LEVEL SECURITY;

-- 2. 로그인한 사용자만 자신의 메시지를 읽을 수 있음
CREATE POLICY "users can read own messages"
  ON messages
  FOR SELECT
  USING (auth.uid() = user_id);

-- 3. 로그인한 사용자만 자신의 메시지를 작성할 수 있음
CREATE POLICY "users can insert own messages"
  ON messages
  FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- 4. Realtime에서도 RLS를 적용 (채널 구독에 토큰 전달)
-- supabase_flutter v2에서는 로그인 세션이 있으면 자동으로 JWT를 Realtime에 전달합니다.
```

Flutter 클라이언트 코드에는 추가 변경이 거의 없습니다. `signIn` 이후에 얻은 세션 토큰이 모든 HTTP 요청과 WebSocket 헤더에 자동으로 포함되므로, 위의 정책이 그대로 적용됩니다.

---

## Storage 활용

이미지 / 파일 업로드도 간결하게 처리할 수 있습니다.

```dart
Future<String> uploadAvatar(String userId, Uint8List bytes) async {
  final path = '$userId/avatar.jpg';
  await supabase.storage
      .from('avatars') // 버킷명
      .uploadBinary(
        path,
        bytes,
        fileOptions: const FileOptions(
          contentType: 'image/jpeg',
          upsert: true, // 덮어쓰기 허용
        ),
      );
  return supabase.storage.from('avatars').getPublicUrl(path);
}
```

---

## 주의사항 및 팁

### 1. 세션 만료 처리

`supabase_flutter`는 자동 토큰 갱신을 지원하지만, 오프라인 상태가 길어지면 갱신에 실패할 수 있습니다. `onAuthStateChange` 스트림에서 `AuthChangeEvent.tokenRefreshed`와 `signedOut` 이벤트를 각각 처리하세요.

### 2. Realtime 채널 정리

앱에서 여러 화면이 동일 테이블을 구독할 경우 채널이 중복 생성될 수 있습니다. `channel(name)` 호출 시 같은 `name`을 사용하면 Supabase가 채널을 재사용하므로, 화면별로 고유한 채널 이름을 쓰거나, 애플리케이션 레벨에서 채널 레퍼런스를 관리하세요.

### 3. `anon` vs `authenticated` 역할

Supabase 정책에서 `TO authenticated`를 명시하면 로그인한 사용자에게만 정책이 적용됩니다. `TO anon`은 비로그인 사용자에게도 적용되므로, 공개 읽기 허용 테이블이 아니라면 반드시 `TO authenticated`를 사용하세요.

### 4. Realtime 디버깅

Supabase 대시보드의 **Realtime Inspector** 탭에서 현재 연결된 채널과 메시지를 실시간으로 확인할 수 있습니다. 구독이 동작하지 않을 때는 테이블의 `REPLICA IDENTITY`가 `FULL`로 설정되어 있는지, Realtime이 대시보드에서 활성화되어 있는지 확인하세요.

### 5. `select()` 컬럼 명시

`from('table').select()` 처럼 모든 컬럼을 가져오면 불필요한 데이터가 전송됩니다. `select('id, content, created_at')` 형태로 필요한 컬럼만 지정하면 대역폭과 파싱 비용을 줄일 수 있습니다.

---

## 참고 자료

- [Supabase Flutter SDK Reference](https://supabase.com/docs/reference/dart/introduction)
- [supabase\_flutter on pub.dev](https://pub.dev/packages/supabase_flutter)
- [Flutter Authorization with RLS — Supabase Blog](https://supabase.com/blog/flutter-authentication-and-authorization-with-rls)
- [Realtime Postgres Changes — Supabase Docs](https://supabase.com/docs/guides/realtime/postgres-changes)
