---
layout: post
title: "Android Room FTS 심화: @Fts4·MATCH 쿼리·External Content로 오프라인 전문 검색 엔진 구현하기"
date: 2026-12-19
categories: [android]
tags: [android, room, fts, sqlite, fts4, full-text-search, kotlin, jetpack]
---

앱 내 검색 기능을 구현할 때 가장 먼저 떠올리는 방법은 `LIKE '%keyword%'` 쿼리입니다. 하지만 데이터가 수천~수만 건을 넘어가면 이 방법은 치명적인 성능 문제를 유발합니다. `LIKE` 쿼리는 인덱스를 활용하지 못하고 테이블 전체를 순차 탐색(Full Table Scan)하기 때문입니다. 이 문제를 근본적으로 해결하는 기술이 바로 **SQLite Full-Text Search(FTS)** 이며, Jetpack Room은 `@Fts4` 어노테이션을 통해 이를 간편하게 활용할 수 있도록 지원합니다.

이 글에서는 Room FTS의 내부 동작 원리부터 `@Fts4` 어노테이션 설정, MATCH 쿼리 작성, External Content 모드를 활용한 저장 공간 최적화, 그리고 한국어 검색 처리 주의사항까지 실전 중심으로 완전히 정복합니다.

---

## FTS가 왜 필요한가

### LIKE 쿼리의 한계

```kotlin
// 느린 방식 — 인덱스 무시, 전체 테이블 스캔
@Query("SELECT * FROM articles WHERE title LIKE '%:keyword%' OR body LIKE '%:keyword%'")
fun searchSlow(keyword: String): List<Article>
```

위 쿼리는 `articles` 테이블의 모든 행을 하나씩 읽어 문자열을 비교합니다. 10만 건의 데이터라면 초당 수십만 번의 비교 연산이 메인 스레드 근처에서 발생하고, 사용자는 버벅거리는 검색 결과를 경험하게 됩니다.

### FTS 가상 테이블의 원리

SQLite FTS는 내부적으로 **역색인(Inverted Index)** 을 유지합니다. 역색인이란 "어떤 단어가 어느 행(rowid)에 존재하는가"를 미리 기록한 별도의 자료구조입니다. 예를 들어 본문에 "코루틴"이라는 단어가 행 3, 7, 15에 존재한다면, `코루틴 → {3, 7, 15}` 형태로 색인됩니다. 검색 시에는 이 역색인을 직접 조회하므로 O(1)에 가까운 속도로 결과를 반환합니다.

FTS3/FTS4는 SQLite의 가상 테이블(Virtual Table) 모듈로 제공되며, Room 2.1.0부터 `@Fts4` 어노테이션으로 간편하게 연동할 수 있습니다.

---

## @Fts4 엔티티 정의

### 기본 구조

```kotlin
@Entity
@Fts4
data class ArticleFts(
    @PrimaryKey
    @ColumnInfo(name = "rowid")
    val rowId: Int = 0,

    val title: String,
    val body: String,
    val author: String
)
```

**핵심 제약 사항:**

- FTS 엔티티의 모든 컬럼은 `TEXT` 어피니티를 가집니다(`rowid` 제외).
- Primary Key는 반드시 이름이 `rowid`이고 `INTEGER` 어피니티여야 합니다.
- `rowid` 필드는 선택 사항이며, 쿼리에서는 사용할 수 있습니다.

### 토크나이저 선택

FTS 테이블에서 단어를 어떻게 분리할지는 **토크나이저(Tokenizer)** 가 결정합니다.

```kotlin
@Entity
@Fts4(
    tokenizer = FtsOptions.TOKENIZER_UNICODE61,
    tokenizerArgs = ["remove_diacritics=0"]
)
data class ArticleFts(
    @PrimaryKey @ColumnInfo(name = "rowid") val rowId: Int = 0,
    val title: String,
    val body: String
)
```

| 토크나이저 | 설명 |
|---|---|
| `TOKENIZER_SIMPLE` (기본) | 영문 소문자로 변환 후 비알파벳 문자 기준으로 분리 |
| `TOKENIZER_PORTER` | Porter Stemming으로 영단어 어간 추출 (search, searches → search) |
| `TOKENIZER_UNICODE61` | 유니코드 6.1 기준 단어 분리, 발음 구별 기호 처리 가능 |

> **한국어 주의:** 기본 토크나이저는 한국어를 단어 단위로 분리하지 못합니다. 한국어 검색 품질을 높이려면 커스텀 토크나이저 연동이나 N-gram 기반 색인이 필요합니다(후반부에서 다룹니다).

---

## DAO 작성: MATCH 쿼리

### 기본 MATCH 검색

```kotlin
@Dao
interface ArticleDao {

    @Insert
    suspend fun insert(article: ArticleFts)

    @Insert
    suspend fun insertAll(articles: List<ArticleFts>)

    // FTS MATCH 쿼리 — 대소문자 구분 없이 동작
    @Query("SELECT * FROM articlefts WHERE articlefts MATCH :query")
    fun search(query: String): Flow<List<ArticleFts>>

    // 특정 컬럼만 검색
    @Query("SELECT * FROM articlefts WHERE title MATCH :query")
    fun searchByTitle(query: String): Flow<List<ArticleFts>>

    // rowid로 단일 행 조회
    @Query("SELECT * FROM articlefts WHERE rowid = :id")
    suspend fun getById(id: Int): ArticleFts?
}
```

### 프리픽스 검색과 특수문자 처리

사용자 입력을 그대로 MATCH 쿼리에 넣으면 `SQLiteException`이 발생할 수 있습니다. `"`, `*`, `(`, `)` 등의 FTS 연산자가 쿼리로 해석되기 때문입니다.

```kotlin
// Repository 계층에서 안전하게 처리
class ArticleRepository(private val dao: ArticleDao) {

    fun search(rawQuery: String): Flow<List<ArticleFts>> {
        val sanitized = sanitizeFtsQuery(rawQuery)
        return if (sanitized.isBlank()) {
            flowOf(emptyList())
        } else {
            dao.search("$sanitized*")  // 프리픽스 검색: "코루틴*" → 코루틴, 코루틴즈 등
        }
    }

    private fun sanitizeFtsQuery(query: String): String {
        // FTS 연산자 및 특수문자를 이스케이프
        return query
            .replace("\"", "\"\"")  // 큰따옴표 이스케이프
            .replace("*", "")
            .replace("(", "")
            .replace(")", "")
            .trim()
    }
}
```

**MATCH 쿼리 문법 핵심:**

```sql
-- 단일 단어
SELECT * FROM articlefts WHERE articlefts MATCH 'kotlin';

-- 프리픽스 검색 (자동완성에 유용)
SELECT * FROM articlefts WHERE articlefts MATCH 'kotlin*';

-- AND 검색 (두 단어 모두 포함)
SELECT * FROM articlefts WHERE articlefts MATCH 'kotlin coroutine';

-- OR 검색
SELECT * FROM articlefts WHERE articlefts MATCH 'kotlin OR java';

-- 특정 컬럼 지정
SELECT * FROM articlefts WHERE articlefts MATCH 'title:kotlin';
```

---

## External Content 모드: 저장 공간 최적화

### 문제: FTS 테이블은 데이터를 중복 저장한다

기본 FTS4 테이블은 원본 텍스트를 내부에 복사해 저장합니다. 즉, 같은 데이터가 일반 테이블과 FTS 테이블 양쪽에 존재하게 되어 저장 공간이 2배로 늘어납니다.

### External Content 모드

`contentEntity` 옵션을 사용하면 FTS 테이블이 역색인만 저장하고, 실제 텍스트는 원본 엔티티 테이블을 참조합니다.

```kotlin
// 1. 원본 데이터 엔티티
@Entity(tableName = "articles")
data class Article(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val title: String,
    val body: String,
    val author: String,
    val publishedAt: Long = System.currentTimeMillis()
)

// 2. FTS 테이블 — 역색인만 저장, 텍스트는 articles 테이블 참조
@Entity(tableName = "articles_fts")
@Fts4(contentEntity = Article::class)
data class ArticleFts(
    @PrimaryKey @ColumnInfo(name = "rowid") val rowId: Int = 0,
    val title: String,
    val body: String,
    val author: String
)
```

Room은 이 선언을 보고 자동으로 `articles` 테이블에 대한 INSERT/UPDATE/DELETE 트리거를 생성하여 `articles_fts` 테이블의 역색인을 동기화합니다.

```kotlin
@Dao
interface ArticleDao {

    // 원본 테이블에만 쓰기 — FTS는 트리거가 자동 갱신
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertArticle(article: Article): Long

    @Update
    suspend fun updateArticle(article: Article)

    @Delete
    suspend fun deleteArticle(article: Article)

    // 검색은 FTS 테이블로, 결과는 원본 Article로 반환
    @Query("""
        SELECT articles.* FROM articles
        INNER JOIN articles_fts ON articles.id = articles_fts.rowid
        WHERE articles_fts MATCH :query
        ORDER BY articles.publishedAt DESC
    """)
    fun searchArticles(query: String): Flow<List<Article>>
}
```

> **주의:** External Content 모드에서는 FTS 테이블에 직접 쓰기 작업을 하면 안 됩니다. 모든 쓰기는 반드시 `articles` 원본 테이블을 통해야 하며, Room이 생성한 트리거가 FTS를 자동으로 갱신합니다.

---

## prefix 옵션: 자동완성 최적화

사용자가 타이핑할 때마다 프리픽스 검색이 호출된다면, `prefix` 옵션으로 미리 여러 길이의 프리픽스를 색인해 성능을 높일 수 있습니다.

```kotlin
@Entity(tableName = "articles_fts")
@Fts4(
    contentEntity = Article::class,
    tokenizer = FtsOptions.TOKENIZER_UNICODE61,
    prefix = [2, 3, 4]  // 2~4글자 프리픽스를 미리 색인
)
data class ArticleFts(
    @PrimaryKey @ColumnInfo(name = "rowid") val rowId: Int = 0,
    val title: String,
    val body: String,
    val author: String
)
```

`prefix = [2, 3, 4]`를 설정하면 "ko", "kot", "kotl" 각각에 대한 역색인이 추가로 생성됩니다. 프리픽스 검색(`kotlin*`) 속도가 대폭 향상되는 대신 색인 크기가 늘어납니다.

---

## ViewModel과 SearchView 연동

```kotlin
@HiltViewModel
class ArticleSearchViewModel @Inject constructor(
    private val repository: ArticleRepository
) : ViewModel() {

    private val _searchQuery = MutableStateFlow("")

    val searchResults: StateFlow<List<Article>> = _searchQuery
        .debounce(300L)              // 타이핑 중 과도한 쿼리 방지
        .distinctUntilChanged()
        .flatMapLatest { query ->
            if (query.length < 2) {
                flowOf(emptyList())  // 2글자 미만은 검색 안 함
            } else {
                repository.search(query)
            }
        }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = emptyList()
        )

    fun onQueryChanged(query: String) {
        _searchQuery.value = query
    }
}
```

Compose UI와 연동:

```kotlin
@Composable
fun ArticleSearchScreen(viewModel: ArticleSearchViewModel = hiltViewModel()) {
    val results by viewModel.searchResults.collectAsStateWithLifecycle()
    var query by remember { mutableStateOf("") }

    Column {
        TextField(
            value = query,
            onValueChange = { newQuery ->
                query = newQuery
                viewModel.onQueryChanged(newQuery)
            },
            placeholder = { Text("검색어 입력...") },
            leadingIcon = { Icon(Icons.Default.Search, contentDescription = null) },
            modifier = Modifier.fillMaxWidth()
        )

        LazyColumn {
            items(results) { article ->
                ArticleItem(article = article)
            }
        }
    }
}
```

---

## 한국어 검색 처리 주의사항

FTS의 기본 토크나이저는 한국어를 올바르게 처리하지 못합니다. "코루틴"을 검색할 때 "코루틴즈"는 찾지 못하고, 형태소 변화("검색하다" → "검색")도 인식하지 못합니다.

### 접근 방법 1: N-gram 색인

한국어를 N개씩 겹쳐 잘라 색인하는 방법입니다. 구현이 단순하지만 색인 크기가 커집니다.

```kotlin
// 2-gram으로 텍스트를 미리 변환해 저장
fun String.toNgram(n: Int = 2): String {
    if (this.length < n) return this
    return (0..this.length - n)
        .joinToString(" ") { i -> this.substring(i, i + n) }
}

// 색인 시: "코루틴" → "코루 루틴"
// 검색 시: "코루" → MATCH '코루*'
```

### 접근 방법 2: 검색어 전처리 + 띄어쓰기 기반

사전 처리 없이 사용할 경우, 검색어를 음절 단위로 분리해 AND 조건으로 연결하면 의미 있는 검색이 가능합니다.

```kotlin
fun buildKoreanFtsQuery(keyword: String): String {
    return keyword
        .filter { it.isLetter() }
        .chunked(2)                     // 2음절씩 분리
        .joinToString(" ") { "$it*" }   // "코루* 루틴*"
}
```

---

## 주의사항 및 팁 정리

**1. FTS 테이블에 직접 @Insert하지 마세요.**  
External Content 모드에서는 원본 테이블에만 쓰기를 해야 합니다. FTS에 직접 삽입하면 트리거와 충돌해 데이터 불일치가 발생합니다.

**2. MATCH 쿼리는 최소 2글자 이상 입력 받으세요.**  
한 글자 단위 검색은 역색인 조회 비용이 크고 결과가 너무 많습니다.

**3. 특수문자를 반드시 이스케이프하세요.**  
사용자 입력을 그대로 MATCH에 전달하면 `SQLiteException`이 발생합니다. `"`, `*`, `(`, `)` 등을 미리 처리하세요.

**4. 마이그레이션 시 FTS 테이블도 처리하세요.**  
Room은 마이그레이션 실행 전 FTS 트리거를 제거하고, 완료 후 재생성합니다. 마이그레이션 중 쓰기 작업이 있다면 FTS와 원본 테이블 양쪽 모두 업데이트해야 합니다.

**5. FTS4 vs FTS5**  
Room 2.x에서는 `@Fts4`를 사용하고, Room 3.0 이상(androidx.room3)에서는 `@Fts5`도 지원합니다. FTS5는 더 나은 성능과 풍부한 기능을 제공하지만, BundledSQLiteDriver가 필요합니다. 플랫폼 기본 SQLite에서는 `@Fts4`가 더 안정적입니다.

---

## 전체 구조 요약

```
[사용자 입력] → ViewModel(debounce) → Repository(sanitize)
    → DAO(@Query MATCH) → SQLite FTS4 가상 테이블(역색인)
    → INNER JOIN articles → Flow<List<Article>>
    → Compose UI
```

Room FTS를 적용하면 `LIKE` 대비 **수십 배 이상의 검색 성능** 향상을 체감할 수 있습니다. 특히 오프라인 우선 앱이나 대용량 로컬 데이터를 다루는 앱이라면 반드시 도입을 검토해야 하는 기술입니다.

---

## 참고 자료

- [Room @Fts4 공식 레퍼런스](https://developer.android.com/reference/kotlin/androidx/room/Fts4)
- [Room 개요 — Android Developers](https://developer.android.com/training/data-storage/room)
- [Android 앱 내 검색 가이드](https://developer.android.com/training/search/search)
