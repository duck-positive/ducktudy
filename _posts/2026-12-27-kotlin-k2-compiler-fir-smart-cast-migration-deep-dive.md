---
layout: post
title: "Kotlin K2 컴파일러 심화: FIR 아키텍처·스마트 캐스트 개선·마이그레이션 완전 정복"
date: 2026-12-27
categories: [android, flutter]
tags: [kotlin, k2, compiler, smart-cast, fir, gradle, android, kmp]
---

## Kotlin K2 컴파일러란 무엇인가

Kotlin K2 컴파일러는 2024년 5월 Kotlin 2.0.0 릴리스와 함께 Stable 상태로 출시된, JetBrains가 수년에 걸쳐 처음부터 새로 작성한 Kotlin 프론트엔드 컴파일러입니다. Kotlin 2.0.0 이후 모든 버전에서 K2가 기본값이며, JVM·Native·Wasm·JS 모든 플랫폼에서 Stable 상태입니다.

기존 컴파일러(흔히 'K1'이라 불림)는 Kotlin 초기부터 함께 성장해 온 코드베이스로, 각 플랫폼(JVM, JS, Native)이 독립적인 프론트엔드 로직을 갖고 있었습니다. 이 구조는 플랫폼 간 코드 중복, 일관성 없는 타입 추론 동작, 그리고 새 언어 기능을 추가할 때마다 여러 곳을 고쳐야 하는 유지보수 부담을 낳았습니다.

K2의 핵심은 **FIR(Frontend Intermediate Representation)**이라는 새로운 중간 표현입니다. FIR은 모든 플랫폼이 공유하는 단일 의미론적 데이터 구조로, 훨씬 더 풍부한 타입 정보와 호출 해결(call resolution) 정보를 담고 있습니다. 덕분에 타입 추론, 스마트 캐스트, 오버로드 해결이 더 정확하고 일관되게 동작합니다.

---

## 왜 K2 컴파일러가 필요한가

### 1. 컴파일 속도의 획기적 개선

JetBrains가 실제 오픈소스 프로젝트를 대상으로 측정한 성능 개선 수치는 놀랍습니다.

- **Anki-Android**: 클린 빌드 57.7초 → 29.7초 (약 48% 단축)
- **Gradle 플러그인 프로젝트**: 최대 **94%** 빠른 클린 빌드
- **IntelliJ IDEA 자체 코드베이스**: 약 37% 개선

이는 단순한 최적화가 아니라 아키텍처 재설계에서 비롯된 구조적 개선입니다. FIR은 한 번의 패스로 더 많은 의미론적 분석을 수행하기 때문에 중복 계산이 대폭 줄어듭니다.

### 2. IDE 분석 성능 향상

IntelliJ IDEA와 Android Studio는 코드 완성, 오류 하이라이팅, 리팩터링 등 IDE 기능을 위해 컴파일러 프론트엔드를 직접 사용합니다. K2 모드를 활성화하면 IDE 분석도 FIR 기반으로 동작하여 대규모 프로젝트에서 훨씬 빠른 응답성을 경험할 수 있습니다.

Android Studio에서 K2 모드 활성화:
> **Settings → Languages & Frameworks → Kotlin → Enable K2 mode**

### 3. 미래 언어 기능을 위한 토대

K1 컴파일러에서는 새 언어 기능을 추가할 때마다 각 플랫폼의 프론트엔드를 별도로 수정해야 했습니다. K2의 통합 FIR 아키텍처 덕분에 JetBrains는 한 곳에서 언어 기능을 구현하면 모든 플랫폼에 적용할 수 있습니다. Kotlin 2.1의 `when` 가드 조건(guard conditions), Kotlin 2.2의 멀티 달러 인터폴레이션 등이 대표적인 예입니다.

---

## 실제 구현 예제

### 예제 1: K2의 스마트 캐스트 개선 — 더 많은 상황에서 자동 추론

K2 컴파일러에서 가장 체감하기 쉬운 변화는 스마트 캐스트(Smart Cast)의 적용 범위 확대입니다. K1에서 컴파일 오류가 나던 여러 패턴이 K2에서는 정상적으로 동작합니다.

```kotlin
// ── 패턴 1: 조건 블록 외부에서 선언한 변수를 활용한 스마트 캐스트 ──
class Cat {
    fun purr() = println("Purr purr")
}

fun petAnimal(animal: Any) {
    val isCat = animal is Cat   // 별도 변수에 타입 체크 결과 저장
    if (isCat) {
        animal.purr()           // K1: 컴파일 오류 / K2: 정상 동작
    }
}

// ── 패턴 2: || 연산자와 공통 상위 타입으로의 스마트 캐스트 ──
interface Status { fun signal() }
class Postponed : Status { override fun signal() = println("postponed") }
class Declined  : Status { override fun signal() = println("declined") }
class Processed : Status { override fun signal() = println("processed") }

fun signalCheck(status: Any) {
    if (status is Postponed || status is Declined) {
        // K1: Any로 추론 → signal() 호출 불가
        // K2: 공통 상위 타입 Status로 스마트 캐스트 → signal() 호출 가능
        status.signal()
    }
}

// ── 패턴 3: 함수 타입 프로퍼티 null 체크 후 호출 ──
class Holder(val provider: (() -> Unit)?) {
    fun process() {
        if (provider != null) {
            provider()  // K1: 컴파일 오류("Smart cast to '() -> Unit' is impossible")
                        // K2: 정상 동작
        }
    }
}

// ── 패턴 4: try-catch 블록 내 스마트 캐스트 ──
fun parseNumber(input: String): Int? {
    val result = input.toIntOrNull()
    return try {
        checkNotNull(result) { "null input" }
        result + 1  // K2: result가 non-null임을 추론
    } catch (e: IllegalStateException) {
        null
    }
}
```

**핵심 포인트**: K2는 FIR의 풍부한 데이터 플로우 분석 덕분에 변수의 타입이 변경될 수 없다고 확신할 수 있는 더 많은 상황을 인식합니다. K1에서 습관적으로 추가했던 `as Cat` 같은 명시적 캐스트나 `let { }` 체인을 K2에서는 제거할 수 있는 경우가 많습니다.

---

### 예제 2: Gradle 설정, compilerOptions DSL, Build Reports

Kotlin 2.0에서는 `kotlinOptions` DSL이 deprecated되었고, 더 타입 안전한 `compilerOptions` DSL을 사용해야 합니다. 또한 K2 컴파일러의 성능 개선을 직접 측정하고 싶다면 빌드 리포트를 활성화하세요.

```kotlin
// build.gradle.kts (Android 앱 모듈)
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)      // Kotlin 2.0부터 별도 플러그인 필요
}

android {
    compileSdk = 36
    defaultConfig {
        minSdk = 26
        targetSdk = 36
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
}

kotlin {
    // kotlinOptions { } 대신 compilerOptions { } 사용 (Kotlin 2.0+)
    compilerOptions {
        jvmTarget.set(JvmTarget.JVM_17)
        allWarningsAsErrors.set(false)
        freeCompilerArgs.addAll(
            "-opt-in=kotlin.RequiresOptIn",
            "-Xconsistent-data-class-copy-visibility"  // Kotlin 2.0 새 플래그
        )
    }
}

dependencies {
    implementation(libs.androidx.core.ktx)
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.compose.ui)
    implementation(libs.androidx.compose.material3)
}
```

```properties
# gradle.properties — 빌드 리포트 및 K2 관련 설정

# 빌드 리포트를 파일로 출력 (컴파일 성능 측정용)
kotlin.build.report.output=file

# 빌드 스캔에도 리포트 추가 (Gradle Enterprise 사용 시)
# kotlin.build.report.output=file,build_scan

# K2 사용 여부 확인을 위한 메타데이터
kotlin.build.report.include_compiler_arguments=true

# 증분 컴파일 최적화 (K2와 함께 사용하면 효과적)
kotlin.incremental=true
kotlin.incremental.usePreciseJavaTracking=true

# Compose 컴파일러 — Kotlin 2.0부터 별도 버전 관리
# compose.kotlinCompilerExtensionVersion 불필요 (플러그인이 자동 처리)
```

빌드 리포트 파일은 `build/reports/kotlin-build/` 디렉터리에 생성됩니다. 각 모듈의 컴파일 시간, 증분/비증분 컴파일 여부, 사용된 컴파일러 버전 등을 상세히 확인할 수 있습니다.

---

## 주의사항 및 마이그레이션 팁

### 1. 주요 동작 변경 사항 (Breaking Changes)

K2로 전환할 때 기존 코드가 컴파일되지 않거나 동작이 달라질 수 있는 주요 케이스들입니다.

**열린 프로퍼티(open val)의 필드 초기화 강제화**
```kotlin
// K1에서는 허용됐지만 K2에서는 컴파일 오류
abstract class Base {
    open val x: Int   // 에러: 초기화 필요
}

// 수정 방법 1: 즉시 초기화
abstract class Base {
    open val x: Int = 0
}

// 수정 방법 2: abstract로 변경
abstract class Base {
    abstract val x: Int
}
```

**스타 프로젝션(Star Projection) 수신자에서의 합성 세터 금지**
```kotlin
// K2에서는 컴파일 오류
fun updateContainer(container: Container<*>) {
    container.foo = "value"  // 에러: 합성 세터를 star projection에서 사용 불가
}
```

**Kotlin/Multiplatform: 공통 코드에서 플랫폼 전용 오버로드 접근 불가**

K2에서는 공통 소스셋의 코드가 플랫폼 소스셋의 선언을 볼 수 없습니다. 공통 코드에서 `foo(42)` 를 호출하면, JVM에 `foo(x: Int)` 오버로드가 있더라도 공통의 `foo(x: Any)` 가 선택됩니다.

### 2. 커스텀 컴파일러 플러그인 대응

K1의 프론트엔드 확장 포인트(Extension Points)를 사용하는 커스텀 플러그인은 FIR Plugin API로 재작성이 필요합니다. 반면 백엔드(IR)만 사용하는 플러그인은 일반 API 호환성 체크만 하면 됩니다.

JetBrains가 공식 지원하는 플러그인은 모두 K2 호환 상태입니다:
- `kapt`, `ksp`, `ksp2`
- `kotlin-serialization`, `kotlin-parcelize`
- `compose-compiler` (별도 Gradle 플러그인으로 분리됨)
- `all-open`, `no-arg`, `power-assert`

### 3. 단계적 마이그레이션 전략

대규모 멀티 모듈 프로젝트라면 다음 순서로 접근하세요.

1. **Kotlin 버전을 2.0.x 이상으로 올린다** — K2가 자동으로 활성화됩니다.
2. **빌드 리포트를 활성화**하고 클린 빌드 시간을 기록합니다.
3. **컴파일 경고/오류를 모두 수정**합니다. K1에서 경고였던 것이 K2에서 오류로 승격된 케이스를 찾아 수정하세요.
4. **테스트를 모두 실행**해 런타임 동작 변화가 없는지 확인합니다.
5. **빌드 리포트를 다시 측정**해 성능 개선을 확인합니다.

### 4. IDE K2 모드 주의사항

Android Studio Meerkat(2024.3) 이상에서 K2 모드를 활성화할 수 있습니다. K2 모드는 IDE 분석에만 영향을 주며, Gradle 빌드는 항상 K2를 사용합니다(Kotlin 2.0+). IDE에서 K2 모드를 꺼도 빌드에는 영향을 주지 않습니다.

### 5. KSP vs KAPT

K2 환경에서는 가능하면 KAPT 대신 KSP 또는 KSP2로 마이그레이션하세요. KAPT는 여전히 동작하지만 K2 최적화의 혜택을 충분히 받지 못합니다. KSP2는 K2의 FIR API를 직접 사용하므로 더 빠르고 정확합니다.

```kotlin
// build.gradle.kts
plugins {
    id("com.google.devtools.ksp") version "2.1.0-1.0.29"  // KSP2 (Kotlin 2.1 대응)
}

dependencies {
    ksp(libs.hilt.android.compiler)  // kapt() 대신 ksp() 사용
    ksp(libs.room.compiler)
}
```

---

## 정리

Kotlin K2 컴파일러는 단순한 성능 개선이 아니라 Kotlin 생태계 전체를 위한 아키텍처 혁신입니다. FIR 기반의 통합 프론트엔드는 더 정확한 타입 추론과 스마트 캐스트를 제공하고, 미래의 언어 기능을 더 빠르게 출시할 수 있는 토대가 됩니다. Android 프로젝트라면 Kotlin 2.0 이상으로 업그레이드하고 `compilerOptions` DSL로 전환하는 것이 현재 시점에서 최선의 선택입니다.

## 참고 자료
- [Kotlin K2 Compiler Migration Guide](https://kotlinlang.org/docs/k2-compiler-migration-guide.html)
- [What's New in Kotlin 2.0.0](https://kotlinlang.org/docs/whatsnew20.html)
