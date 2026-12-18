# ETF 자동 수집 종합 품질 상태

- 상태: **ERROR**
- 미국 시장 기준일: 2026-12-17 (최신 마감일 2026-12-17)
- 검증된 ETF: **214/353 (60.6%)**
- 공식 22개 지표: **14/22**
- 추가 10개 세부 지표: **6/10 자동 정상**
- ISM 2개 수동 확인, NFCI가 오래되면 최신값으로 사용하지 않음.
- 신규 주의/오류 코드: ETF_COVERAGE_LOW, BASE_MACRO_INCOMPLETE, BASE_MACRO_HEALTH_UNSAFE, MODULE_SCREEN_AUDIT_WARN

## 발견 문제

| 수준 | 코드 | 내용 |
|---|---|---|
|ERROR|ETF_COVERAGE_LOW|Verified 214/353 (60.6%), required >=85%|
|ERROR|BASE_MACRO_INCOMPLETE|Baseline 14/22 ok, source state partial|
|ERROR|BASE_MACRO_HEALTH_UNSAFE|Baseline macro health=WARN date=2026-12-17|
|KNOWN|NFCI_NOT_LIVE|NFCI latest official CSV status=stale, requires permitted manual verification|
|WARN|EXTRA_UNAVAILABLE_INITIAL_CLAIMS|Supplemental automatic metric INITIAL_CLAIMS is stale; don't use as current|
|WARN|MODULE_SCREEN_AUDIT_WARN|data/quality/latest.json reports status WARN|
|ERROR|MODULE_JUDGMENT_ARCHIVE_ERROR|data/decisions/latest.json reports status ERROR|
|ERROR|DECISIONS_INVALID_RECORD|ETF research decision evidence contains invalid records|

## 모듈별 최신 상태

|모듈|상태|
|---|---|
|screen_audit|WARN|
|macro_etf_links|available|
|industry_evidence|OK|
|judgment_archive|ERROR|

**기준:** 자동 수집 완료 자체가 발표자료·매매판단 정확도를 보장하지 않음. 변화가 확인되지 않은 지표를 '변화 없음'으로 처리하지 말 것.
개인 계좌/비중/손익 등은 공개 GitHub에 기록하지 않음.
