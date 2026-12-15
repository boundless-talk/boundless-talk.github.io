# B-TALK · Book Talk 프로젝트 안내 (Claude용)

이 문서는 새 세션(다른 PC, 다른 앱, CLI 등)에서 작업을 시작하는 Claude가 프로젝트 맥락을 빠르게 파악하도록 정리한 문서입니다. 사용자는 개발자가 아니므로, 터미널 명령어나 git 조작을 사용자에게 시키지 말고 Claude가 직접 처리할 것.

## 서비스 개요

B-TALK(풀네임 **Book Talk**, 슬로건 **One Book. Four Seats.**)는 **책으로 이야기하는 음성 서비스**입니다.
읽은 책을 책장에 기록하고(상태·별점·독후감), 책 한 권으로 최대 4명이 음성 방에서 대화합니다.

- **프론트엔드**: `index.html` (저장소 루트, 약 12,000줄). GitHub Pages로 실제 서비스 중 (`https://boundless-talk.github.io`). 저장소 안의 `B-Talk-main/`, `discoverfeedredesign/`은 1단계에서 삭제했으니 다시 만들지 말 것.
- **인증/DB**: Firebase Auth (Google/이메일/익명) + Firebase **Realtime Database** (`b-talk-login-default-rtdb`). Firestore 아님.
- **음성 통화**: Agora RTC SDK v4.18.0 — `/token`(Render)에서 토큰 발급.
- **관리자 패널**: `admin.html` — 서버 `/admin/*` 엔드포인트와 `users`/`reports`/`appeals` 조회.

## 1단계(Book Talk 전환) 구조 — 새로 추가된 것

| 경로 | 내용 |
|---|---|
| `users/{uid}/bookroom` | 책방 이름·닉네임·요즘 읽는 책(ISBN/제목)·한 줄 소개 (본인만 읽고 씀) |
| `shelves/{uid}/{isbn13}` | 내 책장 원본: `title, author, publisher, pubdate, status(reading\|done\|want), rating(0~10 정수 = 0.5점 단위), review(≤2000자), publicShelf, publicReview, createdAt, updatedAt, finishedAt` |
| `publicShelves/{uid}/{isbn13}` | 공개한 책장 항목만 복사본(`title, author, status, rating, updatedAt`). 비공개로 돌리면 **삭제(null)** |
| `publicReviews/{isbn13}/{uid}` | 공개한 독후감만(`review, rating, nickname, updatedAt`). 비공개로 돌리면 삭제 |
| `books/{isbn13}`, `isbnIndex/{isbn10}` | 서버가 카카오 책 검색 결과를 캐시(서지정보만, 30일 갱신). 클라이언트 쓰기 금지 |
| `rooms/{id}` | 기존 + `bookIsbn, bookTitle, bookAuthor, question(≤120자)`. 책 방의 채널 ID는 `b_{isbn13}`(+핑퐁 `_pp`, 정원 차면 `_r2`…) |

**`reports/` 폴더는 `.gitignore`에 등록됨** — 점검 보고서·RTDB 규칙 초안은 워크스페이스 `reports/`에만 두고 커밋하지 않는다.

**쓰기 규칙(중요)**: 책장 저장은 항상 **다중경로 update 한 번**으로 `shelves` + `publicShelves` + `publicReviews`를 함께 맞춘다(`btPersistBook()` 참고). 공개를 끄면 공개 사본을 `null`로 지운다 — 규칙을 단순하게 유지하고 새는 경로를 없애기 위해서다.

## 서버(Render `server.js`) 엔드포인트

- `/token` — Agora 토큰 (**ID 토큰 필수**, uid당 분 20회·시간 200회, 익명 계정은 분 8·시간 60)
- `/books/search?q=&page=&size=` — 카카오 책 검색 프록시(키는 `KAKAO_REST_API_KEY` 환경변수만), 60초 메모리 캐시 + `books` 서지정보 캐시. 응답은 `{books:[{isbn13,isbn10,title,author,publisher,pubdate}]}`
- `/books/:isbn` — 단건 조회(캐시 30일 이내면 카카오 호출 생략)
- `/rooms/create`, `/rooms/join`, `/rooms/leave`, `/rooms/unsubscribe`, `/rooms/delete`, `/rooms/entered`, `/rooms/list` — 방·좌석·알림
- `/transcribe`(Whisper), `/translate`(DeepL), `/summarize`(Gemini), `/reportUser`(Gemini 판정)
  — 4개 모두 **Firebase ID 토큰 필수**(`Authorization: Bearer`) + **3중 사용량 제한**(① uid 한도(익명은 더 낮게) ② IP 한도 ③ AI 3종 일일 합산 `AI_DAILY_LIMIT`, 초과 시 429, 한도는 `RATE_LIMITS`·`IP_RATE_LIMITS`) — 일일 상한에 걸러도 `/token`·`/reportUser`는 계속 동작
  — `/getTopic`은 삭제됨(클라이언트는 주제 사전 사용). 되살리지 말 것
- `/listmodels` — 관리자 전용(`isAdminDecoded`)
- `/dodo/create-checkout`, `/dodo/webhook` — 결제(본문 uid를 믿지 않고 ID 토큰으로 확인)
- `/delete-account` — 탈퇴. `shelves/{uid}`, `publicShelves/{uid}`, `publicReviews/*/{uid}` 정리 포함
- `/admin/whoami`, `/admin/rooms`, `/admin/delete-room`, `/admin/scheduled-rooms-today`, `/admin/delete-scheduled-room`
- `/dailyVisitors`, `/dailyVisitors/record`(ID 토큰 필수), `/early50-remaining`, `/claim-early-access`, `/notify-admin-login`(ID 토큰 필수), `/health`(배포 확인용 — `firebaseAdmin`·`authGrace`·`emailVerifyGate`·`mailer`·`aiDailyUsed`/`aiDailyLimit` 반환)
- `/admin/legacy-email-users`(GET), `/admin/legacy-email-users/verify`(POST) — 예전 6자리 코드로 가입한 이메일 계정을 찾아 일괄 `emailVerified=true` 처리. 반드시 관리자(`ADMIN_UIDS`)만, 실제 변경은 `dryRun:false` + `confirm:'verify-legacy-emails'`가 있어야 실행(기본은 미리보기). **`createdBefore`(ISO 8601 또는 초/밀리초 timestamp)로 '그 시각 이전에 만들어진 계정'만 대상** — 값이 없으면 요청 시점이 기준이라 배포 후 새로 가입한 미인증 계정은 섞이지 않는다. 생성 시각을 못 읽는 계정은 제외하고 `skippedNewer`/`skippedNoCreatedTime`으로 보고한다. `admin.html` 대시보드 하단에 [대상 확인]·[일괄 인증 처리]와 기준 시각 입력칸이 연결돼 있다
- **`/sendVerifyEmail`·`/verifyEmailCode`는 삭제됐다.** 서버는 더 이상 메일을 보내지 않는다(nodemailer 의존성도 제거). 인증 메일은 Firebase Auth가 보낸다 — 아래 '이메일 인증' 참고

## 이메일 인증 (3단계 — Firebase Auth 기본 인증 메일)

- **메일 발송**: 클라이언트가 `user.sendEmailVerification({ url: 'https://boundless-talk.github.io/' })`로 보낸다(Firebase가 발송). 서버 발송 코드·SMTP·SendGrid·Resend 환경변수는 없다. Render 무료 플랜의 SMTP 차단 문제도 여기서 끝난다.
- **가입 흐름(`index.html`)**: ① 이메일+비밀번호+비밀번호 확인 → `createUserWithEmailAndPassword` → `sendEmailVerification` → ② 인증 대기 화면(`#email-verify-modal`). 대기 화면에는 스팸함 안내, "아이폰 홈 화면 앱에서는 메일 링크가 Safari로 열린다"는 안내, **[인증 완료 확인]**(`reload()` → `emailVerified` 확인 → `getIdToken(true)` → 화면 새로고침), **[인증 메일 다시 보내기]**(60초 쿨다운), **[로그아웃]**이 있다. 인증 전에는 이 화면이 닫히지 않는다.
- **막는 대상**: `providerData`에 `password`가 있고 `emailVerified !== true`인 계정만. `btIsEmailUnverified()` 하나로 판단한다. **익명(둘러보기)·구글 로그인은 절대 막지 않는다.**
- **막는 지점**: `onAuthStateChanged`(서비스 화면을 열지 않음), 방 입장 `join-btn` 핸들러. 서버는 `authorizeUsage()`에서 `decoded.firebase.sign_in_provider === 'password' && decoded.email_verified !== true` → **403 `email_not_verified`** (`/token`·`/transcribe`·`/translate`·`/summarize`·`/reportUser`).
- **서버 게이트 스위치**: 이 403은 환경변수 **`EMAIL_VERIFY_GATE`** 가 `1`/`true`일 때만 동작한다(**기본 꺼짐**). 배포 순서는 "게이트 끈 채로 배포 → 기존 계정 일괄 인증 → `EMAIL_VERIFY_GATE=1` 켜고 재배포". `/health`의 `emailVerifyGate`는 이 환경변수의 실제 값이다. 게이트를 지우지 말고 스위치를 끄는 방식으로 유지할 것. **화면(`index.html` `btIsEmailUnverified`)의 차단은 이 스위치와 별개**라서, 배포 직후 기존 미인증 계정은 화면에서 인증을 요구받는다(그 계정이 새 링크로 인증하거나 4단계 일괄 인증으로 풀린다). 그래서 3단계(배포) 직후 4단계(일괄 인증)를 바로 한다.
- **Firebase 콘솔**: '이메일 주소 인증' 메일은 **본문 편집이 불가**(편집 가능한 것은 비밀번호 재설정 메일). 콘솔에서 바꾸는 것은 **언어(한국어) · 보내는 사람 이름 `B-TALK` · 제목 `[B-TALK] 이메일 인증을 완료해 주세요`** 뿐이다. **'작업 URL 맞춤설정(Action URL)'은 기본값 그대로** 둘 것 — 이 값은 Continue URL이 아니라 `mode`/`oobCode` 처리 페이지 주소라서, 여기에 사이트 주소를 넣으면 `applyActionCode` 처리가 없는 우리 코드에서는 링크를 눌러도 인증이 끝나지 않는다. Continue URL은 클라이언트의 `sendEmailVerification({ url })`만 쓴다. Settings → Authorized domains에 `boundless-talk.github.io` 등록. 설정값 정리는 `reports/book-talk/07-이메일-인증-템플릿-초안.md`.
- **기존 계정**: 예전 6자리 코드 가입 계정은 `emailVerified=false`로 남아 있다. 머지·배포 직후 `admin.html` 대시보드의 [대상 확인] → [일괄 인증 처리]로 한 번에 처리한다(순서는 `reports/book-talk/06-최종-배포-체크리스트.md`). 처리 후 사용자가 이미 인증 화면에 떠 있으면 [인증 완료 확인]을 누르면 통과한다(클라이언트가 토큰을 강제 갱신).

## 보안 원칙 (반드시 지킬 것)

1. **이 저장소 루트는 GitHub Pages로 전부 공개된다.** `server.js`, `admin.html`, `index.html` 모두 웹에서 열람 가능하다고 가정할 것. 비밀키·관리자 UID/이메일·개인 연락처를 코드에 넣지 않는다.
2. **관리자 판별**: 서버 환경변수 `ADMIN_UIDS`(콤마 구분)만 쓴다. 클라이언트는 `/admin/whoami`로 결과만 받는다(UID/이메일을 클라이언트에 두지 않음). `ADMIN_UIDS`가 비어 있으면 관리자 기능(admin.html, `/admin/*`)은 아무도 쓸 수 없다 — 일반 사용자 기능은 영향 없음.
3. **본문의 uid/email을 신뢰하지 말 것.** 신원이 필요한 엔드포인트는 `verifyIdTokenFromRequest()`(Authorization: Bearer 또는 본문 idToken)로 검증한 `decoded.uid`만 사용한다.
4. **1.5단계 인증 필수 + 2단계 3중 한도**: `/token`·`/transcribe`·`/summarize`·`/translate`·`/reportUser`는 `verifyIdTokenFromRequest()` → `authorizeUsage()`로만 통과한다(uid 한도 → IP 한도 → 일일 AI 상한 순). 클라이언트는 `index.html`의 `authFetch()`로 호출한다(직접 `fetch`하면 401).
   **3단계 이메일 인증 게이트**: `authorizeUsage()`가 uid 한도보다 **먼저** password 계정의 `email_verified`를 검사해 403 `email_not_verified`를 돌려준다(`EMAIL_VERIFY_GATE`가 켜져 있을 때 — 기본은 꺼짐). 이 검사를 지우거나 익명·구글까지 확대하지 말 것.
   `app.set('trust proxy', 1)`을 지우지 말 것 — 이게 없으면 `req.ip`가 프록시 주소가 되어 IP 한도가 한 덩어리가 되고, X-Forwarded-For를 직접 앞에서부터 파싱하면 클라이언트가 조작할 수 있다.
   배포 과도기에만 Render 환경변수 `AUTH_GRACE=1`로 "토큰 없는 요청"을 IP 기준 저한도로 통과시킨다 — 두 배포 확인 후 반드시 지운다.
5. **`database.rules.json`은 커밋하지 않는다**(`.gitignore`에 등록됨). 규칙 전문은 Firebase 콘솔이 원본이고, 초안/병합본은 `reports/book-talk/`에 둔다. 레포에 두면 RTDB 구조와 검증식이 공개된다.
6. **카카오 책 검색 약관**: 표지(thumbnail)·소개(contents)·가격은 저장 금지, 서지정보만 30일 주기로 최신화. **검색 결과를 AI 입력으로 보내는 것 금지.**

## AI 프롬프트 불변식 (깨지 말 것)

`bookIsbn`, `bookTitle`, `bookAuthor`, `question`(방 제목·책 정보)은 **어떤 AI 프롬프트에도 넣지 않는다.**
현재 AI 호출은 `/transcribe`(오디오), `/summarize`(오디오), `/reportUser`(오디오), `/translate`(자막 텍스트)뿐이고 모두 책 정보를 받지 않는다. 2단계에서 책 추천 AI를 붙일 때도 카카오 응답(소개문·표지)을 입력으로 쓰지 말고, 사용자가 쓴 독후감과 제목/저자만 사용한다.

## 용어

- 서비스명 `B-TALK` 유지, 풀네임은 `Book Talk`, 슬로건 `One Book. Four Seats.`
- `친구` → **북친**. 2단계 용어는 계획서의 대체어를 따른다: 한마디, 책방 산책, 책방 음악, 테마.
- 옛날 SNS식 이름·표현과 방문자 카운터 표기는 **코드·주석·커밋 메시지·문서 어디에도 쓰지 않는다**(1단계 기획에서 정리한 금지 목록). 새 기능 이름은 Book Talk 자체 용어로만 짓는다.
- 내부 노드/식별자는 그대로: `friends`, `friendRequests`, `channelId`, 클래스명 `disco-*`

## 1단계에서 화면에 없는 것(미구현 — 숨김이 아니라 다음 단계)

방문자 수, 책방 산책, 북친 탭, 한마디 탭, 책장 꾸미기, 알림 목록(인앱 센터), 고정 방(`fixedRooms`)의 책 지정.

## 배포 구조

1. **Render** — `server.js` (Express), `https://b-talk-0gi0.onrender.com`. 무료 플랜이라 콜드 스타트 20~30초(첫 `/health`로 워밍업 중).
   - 환경변수는 `FIREBASE_SERVICE_ACCOUNT`, `ADMIN_UIDS`, `KAKAO_REST_API_KEY`, `GEMINI_API_KEY`, `OPENAI_API_KEY`, `DEEPL_API_KEY`, `AGORA_APP_ID`/`AGORA_APP_CERTIFICATE`, `DODO_*`, `EMAIL_VERIFY_GATE`(선택, 기본 꺼짐)만 쓴다. **메일 관련 키(`GMAIL_USER`/`GMAIL_PASS`/`SENDGRID_API_KEY`/`RESEND_API_KEY`/`MAIL_FROM`)는 이제 필요 없다** — 인증 메일은 Firebase가 보낸다.
2. **Netlify는 2단계에서 제거**(`netlify/`, `netlify.toml` 삭제). 옛 `b-talk.netlify.app/.netlify/functions/*`를 다시 참조하지 말 것 — 인증 없는 옛 엔드포인트가 살아 있었다.
3. **Firebase 직접 쓰기** — 문의/환불/이의신청 등은 프론트에서 RTDB에 바로 씀.

**주의**: git에 커밋됐다고 실제 서비스에 반영됐다고 가정하지 말 것. Render는 `server.js` 변경 시 재배포가 필요하다.

## Git / 배포 워크플로우

- GitHub 저장소: `boundless-talk/boundless-talk.github.io`
- `main`은 실제 서비스 브랜치. 1단계 작업은 `feat/book-talk-step1`에서 진행하고 **main에는 확인 후에만** 머지한다.
- push 전에 `git fetch origin main`으로 뒤처짐 확인.

## UI 작업 시 항상 지킬 것

- 새 UI 요소는 다크 모드(`data-cute-mode="dark"`, 블랙 + 레드 `#e4362a`)와 큐트/라이트 모드(`data-cute-mode="cute"`, 크림 `#f7f4ee` + 마룬 `#8a2f2a`) 둘 다 톤을 맞춘다. 새 클래스를 만들면 `html[data-cute-mode="cute"] .클래스 {...}` 오버라이드를 함께 추가한다(책방 화면 `#bookhome-screen`·`.bt-*`가 그 예).
- 가능하면 기존 공유 클래스(`.settings-card`, `.disco-modal-box`, `.intro2-start-btn` 등)를 재사용한다.
- 책등은 **표지 이미지 없이 제목 해시 색**(`btSpineColor()`), 책방 그림은 **정면 평면**(창문·나무 책장·스탠드·화분) — 아이소메트릭·아바타 금지.
- 사용자는 비개발자다. 결과 중심으로 짧게 설명하고, 카피에는 "무제한" 같은 모호한 표현 대신 정확한 동작을 쓴다.
