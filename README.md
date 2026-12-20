# mining-global-freelance-saas-opportunities

전 세계 프리랜서/외주 개발 플랫폼의 의뢰글을 수집·분석해, 1인 인디해커가 판매할 B2B SaaS 기회를 발굴하는 에이전트 스킬입니다.

Last updated: 2026-12-20

## 개요

- 대상은 일감을 찾는 프리랜서가 아니라 **제품을 만들어 파는 1인 인디해커**입니다.
- Freelancer.com, Guru, PeoplePerHour, We Work Remotely, Upwork, Wellfound, Workana, Contra 등의 공고에서 반복되는 수작업 페인을 찾습니다.
- 일회성 공고 1건이 아니라 **여러 클라이언트에 걸쳐 반복되는 페인 클러스터**를 후보로 다룹니다.
- 외주 공고를 페인·예산(WTP)·긴급성·바이어 페르소나가 담긴 수요 신호로 보고, 증거 없는 주장과 랭킹을 금지합니다.
- 증거가 충분한 "기회 0개"도 정상 결과로 봅니다. 성공 기준은 개수가 아니라 깊이와 정직입니다.
- 한국 시장은 자매 스킬 `mining-korea-freelance-saas-opportunities`를 사용하고, 이 스킬은 글로벌(영어권) 소스를 기본으로 합니다. 이미 가진 아이디어의 검증용은 아닙니다.

## 주요 기능

- **소스별 수집 경로 라우팅**: WebFetch/RSS/공식 API/사이트맵 같은 싼 경로를 먼저 probe하고, 막힌 사이트만 Browser MCP로 승격합니다.
- **수집 완수 게이트**: 계획한 모든 소스와 쿼리를 닫힌 상태값(`수집됨`, `막힘-사용자조치대기`, `막힘-사용자합의스킵`)으로 종결했는지 Step 3 진입 전에 대조합니다.
- **정규화 및 클러스터링**: 공고를 공통 스키마로 저장하고, 중복제거·예산 정제·staleness 처리를 거쳐 반복 페인 클러스터로 묶습니다.
- **생산화 점수**: 9개 차원(0~5점 × 가중)으로 100점 만점을 계산하고, VETO 안티시그널 게이트와 구독/크레딧/하이브리드 가격모델 적합성, 일회성→반복수익 리프레이밍을 평가합니다.
- **솔로핏과 랭킹**: 웻지·유통·구현 난이도로 1인 적합성을 매기고 생산화 점수와 함께 최종 순위를 정합니다.
- **독립 감사 루프**: `references/auditor-prompt.md`에 따라 별도 감사관 서브에이전트가 증거 파일과 인용문을 직접 확인하고, FAIL이면 지목된 빈틈을 보강해 재감사합니다.

## 사용법

이 저장소는 실행 코드나 설치 스크립트가 아니라 `SKILL.md`와 `references/` 문서로 구성된 스킬 패키지입니다.

스킬을 지원하는 에이전트 환경에서 이 디렉터리를 스킬로 사용하고, 다음과 같이 요청합니다.

```text
아이디어가 없는데 글로벌 프리랜서/외주 시장에서 SaaS·마이크로SaaS 기회를 찾아줘.
```

- 시작 전에 Browser MCP 연결을 확인합니다. `mcp__browsermcp__browser_navigate` 스키마가 로드되는지 확인하고, 연결되어 있지 않으면 `SKILL.md`의 Step B~D 절차에 따라 설치 여부를 판별하고 재연결을 요청합니다. 연결 전에는 싼 경로 수집도 시작하지 않습니다.
- 입력은 관심 분야, 강점/스킬, 타깃 고객, 제외 대상, 최대 실행 시간(기본 60분), 깊이 목표(soft, 기본 2~3개)이며 비워 두면 기본값으로 진행합니다.
- 진행 중 리포트는 `topics/global-freelance-discovery/output/discovery-{YYYYMMDD-HHMM}.md`에, 증거는 `topics/global-freelance-discovery/output/evidence/{YYYYMMDD-HHMM}/`에 저장하는 방식으로 설계되어 있습니다.
- 최종 리포트 골격은 `references/report-template.md`를 사용하며, 종료상태는 `audit-passed`, `budget-exhausted-with-gaps`, `exploration-exhausted` 중 하나입니다.

## 워크플로우

```text
Step 0  입력 수집 + 리포트/증거 폴더 생성
Step 1  계획 — 대상 플랫폼·쿼리 매트릭스·커버리지 매니페스트
Step 2  수집 — 싼 경로 우선, 막히면 Browser MCP 승격, 그래도 막히면 전면 중단·보고·대기
Step 2.5 수집 완수 게이트 — 미수집·미실행 쿼리 0건 확인
Step 3  클러스터링 — 반복 페인 클러스터와 강도 정량화
Step 4  생산화 점수 — 9차원 루브릭 + VETO + 가격모델 + 리프레임
Step 5  솔로핏 점수 + 랭킹
Step 6  독립 감사관(함정테스트 → 감사 → 수정 루프) → 종료상태 확정
```

## 저장소 구조

```text
mining-global-freelance-saas-opportunities/
├── SKILL.md
└── references/
    ├── auditor-prompt.md
    ├── collection-and-access.md
    ├── platform-catalog.md
    ├── productizability-rubric.md
    └── report-template.md
```

| 경로 | 내용 |
|---|---|
| `SKILL.md` | 스킬의 목적, 핵심 원칙, Browser MCP 연결 게이트, 전체 워크플로우와 종료 규칙 |
| `references/platform-catalog.md` | 플랫폼별 개발일감 URL, 접근경로, 수집 가능한 필드와 제외/주의 대상 |
| `references/collection-and-access.md` | 접근 라우팅, 정규화 스키마, 쿼리 매트릭스, 수집 완수 게이트, 클러스터링·정량화 |
| `references/productizability-rubric.md` | 9차원 생산화 점수, VETO 게이트, 가격모델, 반복수익 리프레이밍, 솔로핏 |
| `references/report-template.md` | 한국어 기회 리포트 템플릿과 커버리지 매니페스트·쿼리 실행 대장 |
| `references/auditor-prompt.md` | 독립 감사관 프롬프트, 체크리스트, 함정테스트 및 수정 루프 |

## 요구사항 및 주의사항

- **Browser MCP**: 이 스킬의 선행 게이트는 Browser MCP 연결 확인입니다. `mcp__browsermcp__browser_navigate`, `mcp__browsermcp__browser_snapshot` 등 `mcp__browsermcp__*` 도구를 사용하며, 미연결·로그인 벽·캡챠·봇차단·403·타임아웃·빈결과 등으로 수집이 막히면 다른 수집까지 즉시 멈추고 현재 상태를 저장한 뒤 사용자에게 보고하고 대기합니다.
- **무단 스킵 금지**: 계획에 적은 소스와 쿼리는 실제 probe 후 `수집됨` 또는 막힘+에스컬레이션으로만 종결해야 합니다. "시간상", "한계 가치 낮음" 같은 자가판단으로 건너뛰거나 `미수집` 상태로 클러스터링에 진입할 수 없습니다.
- **접근성은 변합니다**: `references/platform-catalog.md`의 접근성 표시는 2026-06 기준 스냅샷이며 영구적인 사실이 아닙니다. 사용 직전에 직접 probe로 재확인해야 합니다.
- **플랫폼별 제약**: Upwork는 Browser MCP 필수(검색 403, 구 RSS 410)로 기록되어 있고, Wellfound/Workana/Contra 검색 등도 Browser MCP 또는 로그인이 필요합니다. Fiverr/Fiverr Pro, Toptal, Codementor/Lemon.io, Twago 등은 이 스킬의 페인 마이닝 대상에서 제외하거나 주의하도록 정리되어 있습니다.
- **감사와 도구**: Step 6은 Agent 도구로 독립 감사관 서브에이전트를 실행하는 절차를 전제로 합니다. 감사관은 브라우징하지 않고 리포트와 증거 파일만 읽습니다.
- **관련 스킬**: Browser MCP 접근/막힘 대응은 `browser-mcp-access` 스킬을 REQUIRED BACKGROUND로 참조합니다.
- **라이선스 표기**: `SKILL.md` frontmatter에는 `license: Proprietary. 자유 사용.`으로 표기되어 있습니다.
