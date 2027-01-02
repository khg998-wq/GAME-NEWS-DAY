# 🎮 Game News Day (GND)

**게임 소식 & 할인 노트** — 게임 소식과 할인 정보를 정리해서 올리는 **개인 블로그 저장소**입니다.
GitHub Pages로 바로 공개되고, 나중에는 매일 자동으로 소식을 모아 오는 자동화와 수익화(Google 애드센스 · 쿠팡 파트너스)까지 붙여 보는 것이 목표입니다.

- 블로그 주소: <https://khg998-wq.github.io/GAME-NEWS-DAY/>
- 저장소 주소: <https://github.com/khg998-wq/GAME-NEWS-DAY>

## 📁 폴더 구조

```
GAME-NEWS-DAY/
├── index.html              # 블로그 첫 페이지 (메인 화면)
├── posts/
│   └── 001-welcome.html    # 첫 글 (글은 여기에 번호 순서대로 추가)
├── scripts/                # 뉴스·할인 수집 등 자동화 스크립트를 넣을 폴더 (아직 비어 있음)
├── .github/workflows/
│   └── daily-check.yml     # 수동 실행해 보는 연습용 GitHub Actions 워크플로
└── README.md               # 지금 보고 있는 안내 문서
```

- **`index.html`** — 블로그 첫 화면입니다. 새 글을 올리면 여기에 카드를 추가해 링크합니다.
- **`posts/`** — 글 파일을 번호 순서대로 저장합니다. (`001-welcome.html`, `002-....html` ...)
- **`scripts/`** — 나중에 스팀 할인·게임 뉴스를 자동으로 모아 오는 코드를 넣을 자리입니다.
- **`.github/workflows/`** — GitHub Actions 자동화 설정을 넣는 자리입니다.

## ✅ 앞으로 할 일 체크리스트

- [ ] 관심 있는 게임 장르 정하기 (예: 인디 게임, RPG, 스팀 세일 등)
- [ ] 매일 스팀 할인 / 게임 뉴스 수집 자동화 만들기 (`scripts/` + Actions `schedule`)
- [ ] 모아 온 소식에 내 한마디 코멘트 붙이는 형식 정하기
- [ ] 글 템플릿 만들기 (`posts/001-welcome.html`을 복사해서 시작)
- [ ] GitHub Pages 동작 확인하기
- [ ] Google 애드센스 신청 조건 맞추기 (글이 어느 정도 쌓인 뒤에)
- [ ] 쿠팡 파트너스 가입하고 게임 주변기기 소개 글 연동해 보기

## 🚀 GitHub Pages

저장소의 **Settings → Pages**에서 Source를 `Deploy from a branch`, 브랜치를 `main` / `/ (root)`로 설정하면 아래 주소로 블로그가 열립니다.

👉 <https://khg998-wq.github.io/GAME-NEWS-DAY/>

## 🤖 Actions 맛보기

저장소의 **Actions** 탭에서 `daily-check` 워크플로를 골라 **Run workflow**를 누르면 실행됩니다.
지금은 수동 실행만 되고, 매일 자동 실행(`schedule`)은 워크플로 파일 안에 주석으로 꺼 두었습니다. 자동 수집이 준비되면 주석을 풀면 됩니다.
2027-01-02 직접 수정해 봄!
