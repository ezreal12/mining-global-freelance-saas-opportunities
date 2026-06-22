---
name: mining-global-freelance-saas-opportunities
description: 전 세계 프리랜서/외주 개발 플랫폼(Upwork, Freelancer.com, Fiverr, Guru, PeoplePerHour, We Work Remotely, Toptal, Contra 등)의 의뢰글·프로젝트 공고를 분석해, 1인 인디해커가 월구독·크레딧으로 팔 B2B SaaS 기회(반복적이고 자동화 가능한 페인 포인트)를 발굴할 때 사용한다. 일감을 찾는 프리랜서용이 아니다. 싼 경로(WebFetch/RSS/공식 API/사이트맵)로 먼저 수집하고, 로그인·JS렌더·봇차단(403)으로 막힌 사이트는 Browser MCP로 승격하며 절대 조용히 스킵하지 않는다. 공고를 반복 페인 클러스터로 묶어 생산화 가능성 루브릭으로 점수화하고, 증거 기반·독립 감사를 거친 한국어 기회 리포트를 만든다. global freelance marketplace mining, micro-SaaS idea discovery, productized service, market opportunity, Upwork scraping.
license: Proprietary. 자유 사용.
---

# 글로벌 프리랜서 플랫폼 → B2B SaaS 기회 발굴

## 목적
전 세계 프리랜서/외주 개발 플랫폼의 **클라이언트 의뢰글·구인공고**를 수집·분석해, **1인 인디해커가 기업 고객에게 월구독·크레딧으로 팔 SaaS 기회**를 발굴한다. 핵심 가설: **여러 기업이 같은 수작업을 반복해서 외주로 의뢰한다면, 그 일은 사람이 아니라 소프트웨어가 해야 한다.** 외주 공고는 *페인 + 예산(WTP) + 긴급성 + 바이어 페르소나*를 한 건에 담은 가장 강한 수요신호(revealed preference)다.

**성공 기준은 개수가 아니라 깊이·정직이다.** 증거가 충분한 "기회 0개"도 정상 결과다. 본 스킬의 사용자는 **일감을 찾는 프리랜서가 아니라, 제품을 만들어 파는 인디해커**임을 모든 판단에서 잊지 말 것.

## 언제 사용하나
- 사용자가 "아이디어가 없는데 글로벌 프리랜서/외주 시장에서 SaaS·마이크로SaaS 기회를 찾아달라"고 할 때.
- 외주로 반복 의뢰되는 개발 작업에서 **제품화(productize)할 페인**을 찾고 싶을 때.
- 이미 가진 아이디어를 *검증*하려는 경우엔 쓰지 않는다(그건 별도 검증 플로우).
- 한국 시장이 대상이면 자매 스킬 `mining-korea-freelance-saas-opportunities`를 쓴다. 본 스킬은 **글로벌(영어권) 소스 기본**.

## 핵심 원칙 (비협상)
1. **조용한 실패 절대 금지.** 막히거나(403·로그인·SPA·타임아웃·빈결과) 예상 밖 상황이 나면 임의로 보류·생략·축소하지 말고 **탭/상태를 유지한 채 즉시 사용자에게 보고**하고 결정을 기다린다. "무거우니 미시도", "시간상", "depth 판단으로 생략" 같은 *자가발급 제약*으로 단계를 빼는 것은 위반이다. (자세한 절차는 `browser-mcp-access` 스킬 — **REQUIRED BACKGROUND**)
2. **증거 게이트.** 어떤 기회도 *저장된 산출물 파일 + 그 파일에서 따온 직접 인용* 없이는 랭킹될 수 없다. **"기억으로 결론" 금지**(포함도 배제도). 페이지를 열어 저장하지 않았으면 주장할 수 없다.
3. **싼 경로 먼저, 막히면 Browser MCP 승격.** WebFetch/RSS/공식 API/사이트맵으로 되는 소스는 그것으로. 막힌 소스는 Browser MCP로 승격하되, **브라우저 미연결·로그인 필요 시 사용자에게 요청 후 대기**(원칙 1). 막힘 = 스킵 사유가 아니라 보고·승격 사유다.
4. **클러스터로 판단, 단건으로 판단 금지.** 눈에 띄는 공고 1건은 일화다. 제품은 **여러 다른 클라이언트에 걸쳐 같은 요청이 반복될 때만** 실재한다.
5. **페르소나 고정 = 인디해커.** 모든 점수·결론은 "이걸 솔로가 몇 주 안에 만들어 구독/크레딧으로 팔 수 있나"의 렌즈로 본다.

## 선행 확인 (시작 전)
- **Browser MCP 의존성**: 글로벌 싼 소스(Freelancer.com·Guru·PeoplePerHour·We Work Remotely)는 **WebFetch만으로** 된다. 단 **Upwork·Wellfound·Workana·Contra 검색**은 Browser MCP가 필요하다. 이 소스에 도달하기 전에 `.mcp.json`의 `browsermcp` 서버 존재와 연결을 확인하고, 미연결이면 사용자에게 연결을 요청한다. 설치/연결 절차는 `browser-mcp-access` 스킬의 `references/setup-and-troubleshooting.md`를 따른다.
- 도구명은 `mcp__browsermcp__browser_navigate`, `mcp__browsermcp__browser_snapshot` 등 완전수식명으로 호출한다.

## 워크플로우 (체크리스트 — 응답에 복사해 진행 표시)
```
- [ ] Step 0: 입력 수집 + 리포트/증거 폴더 생성
- [ ] Step 1: 계획 — 대상 플랫폼·쿼리 매트릭스·커버리지 매니페스트
- [ ] Step 2: 수집 — 싼 경로 우선, 막힘은 Browser MCP 승격(무단 스킵 금지)
- [ ] Step 3: 클러스터링 — 반복 페인으로 묶고 강도 정량화
- [ ] Step 4: 생산화 점수 — 9차원 루브릭 + VETO + 가격모델 + 리프레임 (증거 게이트)
- [ ] Step 5: 솔로핏 점수 + 랭킹
- [ ] Step 6: 독립 감사관(함정테스트→감사→수정루프) → 종료상태 확정
```

### Step 0 — 입력 수집 (모두 선택, 기본값 적용)
한 번만 간단히 묻고, 비우면 기본값을 적용해 자율 진행한다.
1. 관심 분야/도메인 — 기본: 없음 → 넓게 스캔
2. 강점/스킬 — 기본: 제약 없음(솔로핏 점수에 반영하니 받아두면 좋음)
3. 타깃 고객 — 기본: B2B(인디해커가 파는 대상이므로 B2B 우선)
4. 제외할 것(예: "AI 래퍼 금지") — 기본: 없음
5. **최대 실행 시간(유일한 실제 종료 규칙)** — 기본: 60분
6. 깊이 목표(soft, 종료 규칙 아님): 완성 지향할 기회 수 — 기본: 2~3개

입력 후: 셸로 시작시각 기록(`date +%s`). 리포트 파일을 즉시 빈 헤더로 생성:
`topics/global-freelance-discovery/output/discovery-{YYYYMMDD-HHMM}.md` (`date +%Y%m%d-%H%M`).
증거 폴더 생성: `topics/global-freelance-discovery/output/evidence/{YYYYMMDD-HHMM}/`.
`references/report-template.md`를 리포트 골격으로 로드.

### Step 1 — 계획
`references/platform-catalog.md`에서 대상 플랫폼을 고른다(접근경로 표시). 기본 1차 타겟: **Freelancer.com(API/RSS) + Guru + PeoplePerHour + We Work Remotely(RSS)** = 싼 경로. 2차(Browser MCP): **Upwork**(최대 규모) 우선, 그다음 Wellfound/Workana/Contra. 시드 입력에서 탐색 키워드 3~5개와 **소스별 쿼리 매트릭스**를 도출(`references/collection-and-access.md`). 리포트에 계획 + **커버리지 매니페스트 골격**(각 플랫폼: 상태=미수집, 접근경로=싼/브라우저)을 쓴다. 승인 기다리지 말고 자율 진행.

### Step 2 — 수집 (접근 라우팅, 증거 저장, 무단 스킵 금지)
`references/collection-and-access.md`의 절차대로, 플랫폼마다 **싼 경로를 먼저 probe**한다.
- 성공 → 목록·상세를 저장하고 각 공고를 **정규화 스키마**로 추출(아래). **싼 소스마다 ≥2 페이지(약 40건) 또는 더 적으면 사유 기록** — 페이지1만 긁고 끝내지 말 것.
- 막힘(403·로그인·SPA 빈렌더·타임아웃·빈결과) → **Browser MCP로 승격**(원칙 1·3). **실패 산출물(에러/로그인벽 스크린샷)을 저장**하고, ★**에스컬레이션 기록 의무**: `evidence/{date}/escalation-{platform}.md`에 (사용자에게 보낸 정확한 메시지 + 사용자 결정[연결함/스킵승인/대기])을 적는다. 막힘을 *기록만* 하고 묻지 않으면 무단 스킵이다.
- ★**대기 vs 시계 금지(idle-block 금지)**: 브라우저 미연결 + 예산이 짧으면 가만히 기다리지 말고, 에스컬레이션을 보낸 뒤 **싼 경로 수집을 병렬로 계속**한다. 예산 종료 시 그 소스를 `막힘-사용자연결대기`로 표시(깨끗한 스킵과 구별), 종료상태는 `budget-exhausted-with-gaps`. **"시간상/N분이라" 같은 자가발급 제약으로 스킵 금지.**
- **스니펫으로 결론 금지.** 인용할 공고/스레드는 실제 페이지를 열어 저장하고 그 파일에서 인용한다. 대용량이면 저장 후 `grep`으로 신호 라인(`$`, `monthly`, `recurring`, `automate`, `every`, `ongoing`)을 채굴하거나, 서브에이전트(Agent)에게 전량 정독시킨다(헤드라인 grep으로 깊이를 대체하지 말 것).

**정규화 스키마(공고 1건):** `{ title, description, skills[], budget, rate_type(fixed/hourly/monthly), demand_count(입찰·제안·지원자수), posted_at, client_type, source, url }`. `demand_count`는 플랫폼 간 공통 **수요강도 랭커**(Freelancer **입찰수=HTML에서만, RSS엔 없음**, Guru 견적수, PeoplePerHour 제안수). 정량화 전 **중복제거·예산 sanitize·staleness 처리** 필수(`collection-and-access.md` §6).

매 변화마다 리포트 파일을 갱신한다.

### Step 3 — 클러스터링 (반복 페인으로 묶기)
개별 공고를 **반복 페인 클러스터**로 묶고, 각 클러스터의 강도를 정량화한다(`references/collection-and-access.md`의 클러스터링·정량화 절차): 중복제거 volume, 추세/속도, **공고당 수요강도**(입찰/제안 수), 예산 분포(중앙값·범위), 반복 클라이언트. 클러스터 라벨을 사람이 읽을 수 있게 붙인다.

### Step 4 — 생산화 점수 (증거 게이트, 적대적)
각 **클러스터**(단건 아님)를 `references/productizability-rubric.md`로 채점한다: **9차원(0~5×가중) → 0~100점**, **VETO 안티시그널 게이트**(주말복제·API래퍼·sherlock·커머디티·일회성맞춤·무료시장·과한통합), **구독/크레딧/하이브리드 가격모델 적합**, **일회성→반복수익 리프레이밍**. 
**랭킹 증거 게이트(4종, 각 저장파일+직접 인용):** ① 수요(반복 의뢰 클러스터) ② 경쟁(실제 경쟁 제품/랜딩 페이지) ③ 무료 OSS/빅테크 sherlock 위협(GitHub/웹) ④ 니치 갭. 하나라도 빠지면 검증통과 아님 → 감사관이 FAIL. 모호하면 강등(데모트) 먼저.

### Step 5 — 솔로핏 + 랭킹
검증통과 클러스터마다 **1인 적합성**(웻지/유통/구현난이도 상중하 → 종합)을 매기고(`references/productizability-rubric.md`), 생산화 점수 + 솔로핏으로 최종 랭킹. 수요가 강해도 솔로핏 하면 후순위.

### Step 6 — 마무리: 독립 감사 (게이트 + 수정 루프)
> **짧은 실행용 경량 무결성 체크(예산상 전체 감사 불가 시 최소선):** 시간이 부족해 독립 감사관까지 못 돌리면, 마무리 전 메인이 **반드시** 자가 점검한다 — ① 랭킹된 후보마다 증거 4종 파일이 실제로 존재하고 인용문이 그 파일에 있나, ② 모든 막힘 행에 실패 산출물 **+ 에스컬레이션 기록**이 있나, ③ 후보가 단건이 아니라 클러스터인가. 하나라도 안 되면 그 후보를 강등하거나 종료상태를 `budget-exhausted-with-gaps`로 정직히 표기. 경량 체크는 독립 감사의 *대체가 아니라* 최소 안전망이다.

`references/auditor-prompt.md`대로:
0. **감사관 함정테스트 1회**: 일부러 깨진 리포트(존재하지 않는 증거파일 인용 + 파일에 없는 인용문)를 먹여 FAIL이 나는지 확인. 결과를 `{evidence}/audit/traptest-{date}`에 저장. PASS가 나오면 프롬프트를 고쳐 재시도.
1. 검증통과 후보를 순신호강도 + 솔로핏으로 랭킹.
2. **감사관 서브에이전트 스폰**(Agent 도구). 리포트 경로·증거 폴더·체크리스트만 주고 *대화·추론은 주지 않는다*. 감사관은 브라우징하지 않는다. 감사관이 판정을 `{evidence}/audit/round-{n}.md`에 쓰고, 리포트 감사 섹션은 그 **경로를 참조**(메인이 판정문을 직접 쓰지 말 것).
3. **FAIL이면** 지목된 항목만 Step 2~4로 돌아가 실제로 증거를 보강하고 재감사. **PASS 또는 시간예산 소진까지 반복**.
4. 예산 소진 시: `## 미완/남은 빈틈`에 감사관 위반을 그대로 인용 + 시작/현재 `date +%s` 산술을 기록. 절대 조용히 위반을 삭제하지 않는다.
5. 종료상태를 정확히 하나로: `audit-passed` / `budget-exhausted-with-gaps` / `exploration-exhausted`.

## 종료 (먼저 오는 것)
1. 감사관 PASS(예산 내) — 클린 종료.
2. 최대 시간 초과 — 정직하게 마무리(미완·빈틈·epoch 기록).
3. 탐색 소진 AND 감사관 PASS.
개수 기반 종료는 없다. 증거 충분한 "0개"도 유효한 PASS이나, 빈손이라도 감사관의 **깊이 하한선**(실질 소스 산출물 다수 + 탐색한 클러스터 표)은 충족해야 한다.

## 항상-라이브 리포트 규칙
진행 변화(공고 수집·증거 저장·검증·강등·감사·종료)마다 리포트 파일을 갱신한다. 차단과 무관하게 항상 최신이라 예상치 못한 중단에도 정확하다.

## 참조 파일
- `references/platform-catalog.md` — 글로벌 플랫폼별 개발일감 URL·접근경로(싼/Browser MCP)·노출 필드·정량신호. (먼저 읽기)
- `references/collection-and-access.md` — 싼 경로→Browser MCP 승격 절차, 정규화 스키마, 쿼리 매트릭스, 클러스터링·정량화.
- `references/productizability-rubric.md` — 9차원 생산화 점수 + VETO 게이트 + 가격모델 + 리프레이밍 + 안티패턴 + 솔로핏.
- `references/report-template.md` — 한국어 기회 리포트 템플릿(증거 테이블·커버리지 매니페스트).
- `references/auditor-prompt.md` — 독립 감사관 프롬프트·프로토콜·함정테스트.

**REQUIRED BACKGROUND:** Browser MCP 접근/막힘 대응은 `browser-mcp-access` 스킬을 따른다(규칙 0 무단스킵 금지, 막힘 유형별 사용자 조치 요청, 분업 패턴, 깊이 수집).
