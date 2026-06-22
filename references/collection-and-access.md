# 수집·접근 라우팅 + 클러스터링

## 목차
- 1. 접근 라우팅: 싼 경로 → Browser MCP 승격
- 2. 정규화 스키마
- 3. 소스별 쿼리 매트릭스
- 4. 대용량 페이지 깊이 수집
- 5. 클러스터링 (반복 페인으로 묶기)
- 6. 클러스터 강도 정량화

---

## 1. 접근 라우팅: 싼 경로 → Browser MCP 승격
플랫폼마다 아래 순서로 시도한다. **막힘은 스킵 사유가 아니라 승격·보고·대기 사유**다. 승격조차 막히면 **전면 하드 중단·보고·대기**(SKILL.md 원칙 1·3).

```
1. 싼 경로 probe (플랫폼별, platform-catalog.md 참조)
   - ⚠️ RSS는 인증불요·정형이지만 신호가 빠질 수 있다:
       · Freelancer /rss.xml = 입찰수 없음 + 전분야 잡탕 → 신선도 핑으로만,
         수요강도(demand_count)는 HTML /jobs/{skill}/ 에서 수집.
       · WWR …rss = 본문 전량 OK이나 evergreen 재게시 섞임 → 오래된 pubDate 표시/제외.
   - 공식 API 있으면 API (Freelancer REST) — 단 쿼터 확인
   - 사이트맵으로 신규/개별 URL 열거
   - 서버렌더 목록·상세 WebFetch (demand_count·예산이 필요하면 RSS가 아니라 HTML)
   └─ 성공 → Step 2 정규화 추출
   └─ 막힘(403/로그인/SPA 빈렌더/타임아웃/빈결과) → 2단계
2. Browser MCP 승격 (browser-mcp-access 스킬 절차)
   - browsermcp 연결 확인. 미연결 → 사용자에게 연결(Connect) 요청
   - mcp__browsermcp__browser_navigate → browser_snapshot
   - 봇차단/캡챠/로그인 벽 → 탭 유지 + 사용자에게 직접 열기/Connect/로그인 요청 후 대기(하드 중단)
   - 무거운 SPA 클릭/입력 타임아웃 → 분업(사용자 입력, 메인 snapshot 읽기)
   └─ 실패해도 실패 산출물(스크린샷/에러) 저장 + 매니페스트 '막힘(사유+경로)'
   └─ ★에스컬레이션 증거 의무: 막힘은 '기록'만으로 끝나지 않는다. 반드시
      evidence/{date}/escalation-{platform}.md 에 (a)사용자에게 보낸 정확한 메시지
      (b)사용자 결정(연결함/조치함/스킵승인)을 적는다. 이 파일이 없으면 그 막힘은
      '무단 스킵'으로 간주되고 감사관이 FAIL 처리한다(auditor-prompt 항목 1).
3. ★전면 하드 중단·대기(절대 조용한 스킵·병렬 우회 금지): 어떤 소스든 막히면
   (브라우저 미연결·로그인·캡챠·봇차단·403·SPA 빈렌더·타임아웃·빈결과·그 외 예기치
   못한 이유) → 진행 중이던 다른 싼 경로 수집까지 즉시 멈추고, 증거·리포트·매니페스트를
   현재 상태로 저장한 뒤, 에스컬레이션 메시지를 보내고 사용자 결정을 받을 때까지 대기한다.
   "예산이 짧으니 병렬로 계속" 식의 우회는 금지(SKILL.md 원칙 1). 여기서 기다리는 것은
   회피 대상 idle-block이 아니라 규칙이 요구하는 의도적 대기다. 사용자 미응답으로 최대
   시간이 소진되면 그 소스를 '막힘-사용자조치대기'로 두고 종료상태 budget-exhausted-with-gaps.
4. 스킵/우회는 오직 사용자 결정으로만(escalation 파일에 결정 기록). 사용자가 명시적으로
   승인한 소스만 매니페스트에 '막힘-사용자합의스킵'(사유·영향 명시)으로 남긴다. "시간상/40분
   이라" 같은 자가발급 제약으로 스킵 금지.
```

**robots/예의:** Freelancer는 Crawl-delay 준수, 과도 요청 금지. API 쿼터·ToS 존중. 봇차단은 회피하려 무리하지 말고 Browser MCP 사용자 세션으로 승격.

**probe 원칙:** "막혔다"고 추측 말고 쓰기 직전 1회 직접 시도. WebFetch 403이라도 Browser MCP는 될 수 있고, 자동 navigate 차단이라도 사용자 Connect 탭은 통과하는 경우가 흔하다.

---

## 2. 정규화 스키마
수집한 모든 공고를 동일 스키마로 증거 폴더에 저장(예: `evidence/{date}/listings-{platform}.jsonl` 또는 표):
```
{ title, description, skills[], budget, rate_type(fixed|hourly|monthly),
  demand_count, posted_at, client_type(business|individual|unknown), source, url }
```
- **demand_count** = 플랫폼 공통 수요강도 랭커: Freelancer **입찰수(+평균입찰, HTML에서만)**, Guru **견적수**, PeoplePerHour **제안수**, Upwork **제안 밴드/reply-rate**. 없으면 `null` + 사유. (Freelancer RSS엔 없으니 HTML 사용 — platform-catalog 참조)
- description은 **전문**을 저장(절단 금지). 비로그인 절단 시 그 사실을 기록하고 가능하면 승격으로 전문 확보.
- **client_type**: 싼 소스 대부분은 개인명만 노출해 business/individual 판별이 어렵다. 본문·예산규모·표현으로 추정하되 불명이면 `unknown`으로 두고 진행한다(이 필드 때문에 막히지 말 것).
- **per-source 깊이 하한**: 막히지 않은 싼 소스마다 **≥2 페이지(약 40건) 또는 더 적으면 사유 기록**. 페이지1만 긁고 끝내지 말 것(분포·꼬리가 클러스터 정량화에 필요 — §6).

---

## 3. 소스별 쿼리 매트릭스 (앵글을 다양화 — 동의어 반복 금지)
시드 키워드 `[topic]`을 채우되 *각도*를 바꾼다. 인디해커 렌즈("사람이 반복하는 자동화 가능 작업")로 키워드를 고른다 — 예: automate, recurring, monitor, sync, scrape, report, integration, "every month", ongoing, maintenance.

- **Freelancer.com**: 스킬 슬러그 목록(`/jobs/python/`, `/jobs/web-scraping/`, `/jobs/data-entry/`, `/jobs/api/`) + `/rss.xml`. 최소 **3종 이상 카테고리 교차**, 페이지네이션으로 분포 확인.
- **Guru**: `…/c/programming-development/` + `…/skill/{skill}/`, `/pg/N/`로 꼬리까지.
- **PeoplePerHour**: `…/technology-programming?sort=latest&page=N`.
- **We Work Remotely**: `…/remote-programming-jobs.rss`(전량) — 채용형임을 태깅.
- **Upwork(Browser MCP)**: `…/nx/search/jobs/?q=` 에 자동화·반복 키워드 다양 투입(예 "recurring report automation", "data scraping monthly", "shopify app", "n8n zapier integration").

**교차 다양화 규칙:** 키워드 1개로 끝내지 말 것. "수집 ≠ 특성화" — 가설 확인됐다고 분포 수집을 건너뛰지 않는다.

---

## 4. 대용량 페이지 깊이 수집
- WebFetch/snapshot 결과가 수만 자라 파일로 저장되면, `grep`은 **분류(triage)용**으로만: 차단신호·헤드라인·신호라인(`$`, `/mo`, `monthly`, `recurring`, `ongoing`, `automate`, `every`, `maintain`).
- **분포·순위·꼬리·전체 목록**(클러스터 volume, 예산 분포, 입찰수 분포)이 필요하면 → 저장 파일을 **서브에이전트(Agent)에게 청크 단위 100% 정독**시켜 요약·인용 회수. grep 헤드라인으로 깊이를 대체하지 말 것.
- 사이트당 깊이 하한선: 목록형은 상위 N + 꼬리 표본(페이지네이션), 검색형은 키워드 3종 교차, 결론에 제품 단위 수치가 중요하면 상세 페이지까지.

---

## 5. 클러스터링 (반복 페인으로 묶기)
개별 공고를 **반복 페인 클러스터**(audience × 작업 유형)로 묶는다. 도구 없이 의미 기반으로 묶되 방법론은 BERTopic 파이프라인을 따른다:
1. 각 공고(제목+설명)의 의미를 파악(임베딩 관점).
2. 유사 작업끼리 군집, 노이즈는 별도.
3. 각 군집의 변별 키워드로 **사람이 읽을 라벨** 부여(예: "경쟁사 가격 정기 모니터링", "PDF→구조화 데이터 추출", "리뷰/리드 정기 수집").
대안: JTBD 결과기반 군집(인구통계 아닌 *원하는 결과/미충족 니즈*로 묶기).

> 클러스터는 **여러 다른 클라이언트**에 걸쳐야 의미 있다(SKILL.md 원칙 4). 단일 클라이언트 반복은 클러스터가 아니다.

---

## 6. 클러스터 강도 정량화

**데이터 위생 (정량화 전 필수):**
- **중복제거 키**: 정규화한 `(title + budget + description 앞 100자)`로 dedup. 같은 프로젝트가 여러 페이지·여러 사이트에 중복 게시되므로 안 하면 volume이 부풀려진다.
- **예산 sanitize**: 정상 밴드 밖 값(예 "$137,166/hr" 같은 파싱 오류·이상치)은 중앙값·범위 계산에서 **버리거나 표시**(조용히 쓰지 말 것).
- **staleness**: posted_at이 실행기간(예 최근 90일) 밖이거나 evergreen 재게시(WWR RSS 등)인 항목은 **추세/속도 계산에서 제외/표시**. 액면 pubDate로 추세를 왜곡하지 말 것.

각 클러스터에 복합 강도 점수(가중은 튜닝):
- **(a) Volume** — 클러스터당 공고 수(위 dedup 적용 후).
- **(b) 추세/속도** — 주/월당 공고 수의 기울기 또는 YoY. 상승 > 평탄 > 하락.
- **(c) 수요강도 vs 경쟁** = 공고당 입찰/제안/견적 수. Upwork은 **reply-rate**(플랫폼 평균 ~7.45%) 활용 가능. 규칙: **저볼륨+고리플라이 = 저경쟁 미개척 / 고볼륨+저리플라이 = 함정(포화).** (참고: Lead Gen·정보보안·UX는 미개척 경향, Web/Mobile Dev는 포화 경향.)
- **(d) 예산 분포** — 클러스터별 중앙값·범위($/client). 높을수록 가중.
- **(e) 반복 클라이언트** — 같은 곳이 같은 일을 90일 내 여러 번 = 만성·반복 페인.

```
ClusterStrength = w1·Volume(deduped) + w2·TrendSlope
               + w3·DemandIntensity(reply-rate/역(입찰/공고))
               + w4·MedianBudget + w5·RepeatClientShare
```
랭킹은 *수요*만이 아니라 *기회*로: Opportunity = Importance + max(0, Importance − Satisfaction). 공고 volume/강도→importance, 기존 툴 품질→satisfaction. **고수요 + 저만족(툴 부재/조악) = 최고 클러스터.**
