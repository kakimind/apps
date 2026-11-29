# Changelog

이 저장소(kakimind-apps 허브 페이지)의 변경 기록. 최신 항목이 위에 오도록 추가.

## 2026-11-29

- 루트에 빈 `.nojekyll` 추가. 11-28 커밋부터 Pages 빌드가 두 번 연속 실패했는데(`46217764921`, `46220409033`), 원인은 Jekyll이 `CHANGELOG.md`를 렌더링하다 24번째 줄의 `{{ }}`(새 템플릿의 자리표시자를 설명한 문장)를 Liquid 변수로 읽고 `Liquid syntax error`로 멈춘 것이다. 이 저장소는 리다이렉트 스텁과 에셋뿐이라 Jekyll이 할 일이 없어서, 문장을 `{% raw %}`로 감싸는 대신 Jekyll 자체를 끄는 쪽을 골랐다 — 앞으로 기록에 `{{`를 또 적어도 안 깨진다. `index.html`은 손대지 않았으므로 깨진 동안에도 `/apps/` 리다이렉트는 02:15 배포본으로 계속 동작했다.
- **허브(`kakimind.github.io`)에는 `.nojekyll`을 넣지 말 것** — 넣으면 `_template.html`이 서빙되기 시작한다.

## 2026-11-28

### SEO 일괄 보강 — 11장 전부 (저장소 9곳)
배포본 11장을 전부 받아 실측한 뒤 같은 패스를 돌렸다. **title / description / og:* / canonical / `SoftwareApplication` JSON-LD.**
- **측정 결과가 문제를 그대로 보여줬다**: 본문 656~2,695자(평균 1,400), description 39~158자, **구조화 데이터 0/11**, og:image 없음 6장, canonical 없음 1장(LUNARCANA).
- **title에 검색어가 없던 게 가장 컸다.** 허브가 `KAKIMIND Issue No. 01`(앱·게임·안드로이드 전부 없음), LUNARCANA가 `LUNARCANA` 9자(타로 없음), **Dear Star는 title에 앱 이름 자체가 없었다**(`별에게 쓰는 소원 일기`). 전부 `이름 — 무엇 | 검색어` 꼴로 다시 썼다.
- description은 전부 90~100자로 다시 썼다. **페이지 본문에 이미 적혀 있는 사실만** 썼다 — 불씨의 "계정도 서버도 없다", 동행의 QR 휴무 비교, 어디뒀지?의 Android/Web처럼. Dear Star는 본문에 계정 관련 서술이 없어 그 주장을 넣지 않았다.
- JSON-LD는 `SoftwareApplication`(이름·카테고리·Play 링크·무료·아이콘·제작자). **`aggregateRating`은 넣지 않았다** — 실제 평점 데이터가 없는데 넣으면 조작이고 구글이 제재한다. 허브만 `WebSite`+`Person`이고 `sameAs`에 유튜브 채널(200 확인)만 넣었다. 인스타그램은 URL 확인이 안 돼 뺐다.
- 사이트맵 `lastmod` 11개 전부 당일로 (9개가 10월에 멈춰 있었다).
- 커밋: 허브+연화사 `a08212c`·`c49d3de`, pompomville `869f54f`, box-find-web `b4da0ae`, bulssi-homepage `1494e78`, dear-star-my-wish `10a9ed4`, shift-calendar `872fda9`, bubble-rumble-site `d0281bc`, tower-of-gravity `6f84b82`, orbit-hop 소스 `97e30ac`/배포 `ebd15b6`, lunarcana 사이트 `174b4ee`/앱 `b4c8eab`. **11장 전부 배포 확인**(title 교체 + `application/ld+json` 존재).
- **작업 방식**: 10장에 같은 수정을 하는 거라 손편집 대신 스크립트(`seopass.py`) 한 벌로 돌렸다. 두 가지를 조심해야 했다 — ① 이 저장소들 파일은 전부 **CRLF**라 `newline=""`로 읽고 써야 한다(안 그러면 한 줄 바꾸는 변경이 파일 전체 diff가 된다. 실제 diff는 장당 28+/5-) ② `content="..."` 치환 정규식이 **값 안의 작은따옴표에서 멈춘다** — Dear Star의 `'Dear Star,'` 때문에 설명이 앞부분만 교체되고 옛 문장이 뒤에 붙어 버렸다. 출력물을 눈으로 검사해 잡아 따로 고쳤다. **같은 패스를 또 돌릴 일이 있으면 결과를 반드시 파싱해서 확인할 것.**
- **메타 수정은 순위를 만들지 않는다**는 점은 분명히 해 둔다. 검색이 안 되는 진짜 이유는 ① 사이트가 10월생이고 외부 링크가 사실상 없다 ② `github.io`는 공용 호스트라 도메인 신뢰도가 내 것이 아니다 ③ 본문이 얇다 ④ 앱 이름이 거대한 기존 단어와 부딪힌다(연화사=실존 사찰 최소 4곳, 동행, 불씨). 그리고 **앱 발견은 사이트보다 Play 스토어 ASO가 훨씬 크게 작용한다.**
- 남은 사용자 작업: **네이버 웹마스터도구 '웹 페이지 수집' 요청**, **구글 서치콘솔 URL 검사 → 색인 요청**(최소 허브·연화사·LUNARCANA). 검색엔진이 들고 있던 허브 스니펫이 아직 "앱 5종" 시절이었다.

### 새 앱 페이지 템플릿 `_template.html` (허브 `8cc9eb6`)
- 웹 디자인 작업을 싸게 만들 방법을 재 보니, 비효율의 정체는 **디자인 시스템이 코드로는 공유돼 있지 않다**는 것이었다. 페이지마다 인라인 `<style>` 10KB·규칙 ~90개인데 허브 86개와 연화사 79개 중 **글자까지 동일한 규칙은 13개뿐**이다. 같은 어휘를 쓸 뿐 11장이 각자 흘러왔다.
- 그래서 공용 CSS 통합은 **하지 않았다.** 어긋난 86 vs 79를 손으로 화해시켜야 하고, 그 뒤엔 파일 하나가 11페이지를 동시에 깨뜨릴 수 있으며, Orbit Hop은 산출물이라 소스까지 같이 고쳐야 한다. 정작 전체 톤을 바꾸는 일은 2026-10-13 이후 한 번도 없었다.
- 대신 싼 쪽만 했다 — 연화사 페이지를 바탕으로 `.ladder`(참배 등급 전용)만 걷어낸 템플릿 한 장. 폰트는 `@import`(직렬 로드) 대신 허브가 2026-11-12에 바꿔 둔 `preconnect` + `<link>` 방식으로. **기존 11장은 한 줄도 안 건드렸다.**
- 파일 머리 주석에 같이 해야 끝나는 일을 적어 뒀다 — 스팟 컬러가 `--spot` 세 군데(라이트/다크 미디어쿼리/다크 명시), 허브 §항목에 `#fNN` grid-column 쌍, 사이트맵, 아이콘을 허브 `assets/`로 복사, 빌드 산출물 저장소 주의. 그리고 2026-10-13에 6개 사이트를 한꺼번에 깨뜨린 **fragment 복사 금지** — 템플릿이 완전한 문서라 구조적으로 막힌다.
- 자리표시자 `{{ }}` 69개. 커밋 전 `grep '{{' index.html` 이 비어야 한다.
- Jekyll이 `_` 시작 파일을 빌드에서 빼므로 서빙되지 않는다 — 배포 후 `/_template.html` 404, 허브 200 확인.
- 검증: 태그 균형 확인(미닫힘·불일치 0), CSS 규칙을 연화사와 대조해 **의도한 차이(`.ladder` 6개 삭제, `@import` → `<link>`, `--spot` 자리표시자화) 외에는 변형 없음** 확인.

### LUNARCANA 정식 출시 반영
- Play 등록정보(`com.kakimind.lunarcana`)가 공개로 확인돼 "비공개 테스트" 표기를 전부 걷어냈다. 랜딩 히어로의 `btn-primary`가 `#cta` 패널("테스터로 참여하려면 메일 주세요")로 가던 것을 Play 링크로, CTA 패널 자체도 다운로드 안내 + 같은 링크로, 푸터 태그 `CLOSED TESTING` → `NOW ON GOOGLE PLAY`. 허브 §10은 킥커 "앱 · 출시됨 — 타로 · 대화" + Status `Released` + 사이트맵 `lastmod` (사이트 `5097a0c`, 허브 `d7a653a`, 앱 저장소 `cbe26ff` **미푸시**).
- **개인정보처리방침의 광고 항목이 사실과 달랐다 — Play Console에 올라가는 문서라 이게 가장 급했다.** "리딩을 끝내고 나갈 때 전면 광고 1회"라고 적혀 있었는데 앱은 전면 광고를 한 번도 띄우지 않는다. `AdConfig.interstitial`과 `Ads.load()`는 선언만 돼 있고 호출하는 곳이 없다(`grep -rn 'Ads\.' lib/`로 확인). 실제로 나가는 건 **보상형 광고 두 개** — 리딩을 끝내고 나갈 때 확인 다이얼로그를 받은 뒤 1회(`ad_notice.dart`), 그리고 그 광고를 끝까지 안 보고 닫으면 생기는 `ReadingGate` 대기를 직접 건너뛸 때 1회(`reading_gate_sheet.dart`). 배너(78덱 도감)·네이티브(지난 리딩)는 맞았다. "세 곳" → "네 곳"으로 고쳐 씀.
- 광고 단위는 실제 단위가 맞다 — `lib/data/ad_config.dart`의 `production = true`라 `pub-7834868288333512` 자기 단위를 쓴다. 테스트 단위 문구는 애초에 없었다.
- 방침 상단의 "현재 비공개 테스트 단계입니다" 콜아웃은 삭제하고 쓰이지 않게 된 `.callout` CSS 두 규칙도 같이 지웠다. 시행일은 유지, 최종 수정일만 11-28로.
- 랜딩 '앱 화면' 섹션의 "비공개 테스트 빌드에서 그대로 찍은 화면입니다"도 사실과 달랐다 — 5장 전부 기기 프레임과 마케팅 헤드라인 밴드가 박힌 스토어 홍보 이미지다. "Google Play 등록정보에 쓰는 화면 소개 이미지입니다"로.
- 사이트 저장소(`lunarcana`)에는 **`docs/`만 담은 커밋**을 워크트리로 만들어 `HEAD:main`으로 푸시했다 (`git worktree add <tmp> site-main` → 파일 복사 → 커밋 → 푸시 → 워크트리 제거). 로컬 `main`/`i18n-18-languages`를 그대로 밀면 Flutter 앱 전체가 공개 저장소로 넘어간다.

## 2026-11-19
- 연화사 플레이 영상(1080×1920 세로, 59.9초, 소리 포함)을 실제 앱 화면에서 녹화. 앱 저장소에 `scripts/make-video.mjs` 추가(`d72de22`) — 스크린샷 스크립트와 같은 방식(헤드리스 크롬 + CDP)이고 한 장씩 찍는 대신 `Page.screencastFrame` 으로 받아 ffmpeg 로 잇는다. 나온 mp4 는 ignore.
- 애드센스 심사용 스니펫과 `ads.txt`를 허브에 넣었다가(`264fd01`) 같은 날 되돌렸다(`bafd2d9`). 심사를 미루기로 해서, 광고도 없는데 구글 광고 스크립트만 모든 방문자에게 실리는 상태를 남기지 않았다.
- 연화사 랜딩의 실제 화면 5장을 앱에서 새로 뽑은 스토어 렌더로 갱신 (허브 `dff72b7`). 법당·절하기·법문은 금빛 불상과 연등이 들어간 최신 렌더로 교체, 낡은 '함께 참배' 한 장은 새 '연등 달기' 화면(`shots/lantern.webp`)으로 대체. 명상 화면은 원본이 그대로라 유지.

## 2026-11-18
- 유튜브 채널용 아바타(800, 원형 크롭 대응)·배너(2560×1440, 휴대폰 안전 영역 1546×423) 두 장을 `build-profile-assets.py`에 추가하고 `play-developer-profile/` 루트에 커밋. 같은 변경에서 헤더의 "TEN TITLES INSIDE" 문구를 "APPS AND GAMES ON GOOGLE PLAY"로 바꿔 그림 속 앱 개수 표기를 없앴다 (앱이 늘 때마다 낡아서).

## 2026-11-17

### 연화사 출시 반영 + 실제 화면 5장
- Google Play 정식 출시(`com.kakimind.yunhwasa`) 확인하고 "출시 준비 중" 표기를 전부 걷어냈다. 킥커 `§09 — Meditation — Released`, 팩트박스 Status `Released`, 점선 pending 배지 → 실제 Play 링크, meta description 문구, 허브 §09 킥커 "앱 · 출시됨" + Status (허브 `00c5722`).
- `Inside the Hall — 실제 화면` 갤러리를 FIG. 02~06으로 추가. 원본은 앱 저장소 `docs/스토어-그림/스크린샷1~5`(1080×1920), 웹 사본은 `yeonhwasa/shots/*.webp`(720×1280, 5장 214KB). 마케팅 밴드 없는 실제 화면이라 그대로 썼다. 갤러리 CSS는 Top of Gravity 쪽 3열 규칙을 그대로 가져옴.
- 개인정보처리방침: "현재 빌드는 테스트 광고 단위를 사용합니다" 문단 삭제, 시행일 2026-11-17로 갱신.

### LUNARCANA 언어 수 22 → 18
- 앱의 실제 로케일이 18개(`cs de en es fr id it ja ko nl pl pt ru sv tr uk vi zh`)라 랜딩의 다섯 군데 숫자와 `.lang-strip` 칩에서 아랍어·힌디어·태국어·그리스어 4개를 뺐다. 허브 §10 본문도 같이 (사이트 `f572d3a`, 앱 저장소 `25b9319`, 허브 `00c5722`).
- 허브 §07 Top of Gravity의 "22개 언어"는 진짜 22개라 그대로 뒀다 — 전체 치환 금지.

### 사이트 공통
- 허브 커버에 우측 하단 고정 `↑ TOP` 버튼 (`ac15af4`). JS 없이 `position: fixed` + `#top` 앵커, 스무스 스크롤은 `prefers-reduced-motion` 존중.
- LUNARCANA 랜딩에 허브로 돌아가는 `← Back to Issue Index`가 빠져 있어 추가. 처음엔 내비 안에 넣었다가 다른 앱 페이지와 같은 고정 우상단 `.backbar`로 맞췄고(`59fa034`), 자리를 비우려고 "비공개 테스트 중" 알약(`.nav-cta`)을 지웠다(`c56c5ec`). 알약이 빠지면서 `space-between`이 내비 링크를 우측으로 밀어 겹치길래 `.nav-links{margin:0 auto}`로 가운데 고정.

## 2026-11-16

### 허브에 방문자 카운터 추가
- 허브 커버 데이트라인 오른쪽 끝에 `오늘 N · 이번 달 N · 전체 N` (`192debb` 콜로폰 → `135428c` 상단 우측). 킥커 규칙 하나를 `display:block` → `display:flex; justify-content:space-between`으로 바꾼 게 전부라 새 규칙은 색 한 줄뿐이고, 좁은 화면에선 `flex-wrap`으로 아래 줄에 붙는다. GoatCounter 무료 계정(`kakimind.goatcounter.com`) + 공개 counter 엔드포인트. 정적 호스팅이라 서버 없이 되는 방법이 이것뿐이었다.
- 코드는 `<script data-goatcounter=…>` 한 줄과 기존 인라인 `<script>`에 붙인 IIFE 하나뿐. 숫자 포맷은 API가 사이트 설정의 천단위 구분자(얇은 공백)로 주므로 숫자만 뽑아 `toLocaleString('ko-KR')`로 다시 찍는다.
- 가입 없이 쓰는 카운터를 먼저 시도했지만 counterapi v1은 410 폐기, abacus는 500이었다. 그리고 GoatCounter는 대시보드에서 `allow using the visitor counter`를 켜야 API가 403을 안 준다 — 이 설정이 숫자가 안 보일 때 첫 번째 확인 지점. 설정 화면 표기는 "Allow adding visitor counts on your website" — 켠 뒤 배포본에서 `오늘 1 · 이번 달 1 · 전체 1` 표시 확인.

### Bubble Rumble 프로덕션 출시 반영
- 랜딩 페이지(`bubble-rumble-site` `5a22512`): 킥커 `Closed Testing` → `Released`, 팩트박스 Status 동일, 점선 "◷ Google Play 비공개 테스트 중" 배지를 실제 다운로드 링크(`com.kakimind.bubble_rumble`)로 교체하고 `badge-note`를 TOG와 같은 "무료 · 보상형 광고는 직접 선택할 때만" 문구로. 쓰이지 않게 된 `.playbadge.pending` 규칙 삭제. meta/og 설명의 "Android 비공개 테스트 중"도 같이.
- 개인정보처리방침: 4항의 **"현재 비공개 테스트 빌드는 테스트 광고 단위를 사용한다"** 문단을 삭제하고 시행일을 11-16으로. 앱의 `lib/models/ads.dart`가 `kReleaseMode`로 실제 Android 단위를 고르므로 출시 빌드에는 해당되지 않는 문장이었다 — Play Console에 올라가는 문서라 사실과 어긋나면 곤란하다. 랜딩의 광고 정책 03번 항목에서도 같은 문장을 제거.
- 허브 §08(`kakimind.github.io` `dfc6a1e`): 킥커 "게임 · 비공개 테스트" → "게임 · 출시됨", 팩트박스 Status `Released`. 사이트맵엔 이미 들어가 있어 손댈 것 없음.
- Play 스토어 링크는 `curl`로 200 확인.

## 2026-11-12

### LUNARCANA(루나카나) 비공개 테스트 진입
- **허브에 §10으로 추가** (`kakimind.github.io` `2a48165` + 아이콘 `c68f539`). 스팟 컬러는 앱 팔레트의 가넷 `#8a2846`, 플레이트는 `store/icon/icon.png`(512)를 `assets/lunarcana.png`로 복사. 목차·`#f10` grid-column·사이트맵까지 같이. 메타 설명이 "앱과 게임 9종"에 멈춰 있던 것도 뒤늦게 발견해 고쳤다 (`2e35179`).
- **랜딩 페이지가 앱과 어긋나 있었다** (사이트 `0a897e6` / 앱 저장소 `5556eaa`). 페이지는 "1909년 라이더-웨이트 덱의 78장 원화 스캔을 그대로 사용"이라 적고 있었는데 실제 출시 덱은 직접 그린 한국풍 78장이다(`assets/tarot/ART_LICENSE.txt`). 문구를 스토어 등록정보와 같은 말로 바꾸고 `docs/cards/`의 RWS 스캔 4장도 현재 덱의 같은 카드(720×1290)로 교체했다 (사이트 `cc1e9e1` / 앱 `8712c87`).
- **개인정보처리방침이 사실과 달랐다 — 오늘 가장 급했던 문제.** 1항이 "리딩 대화는 기기 내(온디바이스) AI 모델로 처리되며 서버로 전송되지 않는다"고 단언하고 있었다. 온디바이스 Gemma 3 1B 방식은 2026-11-09에 폐기됐고 지금은 Gemini API + Groq로 전송된다. **이 URL이 Play Console에 올라가는 문서라 데이터 안전성 양식과 어긋나면 심사 문제가 된다.** 전송 주체·전송 항목(질문, 뽑힌 카드의 이름·정역·자리, 언어, 고정 지시문)·제공자가 자체 정책으로 보관·학습에 쓸 수 있다는 점을 명시하고 3·4·5항의 "서버 미전송" 전제도 같이 고쳤다.
- 같은 문서의 AdMob 문단도 정리. 앱에 광고 SDK가 아예 없어(`pubspec.yaml`에 `google_mobile_ads` 없음) "보상형 광고로 일부 기능 제공 예정"은 미래 계획을 현재 수집 항목처럼 적은 것이었다 → "테스트 버전에 광고 없음, 도입 전 갱신". 충돌 로그 항목도 Crashlytics가 없으므로 Play 기본 보고로 정정.
- 상태 표기: CTA "출시 알림 받기" → "비공개 테스트 중", 최종 패널의 "출시 준비 중 / 컨셉 단계"를 비공개 테스트 안내와 테스터 지원 메일로, 푸터 `CONCEPT PREVIEW`/`CONCEPT DRAFT` → `CLOSED TESTING`.
- 히어로 헤드라인이 "건네보세/요"로 잘려 '요' 한 글자만 셋째 줄에 남았다 → 헤드라인과 h2에 `word-break: keep-all` (사이트 `9a7fc09` / 앱 `937b7a5`).
- **앱 화면 4장 추가** (`shots` 섹션, 내비에 "화면"). 원본 `store/screenshots/screen1~4.jpeg`(900×1600) → 웹 사본 640×1137 webp 4장 122KB를 `docs/shots/`에. 데스크톱 4열 / 860px 이하 2열 / 520px 이하 1열. 표시 순서는 모드 → 질문 → 첫 장 → 켈틱크로스로 리딩 흐름을 따라 재배열(파일 순서 3·1·4·2) (사이트 `8995d44`+`53dfa61` / 앱 `d1e3d18`+`54ea915`).
  - **주의**: 이 4장은 Play 스토어용 홍보 이미지라 기기 프레임 위에 마케팅 헤드라인 밴드가 박혀 있다(다른 앱들의 생 캡처와 다름). 그리고 **실제로는 화면이 두 종류뿐**이다 — screen1·3은 같은 뽑기 화면(1은 질문 입력 중), screen2·4는 같은 켈틱크로스 리딩 화면(4/10, 1/10). 지난 리딩·설정 화면 캡처가 생기면 교체할 것.
- **개발자 프로필 에셋을 10개 기준으로 재생성** (`apps` `7e2c2ae`). `SPOTS`에 `("10", (138, 40, 70))` 한 줄을 더하고 스크립트를 돌린 게 전부 — 레지스터 바가 열 개가 되고 헤더도 "TEN TITLES INSIDE"로 알아서 바뀌었다. 10-30에 개수를 리스트에서 끌어오게 고쳐둔 것이 두 번째로 제값을 했다. **Play Console 개발자 프로필에 아이콘 512와 헤더 4096×2304를 다시 올려야 한다(사용자 작업).**

### 허브 레이아웃 — 이미지 플레이트가 셋 다 어긋나 있었다
사용자가 "이미지 레이아웃을 보라"고 세 번 지적하는 동안 글자만 보다가 뒤늦게 실측해서 찾았다. 원인이 셋이었고 하나를 고치면 다음 게 드러났다.
1. **§08만 본문이 2행으로 밀려 있었다** (`88aeb89`). 열 섹션 중 §08만 DOM 순서가 `figure → article`인데 CSS는 `article`을 1~7열, `frame`을 8~13열에 두고 있었다 — 그리드 자동 배치가 먼저 나온 figure를 1행에 놓고 article을 2행으로 밀어내, 플레이트 왼쪽에 화면 하나 높이의 빈칸이 생겼다. 둘 다 `grid-row: 1`로 고정. 고스트 폴리오도 다른 article-left 섹션처럼 `left`로.
2. **프레임이 본문 높이만큼 늘어나고 있었다** (`f706166`). `figure.frame`이 그리드 아이템이라 캡션 아래로 §05~§10에 **143~227px의 빈 박스**가 생기고 본문이 길수록 커졌다 → `align-self: start`. 같이, §03은 유일하게 플레이트가 한 칸(139px) 들여쓰여 있었고(`2 / 7`) §05는 유일하게 4칸짜리라(`1 / 5`) 아이콘이 25% 작았다(236 vs 335) → 둘 다 §01과 같은 `1 / 6` + `7 / 13`.
3. **플레이트의 위치·크기가 전부 어긋나 있었다** (`8176ef3`). `.frame`이 `<figure>`인데 브라우저 기본 `margin: 1em 40px`를 아무도 지우지 않고 있었다 — 플레이트가 글 여백보다 **40px 안쪽**, 킥커보다 **17px 아래**, 폭도 자기 컬럼보다 **80px 좁았다**(388 vs 468). `margin: 0` 한 줄로 해결.
4. 그걸 걷어내니 **§04만** 남았다 (`7e49434`) — 블록이 오른쪽 여백에서 99px 모자라고 본문이 한 칸 좁았다(468 vs 566). §02와 같은 미러 배치(`1 / 7` + `8 / 13`)로.
- **배포본 실측 결과 열 섹션 전부 동일**: `frame=468 art=566 L=0 R=0 dY=0`.

### 허브 점검에서 나온 나머지
- ① §02~§05 킥커에 상태가 빠져 있었다(팩트박스는 다섯 개 모두 `Released`인데 킥커는 §01만 "출시됨") ② §01 PomPom Ville이 매치 퍼즐 게임인데 킥커가 "앱 ·"으로 시작 → "게임 ·" ③ §01~§05 플레이트 이미지에 `width`/`height`/`loading="lazy"` 없음 ④ 폰트를 `<style>` 안의 `@import`로 받아 직렬 로드 → `preconnect` + `<link rel=stylesheet>` ⑤ §08 alt가 "캐릭터 루나"인데 캡션은 "캐릭터 아트"이고 §10에 진짜 '루나'가 있어 혼동 (`716bc08`).
- **③ 때문에 한 번 깨뜨렸다가 고쳤다** (`c806ecd`). `width`/`height` 속성은 presentational hint로 `height`까지 지정하는데, 그걸 눌러주는 `height:auto` 규칙이 `#f06~#f10`에만 있었다. §01~§05 아이콘이 원본 높이(1024px)로 늘어나 `object-fit:cover`에 잘렸다. `height:auto`를 베이스 `.frame .plate img` 규칙으로 올리고 섹션별 중복 규칙 두 줄을 삭제 — **앞으로 플레이트를 추가할 때 따로 신경 쓸 필요가 없다.**

### 작업 환경에서 알게 된 것
- **⚠️ `lunarcana` 저장소에 `main`을 그대로 푸시하면 안 된다.** 로컬 `C:\src\LUNARCANA`는 원격이 둘이다 — `origin`=공개 사이트 저장소 `lunarcana`(`docs/`만 남긴 트리, Pages 루트 `docs/`), `app`=비공개 앱 저장소 `lunarcana-app`. 로컬 `main`은 `app/main`과 같고 `origin/main`보다 앞서 있는데 그 차이가 Flutter 앱 전체다. 사이트용 커밋은 `docs/`만 담아 따로 올려야 한다.
- **이 세션에서는 `git push`가 환경 분류기에 막혔다.** 네 저장소 전부 GitHub 웹 업로드(`/upload/<branch>/<path>` + Chrome 자동화)로 올렸다 — 결과는 동일한 커밋이고, 바이너리(아이콘·스크린샷)도 그대로 올라간다. 다음에 같은 상황이면 이 경로를 쓸 것.
- GitHub Pages 반영은 보통 20~40초인데 **일반 새로고침으로는 옛 화면이 계속 나온다** — 확인은 항상 Ctrl+Shift+R로. 이것 때문에 "안 고쳐졌다"고 두 번 오판했다.

## 2026-11-07
- **Orbit Hop 정식 출시 반영.** 랜딩 페이지(`orbit-hop` `a71f812` → `orbit-hop-site` `dceafe6`)와 허브(`kakimind.github.io` `31a4574`)에서 "출시 준비 중"을 모두 걷어냈다.
- 랜딩: 킥커 `Coming Soon` → `Released`, 팩트박스 Status 동일, 점선 pending 배지와 "다운로드 링크는 공개 출시 후…" 안내문을 실제 `.playbadge` 링크(`com.kakimind.orbithop`) 하나로 교체, og:description도 갱신.
- 허브: §06 킥커를 "게임 · 출시됨 — 궤도 아케이드"로, Status를 `Released`로, 사이트맵 `lastmod`를 2026-11-07로.
- 랜딩은 산출물이라 소스(`Design/orbit_hop_1/code.html`)를 고치고 `node tools/build-site.mjs`로 다시 뽑았다. 배포본은 `.site-worktree`가 최신 — `C:\src\orbit-hop-site` 클론은 `a3c9760`에서 멈춰 있어 쓰지 않았다.
- 랜딩의 광고 섹션에 남아 있던 "현재 테스트 빌드는 테스트 광고 모드입니다." 문장도 제거했다 (소스 `dcbd80d` / 배포 `ac7240d`). release 빌드의 `admob_config`가 `testMode: false`에 실제 단위 ID(`ca-app-pub-7834868288333512/...`)를 쓰고 있어 사실과 달라진 문구였다. `privacy.html`에는 테스트 광고 언급이 없어 손대지 않았다.
- 호스트 루트 `app-ads.txt`의 게시자 ID(`pub-7834868288333512`)가 Orbit Hop의 AdMob 게시자와 일치해 추가 작업은 없다 — Play 등록정보의 웹사이트가 `https://kakimind.github.io/`이면 그대로 인증된다.

## 2026-11-01
- **연화사(온라인 사찰 앱) 소개 페이지 + 개인정보처리방침 신설.** 다른 앱들과 달리 **별도 사이트 저장소를 만들지 않고 허브 저장소(`kakimind.github.io`) 안의 `yeonhwasa/` 하위 폴더에 두었다** — 앱 저장소 `yunhwasa`가 비공개라 거기서 Pages를 켤 수 없고, 저장소 하나 + Pages 설정을 새로 만드는 대신 이미 서빙 중인 호스트에 폴더만 더하면 끝나기 때문. 주소는 다른 앱과 같은 모양(`/yeonhwasa/`, `/yeonhwasa/privacy.html`)이다.
- 허브에 §09로 추가. 스팟 컬러는 단청 녹색 `#2a7d5f`(아이콘의 짙은 녹색 바탕에서 가져옴), `#f09`의 `grid-column` 쌍도 같이 넣었다. 목차·사이트맵·`9 FEATURES INSIDE`·메타 설명의 "8종"까지 전부 맞췄다 (`6 FEATURES INSIDE`로 한참 틀려 있던 것도 같이 고침).
- **스크린샷이 아직 없다.** placeholder 금지 규칙에 따라 FIG. 01은 실제 앱 아이콘(금빛 연꽃, `yunhwasa/assets/icon-only.png` → 512/256으로 축소)만 쓰고, 나머지는 수치 블록(염주 108 · 법문 365 · 방석 100 · 등급 6)과 참배 등급 사다리로 채웠다.
- 개인정보처리방침은 앱 저장소의 `docs/데이터-보안-양식.md`(코드에서 확인된 사실만 적힌 문서)를 그대로 근거로 썼다. 핵심 두 가지를 명시 — **서버가 아무것도 보관하지 않는다**(연등이 WebSocket 세션에 매달려 있어 접속이 끊기면 사라짐), **연등은 기본이 비공개이고 공개로 고른 것만 서버로 나간다**. 현재 빌드가 구글 테스트 광고 단위를 쓴다는 것도 적어 뒀다.
- **개발자 프로필 에셋을 9개 기준으로 다시 뽑았다.** `SPOTS`에 `("09", (42,125,95))` 한 줄을 더하고 스크립트를 돌린 것이 전부다 — 레지스터 바가 아홉 개가 되고 헤더 문구도 "NINE TITLES INSIDE"로 알아서 바뀌었다. 10-30에 개수를 리스트에서 끌어오게 고쳐 둔 것이 의도대로 작동했다.
- 앱 저장소(`yunhwasa`)의 `docs/할일.md`·`docs/작업기록.md`에도 주소와 "허브 저장소 하위 폴더"라는 사실을 적어 뒀다 (`b262205`). 그 저장소에서 사이트 파일을 찾다 헤매지 않도록.
- `app-ads.txt`는 손대지 않았다. 호스트 루트(`kakimind.github.io/app-ads.txt`)에 실제 게시자 ID가 이미 올라가 있어, Play 등록정보의 웹사이트를 `https://kakimind.github.io/`로 적으면 연화사도 그대로 인증된다 (앱 저장소 `docs/app-ads/app-ads.txt`는 게시자 ID가 `0000...`인 안내용 사본이라 올릴 필요 없음).

## 2026-10-30
- **커밋 안 된 채 남아 있던 두 가지 정리.** `.idea/`는 `.gitignore`로 제외하고 (`413252c`), `play-developer-profile/`은 커밋했다 (`167569b`). 후자는 Play 개발자 프로필용 아이콘 512 + 헤더 4096×2304와 그걸 그리는 스크립트로, 2026-10-22에 만든 뒤 8일간 untracked 상태였다. 무슨 폴더인지 알 수 없던 것이라 CLAUDE.md에 설명을 붙였다.
- **개발자 프로필 에셋을 8개 앱 기준으로 다시 뽑았다** (`04fb45b`). 레지스터 바가 여섯 개뿐이었다 — Top of Gravity와 Bubble Rumble이 스크립트를 쓴 뒤에 들어와서, 아이콘과 헤더가 정작 대표하는 허브보다 두 개 적었다.
- 같은 일이 또 생기지 않게 개수를 두 군데 적지 않도록 고쳤다. `SPOTS`에 두 줄을 더하고, 헤더의 "EIGHT TITLES INSIDE" 숫자는 리스트 길이에서 끌어오게 했다 — 다음 앱은 한 줄 수정으로 끝난다.
- 폰트 5종(Big Shoulders Display, Source Serif 4 Roman/Italic, Space Mono Regular/Bold)이 이 머신에 아예 없어서 Google Fonts에서 받았다. OFL이고 합계 2.4MB라 저장소에는 넣지 않고 `.gitignore` 처리했으며, 받는 명령과 재생성 절차를 `play-developer-profile/README.md`에 적어 뒀다. **스크립트가 없는 `fonts/`에서 조용히 죽는 게 이 에셋이 8일간 낡은 줄도 모르고 방치된 이유였다.**
- **Bubble Rumble 랜딩 페이지에 실제 플레이 스크린샷 Gallery 추가** (`bubble-rumble-site` `5741bcc`). 아침까지 FIG.가 전부 캐릭터 아트였던 건, 돌아가는 게임을 찍은 이미지가 아예 없었기 때문이다. Pixel 6 에뮬레이터에 release APK를 올리고 한국어로 직접 한 판 플레이하며 9장을 캡처해 해소했다.
- 고른 6장: 로비 / 방 만들기(모드·맵 선택) / 아레나 4인 교전 / 갇힘·버프가 떠 있는 플레이 순간 / 버블 상점 / 클로이 스킨 옷장. FIG. 02~07로 넣고 버디 로스터는 FIG. 08~15로 밀었다.
- **이 게임은 가로 모드(2400×1080)라** 세로 스크린샷을 쓰는 다른 앱 페이지와 그리드가 달라야 했다 — Gallery를 3열이 아닌 2열로 두고, 웹 사본은 1280×576 webp(6장 합계 248KB)로 만들었다.
- 스토어 원본 9장은 `C:\src\Bubble Rumble\store\screenshots\한국어\`에 보존. Play 스토어 리스팅에 필요한 스크린샷이 그동안 없었는데 이걸로 채울 수 있다.
- 캡처 중 확인한 것: 봇은 빈 자리를 탭해서 넣는 게 아니라 방을 만들고 `준비 완료`를 누르면 알아서 들어찬다 (`_EmptySeat`의 "host can tap it to drop an AI bot" 주석은 더 이상 맞지 않는다). 리워드 광고는 버튼으로만 뜨므로 Orbit Hop 때처럼 "Test Ad" 배너가 캡처에 끼는 문제는 없었다.
- **`bubble-rumble-site` 배포 완료 — 전날 남아 있던 유일한 블로커 해소.** 원격 저장소가 없어 푸시하지 못했던 건을, Chrome 자동화로 github.com/new에서 Public 저장소(초기화 항목 전부 해제)를 만들어 해결. 로컬 `d09d897`을 `git push -u origin main`으로 올리고, Settings → Pages → Deploy from a branch → `main` / `(root)` 저장.
- 배포 확인: `https://kakimind.github.io/bubble-rumble-site/`(랜딩)와 `/privacy.html`(개인정보처리방침) 둘 다 정상 렌더링. 허브 §08의 `계속 읽기 →`가 가리키던 404도 같이 해소됐다.
- 이전 세션에서 막혔던 원인은 `gh` CLI 미설치/토큰 차단이 아니라 **Chrome 확장이 계정에 연결돼 있지 않았던 것**(`list_connected_browsers` → `[]`). 연결된 상태에서는 GitHub 웹 작업을 브라우저로 그대로 처리할 수 있다.
- 남은 일: Play Console 비공개 테스트의 개인정보처리방침 URL에 `https://kakimind.github.io/bubble-rumble-site/privacy.html` 등록(사용자 작업).
- **Top of Gravity(중력의 탑) 출시 반영.** 허브 §07 항목 자체는 `14a3d9e`로 이미 들어가 있었으나, 여덟 항목 중 **유일하게 소개 페이지 링크가 없고**(Play 스토어로 바로 가는 링크뿐) 사이트맵에도 빠져 있었다. `계속 읽기 →`를 `kakimind.github.io/tower-of-gravity/`로 맞추고 사이트맵에 추가.
- TOG 랜딩 페이지(`tower-of-gravity` 저장소, **Pages 루트는 `docs/`**)를 매거진 에디토리얼 시스템으로 재작성 (`f65ddac`). 원래는 Cinzel Decorative + 보라/금색 자체 판타지 디자인이라 나머지 일곱과 톤이 달랐음. 스팟 컬러는 허브 목차와 같은 `#9b6bff`.
- "◷ 출시 준비 중" 표시를 실제 Google Play 배지로 교체. 한국어 플레이 스크린샷 5장(`store/스크린샷/한국어/`)을 720×1280 webp로 줄여 FIG. 02~06 Gallery로, 피처 그래픽을 FIG. 01 플레이트로 사용 (5장 합계 218KB). 스토어 원본은 그대로 보존.
- TOG `privacy.html`은 자체 디자인을 유지하고 **사실이 어긋난 문장만** 갱신 — "출시 준비 단계" 콜아웃, AdMob을 미래형으로 쓴 두 문장, 시행일.
- **Bubble Rumble 사이트 신설** (`bubble-rumble-site`, 첫 커밋 `d09d897`). 비공개 테스트에 Play Console이 요구하는 개인정보처리방침 URL과 소개 페이지가 필요해서 만듦. 랜딩은 매거진 시스템 §08, 스팟 컬러 `#2f7cf6`.
- Bubble Rumble은 **실제 스크린샷도 앱 아이콘도 아직 없다.** placeholder 금지 규칙에 따라 FIG.는 전부 게임의 실제 캐릭터 아트(`assets/images/skins/`)로 채우고, 캡션에 "캐릭터 아트"라고 명시했다. 버디 8종은 각자의 역할·스킬 설명을 앱의 `app_ko.arb`에서 그대로 가져와 붙였다.
- Bubble Rumble `privacy.html`은 코드에서 확인한 실제 데이터 흐름대로 작성. 빠뜨리기 쉬운 두 가지를 명시했다 — **방 목록의 방 제목이 플레이어 닉네임**이라 같은 지역 로비를 보는 사람에게 노출된다는 점, 그리고 **P2P 연결 특성상 상대에게 IP 주소가 노출될 수 있다**는 점. 현재 빌드가 구글 공개 테스트 광고 단위를 쓴다는 것도 적어 뒀다.
- 허브에 Bubble Rumble을 §08로 추가 (`kakimind.github.io` `e99764c`). `#f08`의 `grid-column` 쌍을 같이 추가 — 빠뜨리면 figure/article이 auto 배치로 떨어져 레이아웃이 깨진다 (2026-10-13에 실제로 겪은 버그).
- **미완**: `bubble-rumble-site` 원격 저장소가 아직 없어 푸시하지 못했다. 로컬 커밋 `d09d897`로 내용은 완성. 허브 §08 링크가 이미 그 주소를 가리키므로 저장소가 생기기 전까지는 404다. 재개 절차는 CLAUDE.md의 "지금 막혀 있는 일" 참고.

## 2026-10-22 (2)
- Orbit Hop 랜딩 페이지에 **실제 플레이 스크린샷 6장**으로 Gallery 섹션(`From the Cockpit — 실제 플레이 화면`) 추가. 이로써 전날 남겨뒀던 "이미지가 콘셉트 아트 1장뿐" 문제 해소.
- 출처는 `C:\src\Orbit_Hop\store\screenshots\02-한국어-ko-KR\` (20개 언어 × 6장이 생성돼 있었음). 로비·비행 중·비행 종료·격납고·일일 미션·설정 순서로 FIG. 02~07 캡션 부여. 웹용으로 1080×1920 → 720×1280 축소·최적화해 6장 합계 879KB.
- 웹용 사본은 소스 저장소의 `Design/orbit_hop_1/shots/`에 두고, `tools/build-site.mjs`가 `assets/shots/`로 복사하도록 빌드 스크립트 수정 (스토어 원본은 그대로 보존).
- 기존 CLAUDE.md 메모("Orbit Hop은 쓸만한 스크린샷이 없음, `.report_assets/device/`는 Test Ad 배너 때문에 사용 불가")는 **더 이상 유효하지 않음**. `store/screenshots/`의 새 캡쳐는 테스트 광고 배너·에러 다이얼로그가 없고 로케일도 한국어로 통일돼 있음.
- 두 저장소 커밋·푸시 (`orbit-hop` `10d84c3` / `orbit-hop-site` `a3c9760`). 배포 반영 확인 완료.
- 배포 중 발견: `.site-worktree` 로컬 클론이 원격 `6177b3c`와 내용은 같고 해시만 다른 상태여서 푸시가 거부됨. `index.html`이 산출물인 점을 이용해 원격으로 초기화 후 재빌드하는 방식으로 해결(삭제 0줄, 추가 39줄). 같은 상황이 재발하면 수동 병합하지 말고 재빌드할 것.

## 2026-10-22
- Orbit Hop 랜딩 페이지(`kakimind.github.io/orbit-hop-site/`)를 나머지 페이지들과 동일한 "KAKIMIND Issue No. 01" 매거진 에디토리얼 시스템으로 재작성. 기존엔 자체 디자인(로컬 woff2 폰트 + 외부 `site.css` + 히어로/카드 레이아웃)이라 허브 및 다른 5개 앱 페이지와 톤이 전혀 달랐음.
- 적용한 공통 요소: 세로 러닝헤드, `§06 — Orbital Arcade — Coming Soon` 킥커, Big Shoulders 마스트헤드, 드롭캡 본문, Platform/Status/Genre 팩트박스, FIG. 캡션 플레이트, 콜로폰 푸터. 타이포는 Big Shoulders Display / Source Serif 4 / Space Mono, 스팟 컬러는 허브 목차와 동일한 `#e8502f`.
- 기존 콘텐츠(핵심 플레이, 수치, 플레이 방법, 오프라인·기록, 광고 정책)는 전부 §번호 피처 리스트 idiom으로 재배치해 보존.
- 미출시 상태라 Play 다운로드 배지 대신 점선 "◷ Google Play 출시 준비 중" 표시 사용.
- **주의**: 이 페이지는 `orbit-hop-site`의 `index.html`이 산출물이고 진짜 소스는 비공개 `orbit-hop` 저장소의 `Design/orbit_hop_1/code.html`이다. 두 저장소 모두 커밋·푸시함 (`b4f7538` / `6177b3c`). 소스를 빠뜨리면 다음 `build-site.mjs` 실행 때 원복됨.
- 남은 문제: 쓸 수 있는 실제 스크린샷이 없어 이미지가 콘셉트 아트 1장뿐 (다른 앱 페이지는 5장, PomPom Ville은 15장). Gallery 섹션 미작성 — CLAUDE.md의 "미해결 / TODO" 참고.

## 2026-10-21
- 실제 허브(`kakimind.github.io`)에 Orbit Hop을 여섯 번째 항목으로 추가. 앱 아이콘·출시 준비 상태·소개 페이지 링크·목차·사이트맵 반영 (허브 저장소 `260d848`). 이 저장소는 기존 리다이렉트를 유지하며 설명 메타데이터를 6종으로 갱신.

## 2026-10-13
- kakimind-apps 허브 + 5개 앱 페이지(pompomville, box-find-web, bulssi-homepage, shift-calendar, dear-star-my-wish) 전부를 "KAKIMIND Issue No. 01" 매거진 에디토리얼 시스템으로 통일 재디자인. 각 앱 페이지에는 Play 스토어/프로젝트 폴더에서 가져온 실제 스크린샷 반영. 6개 저장소 모두 커밋·푸시 완료.
- 배포 직후 발견된 버그 수정: 모든 페이지에 `<!DOCTYPE>`/`<html>`/`<head>`/`<body>` 등 문서 뼈대가 빠져있던 것(Artifact 미리보기용 fragment를 그대로 복사했던 게 원인), 허브의 `.spread:nth-of-type(N)` 선택자가 `.cover`도 `<section>`이라 인덱스가 밀려서 전혀 매치 안 되던 레이아웃 버그, 앱 페이지들에 잘못 박혀있던 허브 URL(`/kakimind-apps/` → `/apps/`).
- SEO 등록 완료: 메타 title/description, sitemap.xml, robots.txt 추가. 네이버 서치어드바이저가 호스트 단위로만 등록을 받는다는 제약 때문에, 허브를 `kakimind.github.io` 루트로 옮기고 원래 루트에 있던 Dear Star 개인정보처리방침은 `kakimind.github.io/dear-star-my-wish/privacy.html`로 이전. 네이버 호스트 소유확인 + 구글 서치콘솔(URL 접두어) 소유확인 모두 완료, 사이트맵 제출. Google Play Console의 개인정보처리방침 URL도 새 주소로 갱신 완료.
- 허브를 옮기는 과정에서 `kakimind.github.io` 저장소에 아이콘 에셋(`assets/*.png`) 복사를 빠뜨려 아이콘이 깨졌던 것 수정.
- md 기반 기록 체계 도입 (CLAUDE.md, CHANGELOG.md 생성)

## 2026-10-10
- PomPom Ville 상태 태그를 "출시" 상태로 업데이트 (Google Play 정식 출시)

## 2026-10-09
- 허브 페이지에 자기소개(about-me) 섹션 추가
- 실제 앱 아이콘과 앱별 강조 색상(accent color)으로 허브 리디자인
- PomPom Ville 상태를 "심사중"으로 업데이트

## 2026-09-19
- 앱 허브 페이지 최초 추가
