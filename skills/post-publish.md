# skills/post-publish.md — GND 새 글 발행 표준 절차

GND 블로그에 새 글을 올릴 때는 아래 순서를 그대로 따릅니다. 중간 단계(특히 5~6단계)를 건너뛰면 검색·RSS에 글이 반영되지 않습니다.

## 0. 준비

```bash
git pull origin main
ls posts/   # 마지막 글 번호 확인 (예: 006-... 이면 새 글은 007)
```

기존 최신 글(`posts/`의 마지막 파일)의 `<head>`, CSS, 상단바/푸터 마크업을 템플릿으로 씁니다.

## 1. 사실 검증 (작성 전에)

- **출처**: 공식 발표(게임사·플랫폼 공지, 스토어 페이지, 공식 SNS) 또는 신뢰할 수 있는 매체 기사를 직접 확인합니다. 검색 요약이나 2차 블로그만으로 가격·날짜를 적지 않습니다.
- **한국어 지원**: 자막/음성/인터페이스 중 무엇이 지원되는지 공식 스토어 페이지나 공지에서 확인합니다. 확인되지 않으면 "확인되지 않음"이라고 씁니다.
- **가격**: 한국 스토어 원화 가격을 기준으로 하고, 할인 전후 가격·할인율·마감 시각(KST)을 함께 적습니다. 환율로 추정한 값은 추정임을 밝힙니다.
- **날짜·플랫폼**: 출시일·기간·플랫폼·등급(예: 에센셜/스페셜/프리미엄)을 공식 표기대로 적습니다.
- 확인되지 않은 루머는 본문에서 루머라고 명시합니다. 출처 URL은 본문 하단에 남깁니다.

## 2. 글 파일 작성 — `posts/00X-english-slug.html`

- 번호: 기존 마지막 번호 + 1 (`007`, `008` … 3자리)
- 파일명: 영문 소문자와 하이픈만 사용한 짧은 슬러그 (예: `007-summer-sale-picks.html`)
- 언어·문체: 한국어, 읽는 데 2~3분 분량, 핵심 요약·표·체크포인트·출처 링크 포함
- `<head>`에 반드시 포함:
  - `<title>… · Game News Day (GND)</title>`
  - `<meta name="description" content="…" />` (검색 결과에 보일 1~2문장 요약)
  - `<link rel="canonical" href="https://khg998-wq.github.io/GAME-NEWS-DAY/posts/00X-english-slug.html" />`
  - Open Graph: `og:type`=`article`, `og:title`, `og:description`, `og:url`
  - 기존 글과 같은 GA4 스니펫 (`G-RQ6FTTKWQQ`)
- 상단바에는 첫 페이지로 돌아가는 링크와 이전 글/다음 글 링크(있으면)를 기존 글과 같은 형태로 둡니다.
- 개인정보(실명·전화번호·개인 이메일·주소·학번)를 넣지 않습니다.

## 3. 메인 페이지 카드 추가 — `index.html`

`index.html`은 **통째로 다시 쓰지 말고** "최근 글" 목록 맨 위에 카드 하나만 추가합니다.
(`naver-site-verification` 메타 태그와 기존 카드가 그대로 남아 있어야 합니다.)

```html
<a class="card" href="posts/00X-english-slug.html">
  <div class="meta">
    <span class="tag">태그</span>
    <span>2027. 1. 3.</span>
  </div>
  <h3>글 제목</h3>
  <p>한두 문장 요약.</p>
  <span class="more">글 읽어 보기 →</span>
</a>
```

- `tag`는 기존 분류(예: `무료 배포`, `스팀 할인`, `신작 소식`, `구매 가이드`, `업데이트`) 중 맞는 것을 씁니다.
- 날짜 표기는 `YYYY. M. D.` 형식으로 기존 카드와 맞춥니다.

## 4. 사이트맵·RSS 갱신

### `sitemap.xml`

기존 글 항목들 **위(첫 번째 글 url 앞)**에 새 항목을 추가합니다.

```xml
  <url>
    <loc>https://khg998-wq.github.io/GAME-NEWS-DAY/posts/00X-english-slug.html</loc>
    <lastmod>2027-01-03</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
```

- 루트(`/`) 항목의 `<lastmod>`도 새 글 발행일로 갱신합니다.

### `rss.xml`

- `<lastBuildDate>`를 현재 발행 시각(KST, RFC 822 형식 예: `Sun, 03 Jan 2027 20:05:00 +0900`)으로 갱신합니다.
- `<channel>` 안 맨 위에 새 `<item>`을 추가합니다.

```xml
    <item>
      <title>글 제목</title>
      <link>https://khg998-wq.github.io/GAME-NEWS-DAY/posts/00X-english-slug.html</link>
      <guid isPermaLink="true">https://khg998-wq.github.io/GAME-NEWS-DAY/posts/00X-english-slug.html</guid>
      <pubDate>Sun, 03 Jan 2027 20:05:00 +0900</pubDate>
      <description>한두 문장 요약.</description>
    </item>
```

- 제목과 설명의 `&`, `<`, `>`는 XML 엔티티(`&amp;`, `&lt;`, `&gt;`)로 이스케이프합니다.

## 5. 커밋 전 검증

```bash
# XML 파싱
python3 -c "import xml.etree.ElementTree as ET; ET.parse('sitemap.xml'); ET.parse('rss.xml'); print('XML OK')"

# 모든 HTML에 GA4 포함
grep -L "G-RQ6FTTKWQQ" index.html about.html privacy.html posts/*.html

# 네이버 인증 태그 보존
grep -c "naver-site-verification" index.html

# 개인정보 패턴 (출력 없어야 정상)
grep -rnE "(01[016789]-?[0-9]{3,4}-?[0-9]{4}|[A-Za-z0-9._%+-]+@(gmail|naver|daum|kakao|hanmail)\.(com|net)|학번[ ]?[:：]?[ ]?[0-9]{6,})" --include="*.html" --include="*.xml" --include="*.md" .

# 변경 파일 확인 — 새 글, index.html, sitemap.xml, rss.xml만 바뀌어야 함
git status --short
```

## 6. 커밋·푸시

```bash
git add posts/00X-english-slug.html index.html sitemap.xml rss.xml
git commit -m "feat: publish post 00X <짧은 설명>"
git push origin main
```

## 7. 라이브 확인

GitHub Pages 배포까지 수십 초~1분 정도 기다린 뒤 확인합니다. 200이 아니면 잠시 후 다시 확인하고, 계속 실패하면 Actions/Pages 상태를 확인해 보고합니다.

```bash
curl -s -o /dev/null -w "%{http_code}\n" "https://khg998-wq.github.io/GAME-NEWS-DAY/posts/00X-english-slug.html"
curl -s -o /dev/null -w "%{http_code}\n" "https://khg998-wq.github.io/GAME-NEWS-DAY/"
```

## 8. 보고

- 글 번호·파일명·제목·커밋 해시·발행 날짜
- 라이브 링크와 HTTP 200 확인 결과
- 핵심 1줄 요약
