# AGENTS.md — GND 작업 공통 규칙

이 문서는 **Game News Day (GND)** 저장소에서 일하는 모든 AI 코딩 도구(Claude Code, Codex, Gemini 등)가 공통으로 따르는 작업 원칙입니다.
도구별 진입 문서(`CLAUDE.md` 등)보다 이 문서가 우선이며, 작업을 시작하기 전에 끝까지 읽습니다.

- 저장소: `khg998-wq/GAME-NEWS-DAY`
- 라이브 주소: <https://khg998-wq.github.io/GAME-NEWS-DAY/>
- 블로그 성격: 게임 신작·업데이트·할인·무료 배포 소식을 한국어로 짧고 실용적으로 정리하는 개인 블로그 (GitHub Pages 정적 사이트, 빌드 도구 없음)

---

## 1. 4대 작업 원칙

1. **먼저 생각하고, 모호하면 질문한다.**
   - 바꾸기 전에 관련 파일을 먼저 읽고 현재 구조를 파악합니다.
   - 요구가 모호하거나 결과가 갈리는 지점(디자인, 글 번호, 범위)이 있으면 추측해서 진행하지 말고 질문합니다.
   - 새 기능·미니게임·블로그 개편처럼 규모가 있는 작업은 `skills/grill-me.md` 체크리스트로 기획 구멍부터 확인합니다.
2. **가장 단순한 방법을 먼저 쓴다.**
   - 이 사이트는 정적 HTML + CSS + GitHub Pages입니다. 프레임워크·빌드 도구·외부 JS 라이브러리를 새로 들이지 않습니다.
   - 기존 글에 이미 있는 CSS·마크업 패턴을 재사용하고, 중복 코드를 새로 만들지 않습니다.
   - 자동화가 필요하면 저장소 안의 작은 스크립트로 해결할 수 있는지 먼저 봅니다.
3. **요청받은 범위만 수정한다.**
   - 요청과 무관한 파일, 기존 글(`posts/*`), 문구, 스타일을 리팩터링하지 않습니다.
   - 기존 글의 오타·표현 수정은 별도 요청이 있을 때만 합니다.
   - `git status`로 변경 파일 목록이 요청 범위와 일치하는지 커밋 전에 확인합니다.
4. **검증까지 끝내야 작업이 끝난다.**
   - 수정 후 최소한 다음을 확인합니다: HTML 기본 구조, XML 파싱(`sitemap.xml`, `rss.xml`), 개인정보 미포함, 푸시 후 라이브 URL **HTTP 200**.
   - 실제 확인 결과만 보고합니다. 확인하지 못한 항목은 "미확인"이라고 명시합니다.

---

## 2. GND 프로젝트 필수 규칙

### 2-1. 추적 코드·인증 태그

- **GA4 측정 ID `G-RQ6FTTKWQQ`**: 루트의 모든 HTML(`index.html`, `about.html`, `privacy.html`, `posts/*.html`)과 새로 만드는 HTML 페이지의 `<head>` 또는 `</body>` 직전에 gtag 스니펫이 들어가야 합니다. 기존 스니펫 형태를 그대로 복사해 씁니다.
- **네이버 사이트 인증**: `index.html`의 `<meta name="naver-site-verification" content="..." />` 태그는 **삭제·변경하지 않습니다.** 검색 등록 상태를 증명하는 값이므로 `index.html`을 통째로 다시 쓰지 말고 필요한 부분만 고칩니다.
- 각 페이지의 `<link rel="canonical">`, Open Graph(`og:title`, `og:description`, `og:url`, `og:type`) 메타 태그를 유지합니다.

### 2-2. 새 글 발행 시 항상 함께 갱신

새 글을 올릴 때는 아래 세 곳이 **같은 커밋**에 들어가야 합니다. 절차는 `skills/post-publish.md`를 따릅니다.

1. `posts/00X-english-slug.html` — 새 글 (번호는 기존 마지막 번호 + 1, 3자리)
2. `index.html` — "최근 글" 목록 **맨 위**에 새 글 카드 추가
3. `sitemap.xml`과 `rss.xml` — 새 글 URL·날짜·제목·요약 동시 추가

`rss.xml`의 최신 항목이 맨 위에 오도록 순서를 유지합니다.

### 2-3. 개인정보 절대 금지

블로그는 공개 저장소이므로 아래 정보는 **어떤 파일에도** 적지 않습니다 (글, 코드 주석, 커밋 메시지, 문서, 테스트 예시 포함).

- 실명(운영자 본인·가족·지인·교수 등) — 운영자는 "GND 운영자" 또는 익명으로만 표기
- 전화번호, 주소, 개인 이메일
- 학교·학번·학과·성적 등 개인 신상 정보
- 계정 비밀번호, API 키, 토큰, 인증 값
- 문의 창구는 저장소의 GitHub Issues만 사용합니다.

이미 올라간 글에 개인정보가 보이면 임의로 고치지 말고 먼저 보고합니다.

### 2-4. 콘텐츠 신뢰 규칙

- 날짜·가격·플랫폼·한국어 지원 여부는 공식 발표 또는 신뢰할 수 있는 매체로 확인한 값만 적습니다.
- 확인되지 않은 루머는 루머라고 명시합니다.
- 가격은 한국 스토어 원화 기준을 우선하고, 기간 한정 정보에는 마감 시각(KST)을 씁니다.
- 출처 링크를 본문에 남기고, 외부 글·이미지를 그대로 복제하지 않습니다.

### 2-5. 건드리지 않는 것

- `index.html`, `about.html`, `privacy.html`, `posts/*`, `sitemap.xml`, `rss.xml`, `robots.txt`는 요청받은 범위만 최소 수정합니다. 특히 기존 글과 개인정보처리방침 본문은 별도 요청 없이 수정하지 않습니다.
- `.github/workflows/`가 있다면 내용을 임의로 바꾸지 않습니다.
- `main` 브랜치에 직접 푸시하되, `git pull origin main`으로 최신 상태를 먼저 맞춘 뒤 작업합니다.

---

## 3. 폴더 구조 요약

```text
GAME-NEWS-DAY/
├── index.html        # 첫 페이지 — 최근 글 카드 목록 (맨 위가 최신 글)
├── posts/            # 글 본문 HTML (001-welcome.html … 번호 순)
├── about.html        # 블로그 소개 및 문의 안내
├── privacy.html      # 개인정보처리방침 (GA4 쿠키 안내 포함)
├── sitemap.xml       # 검색엔진용 사이트맵
├── rss.xml           # RSS 2.0 피드
├── robots.txt        # 크롤링 허용 + 사이트맵 위치
├── skills/           # AI 작업용 절차 문서 (grill-me.md, post-publish.md)
├── scripts/          # 향후 자동화 스크립트 자리 (현재 안내 문서만 있음)
├── AGENTS.md         # 이 문서 — 공통 작업 규칙
├── CLAUDE.md         # Claude Code 진입 매뉴얼
└── README.md         # 사람을 위한 저장소 소개
```

---

## 4. 기본 검증 체크리스트

커밋 전 저장소 루트에서 실행합니다.

```bash
# 1) 작업 트리와 원격 최신 상태 확인
git pull origin main
git status --short

# 2) XML 파싱 확인
python3 -c "import xml.etree.ElementTree as ET; ET.parse('sitemap.xml'); ET.parse('rss.xml'); print('XML OK')"

# 3) 모든 HTML에 GA4 ID 포함 확인 (파일 수만큼 출력되어야 함)
grep -L "G-RQ6FTTKWQQ" index.html about.html privacy.html posts/*.html

# 4) 네이버 인증 메타 태그 보존 확인
grep -c "naver-site-verification" index.html

# 5) 개인정보 패턴 점검 (아무것도 출력되지 않아야 정상)
grep -rnE "(01[016789]-?[0-9]{3,4}-?[0-9]{4}|[A-Za-z0-9._%+-]+@(gmail|naver|daum|kakao|hanmail)\.(com|net)|학번[ ]?[:：]?[ ]?[0-9]{6,})" --include="*.html" --include="*.xml" --include="*.md" .
```

푸시 후에는 변경한 페이지의 라이브 URL로 HTTP 200을 확인합니다 (배포 반영까지 수십 초~1분 정도 걸릴 수 있음).

```bash
curl -s -o /dev/null -w "%{http_code}\n" "https://khg998-wq.github.io/GAME-NEWS-DAY/posts/00X-slug.html"
```
