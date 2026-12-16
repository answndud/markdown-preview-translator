# 📝 Markdown Preview Translator - 한글 원본 + 영어 번역 대조 보기

마크다운 문서를 렌더링해 **원본과 영어 번역본을 나란히** 보여 주는 읽기 도구입니다. 화면 전체를 `원본 | English` 두 창이 채우고, 두 창의 스크롤이 함께 움직여 같은 부분을 대조하며 읽을 수 있습니다. 상단 도구 모음, 편집 창, 전체화면 모드는 없습니다.

## 🚀 사용 방법

1. `.md` 또는 `.markdown` 파일을 페이지에 드래그 앤 드롭하거나, 원본 창의 `파일 열기` 버튼으로 선택하거나, `붙여넣기` 버튼을 눌러 나온 칸에 글을 붙여넣기(페이지에 바로 Ctrl+V / ⌘V 해도 됨)
2. 왼쪽 창(파일 이름 표시)에서 원본, 오른쪽 `English` 창에서 번역본 확인
3. 한쪽을 스크롤하면 다른 쪽도 같은 문단으로 따라감

처음 방문하면 마크다운 전체 문법 예제가 표시되고, 마지막으로 연 문서는 다음 방문 때 그대로 복원됩니다. 화면 폭이 900px 이하이면 두 창이 위아래로 배치됩니다.

## ✨ 기능

- 🌐 **영어 번역**: 문서를 열고 약 1초 뒤 렌더링된 원본을 영어로 번역해 오른쪽 창에 표시. `다시 번역`으로 캐시를 비우고 새로 번역
- ↕️ **스크롤 동기화**: 두 창의 같은 문단이 같은 높이에 오도록 맞춰 대조하며 읽기
- 🖍️ **선택 동기화**: 한쪽 창에서 드래그해 선택하면 다른 창의 대응 부분도 선택된 것처럼 표시
- 👆 **문단 짝 표시**: 마우스를 올린 문단과 다른 창의 같은 문단에 옅은 배경 표시
- 📂 **문서 열기**: 드래그 앤 드롭, `파일 열기` 버튼(휴대폰 포함), `붙여넣기` 버튼으로 글 직접 붙여넣기
- 🐙 **GitHub Flavored Markdown (GFM)**: 표·체크박스·취소선, 제목 링크·각주·`> [!NOTE]` 알림
- 🧮 **수학 수식**: KaTeX로 LaTeX 블록·인라인 수식 표시
- 🎨 **코드 문법 하이라이팅** + 코드 블록별 `복사` 버튼
- 🛡️ **안전한 렌더링**: 마크다운 안의 HTML은 DOMPurify로 정리, 외부 링크는 새 탭으로 열림
- 💾 **자동 저장**: 마지막으로 연 문서를 LocalStorage에 보존
- 🌓 **라이트/다크 모드**: 운영체제 설정을 따름

## 🌐 영어 번역 안내

- Google 번역의 **무료 비공식 엔드포인트**(`translate.googleapis.com/translate_a/single?client=gtx`)를 사용합니다. API 키가 필요 없지만, 요청이 많으면 일시적으로 차단되거나 예고 없이 중단될 수 있습니다. 실패한 요청은 자동으로 두 번까지 다시 시도합니다. 그래도 실패하면 `English` 옆에 `번역 실패 (HTTP 429)`처럼 원인이 표시되고 직전 번역은 그대로 남습니다. 일부만 실패하면 번역된 부분은 보여 주고, 못 한 문장은 원문으로 둡니다. 잠시 뒤 `다시 번역`을 누르면 대부분 해결됩니다.
- **문서 내용이 Google로 전송됩니다.** 민감한 문서는 열지 마세요.
- 원본 언어는 자동 감지하고, 코드 블록·인라인 코드·수식은 번역하지 않습니다.
- 문단 단위로 번역해 문장 중간의 `**굵게**`, 링크 같은 서식도 문장과 함께 자연스럽게 번역합니다. 번역 결과에서 서식 위치를 되찾지 못한 문단만 서식 경계에서 나눠 번역합니다.
- 선택 동기화는 문단 안에서 글자 수 비율로 위치를 맞추므로, 문장 일부만 고르면 반대편 위치가 대략적일 수 있습니다.

## 🔗 GitHub Pages 접속 URL

https://answndud.github.io/markdown-preview-translator/

같은 `answndud.github.io`에 기존 Markdown Preview와 함께 배포해도 문서가 섞이지 않도록 LocalStorage 키에 `mpt-` 접두사를 붙입니다.

## 🎨 특징

- 정적 HTML 파일 하나로 구성 (서버 불필요)
- Marked.js, DOMPurify, Highlight.js, KaTeX 등 CDN 사용 (버전 고정 + SRI `integrity` 검증)
- Marked/DOMPurify를 불러오지 못하면 원본 창에 마크다운 원문을 텍스트로 표시하고 번역은 하지 않음

## 🔧 사용된 라이브러리

- [Marked.js](https://marked.js.org/) - Markdown 파싱
- [marked-gfm-heading-id](https://github.com/markedjs/marked-gfm-heading-id) - 제목 ID
- [marked-footnote](https://github.com/bent10/marked-extensions/tree/main/packages/footnote) - 각주
- [KaTeX](https://katex.org/) - LaTeX 수식 렌더링
- [Highlight.js](https://highlightjs.org/) - 코드 문법 하이라이팅
- [DOMPurify](https://github.com/cure53/DOMPurify) - 렌더링된 HTML 정리(XSS 방지)

## 📄 라이선스

MIT License
