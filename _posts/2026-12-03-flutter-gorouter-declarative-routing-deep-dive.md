---
layout: post
title: "Flutter GoRouter 심화: 선언형 라우팅·중첩 네비게이션·인증 가드 완전 정복"
date: 2026-12-03
categories: [android, flutter]
tags: [flutter, gorouter, navigation, routing, deep-link, shell-route, redirect, state-restoration]
---

Flutter 앱의 규모가 커질수록 네비게이션 로직은 급격히 복잡해집니다. `Navigator.pushNamed()`와 `MaterialApp.routes`만으로는 딥링크 처리, 로그인 상태에 따른 리다이렉트, 하단 탭 유지 같은 요구사항을 우아하게 풀기 어렵습니다. **GoRouter**는 Flutter 팀이 공식 관리하는 선언형 라우팅 패키지로, `Navigation 2.0` API 위에서 URL 중심 라우팅을 직관적으로 구성할 수 있게 해 줍니다. 이 글에서는 GoRouter의 핵심 개념부터 실전 패턴까지 깊이 있게 살펴봅니다.

---

## 1. 왜 GoRouter인가?

Flutter 기본 `Navigator 1.0`은 `push/pop` 명령형 방식으로 단순한 앱에는 충분합니다. 하지만 다음 상황에서 한계가 드러납니다.

- **딥링크 / 유니버설 링크**: `myapp://products/42`처럼 URL에서 직접 특정 화면을 열어야 할 때
- **웹 주소 표시줄 연동**: Flutter Web에서 브라우저 뒤로 가기·북마크를 올바르게 처리해야 할 때
- **인증 가드**: 로그인하지 않은 사용자를 로그인 화면으로 자동 리다이렉트해야 할 때
- **하단 탭 네비게이션**: 각 탭이 독립된 네비게이션 스택을 유지해야 할 때

`Navigation 2.0`(`Router` / `RouterDelegate`) API는 이를 해결하지만 보일러플레이트가 엄청납니다. GoRouter는 이 복잡성을 추상화하면서도 필요한 모든 기능을 제공합니다.

---

## 2. 기본 설정

### 2.1 의존성 추가

```yaml
# pubspec.yaml
dependencies:
  go_router: ^18.1.5
```

### 2.2 최소 라우터 구성

```dart
// router.dart
import 'package:go_router/go_router.dart';
import 'package:flutter/material.dart';

final GoRouter appRouter = GoRouter(
  initialLocation: '/home',
  routes: [
    GoRoute(
      path: '/home',
      builder: (context, state) => const HomeScreen(),
    ),
    GoRoute(
      path: '/products',
      builder: (context, state) => const ProductListScreen(),
      routes: [
        GoRoute(
          // /products/:id 형태의 경로 파라미터
          path: ':id',
          builder: (context, state) {
            final id = state.pathParameters['id']!;
            return ProductDetailScreen(productId: id);
          },
        ),
      ],
    ),
    GoRoute(
      path: '/login',
      builder: (context, state) => const LoginScreen(),
    ),
  ],
);
```

```dart
// main.dart
import 'package:flutter/material.dart';
import 'router.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      title: 'GoRouter Demo',
      routerConfig: appRouter,  // GoRouter 인스턴스를 직접 전달
    );
  }
}
```

이미 `MaterialApp.router`에 `routerConfig`를 넘기면 `RouterDelegate`와 `RouteInformationParser` 설정을 GoRouter가 자동으로 처리합니다.

---

## 3. 화면 이동 (Navigation)

GoRouter는 `BuildContext`에 익스텐션 메서드를 추가합니다.

| 메서드 | 동작 |
|---|---|
| `context.go('/path')` | 현재 스택을 대체(replace)하고 이동 |
| `context.push('/path')` | 스택에 추가하고 이동 |
| `context.pop()` | 뒤로 가기 |
| `context.goNamed('name')` | 이름으로 이동 |
| `context.pushNamed('name')` | 이름으로 스택 추가 |

```dart
// 경로 파라미터와 쿼리 파라미터를 함께 전달
context.go('/products/42?tab=reviews');

// pushNamed로 타입 안전하게 이동하고 결과 받기
final result = await context.push<bool>('/confirm-dialog');
if (result == true) {
  // 사용자가 확인을 눌렀을 때 처리
}
```

> **`go` vs `push`**: `go`는 현재 위치를 바꾸므로 뒤로 가기 버튼으로 이전 화면에 돌아올 수 없습니다. `push`는 스택에 쌓으므로 돌아올 수 있습니다. URL 기반 이동(딥링크 등)에는 `go`를, 모달/상세 화면에는 `push`를 사용하는 것이 일반적입니다.

---

## 4. 인증 가드: `redirect` 콜백 심화

GoRouter의 `redirect` 옵션은 경로 이동이 발생할 때마다 호출되어 대상 경로를 변경할 기회를 줍니다. 이를 이용해 인증 상태에 따른 보호 라우트를 구현합니다.

### 4.1 Riverpod와 연동한 인증 가드

```dart
// auth_state.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';

part 'auth_state.g.dart';

@riverpod
class AuthNotifier extends _$AuthNotifier {
  @override
  bool build() => false; // 초기값: 로그인 안 됨

  void login() => state = true;
  void logout() => state = false;
}
```

```dart
// router.dart (Riverpod 연동 버전)
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:go_router/go_router.dart';
import 'auth_state.dart';

GoRouter createRouter(WidgetRef ref) {
  final isLoggedIn = ref.watch(authNotifierProvider);

  return GoRouter(
    initialLocation: '/home',
    // redirect는 모든 경로 이동 전에 실행됩니다.
    redirect: (context, state) {
      final loggingIn = state.matchedLocation == '/login';

      if (!isLoggedIn && !loggingIn) {
        // 로그인하지 않았고, 로그인 화면으로 가는 중도 아니면 → 로그인으로 리다이렉트
        // 원래 가려던 경로를 쿼리로 전달해 로그인 후 복귀 가능하게 함
        final from = state.matchedLocation;
        return '/login?from=$from';
      }

      if (isLoggedIn && loggingIn) {
        // 이미 로그인했는데 로그인 화면에 접근하면 홈으로
        final from = state.uri.queryParameters['from'] ?? '/home';
        return from;
      }

      return null; // null = 리다이렉트 없음, 그대로 이동
    },
    routes: [
      GoRoute(path: '/home',  builder: (_, __) => const HomeScreen()),
      GoRoute(path: '/login', builder: (_, __) => const LoginScreen()),
      GoRoute(path: '/profile', builder: (_, __) => const ProfileScreen()),
    ],
    // 라우터가 상태 변화를 감지하려면 refreshListenable 필요
    refreshListenable: ref.read(authNotifierProvider.notifier),
  );
}
```

> **중요**: `redirect`가 올바르게 반응적으로 동작하려면 `refreshListenable`에 `Listenable`을 연결해야 합니다. `ChangeNotifier`나 Riverpod의 `Notifier`를 `Listenable`로 감싸는 헬퍼를 사용하거나, `GoRouterRefreshStream`을 활용하면 됩니다.

```dart
// StreamProvider를 refreshListenable로 연결하는 헬퍼
class GoRouterRefreshStream extends ChangeNotifier {
  GoRouterRefreshStream(Stream<dynamic> stream) {
    notifyListeners();
    _subscription = stream.listen((_) => notifyListeners());
  }
  late final StreamSubscription<dynamic> _subscription;

  @override
  void dispose() {
    _subscription.cancel();
    super.dispose();
  }
}
```

---

## 5. ShellRoute로 하단 탭 네비게이션 구현

`ShellRoute`는 여러 하위 경로가 하나의 공유 UI 껍데기(Shell) 안에서 렌더링되도록 합니다. 하단 탭 바가 사라지지 않고 탭 간 이동이 가능한 패턴을 구현할 때 사용합니다.

```dart
// shell_scaffold.dart — 탭 바를 포함한 공통 Scaffold
class ShellScaffold extends StatelessWidget {
  const ShellScaffold({super.key, required this.child, required this.location});

  final Widget child;
  final String location;

  static const _tabs = [
    (icon: Icons.home,    label: 'Home',    path: '/home'),
    (icon: Icons.search,  label: 'Search',  path: '/search'),
    (icon: Icons.person,  label: 'Profile', path: '/profile'),
  ];

  @override
  Widget build(BuildContext context) {
    final currentIndex = _tabs.indexWhere(
      (t) => location.startsWith(t.path),
    );

    return Scaffold(
      body: child,
      bottomNavigationBar: NavigationBar(
        selectedIndex: currentIndex < 0 ? 0 : currentIndex,
        destinations: _tabs
            .map((t) => NavigationDestination(icon: Icon(t.icon), label: t.label))
            .toList(),
        onDestinationSelected: (i) => context.go(_tabs[i].path),
      ),
    );
  }
}
```

```dart
// router.dart — ShellRoute 구성
final GoRouter appRouter = GoRouter(
  initialLocation: '/home',
  routes: [
    ShellRoute(
      builder: (context, state, child) => ShellScaffold(
        location: state.matchedLocation,
        child: child,
      ),
      routes: [
        GoRoute(
          path: '/home',
          builder: (_, __) => const HomeScreen(),
        ),
        GoRoute(
          path: '/search',
          builder: (_, __) => const SearchScreen(),
          routes: [
            GoRoute(
              path: 'results',
              builder: (_, state) {
                final query = state.uri.queryParameters['q'] ?? '';
                return SearchResultsScreen(query: query);
              },
            ),
          ],
        ),
        GoRoute(
          path: '/profile',
          builder: (_, __) => const ProfileScreen(),
          routes: [
            GoRoute(
              path: 'edit',
              builder: (_, __) => const EditProfileScreen(),
            ),
          ],
        ),
      ],
    ),
    // 탭 바 밖에 있는 경로 (로그인, 온보딩 등)
    GoRoute(path: '/login', builder: (_, __) => const LoginScreen()),
  ],
);
```

`ShellRoute` 하위의 `GoRoute`들은 Shell의 `child`로 렌더링됩니다. `/profile/edit`으로 이동해도 하단 탭 바가 그대로 유지됩니다.

---

## 6. StatefulShellRoute: 탭별 독립 스택 유지

GoRouter 7.0+부터는 `StatefulShellRoute`가 추가되어 각 탭이 완전히 독립된 네비게이션 스택을 유지합니다. 홈 탭에서 상세 화면으로 이동한 뒤 검색 탭으로 갔다가 다시 홈 탭으로 돌아와도 상세 화면이 살아 있습니다.

```dart
StatefulShellRoute.indexedStack(
  builder: (context, state, navigationShell) {
    return ScaffoldWithNavBar(navigationShell: navigationShell);
  },
  branches: [
    StatefulShellBranch(
      routes: [
        GoRoute(
          path: '/home',
          builder: (_, __) => const HomeScreen(),
          routes: [
            GoRoute(
              path: 'notifications',
              builder: (_, __) => const NotificationsScreen(),
            ),
          ],
        ),
      ],
    ),
    StatefulShellBranch(
      routes: [
        GoRoute(
          path: '/search',
          builder: (_, __) => const SearchScreen(),
        ),
      ],
    ),
    StatefulShellBranch(
      routes: [
        GoRoute(
          path: '/profile',
          builder: (_, __) => const ProfileScreen(),
        ),
      ],
    ),
  ],
);
```

```dart
// ScaffoldWithNavBar — navigationShell을 직접 사용
class ScaffoldWithNavBar extends StatelessWidget {
  const ScaffoldWithNavBar({super.key, required this.navigationShell});

  final StatefulNavigationShell navigationShell;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: navigationShell,
      bottomNavigationBar: NavigationBar(
        selectedIndex: navigationShell.currentIndex,
        onDestinationSelected: (index) {
          navigationShell.goBranch(
            index,
            // 같은 탭을 다시 누르면 해당 탭 스택의 루트로 이동
            initialLocation: index == navigationShell.currentIndex,
          );
        },
        destinations: const [
          NavigationDestination(icon: Icon(Icons.home),   label: 'Home'),
          NavigationDestination(icon: Icon(Icons.search), label: 'Search'),
          NavigationDestination(icon: Icon(Icons.person), label: 'Profile'),
        ],
      ),
    );
  }
}
```

`navigationShell.goBranch(index, initialLocation: true)`를 사용하면 iOS 패턴처럼 같은 탭을 탭할 때 최상위 화면으로 돌아가는 동작을 쉽게 구현할 수 있습니다.

---

## 7. 타입 안전 라우트 (Type-Safe Routes)

GoRouter는 `GoRouteData`를 활용한 코드 생성 방식의 타입 안전 라우팅도 지원합니다. 경로 파라미터를 문자열로 직접 조작하는 대신, 컴파일 타임에 오류를 잡을 수 있습니다.

```dart
// routes.dart
import 'package:go_router/go_router.dart';

part 'routes.g.dart';

@TypedGoRoute<HomeRoute>(path: '/home')
@immutable
class HomeRoute extends GoRouteData {
  const HomeRoute();

  @override
  Widget build(BuildContext context, GoRouterState state) => const HomeScreen();
}

@TypedGoRoute<ProductDetailRoute>(path: '/products/:id')
@immutable
class ProductDetailRoute extends GoRouteData {
  const ProductDetailRoute({required this.id, this.tab = 'info'});

  final String id;
  final String tab; // 쿼리 파라미터로 자동 매핑

  @override
  Widget build(BuildContext context, GoRouterState state) =>
      ProductDetailScreen(productId: id, initialTab: tab);
}
```

이동할 때는 다음처럼 사용합니다:

```dart
// 타입 안전하게 이동
const ProductDetailRoute(id: '42', tab: 'reviews').go(context);

// 또는 push
const ProductDetailRoute(id: '42').push(context);
```

`id`나 `tab` 파라미터가 변경되어도 컴파일러가 모든 사용처를 체크해 주므로 리팩터링에 안전합니다. `build_runner`로 `routes.g.dart`를 생성해야 하므로 `pubspec.yaml`에 `go_router_builder`를 `dev_dependencies`에 추가합니다.

---

## 8. 커스텀 트랜지션 애니메이션

`GoRoute`의 `pageBuilder`를 사용하면 화면 전환 애니메이션을 완전히 커스터마이즈할 수 있습니다.

```dart
GoRoute(
  path: '/modal-sheet',
  pageBuilder: (context, state) => CustomTransitionPage(
    key: state.pageKey,
    child: const ModalSheetScreen(),
    transitionDuration: const Duration(milliseconds: 400),
    transitionsBuilder: (context, animation, secondaryAnimation, child) {
      // 아래에서 위로 슬라이드하는 모달 트랜지션
      const begin = Offset(0.0, 1.0);
      const end = Offset.zero;
      const curve = Curves.easeOutCubic;
      final tween = Tween(begin: begin, end: end)
          .chain(CurveTween(curve: curve));
      return SlideTransition(
        position: animation.drive(tween),
        child: child,
      );
    },
  ),
),
```

플랫폼 기본 트랜지션을 원하면 `MaterialPage`나 `CupertinoPage`를 직접 반환하는 `pageBuilder`를 사용하면 됩니다.

---

## 9. 에러 처리

존재하지 않는 경로에 접근하거나 `redirect`에서 오류가 발생할 때 보여줄 화면을 `errorBuilder`로 지정합니다.

```dart
final GoRouter appRouter = GoRouter(
  routes: [...],
  errorBuilder: (context, state) => Scaffold(
    body: Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          const Icon(Icons.error_outline, size: 64, color: Colors.red),
          const SizedBox(height: 16),
          Text('페이지를 찾을 수 없습니다', style: Theme.of(context).textTheme.titleLarge),
          Text(state.matchedLocation, style: Theme.of(context).textTheme.bodySmall),
          const SizedBox(height: 24),
          FilledButton(
            onPressed: () => context.go('/home'),
            child: const Text('홈으로 돌아가기'),
          ),
        ],
      ),
    ),
  ),
);
```

---

## 10. 주의사항 및 실전 팁

### 10.1 `go` vs `push` 선택 기준
딥링크나 URL 공유로 열리는 화면은 반드시 `go`를 사용하세요. `push`로 쌓인 화면은 URL이 변경되지 않으므로 공유하거나 새로고침하면 최상위 경로로 이동합니다.

### 10.2 `GoRouter`를 `Provider`/`Riverpod`으로 관리하기
`GoRouter`는 `Listenable`을 구현하므로 `ChangeNotifierProvider`나 `riverpod`의 `Provider`에 담아 앱 전체에서 공유할 수 있습니다. 하지만 `createRouter` 함수 내에서 `ref.watch`를 사용하면 인증 상태 변경 시 라우터 전체가 재생성됩니다. 성능을 위해 `redirect`와 `refreshListenable`만으로 처리하고 라우터는 한 번만 생성하는 것을 권장합니다.

### 10.3 중첩 `Navigator`와 `GoRouter` 혼용 주의
`GoRouter` 내부에서 `showDialog`나 `showModalBottomSheet` 같은 Navigator 1.0 API를 사용하면 URL이 변경되지 않습니다. URL 추적이 필요한 모달이면 `GoRoute`를 `fullscreenDialog: true`로 설정하거나 `ShellRoute`와 `CustomTransitionPage`를 조합하세요.

### 10.4 `initialLocation`과 딥링크 충돌
`initialLocation`은 앱이 일반 실행될 때만 적용됩니다. 딥링크로 열리면 GoRouter가 자동으로 해당 경로를 초기 위치로 설정합니다. 그러나 `redirect`가 로그인 여부를 체크하고 있다면, 딥링크로 들어온 경로는 `state.uri.queryParameters['from']`으로 보존해 로그인 후 복귀할 수 있도록 구현하세요.

### 10.5 GoRouter 18.x 변경 사항
버전 18부터 `GoRouterState.name`과 `GoRouterState.path`가 null일 수 있는 경우가 명시적으로 문서화되었습니다. 이 값을 사용할 때는 반드시 null 체크를 추가하세요.

---

## 마치며

GoRouter는 단순한 화면 전환 도구를 넘어, URL 기반 라우팅의 복잡성을 깔끔하게 추상화한 Flutter 공식 솔루션입니다. `redirect`로 인증 가드를 선언적으로 표현하고, `StatefulShellRoute`로 탭별 독립 스택을 유지하며, 타입 안전 라우트로 리팩터링 안전성을 높이는 세 가지 패턴만 익혀도 대부분의 프로덕션 앱 요구사항을 커버할 수 있습니다. Flutter 팀이 "feature-complete" 상태로 안정성 중심 관리로 전환했다는 점도 장기적으로 도입을 고려할 긍정적 신호입니다.

---

## 참고 자료

- [go_router 패키지 (pub.dev)](https://pub.dev/packages/go_router)
- [go_router API 문서 (pub.dev)](https://pub.dev/documentation/go_router/latest/)
- [go_router CHANGELOG](https://pub.dev/packages/go_router/changelog)
