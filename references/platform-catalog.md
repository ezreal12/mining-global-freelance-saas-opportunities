# 글로벌 프리랜서/외주 플랫폼 카탈로그 (개발 일감)

## 목차
- 접근경로 요약표 (먼저 읽기)
- 싼 경로 소스 (WebFetch/RSS/API/사이트맵) — 1차 타겟
- Browser MCP 필수 소스 — 2차 타겟
- 제외/주의 (잘못된 형태·폐업)
- 접근성은 변한다 — probe 원칙

> 접근성은 **(1) 도구마다 다르고 (2) 시간에 따라 변한다.** 아래 ✅/❌는 2026-06 WebFetch 실측 스냅샷이며 영구 진실이 아니다. **쓰기 직전 1회 직접 시도(probe)로 재확인**한다. 한 번 막힘을 영구 차단으로 일반화하지 말 것.

---

## 접근경로 요약표

| 순위 | 플랫폼 | 지역 | 규모(2026 추정) | 개발일감 URL | 접근경로 | 비로그인 핵심 필드 | API/사이트맵/RSS |
|---|---|---|---|---|---|---|---|
| 1 | **Freelancer.com** | 글로벌 | ~4.2M 방문/월; 누적등록 ~88.7M(누적, 활성 아님) | `freelancer.com/jobs/python/` | **WebFetch ✅** (서버렌더) | 제목·전체설명·스킬·예산범위·고정/시급·**입찰수+평균입찰**·등록일·프로젝트ID | 공식 OAuth2 REST API + Python SDK / 사이트맵 / ⚠️**RSS `/rss.xml`는 입찰수 없음·전분야 잡탕(신선도용)** |
| 2 | **Guru.com** | 글로벌(US) | ~550K 방문/월 | `guru.com/d/jobs/c/programming-development/` | **WebFetch ✅** | 제목·설명·예산·고정/시급·**견적수(quotes)**·등록일·고용주 지출/평점·스킬 | 공개 API/RSS 없음; 사이트맵 + `/pg/N/` 페이지네이션 |
| 3 | **PeoplePerHour** | UK/EU | ~1.2~3M 방문/월(출처 불일치) | `peopleperhour.com/freelance-jobs/technology-programming` | **WebFetch ✅** | 제목·**전체설명**·예산·고정/시급·**제안수(proposals)**·등록일·클라이언트명 | 미확인; `?sort=latest&page=N` 동작 |
| 4 | **We Work Remotely** | 원격 글로벌 | ~2.4M 방문/월 | `weworkremotely.com/categories/remote-programming-jobs` | **WebFetch ✅** | 제목·회사·전체설명·지역·카테고리·등록일·간혹 연봉 | **깨끗한 RSS** `…/remote-programming-jobs.rss`(정형 전문) |
| 5 | **Arc.dev** | 원격 글로벌 | ~1M 방문/월 | `arc.dev/remote-jobs` | **WebFetch ✅** | 제목·회사·연봉/시급범위·위치·등록일·스킬 (일부는 가입후) | 공개 API/RSS 없음 |
| 6 | **Contra** | 글로벌 | ~1.5~1.8M 방문/월 | `contra.com/search?type=projects` | **혼합 → Browser MCP 권장**: 검색은 빈 SPA, 홈/프로필/챌린지는 서버렌더 | 페이지마다 다름 | 공개 API/RSS 없음; SPA |
| 7 | **Gun.io** | US, vetted | ~109K 방문/월 | `gun.io/jobs/` | **WebFetch 부분 ✅**(공개 티저만) | 제목·스택; **요율 없음**, 상세는 가입후 | 없음 |
| ★ | **Upwork** | 글로벌(최대 GSV) | ~35.7M 방문/월; ~18M 프리랜서; FY24 GSV $4.0B; Q1-2026 GSV $987M, 활성클라이언트 ~784K | `upwork.com/nx/search/jobs/?q=…` | **Browser MCP 필수**: 검색 **403**, 구 RSS **410 Gone** | (WebFetch 불가) | RSS 폐기(410); 공개 API는 파트너 승인제 |
| — | **Wellfound**(ex-AngelList) | 스타트업 글로벌 | ~4.3M 방문/월; 자칭 12M 후보(~½ 엔지니어) | `wellfound.com/jobs` | **Browser MCP/로그인 필수**: `/jobs` **403**, 검색 로그인 요구 | 비로그인 불가 | 없음 |
| — | **Workana** | 라틴아메리카 | ~2.5M 방문/월; 자칭 ~2M 프리랜서(브라질 多) | `workana.com/en/jobs?category=it-programming` | **Browser MCP 필요**: `/jobs`가 가입 splash 반환 | 비로그인 불가(테스트 URL 기준) | 미확인 |

---

## 싼 경로 소스 (1차 타겟) — WebFetch/RSS/API로 즉시 마이닝

### 1. Freelancer.com — 최우선 (원자료·접근성 모두 최고)
- **목록**: `https://www.freelancer.com/jobs/python/`(서버렌더). 페이지네이션 `…/jobs/python/2/`(최대 100/페이지). 다른 스킬 슬러그: `/jobs/php/`, `/jobs/javascript/`, `/jobs/web-development/` 등.
- **상세**(`…/projects/python/{slug}`): 비로그인으로 전체 제목·**전체 미절단 설명**·스킬태그·예산범위·고정/시급·**입찰수(예 144)**·**평균입찰($/hr)**·등록일·상태·숫자 프로젝트ID 노출.
- **기계 판독 3종**:
  - 공식 REST API: `https://www.freelancer.com/api/projects/0.1/projects`(헤더 `freelancer-oauth-v1`), 공식 Python SDK가 프로젝트 검색 지원. ⚠️ 무료 티어 쿼터는 미확인 — 대량 마이닝 전 한도 확인.
  - ⚠️ **RSS**: `https://www.freelancer.com/rss.xml`(20건: title·link·예산 description·pubDate·category). **입찰수(demand_count) 없음 + 개발 전용 아님(전 분야 잡탕 firehose — 실측상 20건 중 SW는 ~2건).** → **신선도 핑(새 공고 감지)으로만** 쓰고, **수요강도가 필요하면 반드시 HTML 목록 `/jobs/{skill}/`을 쓴다**(거기에만 입찰수·평균입찰 있음). RSS만으로 수집하면 핵심 신호가 빠진다.
  - SEO 사이트맵.
- **신호**: 입찰수/평균입찰 = 강력한 수요강도(단 **HTML 목록·상세에서만**, RSS엔 없음). 저가·고볼륨 **입찰형** 마켓이라 딜플로우 막대.
- ⚠️ **데이터 위생**: HTML 목록에 비정상 예산이 섞임(실측 "$137,166/hr" 등). 예산은 정상 밴드 밖이면 버리거나 표시(`collection-and-access.md` §6).

### 2. Guru.com — 강력한 2번 (개방·견적수 신호)
- **목록**: `https://www.guru.com/d/jobs/c/programming-development/` (WebFetch ✅). 페이지네이션 `…/pg/2/`. 스킬 변형 `…/jobs/skill/software-development/`. "Sort by: Newest" 가능.
- **필드**: 제목·설명·예산·고정/시급·**견적수(quotes, 예 34·95·117)**·등록일·고용주 지출/평점.
- 공개 API/RSS 없음. 규모는 작지만 Programming&Development가 최대 카테고리, US/비즈니스 클라이언트 비중.

### 3. PeoplePerHour — UK/EU 클라이언트 (롱테일이 다름)
- **목록**: `https://www.peopleperhour.com/freelance-jobs/technology-programming` (WebFetch ✅, ~141건 렌더). `?sort=latest&page=N`.
- **필드**: 제목·**다단락 전체설명**·예산(고정/시급)·**제안수(proposals, 예 49·107·131)**·등록일·클라이언트명. 스킬은 본문 내부에 섞임(별도 태그 아님).

### 4. We Work Remotely — 최고의 RSS (단, 채용형)
- **목록**: `https://weworkremotely.com/categories/remote-programming-jobs` (WebFetch ✅).
- **RSS**: 같은 경로 + `.rss` → 정형 전문(title·company·region·category·**전체 HTML 설명**·pubDate·link·logo). 가장 마찰 없는 수집원.
- ⚠️ **주의1**: 대부분 **정규/계약 채용**이지 스코프형 프로젝트가 아님 → 페인 신호가 "채용 니즈" 형태. 그래도 폭넓은 수집에 유용.
- ⚠️ **주의2(staleness)**: RSS에 **evergreen 재게시**가 섞임(실측 pubDate 2024-05, 2026-04이 최신과 혼재). pubDate를 액면 그대로 추세 계산에 쓰지 말 것 — 실행기간보다 오래된 항목은 표시/제외(`collection-and-access.md` §6).

### 5·7. Arc.dev / Gun.io — 보조
- Arc.dev `arc.dev/remote-jobs`(WebFetch ✅): vetted 원격 개발 수요, 채용형. Gun.io `gun.io/jobs/`: 공개 티저(요율 없음).

---

## Browser MCP 필수 소스 (2차 타겟) — 막힘 = 승격, 스킵 아님

> 아래는 싼 경로로 안 되는 것이 **실측 확인된** 소스다. `browser-mcp-access` 스킬 절차로 승격한다: navigate→snapshot, 막히면(봇차단/캡챠/로그인) 사용자에게 탭 열기·Connect·로그인 요청 후 대기. 브라우저 미연결이면 먼저 연결 요청.

### Upwork — 최대 규모, 최대 마찰 (2차 1순위)
- 개발일감 검색: `https://www.upwork.com/nx/search/jobs/?q=web+scraping`(쿼리 다양화). WebFetch는 **403**, 구 RSS는 **410**. → **Browser MCP 전용.**
- 비로그인 navigate가 막히면 사용자에게 "Upwork 탭 직접 열고 BrowserMCP Connect(또는 로그인)"를 요청. 로그인 세션이면 검색·상세가 대개 열린다.
- 수집 후 정규화: 제목·설명·스킬·예산(고정/시급)·**제안수(밴드로 표기되곤 함)**·클라이언트 총지출·등록일. 제안수가 가려지면 reply-rate/밴드로 대체.
- 카테고리/리플라이율 참고: Web Dev·Mobile은 포화(경쟁 高), Lead Gen·정보보안·UX는 상대적 저경쟁(`collection-and-access.md` 참조).

### Wellfound / Workana / Contra(검색)
- **Wellfound** `wellfound.com/jobs`(403/로그인): 스타트업 개발 수요. 로그인 후 Browser MCP.
- **Workana** `workana.com/en/jobs?category=it-programming`(로그인 splash): 라틴아메리카 수요. 실제 목록 경로는 Browser MCP로 확인 필요.
- **Contra** `contra.com/search?type=projects`(빈 SPA): 노코드/인디 인접. 검색은 Browser MCP, 단 홈/프로필/챌린지 페이지는 서버렌더라 WebFetch로도 일부 됨.

---

## 제외 / 주의 (페인 마이닝에 부적합)
- **Fiverr / Fiverr Pro**: **공개 의뢰판 없음.** 구 "Buyer Requests"는 2023 폐지, 비공개 AI매칭 "Briefs"로 대체 → 클라이언트 페인 마이닝 불가. (규모는 큼: ~36.7M 방문/월.)
- **Toptal**: `/freelance-jobs/*`가 **403**, 실제론 SEO/마케팅 페이지지 라이브 의뢰판 아님. Browser MCP로도 마케팅 콘텐츠만.
- **Codementor / Lemon.io**: **개발자 디렉터리**(개발자를 고용하는 곳)지 클라이언트 의뢰글 아님 — 잘못된 형태.
- **99designs**: `99designs.com/contests`는 잘 열리고(제목·브리프·**상금**·참가수) 풍부하나 **디자인 전용** — SW 페인 확장 시에만 인접 활용.
- **Twago**: **폐업**(2024경, → Randstad talent-pool.com 리다이렉트). 드롭.

---

## 접근성은 변한다 — probe 원칙
- ✅/❌는 스냅샷이다. **쓰기 직전 1회 직접 navigate/WebFetch로 재확인**한다.
- 한 도구가 막혀도 다른 도구는 될 수 있다(WebFetch 403 → Browser MCP 가능 등).
- 자동 navigate 차단 ≠ 영구 불가. 사용자 세션 탭 + Connect로 뚫리는 경우가 흔하다.
- 404·"이전됨" 신호는 끝이 아니라 추적 단서다(`browser-mcp-access` 규칙 5).
