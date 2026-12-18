# ETF 거시경제 자동 수집 품질 점검

- 품질 상태: **WARN**
- 미국 시장 기준일: 2026-12-17
- 점검 시각 UTC: 2026-12-18T02:33:53.025727+00:00
- 거시 수집 생성 시각 UTC: 2026-12-18T02:33:52.944127+00:00
- 기술 데이터 생성 시각 UTC: 2026-12-18T02:33:51.041600+00:00
- 요청/수집/시차 기준 정상: **22 / 14 / 14**

## 분야별 수집 상태

| 분야 | 정상 | 요청 | 누락 또는 오래됨 |
|---|---:|---:|---|
| treasury | 4 | 4 | - |
| inflation | 2 | 4 | CPI_SHELTER, PPI_FD |
| labor | 0 | 6 | UNRATE, PAYROLLS, JOLTS_OPENINGS, LFPR, AVG_HOURLY_EARNINGS, AVG_WEEKLY_HOURS |
| energy | 2 | 2 | - |
| volatility | 2 | 2 | - |
| foreign_exchange | 2 | 2 | - |
| money_markets | 2 | 2 | - |

## 발견한 문제

- Macro status is partial, not ok
- Missing required series: AVG_HOURLY_EARNINGS, AVG_WEEKLY_HOURS, CPI_SHELTER, JOLTS_OPENINGS, LFPR, PAYROLLS, PPI_FD, UNRATE
- Source failures: 8

## 원출처 오류

- UNRATE: RuntimeError: ValueError: BLS API status REQUEST_NOT_PROCESSED: ['Request could not be serviced, as the daily threshold for total number of requ
- PAYROLLS: RuntimeError: ValueError: BLS API status REQUEST_NOT_PROCESSED: ['Request could not be serviced, as the daily threshold for total number of requ
- PPI_FD: RuntimeError: ValueError: BLS API status REQUEST_NOT_PROCESSED: ['Request could not be serviced, as the daily threshold for total number of requ
- JOLTS_OPENINGS: RuntimeError: ValueError: BLS API status REQUEST_NOT_PROCESSED: ['Request could not be serviced, as the daily threshold for total number of requ
- LFPR: RuntimeError: ValueError: BLS API status REQUEST_NOT_PROCESSED: ['Request could not be serviced, as the daily threshold for total number of requ
- AVG_HOURLY_EARNINGS: RuntimeError: ValueError: BLS API status REQUEST_NOT_PROCESSED: ['Request could not be serviced, as the daily threshold for total number of requ
- AVG_WEEKLY_HOURS: RuntimeError: ValueError: BLS API status REQUEST_NOT_PROCESSED: ['Request could not be serviced, as the daily threshold for total number of requ
- CPI_SHELTER: RuntimeError: ValueError: BLS API status REQUEST_NOT_PROCESSED: ['Request could not be serviced, as the daily threshold for total number of requ

## 사용 시 주의

- 수집 수치는 지표별 관측일과 발표일이 다를 수 있고 수정될 수 있음.
- 하이일드 회사채 ETF 가격수익률 차이는 실제 신용스프레드/OAS가 아님.
- 보유계좌·현금·개인 수익률은 공개 저장소에 기록하지 않음.
