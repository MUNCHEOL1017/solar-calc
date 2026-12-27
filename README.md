# 솔라계산기 — 독립 웹·PWA

태양광 발전소를 직접 운영하는 사업자를 위한 **월 예상 수익(SMP·REC) · 월 순수익(실수령) 계산기 + 현물 vs 장기계약 비교 + 월별 실적 기록장 + 세금계산서 마감 · 인증서/안전검사 만료 D-Day** 도구의 독립 웹·PWA 배포본입니다.

- 배포 주소: **https://solar.ojiraper.co.kr/**
- 호스팅: GitHub Pages (`main` 브랜치 / 루트) · 커스텀 도메인 `CNAME` = `solar.ojiraper.co.kr`
- 원본: `MUNCHEOL1017/taesan-ai-office` 저장소의 `apps-in-toss-solar-calc/index.html` (앱인토스 미니앱과 같은 단일 HTML 앱 — 계산 로직·디자인·본문 동일)
- 로그인·회원가입·결제·광고 없음. 입력값·저장한 발전소·비교 조건·기록장·만료일·체크리스트는 모두 사용자 기기의 `localStorage`에만 저장됩니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 앱 본체 (원본 복사 + `<head>` PWA·공유 메타, 서비스 워커 등록만 추가) |
| `manifest.webmanifest` | 웹 앱 매니페스트 (상대 경로 `./`, `start_url: "./"`, `scope: "./"`, `display: "standalone"`) |
| `sw.js` | 서비스 워커 — 프리캐시 + 페이지는 네트워크 우선 · 정적 자산은 캐시 우선 + 오프라인 폴백 |
| `icons/icon-192.png` · `icons/icon-512.png` | 앱 아이콘 (원본 앱 아이콘 1024 PNG 축소) |
| `icons/icon-maskable-512.png` | 마스커블 아이콘 (안전 원 안에 들어오도록 그림 86%) |
| `icons/apple-touch-icon.png` | iOS 홈 화면 아이콘 (180×180) |
| `assets/app-icon.svg` | 원본 앱 아이콘 SVG (파비콘) |
| `assets/og-image.png` | 공유(OG·Twitter) 미리보기 이미지 1200×600 |
| `CNAME` | GitHub Pages 커스텀 도메인 `solar.ojiraper.co.kr` |
| `robots.txt` · `sitemap.xml` | 검색엔진 허용 + 사이트맵 |
| `.nojekyll` | GitHub Pages 가 Jekyll 없이 정적 파일을 그대로 서빙 |

## 업데이트 방법

1. 원본 `taesan-ai-office/apps-in-toss-solar-calc/index.html` 수정분을 이 저장소의 `index.html` 에 반영합니다.  
   (`<head>` 의 `manifest` · `canonical` · OG 메타 블록과 `</body>` 앞 서비스 워커 등록 스니펫은 유지)
   - **v2 (2026-12-27)**: 대출 `거치기간`(0~10년) · `상환 방식`(원리금균등/원금균등) · 거치 중 vs 상환 시작 후 월 순수익 비교를 추가한 작업 소스 `/workspace/work/solar-calc-src-v2/index.html` 을 `work/solar-calc-web-build/build_site.py` 로 빌드해 반영했습니다. 서비스 워커 캐시는 `solar-calc-v2` 입니다.
2. `sw.js` 의 `CACHE_VERSION` 숫자를 올립니다 — 브라우저가 새 앱 셸을 받아옵니다.
3. `main` 에 push 하면 GitHub Pages 가 1~2분 안에 반영합니다.

## PWA 설치

- Android Chrome: 주소창 메뉴 → **앱 설치** / 홈 화면에 추가
- iPhone Safari: 공유 → **홈 화면에 추가**
- 캐시·오프라인 동작·앱 창은 도메인(`https://solar.ojiraper.co.kr/`) 단위로 분리됩니다.

## 참고

계산 결과는 예시 단가 기준 추정치이며, 실제 정산액은 한전·전력거래소 고지서 기준입니다.
