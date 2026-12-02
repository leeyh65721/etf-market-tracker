# ETF 자동 수집 종합 품질 상태

- 상태: **ERROR**
- 미국 시장 기준일: 2026-12-02 (최신 마감일 2026-12-01)
- 검증된 ETF: **338/353 (95.8%)**
- 공식 22개 지표: **18/22**
- 추가 10개 세부 지표: **6/10 자동 정상**
- ISM 2개 수동 확인, NFCI가 오래되면 최신값으로 사용하지 않음.
- 신규 주의/오류 코드: STALE_ETF_SESSION, BASE_MACRO_INCOMPLETE, BASE_MACRO_HEALTH_UNSAFE, STALE_SCREEN_AUDIT, LINKED_ETF_COVERAGE, LINKED_MACRO_ISSUES, STEP_SCREEN_AUDIT

## 발견 문제

| 수준 | 코드 | 내용 |
|---|---|---|
|ERROR|STALE_ETF_SESSION|Latest closed NYSE session 2026-12-01, scanner shows 2026-12-02|
|ERROR|BASE_MACRO_INCOMPLETE|Baseline 18/22 ok, source state partial|
|ERROR|BASE_MACRO_HEALTH_UNSAFE|Baseline macro health=WARN date=2026-12-02|
|KNOWN|NFCI_NOT_LIVE|NFCI latest official CSV status=stale, requires permitted manual verification|
|WARN|EXTRA_UNAVAILABLE_MFG_NEW_ORDERS|Supplemental automatic metric MFG_NEW_ORDERS is stale; don't use as current|
|ERROR|STALE_SCREEN_AUDIT|data/quality/latest.json shows 2026-11-30 not 2026-12-02|
|WARN|LINKED_ETF_COVERAGE|Insufficient representative ETF same-session price pairs|
|WARN|LINKED_MACRO_ISSUES|1 macro-ETF link data issues|
|ERROR|MODULE_JUDGMENT_ARCHIVE_ERROR|data/decisions/latest.json reports status ERROR|
|ERROR|DECISIONS_INVALID_RECORD|ETF research decision evidence contains invalid records|
|ERROR|STEP_SCREEN_AUDIT|GitHub Actions stage outcome=failure|

## 모듈별 최신 상태

|모듈|상태|
|---|---|
|screen_audit|OK|
|macro_etf_links|available|
|industry_evidence|OK|
|judgment_archive|ERROR|

**기준:** 자동 수집 완료 자체가 발표자료·매매판단 정확도를 보장하지 않음. 변화가 확인되지 않은 지표를 '변화 없음'으로 처리하지 말 것.
개인 계좌/비중/손익 등은 공개 GitHub에 기록하지 않음.
