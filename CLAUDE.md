# CLAUDE.md — Claude Code 진입 매뉴얼

GND(Game News Day) 저장소에서 Claude Code로 작업할 때 가장 먼저 읽는 문서입니다.

## 0. 시작 전에

1. **`AGENTS.md`를 먼저 끝까지 읽습니다.** 4대 작업 원칙, GA4·네이버 인증 태그, 개인정보 금지, 콘텐츠 신뢰 규칙이 모두 그쪽에 있습니다.
2. `git pull origin main`으로 최신 커밋을 받고 `git status`로 작업 트리를 확인합니다.
3. 요청 범위 밖의 파일(특히 기존 `posts/*`와 `privacy.html`)은 수정하지 않습니다.

## 1. 사이트 정보

| 항목 | 값 |
| --- | --- |
| 서비스명 | Game News Day (GND) — 게임 소식 & 할인 노트 |
| 저장소 | `khg998-wq/GAME-NEWS-DAY` |
| 라이브 URL | https://khg998-wq.github.io/GAME-NEWS-DAY/ |
| 호스팅 | GitHub Pages (`main` 브랜치 `/` 루트, 빌드 없음) |
| GA4 측정 ID | `G-RQ6FTTKWQQ` |
| RSS | https://khg998-wq.github.io/GAME-NEWS-DAY/rss.xml |
| 사이트맵 | https://khg998-wq.github.io/GAME-NEWS-DAY/sitemap.xml |

## 2. 작업별 진입점

| 하려는 일 | 참고 문서 |
| --- | --- |
| 새 기능·웹 미니게임·블로그 개편 기획 | `skills/grill-me.md` — 질문으로 기획 구멍을 먼저 찾습니다 |
| 새 글 발행 | `skills/post-publish.md` — 출처 검증부터 HTTP 200 확인까지 표준 절차 |
| 문체·구조 참고 | 가장 최근 글 `posts/006-ps-plus-january-2027-free-games.html`의 `<head>`, CSS, 카드 마크업 |

## 3. 주요 명령

```bash
# 최신 상태 받기
git pull origin main

# 변경 확인 및 커밋
git status --short
git add <변경 파일>
git commit -m "feat: ..."
git push origin main

# 라이브 응답 확인 (200이 나와야 함)
curl -s -o /dev/null -w "%{http_code}\n" "https://khg998-wq.github.io/GAME-NEWS-DAY/"
```

## 4. 검증 체크리스트 (작업 끝내기 전에)

- [ ] **XML 파싱**: `sitemap.xml`, `rss.xml`이 오류 없이 파싱됨
  `python3 -c "import xml.etree.ElementTree as ET; ET.parse('sitemap.xml'); ET.parse('rss.xml'); print('XML OK')"`
- [ ] **GA4**: 새로 만들거나 수정한 모든 HTML에 `G-RQ6FTTKWQQ` 포함
  `grep -L "G-RQ6FTTKWQQ" index.html about.html privacy.html posts/*.html` → 출력 없음
- [ ] **네이버 인증**: `index.html`의 `naver-site-verification` 메타 태그 그대로 존재
  `grep -c "naver-site-verification" index.html` → `1`
- [ ] **개인정보 grep**: 실명·전화번호·개인 이메일·주소·학번이 새 내용에 없음
  `grep -rnE "(01[016789]-?[0-9]{3,4}-?[0-9]{4}|[A-Za-z0-9._%+-]+@(gmail|naver|daum|kakao|hanmail)\.(com|net)|학번[ ]?[:：]?[ ]?[0-9]{6,})" --include="*.html" --include="*.xml" --include="*.md" .` → 출력 없음
- [ ] **HTTP 200**: 푸시 후 변경한 라이브 페이지가 200으로 응답
- [ ] **변경 범위**: `git status`에 요청받은 파일만 변경됨

## 5. 자주 하는 실수 방지

- `index.html`을 전체 재작성하지 말 것 — 네이버 인증 태그와 기존 카드가 사라질 수 있음. 새 카드만 목록 맨 위에 끼워 넣습니다.
- 새 글 발행 시 `sitemap.xml`·`rss.xml` 갱신을 잊지 말 것.
- 글 번호는 `posts/`의 마지막 번호 + 1 (현재 006번까지 있음).
- 문서·코드·커밋 메시지 어디에도 운영자 개인정보를 쓰지 않습니다. 문의처는 GitHub Issues로만 안내합니다.
