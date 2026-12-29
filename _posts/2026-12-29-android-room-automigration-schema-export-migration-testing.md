---
layout: post
title: "Android Room Database Migration 심화: AutoMigration·Schema Export·MigrationTestHelper 완전 정복"
date: 2026-12-29
categories: [android]
tags: [android, room, database, migration, automigration, kotlin, jetpack]
---

앱이 성장하면서 피할 수 없는 과제가 하나 있다. 바로 **데이터베이스 스키마 변경**이다. 새로운 기능을 추가하거나 기존 테이블 구조를 개선할 때마다, 이미 사용자 기기에 설치된 앱의 데이터를 안전하게 보존하면서 스키마를 업그레이드해야 한다. Android Jetpack의 Room은 이를 위한 체계적인 마이그레이션 시스템을 제공한다. 이 글에서는 Room 2.4+에서 도입된 `@AutoMigration`, Schema Export 설정, 그리고 `MigrationTestHelper`를 활용한 마이그레이션 테스팅까지 심층적으로 다룬다.

---

## 1. Room Migration이란, 그리고 왜 중요한가

Room은 SQLite 위에서 동작하는 ORM(Object-Relational Mapping) 라이브러리다. `@Database` 어노테이션의 `version` 프로퍼티가 증가할 때마다, Room은 기기에 저장된 기존 DB를 새 버전으로 업그레이드해야 한다는 것을 인식한다.

마이그레이션 경로가 없는 상태에서 버전이 올라가면 두 가지 결과 중 하나가 발생한다:

1. **앱 크래시**: `IllegalStateException`을 던지며 앱이 종료된다.
2. **데이터 전부 삭제**: `fallbackToDestructiveMigration()`을 설정한 경우, 사용자의 모든 로컬 데이터가 지워진다.

두 결과 모두 최악이다. 올바른 마이그레이션 전략을 세워야 하는 이유가 여기 있다.

Room의 마이그레이션은 크게 두 가지로 나뉜다:

- **자동 마이그레이션(AutoMigration)**: 컬럼/테이블 추가·삭제·이름 변경처럼 비교적 단순한 변경을 Room이 자동으로 처리.
- **수동 마이그레이션(Manual Migration)**: 테이블 분할, 데이터 변환 등 복잡한 변경은 개발자가 SQL을 직접 작성.

---

## 2. Schema Export 설정 — 모든 것의 출발점

AutoMigration과 MigrationTestHelper 모두 **스키마 JSON 파일**에 의존한다. Room은 컴파일 타임에 각 버전의 DB 스키마를 JSON으로 내보내고, 이 파일들을 비교해 마이그레이션 코드를 자동 생성하거나 테스트 시 기준 스키마로 활용한다.

### Room Gradle Plugin 사용 (권장)

`build.gradle.kts`에 Room Gradle Plugin을 적용하면 가장 간결하게 설정할 수 있다:

```kotlin
// build.gradle.kts (app 모듈)
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("com.google.devtools.ksp")
    id("androidx.room")  // Room Gradle Plugin
}

room {
    schemaDirectory("$projectDir/schemas")
}

dependencies {
    implementation("androidx.room:room-runtime:2.7.1")
    implementation("androidx.room:room-ktx:2.7.1")
    ksp("androidx.room:room-compiler:2.7.1")

    // 마이그레이션 테스팅
    androidTestImplementation("androidx.room:room-testing:2.7.1")
}
```

> **중요**: 생성된 `schemas/` 디렉토리는 반드시 Git에 커밋해야 한다. `schemas/com.example.app.AppDatabase/1.json`, `2.json` 형태로 버전별 스키마가 쌓이며, 이 파일들이 AutoMigration 생성과 마이그레이션 테스트의 근거가 된다.

---

## 3. AutoMigration 실전 구현

### 3-1. 기본 AutoMigration — 컬럼 추가

가장 흔한 시나리오다. `User` 테이블에 `profileImageUrl` 컬럼을 추가한다고 가정하자.

```kotlin
// 버전 1: 기존 엔티티
@Entity(tableName = "users")
data class User(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val name: String,
    val email: String
)

// 버전 2: profileImageUrl 컬럼 추가
@Entity(tableName = "users")
data class User(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val name: String,
    val email: String,
    val profileImageUrl: String? = null  // nullable이어야 기존 행과 호환
)

// AppDatabase.kt
@Database(
    entities = [User::class],
    version = 2,
    autoMigrations = [
        AutoMigration(from = 1, to = 2)  // Room이 ALTER TABLE을 자동 생성
    ]
)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
}
```

Room은 `schemas/1.json`과 `schemas/2.json`을 비교해 `ALTER TABLE users ADD COLUMN profileImageUrl TEXT DEFAULT NULL` SQL을 자동 생성한다. 개발자가 SQL을 직접 쓸 필요가 없다.

### 3-2. AutoMigrationSpec — 컬럼·테이블 이름 변경 및 삭제

Room이 단독으로 처리하지 못하는 모호한 변경(컬럼/테이블 이름 변경, 삭제)은 `AutoMigrationSpec`으로 힌트를 제공해야 한다.

```kotlin
// 버전 2 → 3: 컬럼 이름 변경 + 사용 중단 컬럼 삭제
@Entity(tableName = "users")
data class User(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val fullName: String,         // name → fullName으로 이름 변경
    val email: String,
    val avatarUrl: String? = null // profileImageUrl → avatarUrl로 이름 변경
    // legacyField 컬럼 삭제
)

@Database(
    entities = [User::class],
    version = 3,
    autoMigrations = [
        AutoMigration(from = 1, to = 2),
        AutoMigration(
            from = 2,
            to = 3,
            spec = AppDatabase.Migration2To3::class  // Spec 지정
        )
    ]
)
abstract class AppDatabase : RoomDatabase() {

    // AutoMigrationSpec을 내부 클래스로 정의
    @RenameColumn(tableName = "users", fromColumnName = "name", toColumnName = "fullName")
    @RenameColumn(tableName = "users", fromColumnName = "profileImageUrl", toColumnName = "avatarUrl")
    @DeleteColumn(tableName = "users", columnName = "legacyField")
    class Migration2To3 : AutoMigrationSpec {
        // onPostMigrate: 마이그레이션 완료 후 추가 작업이 필요할 때 구현
        override fun onPostMigrate(db: SupportSQLiteDatabase) {
            // 예: 마이그레이션 완료 플래그 SharedPreferences에 저장
        }
    }

    abstract fun userDao(): UserDao
}
```

`@RenameTable`, `@DeleteTable` 어노테이션도 동일한 방식으로 사용한다.

---

## 4. Manual Migration — SQL을 직접 작성해야 할 때

AutoMigration이 처리할 수 없는 복잡한 변경은 `Migration` 클래스를 직접 구현한다. 대표적인 예로 **하나의 테이블을 두 개로 분리**하는 경우다.

```kotlin
// 버전 3 → 4: users 테이블을 users + user_profiles로 분리
// 새 엔티티 UserProfile
@Entity(tableName = "user_profiles")
data class UserProfile(
    @PrimaryKey val userId: Int,
    val avatarUrl: String?,
    val bio: String?,
    val followersCount: Int = 0
)

// 버전 3의 users에서 프로필 정보를 user_profiles로 이전하는 수동 마이그레이션
val MIGRATION_3_4 = object : Migration(3, 4) {
    override fun migrate(db: SupportSQLiteDatabase) {
        // 1. 새 테이블 생성
        db.execSQL(
            """
            CREATE TABLE IF NOT EXISTS `user_profiles` (
                `userId` INTEGER NOT NULL,
                `avatarUrl` TEXT,
                `bio` TEXT,
                `followersCount` INTEGER NOT NULL DEFAULT 0,
                PRIMARY KEY(`userId`)
            )
            """.trimIndent()
        )

        // 2. 기존 데이터를 새 테이블로 복사
        db.execSQL(
            """
            INSERT INTO `user_profiles` (userId, avatarUrl, bio)
            SELECT id, avatarUrl, NULL FROM `users`
            """.trimIndent()
        )

        // 3. 기존 테이블에서 이전한 컬럼 제거 (SQLite는 DROP COLUMN 미지원 버전 대응)
        db.execSQL("CREATE TABLE users_new (id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL, fullName TEXT NOT NULL, email TEXT NOT NULL)")
        db.execSQL("INSERT INTO users_new (id, fullName, email) SELECT id, fullName, email FROM users")
        db.execSQL("DROP TABLE users")
        db.execSQL("ALTER TABLE users_new RENAME TO users")
    }
}

// RoomDatabase 빌더에 등록
@Database(
    entities = [User::class, UserProfile::class],
    version = 4,
    autoMigrations = [
        AutoMigration(from = 1, to = 2),
        AutoMigration(from = 2, to = 3, spec = AppDatabase.Migration2To3::class)
        // 3→4는 autoMigrations에 없음: 수동 마이그레이션 사용
    ]
)
abstract class AppDatabase : RoomDatabase() {
    // ...
}

// 데이터베이스 인스턴스 생성 시
val db = Room.databaseBuilder(context, AppDatabase::class.java, "app-db")
    .addMigrations(MIGRATION_3_4)  // 수동 마이그레이션 등록
    .build()
```

> **주의**: Manual Migration에서 쿼리를 쓸 때는 테이블·컬럼 이름을 상수 참조 대신 **직접 문자열로 작성**하라. 나중에 엔티티 이름이 바뀌어도 마이그레이션 로직은 그 시점의 스키마 그대로 유지되어야 하기 때문이다.

---

## 5. 마이그레이션 테스팅 — MigrationTestHelper 완전 활용

마이그레이션은 반드시 테스트해야 한다. 잘못된 마이그레이션은 프로덕션에서 사용자 데이터를 날린다.

### 5-1. 테스트 환경 설정

```kotlin
// build.gradle.kts
android {
    sourceSets {
        getByName("androidTest").assets.srcDir("$projectDir/schemas")
    }
}

dependencies {
    androidTestImplementation("androidx.room:room-testing:2.7.1")
    androidTestImplementation("androidx.test.ext:junit:1.2.1")
    androidTestImplementation("androidx.test:runner:1.6.2")
}
```

### 5-2. 단일 마이그레이션 테스트

```kotlin
@RunWith(AndroidJUnit4::class)
class DatabaseMigrationTest {

    private val TEST_DB = "migration-test"
    private val instrumentation = InstrumentationRegistry.getInstrumentation()

    @get:Rule
    val helper = MigrationTestHelper(
        instrumentation = instrumentation,
        databaseClass = AppDatabase::class.java,
        // AutoMigrationSpec이 있다면 목록에 추가
        specs = listOf(AppDatabase.Migration2To3()),
    )

    @Test
    fun migrate1To2() {
        // 1. 버전 1 DB 생성 (schemas/1.json 기준)
        helper.createDatabase(TEST_DB, 1).apply {
            // 버전 1의 스키마로만 접근 가능 (DAO 사용 불가)
            execSQL("INSERT INTO users (name, email) VALUES ('홍길동', 'hong@example.com')")
            close()
        }

        // 2. 버전 2로 마이그레이션 실행 및 스키마 검증
        // AutoMigration은 migrations 목록에 추가할 필요 없음 — Room이 자동 포함
        val db = helper.runMigrationsAndValidate(TEST_DB, 2, true)

        // 3. 데이터 보존 여부 확인
        db.query("SELECT profileImageUrl FROM users WHERE name = '홍길동'").use { cursor ->
            assertTrue(cursor.moveToFirst())
            // 새 컬럼은 DEFAULT NULL이므로 null이어야 함
            assertTrue(cursor.isNull(0))
        }

        db.close()
    }

    @Test
    fun migrate3To4_manualMigration() {
        helper.createDatabase(TEST_DB, 3).apply {
            execSQL("INSERT INTO users (fullName, email, avatarUrl) VALUES ('김철수', 'kim@example.com', 'https://example.com/avatar.png')")
            close()
        }

        // 수동 마이그레이션은 명시적으로 전달
        val db = helper.runMigrationsAndValidate(TEST_DB, 4, true, MIGRATION_3_4)

        // user_profiles 테이블로 데이터가 이전됐는지 확인
        db.query("SELECT avatarUrl FROM user_profiles").use { cursor ->
            assertTrue("user_profiles에 데이터가 없음", cursor.moveToFirst())
            assertEquals("https://example.com/avatar.png", cursor.getString(0))
        }

        db.close()
    }

    @Test
    fun migrateAll() {
        // 가장 오래된 버전부터 최신 버전까지 전체 마이그레이션 검증
        helper.createDatabase(TEST_DB, 1).close()

        val db = Room.databaseBuilder(
            instrumentation.targetContext,
            AppDatabase::class.java,
            TEST_DB
        )
            .addMigrations(MIGRATION_3_4)
            .build()

        // 데이터베이스를 열기만 해도 Room이 스키마를 검증한다
        db.openHelper.writableDatabase
        db.close()
    }
}
```

---

## 6. 주의사항과 실전 팁

### fallbackToDestructiveMigration은 개발 환경에서만

```kotlin
val db = Room.databaseBuilder(context, AppDatabase::class.java, "app-db")
    .apply {
        if (BuildConfig.DEBUG) {
            fallbackToDestructiveMigration()  // 개발 중에만 허용
        } else {
            addMigrations(MIGRATION_3_4)      // 프로덕션은 반드시 마이그레이션
        }
    }
    .build()
```

### AutoMigration 주의사항

- `exportSchema = false`이면 AutoMigration 컴파일 오류 발생. 반드시 `true`(기본값)여야 한다.
- 같은 버전 범위에 AutoMigration과 Manual Migration 모두 정의되면 **Manual Migration이 우선** 적용된다.
- Kotlin에서 같은 타입의 어노테이션을 여러 개 쓸 때는 `@RenameColumn.Entries(...)`로 묶어야 한다.

### 멀티 버전 점프 지원

사용자가 여러 버전을 건너뛰어 업데이트한 경우(예: v1 → v4), Room은 `1→2`, `2→3`, `3→4` 마이그레이션을 순차적으로 실행한다. 각 버전 간 마이그레이션이 모두 정의되어 있어야 한다. `fallbackToDestructiveMigrationFrom(2)` 처럼 특정 구버전에서만 소거를 허용하는 방법도 있다.

### 스키마 JSON 파일 관리

- `schemas/` 디렉토리는 `.gitignore`에 절대 추가하지 말 것.
- 각 버전 JSON 파일은 한 번 커밋된 후 절대 수정하면 안 된다. 이미 출시된 버전의 스키마는 불변이다.

---

## 참고 자료

- [Migrate your Room database — Android Developers](https://developer.android.com/training/data-storage/room/migrating-db-versions)
- [MigrationTestHelper API Reference](https://developer.android.com/reference/kotlin/androidx/room/testing/MigrationTestHelper)
