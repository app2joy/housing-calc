# 2026-12-24 지도 로딩 속도 최적화

`app2joy/housing-calc` — 주택 위치 지도(`/map/`) 첫 화면 로딩 최적화.

## 1. 진단 (사용자 화면 녹화 + 실측)

- 사용자 영상(`attachments/2026-12-24/1000133576-ca6ffbaccf6a4534826eaa1aac48a75a.mp4`, 15.95초): 계산기에서 지도 탭을 누른 뒤 약 9~10초 동안 배경 지도만 있고 공고 선택 칸·유형 칩·핀·범례·상단 개수가 비어 있었다(상단 개수는 `—`). 데이터가 도착한 뒤에야 핀 44개와 라벨이 한꺼번에 그려졌다.
- 원인 ① `map/index.html`의 `init()`이 `notices.json`을 받은 뒤 **지도 JSON 29개(약 1.15MB)를 하나씩 순서대로 `await`** 하고, 그다음에야 첫 공고를 그렸다. 모바일 Slow 4G에서 파일마다 왕복이 붙어 5.7초가 더 걸렸다.
- 원인 ② 모든 `fetch`에 `cache: 'no-cache'`가 붙어 재방문·탭 복귀 때도 29개 파일을 매번 재검증했다(캐시가 있어도 5초).
- 원인 ③ Leaflet·MapLibre·maplibre-gl-leaflet 스크립트가 본문에서 동기로 로드되어, 1MB짜리 maplibre-gl이 끝날 때까지(DOMContentLoaded 3.0초) 아무것도 그리지 못했고 데이터 요청도 그 뒤에야 시작됐다.
- 원인 ④ 계산기(`index.html`)에서 지도 탭으로 넘어갈 때 연결·리소스 준비가 전혀 없었다.

## 2. 적용한 최적화

| 항목 | 내용 |
| --- | --- |
| 첫 공고만 먼저 로드 | `init()`이 첫 화면(또는 `?notice=`)에 필요한 지도 JSON **1개만** 받아 바로 그린다. 나머지 28개는 공고를 바꿀 때 그 파일 하나만 지연 로드(`ensureNoticeData`, `switchNotice`)하고 메모리에 캐시. 공고 선택 칸을 누르면(`pointerdown`·`focus`·`keydown`) 나머지를 동시 3개씩 미리 받는다. |
| 데이터 조기 요청 | `<head>`의 작은 인라인 스크립트(`window.__prefetch`)가 라이브러리를 내려받는 동안 `notices.json` → 첫 공고 지도 JSON → `map-style-liberty.json`을 동시에 미리 받는다. `loadJson()`이 이 약속을 그대로 재사용해 중복 요청이 없다. |
| 캐시 전략 | `fetch(path, { cache: 'no-cache' })` → `{ cache: 'default' }`. GitHub Pages `Cache-Control: max-age=600` 안에서 재방문·탭 전환은 캐시에서 즉시 응답한다. |
| 비동기 MapLibre | Leaflet(약 42KB)만 동기로 받아 주택 핀·필터·상세 패널을 먼저 그리고, maplibre-gl과 maplibre-gl-leaflet은 `defer`로 내려받은 뒤 `window.__attachBaseMap()`에서 배경 레이어를 붙인다. maplibre를 못 불러오면 기존과 같은 폴백 안내를 띄우고 핀·패널은 그대로 동작한다. |
| CDN·연결 최적화 | `preconnect`/`dns-prefetch`(`tiles.openfreemap.org`, `cdn.jsdelivr.net`), 스크립트 3종 `preload`, 라이브러리 CDN을 unpkg → jsDelivr(brotli)로 전환. 파일 내용이 byte 단위로 같아 기존 SRI(`integrity`) 해시는 그대로 유효함을 확인했다. |
| 계산기 → 지도 프리로드 | `index.html`에서 지도 탭에 `pointerenter`·`touchstart`·`focus`가 닿거나 유휴(`requestIdleCallback`)일 때 `map/`, `data/map-style-liberty.json`, `data/notices.json`, 첫 공고 지도 JSON을 `<link rel="prefetch">`로 가볍게 미리 받는다. 두 페이지 `<head>`에 타일 서버·CDN `preconnect`. |
| 스타일 정리 | `data/map-style-liberty.json`에서 이미 `visibility: none`이던 도로 번호 실드 레이어 3개(`highway-shield-non-us`, `highway-shield-us-interstate`, `road_shield_us`)를 제거(레이어 104→101, 39,390→37,420바이트). 나머지 레이어·필터·지명은 바이트 비교로 동일 확인(군사구역 제외·비행장 제외·철도역만·한국어 지명 유지). |
| 로딩 안내 | 지도 위에 스피너+`지도와 주택 정보를 불러오는 중…` 알약 표시(상단 개수는 `불러오는 중…`), 핀·UI가 그려지면 0.25초 페이드로 사라진다. 공고 전환 중에는 `공고 지도를 불러오는 중…`. 데이터 그리기 전에는 빈 범례·빈 선택 상자를 CSS `:empty`로 숨긴다. |

기능·디자인·지명·도로번호 제거·군사구역 제외·개인정보 규칙은 변경하지 않았다. 기존 29개 공고 드롭다운, 접수 상태 배지·공고일, 핀·패널·전환 보증금·검색·필터·한 손 더블탭 줌·GA4는 그대로다.

## 3. 전/후 실측 (로컬 GitHub Pages 유사 서버 + Playwright Chromium)

CDP 네트워크 스로틀: Slow 4G = RTT 150ms·1.6Mbps/750kbps, Fast 3G = RTT 300ms·1.6Mbps/750kbps. 값은 페이지 내 `requestAnimationFrame` 기준(ms), 괄호는 외부 실측.

| 시나리오 | 첫 주택 핀·UI | 배경 지도 스타일 | 타일까지 완료(유휴) | 요청 수 | 같은 출처 전송량 |
| --- | ---: | ---: | ---: | ---: | ---: |
| PC 1440×900 첫 방문 | 2.55초 → **0.19초** (13.4배) | 1.44 → 1.08초 | 4.32 → 2.40초 | 42 → 15 | 183KB → 29KB |
| PC 계산기→지도 탭 | 2.15초 → **0.11초** (19.0배) | 1.08 → 0.91초 | 3.92 → 2.22초 | 42 → 15 | 167KB → 0KB(캐시) |
| 모바일 Slow 4G 첫 방문 | 9.07초 → **1.15초** (7.9배) | 4.70 → 4.20초 | 10.90 → 5.51초 | 43 → 14 | 183KB → 29KB |
| 모바일 Fast 3G 첫 방문 | 13.79초 → **1.62초** (8.5배) | 5.32 → 4.74초 | 15.62 → 6.07초 | 43 → 14 | 183KB → 29KB |
| 모바일 Slow 4G 계산기→지도 탭 | 8.10초 → **0.67초** (12.2배) | 3.79 → 2.99초 | 9.96 → 4.33초 | 43 → 14 | 167KB → 0KB(캐시) |
| 모바일 Slow 4G 재방문(캐시) | 5.06초 → **0.16초** (31.8배) | 0.71 → 0.69초 | 7.43 → 2.30초 | 43 → 14 | 9KB → 0KB |

- 첫 방문 전송량: CDN 라이브러리 약 330KB(jsDelivr brotli) + 같은 출처 183→29KB. 재방문·탭 전환은 같은 출처 데이터 0KB(캐시·프리페치 적중).
- 스크린샷 비교(PC 1440×900) 픽셀 차이 0. 모바일은 지도 지명 글자 안티앨리어싱만 미세하게 달라 변경 픽셀 0.68%(레이아웃·핀·라벨 위치 동일).

## 4. 회귀 검증 (54개 항목 모두 통과)

- 핀 44개·드롭다운 29개·첫 공고 문구(`44개 건물 · 486세대`)·배지/공고일·범례·출처·개인정보 링크.
- 스타일: 도로번호 실드 0, `visibility:none` 0, `aeroway` 0, POI는 `poi_transit`만, 이름 라벨 `name:ko`, 군사구역 제외 필터 유지, 레이어 101개.
- 상세 패널 열기/닫기, 임대조건 변경 표 갱신, 검색 추천·선택·초기화, GA4 `map_select_house`.
- 아직 받지 않은 공고(화곡 사회주택 1핀) 선택 → 그 파일만 지연 로드 후 표시·URL `?notice=` 갱신·로딩 숨김, 큰 파일(LH 4차 매입임대 107핀) 전환, 첫 공고 복귀.
- `?notice=lh-2026-12-happy-yangwon-s2` 딥링크 첫 공고로 열림.
- 계산기 탭 호버·유휴 시 `map/`·스타일·기본 지도 JSON prefetch 삽입, 계산기→지도 전환.
- 모바일 390×844: 가로 넘침 0, 공고 선택 30px, 핀 탭→패널, 더블탭 +1 줌(10.33→11.33), 콘솔 오류 0·HTTP 실패 0.
- maplibre 스크립트 차단(폴백) 시 "지도 배경을 표시할 수 없습니다" 안내 + 핀 44개·상세 패널 정상, `데이터를 불러오지 못했습니다` 오표시 없음.

검증 스크립트: `work/speed-check/measure.py`, `work/speed-check/verify_map.py`, 결과 `work/speed-check/results-{before,after}.json`, `work/speed-check/COMPARISON.md`.
