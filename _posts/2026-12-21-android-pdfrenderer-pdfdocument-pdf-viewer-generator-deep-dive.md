---
layout: post
title: "Android PdfRenderer & PdfDocument 심화: 네이티브 API로 PDF 뷰어와 PDF 생성기 완전 구현하기"
date: 2026-12-21
categories: [android]
tags: [android, pdf, pdfrenderer, pdfdocument, kotlin, jetpack, androidx-pdf]
---

PDF(Portable Document Format)는 플랫폼에 독립적으로 문서를 표현하는 표준 형식입니다. Android는 API 19(KitKat)부터 `PdfDocument`를 통한 PDF 생성을, API 21(Lollipop)부터 `PdfRenderer`를 통한 PDF 렌더링을 네이티브 API로 제공합니다. 그럼에도 많은 프로젝트가 여전히 무거운 서드파티 라이브러리에 의존하고 있습니다. 이 글에서는 Android 네이티브 PDF API의 전체 구조를 심층 분석하고, 실전에서 바로 사용할 수 있는 완성도 높은 구현 예제를 소개합니다.

## 개념 설명

### 주요 클래스 구조

**PdfRenderer (android.graphics.pdf, API 21+)**

기존 PDF 파일을 비트맵으로 렌더링하는 클래스입니다. `ParcelFileDescriptor`(seekable 파일 디스크립터)를 입력으로 받으며, `openPage(int index)`로 개별 페이지에 접근합니다. `PdfRenderer.Page.render()` 메서드가 Bitmap에 PDF 콘텐츠를 그립니다. Android 15(API 35)부터는 `LoadParams`로 비밀번호 보호 PDF를 열거나 `write()` 메서드로 수정된 PDF를 저장할 수 있습니다.

**PdfDocument (android.graphics.pdf, API 19+)**

프로그래밍 방식으로 처음부터 PDF를 생성하는 클래스입니다. `startPage(PageInfo)`로 페이지를 시작하고, 반환된 `PdfDocument.Page`에서 `Canvas`를 얻어 그림을 그린 뒤, `finishPage()`로 페이지를 완성합니다. 최종적으로 `writeTo(OutputStream)`으로 파일에 저장합니다.

**androidx.pdf (Jetpack PDF 라이브러리, minSdk 28+)**

2026년 8월 26일 `1.0.0-beta01`이 출시된 새로운 Jetpack 라이브러리입니다. `PdfViewerFragment`와 `PdfViewer` Composable로 선언적 PDF 뷰어를 구현할 수 있으며, 텍스트 선택·검색·주석·폼 작성 기능을 내장합니다. `EditablePdfViewerFragment`를 사용하면 주석 추가, 폼 편집, 저장까지 지원합니다.

---

## 왜 필요한가

기존에는 PDF를 다루려면 MuPDF, iTextG, PdfiumAndroid 등 무거운 서드파티 라이브러리를 사용하거나, PDF를 이미지로 변환해 표시해야 했습니다. 이는 다음과 같은 문제를 야기했습니다.

- **앱 크기 증가**: MuPDF는 10~15MB 이상의 네이티브 라이브러리를 추가합니다.
- **라이선스 문제**: 일부 라이브러리는 상용 사용 시 라이선스 비용이 발생합니다.
- **보안 취약점**: 서드파티 라이브러리의 취약점을 직접 패치해야 합니다.
- **유지보수 부담**: 라이브러리 업데이트와 API 변경을 직접 추적해야 합니다.

**네이티브 API 사용의 장점:**

| 항목 | 네이티브 API | 서드파티 라이브러리 |
|------|------------|-----------------|
| 앱 크기 | 추가 없음 | 5~15MB 증가 |
| 라이선스 | 무료 | 유료/LGPL |
| 보안 패치 | 자동 (OS 업데이트) | 수동 대응 필요 |
| Android 통합 | 완벽 | 제한적 |

**실제 활용 시나리오:**
- 계약서·보고서·전자책 뷰어 앱
- 청구서·영수증·명세서 PDF 생성
- 기업 내부 문서 관리 시스템
- 전자서명 솔루션

---

## 실제 구현 예제

### 예제 1: PdfRenderer를 활용한 커스텀 PDF 뷰어 (ViewPager2 + Coroutines)

단순히 단일 페이지를 보여주는 것에서 나아가, ViewPager2로 페이지를 스와이프하고 코루틴으로 비동기 렌더링을 수행하는 완성도 높은 뷰어를 구현합니다.

```kotlin
// PdfPageRenderer.kt - 렌더링 로직을 별도 클래스로 분리
class PdfPageRenderer(private val file: File) : AutoCloseable {

    private val fileDescriptor = ParcelFileDescriptor.open(
        file, ParcelFileDescriptor.MODE_READ_ONLY
    )
    private val renderer = PdfRenderer(fileDescriptor)

    val pageCount: Int get() = renderer.pageCount

    suspend fun renderPage(
        pageIndex: Int,
        targetWidth: Int
    ): Bitmap = withContext(Dispatchers.IO) {
        renderer.openPage(pageIndex).use { page ->
            // 가로 크기 기준으로 비율에 맞게 높이 계산
            val scale = targetWidth.toFloat() / page.width
            val targetHeight = (page.height * scale).toInt()

            Bitmap.createBitmap(
                targetWidth,
                targetHeight,
                Bitmap.Config.ARGB_8888
            ).also { bitmap ->
                bitmap.eraseColor(Color.WHITE)
                val matrix = Matrix().apply {
                    setScale(scale, scale)
                }
                page.render(
                    bitmap,
                    null,
                    matrix,
                    PdfRenderer.Page.RENDER_MODE_FOR_DISPLAY
                )
            }
        }
    }

    override fun close() {
        renderer.close()
        fileDescriptor.close()
    }
}

// PdfPagerAdapter.kt
class PdfPagerAdapter(
    private val pageRenderer: PdfPageRenderer,
    private val pageWidth: Int
) : RecyclerView.Adapter<PdfPagerAdapter.PageViewHolder>() {

    override fun getItemCount() = pageRenderer.pageCount

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): PageViewHolder {
        val imageView = PhotoView(parent.context).apply {
            layoutParams = ViewGroup.LayoutParams(
                ViewGroup.LayoutParams.MATCH_PARENT,
                ViewGroup.LayoutParams.MATCH_PARENT
            )
        }
        return PageViewHolder(imageView)
    }

    override fun onBindViewHolder(holder: PageViewHolder, position: Int) {
        holder.bind(position)
    }

    inner class PageViewHolder(
        private val imageView: ImageView
    ) : RecyclerView.ViewHolder(imageView) {

        private var renderJob: Job? = null

        fun bind(pageIndex: Int) {
            renderJob?.cancel()
            imageView.setImageResource(R.drawable.ic_pdf_placeholder)

            renderJob = (imageView.context as? LifecycleOwner)
                ?.lifecycleScope
                ?.launch {
                    val bitmap = pageRenderer.renderPage(pageIndex, pageWidth)
                    imageView.setImageBitmap(bitmap)
                }
        }
    }
}

// PdfViewerActivity.kt
class PdfViewerActivity : AppCompatActivity() {

    private lateinit var binding: ActivityPdfViewerBinding
    private var pageRenderer: PdfPageRenderer? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityPdfViewerBinding.inflate(layoutInflater)
        setContentView(binding.root)

        val pdfFile = intent.getSerializableExtra("pdf_file") as? File ?: return
        setupPdfViewer(pdfFile)
    }

    private fun setupPdfViewer(file: File) {
        pageRenderer = PdfPageRenderer(file)
        val renderer = pageRenderer!!

        val adapter = PdfPagerAdapter(
            pageRenderer = renderer,
            pageWidth = resources.displayMetrics.widthPixels
        )

        binding.viewPager.adapter = adapter

        // 현재 페이지 번호 표시
        binding.viewPager.registerOnPageChangeCallback(object :
            ViewPager2.OnPageChangeCallback() {
            override fun onPageSelected(position: Int) {
                binding.tvPageIndicator.text =
                    "${position + 1} / ${renderer.pageCount}"
            }
        })
    }

    override fun onDestroy() {
        pageRenderer?.close()
        super.onDestroy()
    }
}
```

### 예제 2: PdfDocument를 활용한 프로그래밍 방식 PDF 생성

청구서를 PDF로 생성하고 `FileProvider`를 통해 공유하는 완전한 예제입니다.

```kotlin
// InvoicePdfBuilder.kt
class InvoicePdfBuilder(private val context: Context) {

    companion object {
        const val A4_WIDTH_PT = 595   // A4 가로 (72DPI 포인트 단위)
        const val A4_HEIGHT_PT = 842  // A4 세로
        const val MARGIN = 50f
    }

    fun build(invoice: Invoice): File {
        val pdfDocument = PdfDocument()
        val paint = Paint().apply { isAntiAlias = true }

        try {
            val pageInfo = PdfDocument.PageInfo.Builder(
                A4_WIDTH_PT, A4_HEIGHT_PT, 1
            ).create()

            val page = pdfDocument.startPage(pageInfo)
            drawInvoice(page.canvas, paint, invoice)
            pdfDocument.finishPage(page)

            val outputDir = File(context.cacheDir, "pdf_output").also { it.mkdirs() }
            val outputFile = File(outputDir, "invoice_${invoice.number}.pdf")

            FileOutputStream(outputFile).use { stream ->
                pdfDocument.writeTo(stream)
            }

            return outputFile
        } finally {
            pdfDocument.close()
        }
    }

    private fun drawInvoice(canvas: Canvas, paint: Paint, invoice: Invoice) {
        val contentWidth = A4_WIDTH_PT - MARGIN * 2

        // --- 헤더 영역 ---
        paint.apply {
            color = Color.parseColor("#1A1A2E")
            style = Paint.Style.FILL
        }
        canvas.drawRect(0f, 0f, A4_WIDTH_PT.toFloat(), 90f, paint)

        paint.apply {
            color = Color.WHITE
            textSize = 24f
            typeface = Typeface.create(Typeface.DEFAULT, Typeface.BOLD)
        }
        canvas.drawText("청 구 서", MARGIN, 60f, paint)

        paint.apply {
            textSize = 11f
            typeface = Typeface.DEFAULT
        }
        canvas.drawText("No. ${invoice.number}", A4_WIDTH_PT - MARGIN - 100f, 60f, paint)

        // --- 메타 정보 ---
        paint.apply {
            color = Color.DKGRAY
            textSize = 10f
        }
        var y = 120f
        canvas.drawText("발행일: ${invoice.issueDate}", MARGIN, y, paint)
        canvas.drawText("만기일: ${invoice.dueDate}", MARGIN + 200f, y, paint)
        y += 20f
        canvas.drawText("수신인: ${invoice.recipientName}", MARGIN, y, paint)
        canvas.drawText("이메일: ${invoice.recipientEmail}", MARGIN + 200f, y, paint)

        // 구분선
        y += 20f
        paint.apply {
            color = Color.LTGRAY
            strokeWidth = 0.5f
            style = Paint.Style.STROKE
        }
        canvas.drawLine(MARGIN, y, MARGIN + contentWidth, y, paint)

        // --- 항목 테이블 헤더 ---
        y += 25f
        paint.apply {
            color = Color.BLACK
            style = Paint.Style.FILL
            textSize = 10f
            typeface = Typeface.create(Typeface.DEFAULT, Typeface.BOLD)
        }
        canvas.drawText("품목", MARGIN, y, paint)
        canvas.drawText("수량", MARGIN + contentWidth * 0.55f, y, paint)
        canvas.drawText("단가", MARGIN + contentWidth * 0.68f, y, paint)
        canvas.drawText("금액", MARGIN + contentWidth * 0.83f, y, paint)

        // 테이블 헤더 하단 선
        y += 8f
        paint.apply {
            color = Color.DKGRAY
            strokeWidth = 0.5f
            style = Paint.Style.STROKE
        }
        canvas.drawLine(MARGIN, y, MARGIN + contentWidth, y, paint)

        // --- 항목 목록 ---
        paint.apply {
            color = Color.BLACK
            style = Paint.Style.FILL
            textSize = 10f
            typeface = Typeface.DEFAULT
        }
        y += 18f
        invoice.items.forEachIndexed { index, item ->
            if (index % 2 == 1) {
                // 짝수 행 배경
                paint.apply {
                    color = Color.parseColor("#F8F8F8")
                    style = Paint.Style.FILL
                }
                canvas.drawRect(MARGIN, y - 14f, MARGIN + contentWidth, y + 4f, paint)
                paint.apply { color = Color.BLACK; style = Paint.Style.FILL }
            }
            canvas.drawText(item.name, MARGIN + 5f, y, paint)
            canvas.drawText("${item.quantity}", MARGIN + contentWidth * 0.57f, y, paint)
            canvas.drawText(formatWon(item.unitPrice), MARGIN + contentWidth * 0.65f, y, paint)
            canvas.drawText(formatWon(item.total), MARGIN + contentWidth * 0.80f, y, paint)
            y += 22f
        }

        // --- 합계 ---
        y += 10f
        paint.apply {
            color = Color.LTGRAY
            strokeWidth = 0.5f
            style = Paint.Style.STROKE
        }
        canvas.drawLine(MARGIN, y, MARGIN + contentWidth, y, paint)

        y += 20f
        paint.apply {
            color = Color.BLACK
            style = Paint.Style.FILL
            textSize = 12f
            typeface = Typeface.create(Typeface.DEFAULT, Typeface.BOLD)
        }
        canvas.drawText("합계", MARGIN + contentWidth * 0.6f, y, paint)
        canvas.drawText(formatWon(invoice.totalAmount), MARGIN + contentWidth * 0.78f, y, paint)

        // --- VAT ---
        y += 20f
        paint.apply {
            textSize = 10f
            typeface = Typeface.DEFAULT
            color = Color.DKGRAY
        }
        val vat = (invoice.totalAmount * 0.1).toLong()
        canvas.drawText("VAT(10%)", MARGIN + contentWidth * 0.6f, y, paint)
        canvas.drawText(formatWon(vat), MARGIN + contentWidth * 0.78f, y, paint)

        y += 20f
        paint.apply {
            color = Color.parseColor("#E94560")
            textSize = 13f
            typeface = Typeface.create(Typeface.DEFAULT, Typeface.BOLD)
        }
        canvas.drawText("최종 금액", MARGIN + contentWidth * 0.6f, y, paint)
        canvas.drawText(formatWon(invoice.totalAmount + vat), MARGIN + contentWidth * 0.78f, y, paint)

        // --- 하단 푸터 ---
        paint.apply {
            color = Color.GRAY
            textSize = 9f
            typeface = Typeface.DEFAULT
        }
        canvas.drawText(
            "본 청구서는 자동으로 생성되었습니다. 문의: ${invoice.senderEmail}",
            MARGIN,
            A4_HEIGHT_PT - 30f,
            paint
        )
    }

    private fun formatWon(amount: Long): String =
        NumberFormat.getCurrencyInstance(Locale.KOREA).format(amount)
}

// 사용 예시
fun shareInvoice(activity: AppCompatActivity, invoice: Invoice) {
    activity.lifecycleScope.launch {
        val pdfFile = withContext(Dispatchers.IO) {
            InvoicePdfBuilder(activity).build(invoice)
        }

        val uri = FileProvider.getUriForFile(
            activity,
            "${activity.packageName}.fileprovider",
            pdfFile
        )

        val shareIntent = Intent(Intent.ACTION_SEND).apply {
            type = "application/pdf"
            putExtra(Intent.EXTRA_STREAM, uri)
            addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
        }
        activity.startActivity(Intent.createChooser(shareIntent, "청구서 공유"))
    }
}

data class Invoice(
    val number: String,
    val issueDate: String,
    val dueDate: String,
    val recipientName: String,
    val recipientEmail: String,
    val senderEmail: String,
    val items: List<InvoiceItem>,
    val totalAmount: Long
)

data class InvoiceItem(
    val name: String,
    val quantity: Int,
    val unitPrice: Long,
    val total: Long = quantity.toLong() * unitPrice
)
```

---

## Jetpack PDF 라이브러리 (androidx.pdf) 활용

2026년 8월 베타로 승격된 `androidx.pdf` 라이브러리를 사용하면 단 몇 줄로 고급 PDF 뷰어를 구현할 수 있습니다.

```kotlin
// build.gradle.kts
dependencies {
    implementation("androidx.pdf:pdf-viewer-fragment:1.0.0-beta01")
}

// PdfActivity.kt
class PdfActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_pdf)

        val pdfUri = intent.getParcelableExtra<Uri>("pdf_uri") ?: return

        val fragment = PdfViewerFragment().apply {
            documentUri = pdfUri
        }

        supportFragmentManager.beginTransaction()
            .replace(R.id.pdf_container, fragment)
            .commit()

        // 주석/편집 기능이 필요할 경우 EditablePdfViewerFragment 사용
        // val editableFragment = EditablePdfViewerFragment()
    }
}
```

`PdfViewerFragment`는 다음 기능을 내장합니다:
- 핀치 줌·더블탭 줌
- 빠른 스크롤 (FastScroller)
- 텍스트 선택·복사
- PDF 내 텍스트 검색 (findInFile)
- 비밀번호 보호 PDF 지원
- 하이퍼링크 클릭 처리
- 접근성(TalkBack) 지원

---

## 주의사항/팁

### 1. 메모리 관리: use 블록과 AutoCloseable

`PdfRenderer`, `PdfRenderer.Page`, `PdfDocument`는 모두 `AutoCloseable`을 구현합니다. Kotlin `use` 블록을 활용해 자원 누수를 방지하세요.

```kotlin
// 권장: use 블록 중첩
fun quickRender(file: File, pageIndex: Int, width: Int): Bitmap {
    return ParcelFileDescriptor.open(file, ParcelFileDescriptor.MODE_READ_ONLY).use { fd ->
        PdfRenderer(fd).use { renderer ->
            renderer.openPage(pageIndex).use { page ->
                val bitmap = Bitmap.createBitmap(width, width * page.height / page.width, Bitmap.Config.ARGB_8888)
                bitmap.eraseColor(Color.WHITE)
                page.render(bitmap, null, null, PdfRenderer.Page.RENDER_MODE_FOR_DISPLAY)
                bitmap
            }
        }
    }
}
```

### 2. 고해상도 렌더링: Matrix 스케일링

기본 렌더링은 PDF의 72DPI 해상도로 수행됩니다. 고DPI 디스플레이에서 선명한 이미지를 얻으려면 `Matrix`로 스케일을 조정하세요.

```kotlin
val density = resources.displayMetrics.density  // 예: 3.0 (xxhdpi)
val matrix = Matrix().apply { setScale(density, density) }

val bitmap = Bitmap.createBitmap(
    (page.width * density).toInt(),
    (page.height * density).toInt(),
    Bitmap.Config.ARGB_8888
)
page.render(bitmap, null, matrix, PdfRenderer.Page.RENDER_MODE_FOR_DISPLAY)
```

`RENDER_MODE_FOR_PRINT`는 인쇄 품질로 렌더링하지만 `FOR_DISPLAY`보다 현저히 느립니다. 화면 표시에는 `FOR_DISPLAY`를, PDF-to-Image 변환·인쇄용 고화질에는 `FOR_PRINT`를 사용하세요.

### 3. 비동기 처리: 메인 스레드 차단 금지

PDF 렌더링은 CPU·메모리 집약적 작업입니다. `Dispatchers.IO`에서 처리하세요.

```kotlin
viewLifecycleOwner.lifecycleScope.launch {
    val bitmap = withContext(Dispatchers.IO) {
        quickRender(pdfFile, currentPage, displayWidth)
    }
    imageView.setImageBitmap(bitmap)
}
```

### 4. 대용량 PDF: 가상화 렌더링

페이지가 100장이 넘는 PDF는 모든 페이지를 메모리에 올리면 OOM이 발생합니다. 화면에 보이는 페이지만 렌더링하고, 화면 밖 페이지는 `Bitmap.recycle()`을 호출하세요. ViewPager2의 `offscreenPageLimit`을 1로 설정하면 현재 페이지 ±1만 유지합니다.

```kotlin
binding.viewPager.offscreenPageLimit = 1
```

### 5. 비밀번호 보호 PDF (API 35+)

```kotlin
val params = PdfRenderer.LoadParams.Builder()
    .setPassword("secret123")
    .build()

try {
    val renderer = PdfRenderer(fileDescriptor, params)
    // 정상 처리
} catch (e: SecurityException) {
    // 비밀번호 오류 → 사용자에게 재입력 요청
}
```

### 6. 보안 고려사항

민감한 PDF를 처리할 때는 다음을 반드시 적용하세요.

- **화면 캡처 차단**: `window.addFlags(WindowManager.LayoutParams.FLAG_SECURE)`
- **캐시 암호화**: `EncryptedFile` (security-crypto 라이브러리)로 임시 파일 암호화
- **공유 시 FileProvider 사용**: 직접 경로 노출 대신 Content URI 활용
- **격리 프로세스**: 신뢰할 수 없는 소스의 PDF는 별도 프로세스에서 렌더링 (`android:process=":pdf_renderer"`)

---

## 마무리

Android 네이티브 PDF API는 무겁고 복잡하다는 선입견과 달리, 올바르게 활용하면 서드파티 라이브러리와 비교해도 손색 없는 성능과 기능을 제공합니다. `PdfRenderer`로 뷰어를, `PdfDocument`로 생성기를 직접 구현하면 앱 크기와 라이선스 부담 없이 PDF 기능을 완성할 수 있습니다. 더 나아가 `androidx.pdf` Jetpack 라이브러리를 활용하면 주석, 폼 편집, 텍스트 검색 등 고급 기능도 단 몇 줄로 적용할 수 있습니다.

## 참고 자료

- [Android PdfRenderer 공식 레퍼런스](https://developer.android.com/reference/android/graphics/pdf/PdfRenderer)
- [Android PdfDocument 공식 레퍼런스](https://developer.android.com/reference/android/graphics/pdf/PdfDocument)
- [커스텀 문서 인쇄 가이드 (PrintedPdfDocument)](https://developer.android.com/training/printing/custom-docs)
- [Jetpack PDF 라이브러리 릴리즈 노트](https://developer.android.com/jetpack/androidx/releases/pdf)
