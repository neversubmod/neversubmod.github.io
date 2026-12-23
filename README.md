# NEVERSUB MOD

> Minecraft 26.3 **CAR MOD**(자동차·고속도로·터널·교량·데저트 이글)와 **REAL HARVEST MOD**(작물 116종·세계 요리 500종·가구 200종) 공식 멀티 모드 허브
> Official multi-mod hub for NEVERSUB MOD — CAR MOD & REAL HARVEST MOD for Minecraft 26.3

**사이트 주소 / Site:** https://neversubmod.github.io

## 화면 구성 / Views

- 첫 화면(모드 목록): `https://neversubmod.github.io/` 또는 `#list` — **모드 (Mods) | 맵 (Maps)** 탭 · CAR MOD / REAL HARVEST MOD + 커뮤니티 모드
- 맵 목록: `#maps` — 공식 맵 2종(한반도 맵 · 일본 열도 맵) + 승인된 커뮤니티 맵 목록 (탈출맵·점프맵·건축·도시·서바이벌·미니게임·기타)
- 공식 맵 상세 — 한반도 맵: `#korea-peninsula` · 일본 열도 맵: `#japan-map` — 히어로·홍보영상·고화질 지도 미리보기(클릭 확대)·지형/랜드마크·다운로드(Java 26.3 월드 ZIP, Bedrock은 Chunker 변환 안내)
- CAR MOD 상세: `#car-mod` — 설명·트레일러·29종 레시피·다운로드·설치 가이드·갤러리
- REAL HARVEST MOD 상세: `#real-harvest` — 설명·홍보영상·500종 요리 도감(카테고리·한/영 검색)·레시피 시트·다운로드·설치 가이드
- 상세 화면 상단의 `← 모드 목록` 버튼과 브라우저 뒤로가기를 목록 ↔ 상세를 오갈 수 있습니다.
- `KO | EN` 버튼으로 전체 문구를 한국어↔영어로 즉시 전환합니다.
- `+ 모드 올리기`(`#submit`) — 로그인 후 모드 또는 맵 제출 (유형 선택, 관리자 승인 후 공개)
- `로그인 / 가입` — Google · GitHub · 이메일/비밀번호 로그인 및 회원가입
- `내 제출 내역 · 관리자`(`#admin`) — 내가 올린 모드의 승인 상태 확인, 관리자 계정은 승인·거절·삭제
- 커뮤니티 모드 상세: `#mod/<docId>`

## 커뮤니티 기능 · Firebase 설정 / Community setup

Firebase 프로젝트 `neversubmod` 웹 설정은 `index.html` 상단 `FIREBASE_CONFIG`에 들어 있습니다.
SDK(`firebase-app.js`, `firebase-auth.js`, `firebase-firestore.js` 11.0.2)는 필요한 화면에서만 CDN ES 모듈로 동적 로드하며, Firebase가 설정되지 않았거나 오프라인이어도 기존 모드 화면은 정상 동작합니다.

**실제 운영 전 Firebase 콘솔에서 할 일**
1. **Authentication → Sign-in method**: `Google`, `GitHub`, `이메일/비밀번호` 사용 설정
   - GitHub OAuth App 콜백 URL: `https://neversubmod.firebaseapp.com/__/auth/handler`
   - GitHub OAuth App의 Client ID / Secret을 Firebase GitHub 제공업체에 입력
2. **Authentication → Settings → Authorized domains**: `neversubmod.github.io` 추가
3. **Firestore Database** 생성 후 **Rules** 탭에 이 저장소의 `firestore.rules` 전문을 붙여넣고 게시
4. (관리자 변경 시) `index.html` 상단 `ADMIN_EMAILS` 배열과 `firestore.rules`의 관리자 이메일을 함께 변경

관리자 계정: `12345678fhkdlaekjslfd@gmail.com` (Google 로그인 · 이메일 인증 완료 시 승인/거절/삭제 가능)

## 지원 에디션 / Supported editions

- **Minecraft 26.3 · Fabric**
- **Minecraft 26.3 · Forge**
- **Minecraft · Bedrock Addon** (`.mcaddon`)

## 구성 / Contents

- `index.html` — 멀티 모드 허브(랜딩 모드 목록 + CAR MOD / REAL HARVEST MOD 상세, 커뮤니티 모드 목록·제출·승인·상세, 해시 라우팅, KO/EN 전환, 반응형)
- `firestore.rules` — Firestore 보안 규칙(커뮤니티 모드·맵 조회/제출/승인) 
- `media/` — CAR MOD 썸네일·스크린샷·다운로드 번들(JS) + REAL HARVEST MOD 홍보영상(`real-harvest-promo.mp4`)·레시피 시트(`rh-recipe-sheet-1-kitchen.png`)·500종 요리 도감 데이터(`dishes_500.json`)·히어로/포스터 이미지
- `downloads/` — REAL HARVEST MOD 실제 다운로드 파일 3종
  - `real-harvest-fabric-1.0.0.jar`
  - `real-harvest-forge-1.0.0.jar`
  - `real-harvest-bedrock.mcaddon`
- 공식 맵(한반도 맵 · 일본 열도 맵) — `downloads/korea-peninsula-java-26.3-1024x1536.zip` · `downloads/japan-map-java-26.3.zip`, `media/kp_preview_large.png` · `media/jp_preview.png`, `media/korea-peninsula-promo-seamless.mp4` · `media/japan-map-promo.mp4`, `media/kp_hero.jpg` · `media/jp_hero.jpg`
- `.nojekyll` — GitHub Pages가 파일명을 건드리지 않도록 설정

## 다운로드 / Download

사이트의 각 모드 상세 화면에 있는 다운로드 버튼에서 받을 수 있습니다. / Use the download buttons in each mod’s detail screen.
