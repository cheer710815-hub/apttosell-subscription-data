# 변수 정의 / Data dictionary

Internal aggregate tables are described for interpretation only; no CSV is included in this documentation draft.

- year: 모집공고 연도 (notice year); period: observed / feb_sep.
- region: 수도권/비수도권 또는 시도; 수도권=서울·경기·인천.
- n, notices: 공고 수; req, applications: 일반공급 1순위 신청건수(명 아님).
- top1, top5, top10: 신청 상위 ceil(p*N)개 공고의 신청 점유율(%); gini: 신청건수 지니계수(0~1). median: 공고별 경쟁률 중앙값(배).
- initial, initial_supply: 최초 일반공급 세대수; competition_supply: 경쟁률 자료에서 주택형별 한 번 집계한 공급세대수. weighted_rate=총 신청/경쟁률 자료 공급 합계; initial_ratio=총 신청/최초 일반공급 합계.
- group: 민감도 분석 집단 또는 top10/rest; mean_applications: 공고당 신청 평균.
- size_band: 최초 일반공급 규모 구간(세대); n2025/n2026, req2025/req2026, mean2025/mean2026: 각 연도 공고수, 신청합, 평균; change: 신청합 차이, count_effect/mean_effect: 대칭 산술분해 기여(건).
- unweighted_fractional_top10, standardized_top10, original_ceiling_top10: 분할 경계 비가중, 구성 가중, 올림 경계 신청점유율(%).
- all_n/common_n, all_req/common_req: 민영 전체/양년 공통 가격·지역·규모 집단의 공고 수/신청 합; all_top10/common_top10/standardized_top10: 각각 분할 경계 비가중 전체/공통/표준화 점유율(%).
- denominator_audit.csv의 n: 주택형 수; equal/lower/higher: 경쟁률 공급이 최초 공급과 동일/작음/큼인 주택형 수. 관측 전체 기간.
- input_manifest: 원본 파일명, 바이트, SHA256; 원본 파일은 미포함.
