# 📝 Markdown Preview Translator 기술 문서

> 한글 마크다운 원본과 영어 번역본을 나란히 대조해 읽는 정적 페이지
>
> `markdown-preview`를 복사해 만든 읽기 전용 버전입니다. 상단 도구 모음(템플릿·테마 전환·MD 복사/저장·HTML/PDF 저장), 편집 창, 전체화면 모드는 없앴고, 번역 관련 내용은 [영어 번역 패널](#영어-번역-패널)에 있습니다.

## 📋 목차

0. [영어 번역 패널](#영어-번역-패널)
1. [프로젝트 개요](#프로젝트-개요)
2. [Marked.js 마크다운 파싱](#markedjs-마크다운-파싱)
3. [Highlight.js 코드 하이라이팅](#highlightjs-코드-하이라이팅)
4. [GitHub Flavored Markdown](#github-flavored-markdown)
5. [실시간 미리보기](#실시간-미리보기)
6. [LocalStorage 활용](#localstorage-활용)
7. [UI/UX 구현](#uiux-구현)

---

## 영어 번역 패널

### 레이아웃

`.editor-container`는 `repeat(2, minmax(0, 1fr))` 2열(`#preview` | `#translated`)이며, 900px 이하에서는 1열 2행으로 쌓입니다. 원본 창 제목에는 열린 파일 이름이 표시됩니다. 편집기 패널(`#editor-panel`)은 `display: none`으로 숨기지만 DOM에는 남겨 둡니다. 숨겨진 `<textarea id="editor">`가 문서 원본이라 드래그 앤 드롭한 파일이 여기에 들어가고, 렌더링·자동 저장도 여기서 읽습니다. 화면에서 편집할 수 없어 잃을 내용이 없으므로 파일을 놓으면 확인 없이 바로 교체합니다. `#translated`도 `.preview` 클래스를 써서 GFM 스타일을 그대로 받습니다.

### 번역 파이프라인

마크다운 원문을 번역하면 `**`, `|`, 들여쓰기 같은 문법이 깨지므로, **정리·후처리가 끝난 미리보기 DOM을 복제해 텍스트 노드만 번역**합니다.

```
updatePreview() ── scheduleTranslation() (1000ms 디바운스)
                         │
                         ▼
translatePreview()
  1. preview.cloneNode(true), 코드 복사 버튼 제거
  2. TreeWalker로 글자가 있는 텍스트 노드 수집
     (pre, code, .katex, .math-block, [data-math] 내부 제외)
  3. 캐시(Map)에 없는 문자열만 '\n'으로 묶어 ~1800자 단위 POST, 동시 2개
  4. 세대 번호가 바뀌었으면(그 사이 새 입력) 결과 폐기
  5. 텍스트 교체 → id·#href·aria 참조에 en- 접두사 → #translated에 반영
  6. addCopyButtons(translated)
```

- 엔드포인트: `POST https://translate.googleapis.com/translate_a/single?client=gtx&sl=auto&tl=en&dt=t`, 본문 `q=<text>`. 응답 `data[0]`의 각 조각 `[번역, 원문, ...]`에서 번역만 이어 붙입니다. 비공식 엔드포인트라 키는 필요 없지만 차단·중단될 수 있습니다.
- 묶음 응답을 `\n`으로 나눈 개수가 요청 개수와 다르면 그 묶음을 반으로 나눠 다시 요청합니다(`translateBatch`). 문자열별로 하나씩 보내면 요청 수가 급증해 차단되기 쉽기 때문입니다.
- 429·5xx·네트워크 오류는 1초, 3초 뒤 최대 두 번 다시 시도합니다(`requestTranslation`). 400 같은 다른 오류는 바로 실패로 처리합니다.
- 텍스트 노드 앞뒤 공백은 보존하고, 안쪽 공백은 하나로 합쳐 캐시 키로 씁니다. 한국어는 `**굵게**도`처럼 조사가 공백 없이 붙으므로, 번역 결과가 요소 경계에 닿으면 공백을 하나 넣습니다.
- 한 묶음이 실패해도 나머지 묶음은 계속 번역합니다. 일부만 실패하면 번역된 부분은 보여 주고 못 한 문장은 원문으로 두며 `일부 번역 실패 (원인)`을 표시합니다. 하나도 번역하지 못하면 `번역 실패 (원인)`을 표시하고 직전 번역을 유지합니다. 원인은 `HTTP 429`처럼 상태 코드이거나 `연결 차단 또는 네트워크 오류`입니다. 토스트는 연속 실패 중 한 번만 띄웁니다. `다시 번역`은 캐시를 비우고 즉시 번역합니다.
- 한계: 텍스트 노드 단위 번역이라 문장 중간의 인라인 서식에서 문장이 나뉘고, 이미지 `alt`/`title`은 번역하지 않습니다.

### 스크롤 동기화 (대조 읽기)

`syncScroll(source)`가 두 창을 문서 전체의 진행 비율로 맞춥니다. 사용자가 스크롤하는 창이 150ms 동안 '리더'가 되고, 그동안 리더가 움직인 다른 창의 `scroll` 이벤트는 무시해 되먹임을 막습니다. 번역이 갱신되면 번역 창의 높이가 바뀌므로 `syncScroll(preview)`로 원본 위치에 다시 맞춥니다. 비율 기준이라 번역문 길이가 원문과 크게 다른 구간에서는 약간 어긋날 수 있습니다.

### 선택 영역 동기화

한쪽 창에서 드래그해 선택하면 `updateMirrorSelection()`이 `selectionchange` 때마다 다른 창의 대응 부분을 선택된 것처럼 칠합니다. 번역 창은 원본 DOM을 복제해 텍스트 노드 값만 바꾼 것이라 두 창의 노드 구조가 같습니다. 그래서 선택의 시작·끝을 루트로부터의 자식 인덱스 경로(`nodePath`)로 찾고, 대응 텍스트 노드에서 같은 비율의 위치로 옮긴 뒤 단어 경계까지 넓힙니다(`mapBoundary`). 표시는 CSS Custom Highlight API(`::highlight(mirror-selection)`, 색은 시스템 `Highlight`)로 하므로 실제 선택과 복사는 건드리지 않습니다. 번역이 갱신되면 다시 계산합니다. 한계: 한 텍스트 노드 안에서는 글자 수 비율로 맞추므로 문장 일부만 고르면 대응 위치가 대략적이고, 이 API가 없는 브라우저에서는 동작하지 않습니다.

---

## 프로젝트 개요

### 아키텍처

```
┌─────────────────────────────────────────────────────────────┐
│                    Markdown Preview                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌─────────────────┐        ┌─────────────────┐            │
│   │   📝 Editor     │        │   👁️ Preview    │            │
│   │   (textarea)    │  ───▶  │   (rendered)    │            │
│   │                 │        │                 │            │
│   │   Markdown      │        │   HTML          │            │
│   └─────────────────┘        └─────────────────┘            │
│            │                          │                      │
│            ▼                          ▼                      │
│   ┌─────────────────┐        ┌─────────────────┐            │
│   │   Marked.js     │  ───▶  │   DOMPurify     │            │
│   │   (Parser)      │        │   (Sanitize)    │            │
│   └─────────────────┘        └────────┬────────┘            │
│                                       ▼                      │
│                     KaTeX (수식) · Highlight.js (코드)        │
│                                                              │
│   ┌─────────────────────────────────────────────┐           │
│   │              LocalStorage                    │           │
│   │   (content, theme persistence)               │           │
│   └─────────────────────────────────────────────┘           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 사용된 라이브러리

| 라이브러리 | 버전 | 용도 | CDN |
|-----------|------|------|-----|
| **Marked.js** | 12.0.0 | Markdown → HTML 변환 | cdnjs |
| **marked-gfm-heading-id** | 3.2.0 | 제목 ID | jsDelivr |
| **marked-footnote** | 1.2.4 | 각주 | jsDelivr |
| **DOMPurify** | 3.2.6 | 렌더링된 HTML 정리 (XSS 방지) | cdnjs |
| **Highlight.js** | 11.9.0 | 코드 문법 하이라이팅 | cdnjs |
| **KaTeX** | 0.16.22 | LaTeX 수식 | jsDelivr |

모든 CDN 스크립트와 스타일시트(Google Fonts 제외)는 버전을 고정하고 `integrity`(SHA-384) + `crossorigin="anonymous"`로 무결성을 검증합니다. 버전을 올릴 때는 해시도 함께 갱신해야 합니다.

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/marked/12.0.0/marked.min.js"
        integrity="sha384-..." crossorigin="anonymous"></script>
```

### 라이브러리 로딩 실패

스크립트마다 `typeof`로 존재 여부를 확인합니다. Marked나 DOMPurify가 없으면 HTML을 만들지 않고 원본 창에 안내 문구와 원문(`textContent`)을 표시하며 번역은 하지 않습니다. Highlight.js·KaTeX·확장 플러그인이 없으면 해당 기능만 건너뜁니다(수식은 TeX 원문 표시). 누락된 라이브러리 이름은 토스트로 알립니다.

---

## Marked.js 마크다운 파싱

### Marked.js란?

**Marked.js**는 JavaScript로 작성된 빠른 마크다운 파서입니다.

- ⚡ **빠름**: C로 작성된 파서와 비슷한 속도
- 📦 **경량**: 압축 시 ~35KB
- 🌐 **표준 준수**: CommonMark 명세 지원
- 🐙 **GFM 지원**: GitHub Flavored Markdown

### 기본 사용법

```javascript
// 마크다운 → HTML 변환
const markdown = '# Hello World';
const html = marked.parse(markdown);
// 결과: '<h1>Hello World</h1>'
```

### 옵션 설정

```javascript
marked.use({
    gfm: true,        // GitHub Flavored Markdown 활성화
    breaks: true,     // 줄바꿈을 <br>로 변환
    extensions: mathExtensions   // $...$, $$...$$ 수식 토큰
});
marked.use(markedGfmHeadingId.gfmHeadingId(), markedFootnote());
```

Marked v12에는 `highlight` 옵션이 없으므로, 코드 하이라이팅은 렌더링 후 DOM에서 처리합니다(아래 참고).

### 파싱 과정

```
Markdown 입력
    │
    ▼
┌─────────────────┐
│    Lexer        │  ← 토큰화 (Tokenization)
│   (토큰 생성)    │
└────────┬────────┘
         │
    Token Array
    [heading, paragraph, code, ...]
         │
         ▼
┌─────────────────┐
│    Parser       │  ← 토큰 → AST 변환
│   (구문 분석)    │
└────────┬────────┘
         │
    AST (추상 구문 트리)
         │
         ▼
┌─────────────────┐
│   Renderer      │  ← AST → HTML 변환
│   (HTML 생성)    │
└────────┬────────┘
         │
         ▼
    HTML 출력
```

### 렌더링 후 DOM 후처리

커스텀 렌더러 대신, 정리(sanitize)된 DOM을 후처리합니다:

```javascript
// 체크박스가 있는 목록 항목에 클래스 추가 (marked v12는 자동으로 붙이지 않음)
preview.querySelectorAll('li input[type="checkbox"]').forEach(checkbox => {
    checkbox.closest('li').classList.add('task-list-item');
});
```

같은 단계에서 표를 가로 스크롤 영역으로 감싸고, `> [!NOTE]` 형태의 인용문을 알림 블록으로 바꿉니다.

### HTML 정리 (DOMPurify)

마크다운에는 원시 HTML을 쓸 수 있고 내용이 LocalStorage에서 다시 로드되므로, `marked.parse()` 결과는 항상 DOMPurify를 거친 뒤에만 페이지에 들어갑니다.

```javascript
const PURIFY_CONFIG = { SANITIZE_DOM: false, FORBID_TAGS: ['form'], FORBID_ATTR: ['name', 'formaction'] };
preview.innerHTML = DOMPurify.sanitize(marked.parse(markdown), PURIFY_CONFIG);
renderMathPlaceholders(preview);   // KaTeX
// 이후 hljs.highlightElement(), 표/알림/체크박스 후처리
```

- `<script>`, `on*` 이벤트 속성, `javascript:` URL, `<iframe>`, `<form>`은 제거됩니다.
- `SANITIZE_DOM: false`로 `links`, `title` 같은 제목 ID를 유지하고, 대신 문서 객체 덮어쓰기(DOM clobbering)에 쓰이는 `name` 속성을 제거합니다.
- `afterSanitizeAttributes` 훅이 다른 출처로 가는 `http(s)` 링크에 `target="_blank" rel="noopener noreferrer"`를 붙입니다.
- 수식은 Marked 단계에서 TeX 원문을 담은 자리표시자(`data-math`)로만 출력하고, 정리 후 KaTeX(`trust: false`)가 렌더링합니다. 따라서 KaTeX의 MathML/SVG를 DOMPurify 허용 목록에 넣을 필요가 없습니다.
- 영어 번역은 이미 정리된 미리보기 DOM을 복제해 텍스트만 바꾸므로, 번역 결과가 HTML로 해석되지 않습니다(`nodeValue`로만 설정).

---

## Highlight.js 코드 하이라이팅

### 작동 원리

Highlight.js는 코드를 분석하여 **토큰별로 `<span>` 태그**를 추가합니다:

```javascript
// 입력
function hello() {
    return "world";
}

// 출력 (하이라이팅된 HTML)
<span class="hljs-keyword">function</span> 
<span class="hljs-title">hello</span>() {
    <span class="hljs-keyword">return</span> 
    <span class="hljs-string">"world"</span>;
}
```

### 렌더링 후 하이라이팅

정리된 미리보기 DOM의 코드 블록을 `hljs.highlightElement()`로 하이라이팅합니다. 언어가 지정되지 않은 블록은 Highlight.js가 자동 감지합니다. Highlight.js를 불러오지 못했으면 이 단계를 건너뜁니다.

```javascript
if (typeof hljs !== 'undefined') {
    preview.querySelectorAll('pre code').forEach(block => {
        hljs.highlightElement(block);
    });
}
```

### 테마 전환

Highlight.js는 **CSS 파일로 테마**를 제공합니다. 다크/라이트 모드 전환 시:

```html
<!-- 두 테마를 모두 로드하고, disabled 속성으로 전환 -->
<link rel="stylesheet" href=".../github.min.css" id="hljs-theme-light">
<link rel="stylesheet" href=".../github-dark.min.css" id="hljs-theme-dark" disabled>
```

```javascript
function setTheme(theme) {
    const hljsDark = document.getElementById('hljs-theme-dark');
    const hljsLight = document.getElementById('hljs-theme-light');
    
    if (theme === 'dark') {
        hljsDark.disabled = false;
        hljsLight.disabled = true;
    } else {
        hljsDark.disabled = true;
        hljsLight.disabled = false;
    }
}
```

### 지원 언어

Highlight.js는 **190개 이상의 언어**를 지원합니다:

| 카테고리 | 언어 |
|---------|------|
| 웹 | JavaScript, TypeScript, HTML, CSS, JSON |
| 백엔드 | Python, Java, Go, Rust, Ruby, PHP |
| 시스템 | C, C++, Rust, Assembly |
| 쉘 | Bash, PowerShell, Zsh |
| 데이터 | SQL, YAML, XML, Markdown |
| 기타 | Dockerfile, Makefile, Nginx |

---

## GitHub Flavored Markdown

### GFM이란?

**GitHub Flavored Markdown (GFM)**은 GitHub이 확장한 마크다운 명세입니다.

### 표준 마크다운 vs GFM

| 기능 | 표준 Markdown | GFM |
|------|--------------|-----|
| 테이블 | ❌ | ✅ |
| 체크박스 | ❌ | ✅ |
| 취소선 | ❌ | ✅ `~~text~~` |
| 자동 링크 | ❌ | ✅ |
| 코드 블록 (펜스) | 일부 | ✅ ` ``` ` |
| 이모지 | ❌ | ✅ `:emoji:` |

### 테이블 문법

```markdown
| 왼쪽 | 가운데 | 오른쪽 |
|:-----|:------:|-------:|
| L    |   C    |      R |
```

**정렬 규칙**:
- `:---` 왼쪽 정렬
- `:---:` 가운데 정렬
- `---:` 오른쪽 정렬

### 체크박스 (Task List)

```markdown
- [x] 완료된 항목
- [ ] 미완료 항목
```

**렌더링 결과** (`task-list-item` 클래스는 후처리에서 추가):
```html
<ul>
  <li class="task-list-item">
    <input checked="" disabled="" type="checkbox"> 완료된 항목
  </li>
  <li class="task-list-item">
    <input disabled="" type="checkbox"> 미완료 항목
  </li>
</ul>
```

### 취소선

```markdown
~~취소된 텍스트~~
```

→ `<del>취소된 텍스트</del>`

### GFM 활성화

```javascript
marked.use({
    gfm: true,     // GFM 활성화
    breaks: true   // 줄바꿈을 <br>로 (GFM 스타일)
});
```

---

## 실시간 미리보기

### 이벤트 기반 업데이트 (디바운스)

```javascript
function updatePreview() {
    clearTimeout(previewTimer);
    const markdown = editor.value;
    renderPreviewHtml(markdown);          // marked → DOMPurify → KaTeX
    // ... Highlight.js, 표/알림/체크박스 후처리, 코드 복사 버튼
    storageSet('markdown-content', markdown);   // 자동 저장 (실패 시 1회 알림)
}

// 입력할 때마다 렌더링하지 않고, 입력이 120ms 멈추면 한 번 렌더링·저장
function schedulePreview() {
    clearTimeout(previewTimer);
    previewTimer = setTimeout(updatePreview, 120);
}
editor.addEventListener('input', schedulePreview);

// 페이지를 떠날 때 대기 중인 저장을 즉시 실행
window.addEventListener('pagehide', () => { if (previewTimer) updatePreview(); });
```

원본 프로젝트에서 물려받은 구조입니다. 이 버전은 편집 창이 숨겨져 있어 `input` 이벤트는 사실상 발생하지 않고, 파일을 드롭하면 `replaceDocument()`가 `updatePreview()`를 바로 호출합니다. `updatePreview()` 끝에서 `scheduleTranslation()`이 번역을 예약합니다.

---

## LocalStorage 활용

### 자동 저장

모든 입력은 렌더링 후 **LocalStorage에 자동 저장**됩니다. 비공개 모드나 저장 공간 부족에서는 `localStorage`가 예외를 던질 수 있으므로 모든 접근을 감쌉니다:

```javascript
function storageGet(key) {
    try { return localStorage.getItem(key); } catch (e) { return null; }
}
function storageSet(key, value) {
    try { localStorage.setItem(key, value); return true; } catch (e) { return false; }
}
```

저장에 실패하면 토스트로 한 번 알리고, 다음에 저장이 성공할 때까지 반복해서 알리지 않습니다.

### 복원

페이지 로드 시 저장된 내용 복원. 빈 문자열도 "저장된 빈 문서"이므로 `null`과 구분합니다:

```javascript
const savedContent = storageGet('markdown-content');
if (savedContent !== null) {
    editor.value = savedContent;
    updatePreview();
}
// 저장된 내용이 없을 때만 전체 문법 예제 템플릿을 표시
```

### 테마

테마 선택 버튼은 없고 운영체제의 라이트/다크 설정(`prefers-color-scheme`)만 따릅니다. 페이지 초기화 시 `data-theme`와 `color-scheme`을 먼저 설정해 깜빡임을 막고, 운영체제 설정이 바뀌면 `applyTheme()`가 즉시 반영합니다. Highlight.js의 `github` / `github-dark` 스타일시트도 함께 전환합니다.

### LocalStorage vs SessionStorage

| 특성 | LocalStorage | SessionStorage |
|------|-------------|----------------|
| 지속성 | **영구** (명시적 삭제 전까지) | 탭/창 닫으면 삭제 |
| 범위 | 같은 도메인 모든 탭 | 현재 탭만 |
| 용량 | ~5-10MB | ~5-10MB |
| 용도 | 설정, 저장된 문서 | 임시 상태 |

### 저장 데이터 구조

```javascript
// 이 앱에서 사용하는 키들 (storageGet/Set/Remove가 'mpt-' 접두사를 자동으로 붙임)
{
    'mpt-markdown-content': '# 문서 내용...',
    'mpt-markdown-filename': '열었던 파일 이름.md'
}
```

GitHub Pages에서는 `USERNAME.github.io` 아래 모든 프로젝트가 같은 origin이라 LocalStorage를 공유합니다. 접두사 덕분에 원본 Markdown Preview와 문서·설정이 섞이지 않습니다. 번역 캐시는 메모리에만 두며 저장하지 않습니다.

---

## UI/UX 구현

### 레이아웃

상단 헤더·푸터 없이 `.container`(`height: 100vh`, `padding: 12px`)를 두 패널이 채웁니다. 원본 프로젝트의 `html { zoom: 0.9 }`도 없애 글자가 더 크게 보입니다. 2열 그리드와 스크롤 동기화는 [영어 번역 패널](#영어-번역-패널)을 참고하세요.

```
Desktop (가로 분할)              폭 900px 이하 (세로 분할)
┌───────────┬───────────┐        ┌─────────────────┐
│ 원본      │ English   │        │      원본       │
│ (preview) │(translated│   →    ├─────────────────┤
│           │           │        │     English     │
└───────────┴───────────┘        └─────────────────┘
```

### 토스트 알림

```javascript
let toastTimer = null;
function showToast(message, { top = false } = {}) {
    // 기존 토스트와 타이머 제거
    document.querySelector('.toast')?.remove();
    clearTimeout(toastTimer);

    // 새 토스트 생성 (화면용). 스크린 리더에는 #toast-live(aria-live)로 알림
    const toast = document.createElement('div');
    toast.className = 'toast';
    toast.setAttribute('aria-hidden', 'true');
    if (top) toast.classList.add('toast-top');
    toast.textContent = message;
    document.body.appendChild(toast);
    document.getElementById('toast-live').textContent = message;

    // 2초 후 제거
    toastTimer = setTimeout(() => {
        toast.remove();
        document.getElementById('toast-live').textContent = '';
    }, 2000);
}
```

```css
.toast {
    position: fixed;
    bottom: 30px;
    left: 50%;
    transform: translateX(-50%);
    background: var(--bg-card);
    color: var(--text-primary);
    border: 1px solid var(--border-color);
    padding: 12px 24px;
    border-radius: 0;
    animation: slideUp 0.3s ease;
}

@keyframes slideUp {
    from { 
        opacity: 0; 
        transform: translateX(-50%) translateY(20px); 
    }
    to { 
        opacity: 1; 
        transform: translateX(-50%) translateY(0); 
    }
}
```

### 클립보드 복사

`navigator.clipboard`는 보안 컨텍스트가 아니거나 권한이 거부되면 없거나 실패할 수 있습니다. 코드 블록의 `복사` 버튼은 실패하면 `복사 실패`로 표시하고 토스트로 알립니다. 버튼은 마우스를 올리거나 키보드 포커스가 들어오면 나타나고, 터치 기기(`hover: none`)에서는 항상 보입니다.

```javascript
function copyText(text) {
    return Promise.resolve().then(() => navigator.clipboard.writeText(text));
}
```

---

## 성능 고려사항

### 디바운싱

번역은 1000ms 디바운스와 문자열 캐시로 요청 수를 줄입니다([번역 파이프라인](#번역-파이프라인) 참고). 같은 문서를 다시 렌더링해도 이미 번역한 문자열은 다시 요청하지 않습니다.

### Marked.js 비동기 처리

대용량 문서의 경우:

```javascript
// 비동기 파싱 (대용량 문서용)
marked.parse(markdown, { async: true })
    .then(html => {
        preview.innerHTML = html;
    });
```

---

## 마치며

### 핵심 기술 요약

| 기능 | 기술 |
|------|------|
| Markdown 파싱 | Marked.js |
| 코드 하이라이팅 | Highlight.js |
| HTML 정리 | DOMPurify |
| 문서 열기 | 드래그 앤 드롭 + FileReader |
| 영어 번역 | Google 번역(gtx) + DOM 텍스트 노드 치환 |
| 데이터 저장 | LocalStorage |
| 테마 전환 | CSS 변수 + disabled 속성 |

### 확장 가능성

1. **이미지 업로드**: Base64 인코딩 또는 외부 서비스 연동
2. **협업 편집**: WebSocket 실시간 동기화
3. **오프라인 지원**: Service Worker로 PWA 구현
4. **문단 단위 정렬**: 스크롤 비율 대신 원문·번역문의 같은 블록을 맞춰 대조

### 참고 자료

- [Marked.js 공식 문서](https://marked.js.org/)
- [Highlight.js 공식 문서](https://highlightjs.org/)
- [GitHub Flavored Markdown 명세](https://github.github.com/gfm/)
- [CommonMark 명세](https://commonmark.org/)

---

*작성일: 2026년 1월*
