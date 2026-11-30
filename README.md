# AptToSell Apartment Subscription Data

> **Research integrity / DOI audit notice (2026-11-24):** Existing DOI links below are **historical identifiers, not confirmations of live availability or current deposit validity**. Figshare account access is disabled and Zenodo access restrictions remain unresolved. No new DOI deposits, cross-platform re-uploads or account workarounds are authorized. This repository contains **related datasets derived from the same 196-project cohort**, not separate independently sampled studies. See [research provenance](RESEARCH_INVENTORY.md), [DOI register](DOI_REGISTRY.md), and [publication safeguards](PUBLICATION_POLICY.md). Existing source data and frozen archives have not been changed by this audit.


[![Validate reference CSV structure](https://github.com/cheer710815-hub/apttosell-subscription-data/actions/workflows/validate-reference-csv.yml/badge.svg)](https://github.com/cheer710815-hub/apttosell-subscription-data/actions/workflows/validate-reference-csv.yml)

South Korea's 2026 housing-subscription reference data for private housing applications, including the 84-point subscription score structure and region/area-specific required deposit amounts.

아파트 청약과 분양에서 신청자가 확인해야 할 자격, 일정, 공급가격, 계약조건과 의무사항을 공식 공고문과 주택공급 관련 규정 기준으로 정리하는 공개 자료 저장소입니다. CSV·JSON, 방법론, 출처 정책과 인용 메타데이터를 함께 제공하여 연구·교육·분석 및 재사용이 가능하도록 구성합니다.

## Quick reference

- **Canonical data center:** https://apttosell.com/housing-subscription-data/
- **Canonical GitHub repository:** https://github.com/cheer710815-hub/apttosell-subscription-data
- **Reference release:** 2026-09-18
- **Zenodo DOI:** https://doi.org/10.5281/zenodo.22842058
- **Figshare DOI:** https://doi.org/10.6084/m9.figshare.33948556
- **Harvard Dataverse DOI:** https://doi.org/10.7910/DVN/TSALWZ
- **Mendeley Data DOI:** https://doi.org/10.17632/shdpkfbj3c.1
- **License:** CC BY 4.0

For versioned machine-readable files, methodology, source metadata, updates, and citation information, use the canonical GitHub repository and data center above.

**Field-level data dictionary:** [DATA-DICTIONARY.md](DATA-DICTIONARY.md) — column types, units, scenario definitions, and reuse limitations.

## For developers: corrected contract-date regression case (N06)

Building a Korean housing-subscription calendar, API client, or notice comparison tool? The [N06 contract-date integration test case](research/n06-apartment-contract-schedule-249-2026/INTEGRATION-TEST-CASE.md) provides a reusable illustrative JSON fixture, six regression assertions, and a TypeScript provenance model.

- **Concrete case:** housing management ID `2026820004` — preserved ApplyHome API contract start `2026-11-07` versus final corrected official notice `2026-11-04`; contract end `2026-11-13` in both.
- **Scope:** 249 API projects; 30 individually checked against official scheduled contract information, of which 1 differed. The other 219 were not individually final-notice-verified.
- **Citation:** [N06 dataset, Zenodo v1.0](https://doi.org/10.5281/zenodo.23656772). Dates are scheduled, not proof of executed contracts.
- **Use:** retain API provenance and label official-notice verification separately; independently check the latest notice before making a current scheduling claim.

## Reproducible 2026 subscription competition and follow-up study (196 projects)

This study is **separate from** the 103-record first-event registry and other research datasets in this repository. It links 196 initial apartment subscription projects with subsequently observed supply notices (observation cutoff: 2026-10-04). Of these, 193 have known first-priority competition rates; the published summary uses those 193 complete cases. Follow-up notices are **not** proof of failed contracts or cancellation rates.

- **Source dataset and viewer:** [Hugging Face — 196 project records and 11 summary rows](https://huggingface.co/datasets/eunguneun/korea-apartment-subscription-followup-supply-2026)
- **Reproduce the calculations:** [Python code, tests, reported audit and sensitivity tables](reproducibility/hf-followup-supply-2026/stage40/README.md)
- **Methodology, denominator clarification and limitations:** [Hugging Face METHODOLOGY.md](https://huggingface.co/datasets/eunguneun/korea-apartment-subscription-followup-supply-2026/blob/main/METHODOLOGY.md)
- **Original research article:** https://apttosell.com/%ec%b2%ad%ec%95%bd-%ea%b2%bd%ec%9f%81%eb%a5%a0/
- **Provenance:** source CSV files remain hosted by Hugging Face; this GitHub companion does not redistribute or alter those originals and does not mint a new DOI.

## Reproduce the reference tables / 참고표 검증하기

- [Reproduction guide: 84-point score and deposit CSV checks](REPRODUCE-REFERENCE-TABLES.md) — verify the 32 + 35 + 17 score maxima, row counts, deposit units, and dataset metadata without an API key.
- These checks verify **structural consistency**, not the current legal validity of rules or eligibility for a specific application. Consult current official rules and the relevant recruitment notice.
- This guide applies to the reference CSVs only; N09, N01-AGG, and the follow-up event registry have distinct methods and citation records.

## Which dataset should I cite? / 연구자료별 인용 안내

이 저장소에는 **서로 다른 연구와 버전**이 함께 있습니다. 최상위 [CITATION.cff](CITATION.cff)는 저장소 카탈로그의 인용 메타데이터입니다. 개별 연구는 [연구 목록](RESEARCH_INVENTORY.md)과 [DOI 등록 이력](DOI_REGISTRY.md), 해당 연구의 인용 파일에서 실제 사용한 자료의 제목·버전·식별자 및 검증 상태를 확인하여 인용하세요.

| 사용한 자료 | 우선 확인할 인용 정보 |
| --- | --- |
| N07 특별공급 신청·배정 471개 사업·2,591개 주택형 (2025–2026) | [AptToSell 연구 해설](https://apttosell.com/apartment-special-supply-allocation-demand-2025-2026/) · [Zenodo 데이터셋 DOI](https://doi.org/10.5281/zenodo.23827229) · [OpenAIRE 검색 결과](https://explore.openaire.eu/search/result?pid=10.5281/zenodo.23827229) |
| N06 아파트 모집공고·당첨발표·계약 예정기간 249개 사업 및 30개 공식 일정 검증 | [N06 연구별 데이터 안내](research/n06-apartment-contract-schedule-249-2026/README.md) · [Zenodo v1.0](https://doi.org/10.5281/zenodo.23656772) |
| 청약가점 84점·지역별 예치금 기준표 | [원문 데이터표](https://apttosell.com/cheongyak-score-data/) · [Zenodo 기록](https://doi.org/10.5281/zenodo.22842058) |
| 고경쟁 주택형의 첫 무순위 공고 분석(N09) | [연구별 인용 파일](datasets/competition-band-followup-2026/CITATION.cff) · [Zenodo v1.0](https://doi.org/10.5281/zenodo.23493356) |
| 분양권 거래 집계 통계(N01-AGG) | [연구 방법 및 인용](research/presale-rights-transaction-descriptives-2026/README.md) · [Zenodo v2.0](https://doi.org/10.5281/zenodo.23432291) |
| 청약 경쟁률과 이후 공고 유형 분석 | [원문 연구](https://apttosell.com/%ec%b2%ad%ec%95%bd-%ea%b2%bd%ec%9f%81%eb%a5%a0/) · [Figshare 기록](https://doi.org/10.6084/m9.figshare.34064439) |
| 첫 공고 이후 공고 연결 이벤트 자료 | [연구 데이터 폴더](datasets/followup-event-registry-2026/) · [Zenodo 기록](https://doi.org/10.5281/zenodo.23176906) |

**인용 원칙:** 실제 사용한 자료의 제목, 작성자(AptToSell), 해당 버전, 관측 기준일, 원문 URL 및 그 자료의 DOI를 함께 확인하세요. DOI의 현재 접근 가능 여부가 검증되지 않은 경우에는 정상 공개를 단정하지 않습니다. 데이터 패키지 버전(현재 `datapackage.json` 1.2)과 개별 연구 배포 버전은 서로 다른 범위입니다. 무순위·임의공급 등 공급 유형은 원래 공고에 적힌 명칭으로 구분합니다.

## N07 discoverability and citation status (checked 2026-11-04)

- **Study:** *South Korea Apartment Special Supply Applications and Allocations, 2025–2026: 471 Projects and 2,591 Housing Types* (Kim, E., 2026, version 1.0).
- **Dataset DOI supplied in the research citation:** https://doi.org/10.5281/zenodo.23827229
- **Explanatory article:** https://apttosell.com/apartment-special-supply-allocation-demand-2025-2026/
- **External discovery:** [OpenAIRE dataset result](https://explore.openaire.eu/search/result?pid=10.5281/zenodo.23827229) was accessible in a 2026-11-04 check, but its status included **Under curation**. Indexing is not proof of independent citation or peer review.
- **Metadata correction needed:** the propagated abstract still contains the stale phrase `Dataset DOI (reserved, pending publication)`. The record metadata should be reconciled with the release state when Zenodo account access is restored; do not mint a replacement DOI for a wording correction.
- **Verification limit:** a direct Zenodo record/API and DataCite DOI response were not independently validated in this check. OpenAIRE discoverability alone is not proof of live DOI resolution.
- **Interpretation limit:** application/allocated-unit ratios are descriptive, not legal competition rates, housing-contract rates or individual odds of winning.

## Published research: high competition followed by first-round no-priority supply (N09)

AptToSell examined **25 selected housing types across 14 projects**, with **366 first-round no-priority offered units** following initial local-first-priority subscription competition of at least 10:1. This is a selected-case observational dataset, **not** a measured contract-cancellation rate or nationwide no-priority incidence estimate.

- **Original research article (AptToSell):** https://apttosell.com/high-subscription-competition-first-musunwi-25-types-2026/
- **Published dataset, Version 1.0 (Zenodo):** https://doi.org/10.5281/zenodo.23493356
- **All-versions DOI:** https://doi.org/10.5281/zenodo.23493355
- **Evidence master, methods and citation:** [research dataset folder](datasets/competition-band-followup-2026/README.md) / [dataset-specific citation](datasets/competition-band-followup-2026/CITATION.cff)
- **Evidence limits:** 146 offered units had PDF supply tables reviewed before the DOI release; 220 were independently reconciled against 18 archived official API response JSONs and their submitted SHA-256 digests. Later GitHub v6 documents additional online PDF supply-table reviews but is **not** the published v1.0 dataset.

## Published presale-rights transaction statistics (N01-AGG)

AptToSell's descriptive analysis of **980 person-to-person, broker-mediated apartment presale-rights transactions** reported in September–October 2026 is available as four aggregated CSV tables on Zenodo. It is **not** a study of resale premiums or seller profits.

- **Published dataset (version 2.0):** https://doi.org/10.5281/zenodo.23432291
- **All-versions DOI:** https://doi.org/10.5281/zenodo.23432290
- **Methods and citation:** [N01 research README](research/presale-rights-transaction-descriptives-2026/README.md)
- **Data citation:** AptToSell (2026), *South Korea Apartment Presale Rights Transactions: Regional and Size-Based Descriptive Statistics, September–October 2026*, Zenodo, version 2.0.

## Website

- https://apttosell.com/

## Canonical data source

- [2026 청약가점 84점 데이터표](https://apttosell.com/cheongyak-score-data/)
- 기준 공개본: 2026-09-18
- Zenodo DOI: https://doi.org/10.5281/zenodo.22842058
- Zenodo concept DOI: https://doi.org/10.5281/zenodo.22842057
- Zenodo Community: https://zenodo.org/communities/apttosell-housing-subscription-data/
- Figshare DOI: https://doi.org/10.6084/m9.figshare.33948556
- Harvard Dataverse DOI: https://doi.org/10.7910/DVN/TSALWZ
- Mendeley Data DOI: https://doi.org/10.17632/shdpkfbj3c.1
- Mendeley Data record: https://data.mendeley.com/datasets/shdpkfbj3c/1
- Hugging Face dataset: https://huggingface.co/datasets/eunguneun/korea-housing-subscription-score-2026
- Kaggle dataset: https://www.kaggle.com/datasets/resimanor/korea-housing-subscription-score-2026

이 저장소는 위 원문 데이터 페이지의 배점 구조, 검수 원칙과 재사용 정보를 보조하기 위한 공개 저장소입니다. 법령 개정이나 설명 수정이 있는 경우 최신 canonical data source를 우선합니다.

## Dataset versions and official notice types

The repository-level `datapackage.json` catalog and individual research releases have different version scopes. The root `CITATION.cff` describes the catalog; consult the study-specific citation metadata for the version and historical DOI actually used.

For reproducible research, cite the specific dataset DOI and its recorded version.

### 공급 유형 구분

**공식 공급 유형은 공고문에 적힌 명칭을 우선합니다.** 무순위와 임의공급은 서로 다른 유형이므로 합쳐서 '무순위'로 집계하지 않습니다.

이 저장소의 과거 연구명·데이터 필드에 남아 있는 '후속공급'은 최초 공고 뒤에 확인된 공고들을 묶은 **기존 분석용 분류명**일 뿐, 공식 공급 유형명이 아닙니다. 해당 데이터셋에 임의공급이 포함되어 있다면 무순위만을 분석한 결과로 해석해서는 안 됩니다. 연구명과 원자료 필드명은 재현성을 위해 유지하며, 새로운 설명에서는 **무순위·임의공급 등 실제 공고 유형을 구분**합니다.

후속 공고가 확인됐다는 사실만으로 미계약, 계약취소 또는 잔여세대 수를 확정할 수 없습니다.

## Featured data report — 2026 청약 경쟁률 × 후속공급

AptToSell이 2026년 1~9월 최초 모집공고 아파트를 기준으로 **청약 경쟁률, 분양가, 무순위·잔여세대·임의공급 후속공급**을 연결한 파생 데이터 분석입니다.

- **Canonical article:** https://apttosell.com/%ec%b2%ad%ec%95%bd-%ea%b2%bd%ec%9f%81%eb%a5%a0/
- **Final cohort:** 196 projects
- **Competition-rate coverage:** 193 projects
- **First-priority competition ≥10:1:** 44 projects
- **Follow-up supply observed among ≥10:1:** 19 projects
- **Simple observed rate:** 43.2%
- **60-day eligible cohort:** 36 projects
- **Follow-up within 60 days:** 13 projects
- **60-day rate:** 36.1%
- **Observation cutoff:** 2026-10-04
- **Figshare DOI:** https://doi.org/10.6084/m9.figshare.34064439
- **RePEc handle:** RePEc:gyv:aptsub:1
- **RePEc archive:** https://cheer710815-hub.github.io/resimanor-housing-finance-data/RePEc/gyv/
- **SchemaFinder:** https://schemafinder.com/dataset/c-1791120376-dsjx89

Public files:

- [Project-level CSV — 196 projects](./reports/apttosell-apartment-subscription-followup-projects-2026-jan-sep.csv)
- [Summary CSV](./reports/apttosell-followup-analysis-2026-jan-sep-summary.csv)
- [Data dictionary](./reports/apttosell-followup-analysis-data-dictionary.md)
- [Methodology and citation guide](./reports/apttosell-followup-analysis-2026-jan-sep-methodology.md)
- [Media brief](./MEDIA-BRIEF-2026-10-SUBSCRIPTION-FOLLOWUP.md)

> Important: “follow-up supply” is not a contract failure rate or non-contract rate. It only means a later official residual/unsold or optional-supply announcement was identified and matched to the initial project.

Suggested citation:

> AptToSell, “2026 아파트 청약 경쟁률과 후속공급 분석”, data cutoff 2026-10-04, derived from Korea Real Estate Board ApplyHome public API data. https://apttosell.com/%ec%b2%ad%ec%95%bd-%ea%b2%bd%ec%9f%81%eb%a5%a0/

## New derived report — 60-day follow-up by region and competition (2026-10-10)

- [Regional competition cross-tab CSV (11 groups)](./reports/apttosell-followup-60day-region-competition-2026-jan-sep.csv)
- [Methodology, cohort definitions and limitations](./reports/apttosell-followup-60day-region-competition-2026-jan-sep-methodology.md)
- Based on the same 196-project dataset, with 161 projects eligible for 60-day observation and 83 observed 60-day follow-up notices (all competition bands).
- The separate high-competition (first-priority >=10:1) cohort remains 13/36 (36.11%); **do not confuse these denominators**.
- A follow-up announcement does not establish a cancellation, contract failure, unsold-household count, or causal effect.
- **No new DOI is claimed for this derivative.** Underlying analysis DOI: https://doi.org/10.6084/m9.figshare.34064439

## Educational & institutional resource

- [INSTITUTIONAL-RESOURCE.md](./INSTITUTIONAL-RESOURCE.md) — 대학·연구기관·교육기관용 자료 안내
- [INSTITUTIONAL-LINK-PLAYBOOK.md](./INSTITUTIONAL-LINK-PLAYBOOK.md) — 기관형 링크 획득 운영 기준
- 추천 링크명: 청약가점 계산기 / 청약가점 84점 데이터 / 청약·분양 데이터센터

## Media & citation kit

- [PRESS-KIT.md](./PRESS-KIT.md)
- [EMBED.md](./EMBED.md) — 복사해서 붙여넣을 수 있는 차트·출처 링크 코드

## Current media brief

- [2026 추석 직후 9/28~10/2 청약 LIVE 브리프](./MEDIA-BRIEF-2026-09-25-POST-CHUSEOK-SUBSCRIPTIONS.md)
- [9/28~10/2 LIVE 청약 일정 CSV](./live_subscription_schedule_2026-09-28_to_10-02.csv)
- [2026 수도권 공공분양 의무기간 미디어 브리프](./MEDIA-BRIEF-2026-09-PUBLIC-PRESALE-OBLIGATIONS.md)
- [공공분양 의무기간 비교 CSV](./media_public_presale_obligation_compare_2026_09.csv)

## Public documentation

- [DagsHub public repository](https://dagshub.com/cheer710815-hub/apttosell-subscription-data)
- [GitLab public mirror](https://gitlab.com/housing-data-korea-group/apttosell-subscription-data)
- [GitBook public documentation](https://housing-data-korea.gitbook.io/housing-data-korea-docs/apttosell-housing-subscription/)

## Reference and citation pages

- [2026 청약·분양 데이터센터](https://apttosell.com/housing-subscription-data/)
- [자료 이용·인용 정책](https://apttosell.com/citation-policy/)
- [2026 민영주택 청약 예치금 데이터표](https://apttosell.com/private-housing-deposit-data/)

외부 데이터 저장소에서 이 자료를 인용하거나 재사용할 때는 가능한 경우 위 원문 데이터 페이지와 인용 정책을 함께 확인해 주세요.

## Related public datasets

### South Korea Housing Subscription Rules 2026

- Canonical source: https://apttosell.com/housing-subscription-data/
- Kaggle dataset: https://www.kaggle.com/datasets/resimanor/south-korea-housing-subscription-rules-2026

청약 공고, 자격, 가점, 예치금, 특별공급과 자금계획 등 2026년 주택청약 규칙을 한곳에서 확인할 수 있도록 연결한 공개 데이터입니다.

### 2026 민영주택 청약 예치금 데이터표

- Canonical source: https://apttosell.com/private-housing-deposit-data/
- Figshare DOI: https://doi.org/10.6084/m9.figshare.33948868
- Kaggle dataset: https://www.kaggle.com/datasets/resimanor/korea-private-housing-subscription-deposits

민영주택 청약 시 신청자의 거주지역과 공급받을 주택 전용면적에 따라 적용되는 예치기준금액을 정리한 공개 데이터입니다.

## Purpose

입주자모집공고의 핵심 조건을 구조화하고, 청약자가 자신의 자격과 자금계획을 스스로 검토할 수 있도록 근거와 확인 절차를 공개합니다.

## Coverage

- 일반공급과 특별공급 신청자격
- 해당지역과 기타지역 우선공급
- 청약 일정과 접수방법
- 분양가격, 계약금, 중도금과 잔금
- 전매제한, 거주의무와 재당첨제한
- 발코니 확장비 및 선택품목

## Repository structure

- `METHODOLOGY.md`: 공고문 분석 및 검수 절차
- `SOURCE_POLICY.md`: 공식 출처와 링크 기준
- `CITATION.cff`: GitHub·연구도구용 인용 메타데이터
- `datapackage.json`: 원문 URL, DOI, 라이선스와 주제 키워드를 담은 기계판독형 데이터 패키지 메타데이터

## Data policy

1. 입주자모집공고와 정정공고를 최우선 근거로 사용합니다.
2. 공급주체의 홍보문보다 청약홈과 공공기관 원문을 우선합니다.
3. 일정과 가격은 공고 기준일을 함께 표시합니다.
4. 단지별 조건을 다른 사업장에 일반화하지 않습니다.

## Citation

자료를 인용할 때는 저장소 이름, 단지 또는 문서명, 공고일과 원문 URL을 함께 표시해 주세요.

권장 원문 표기:

> AptToSell, "2026 청약가점 84점 데이터표", https://apttosell.com/cheongyak-score-data/

## Disclaimer

본 저장소는 정보 제공을 목적으로 합니다. 청약 신청과 계약 전에는 반드시 최신 입주자모집공고, 정정공고 및 관계기관 안내를 직접 확인해야 합니다.


## Developer access

Machine-readable JSON:
https://raw.githubusercontent.com/cheer710815-hub/apttosell-subscription-data/main/housing_subscription_score_2026.json

CSV:
https://raw.githubusercontent.com/cheer710815-hub/apttosell-subscription-data/main/housing_subscription_score_2026.csv

Use the JSON endpoint for apps, MCP servers, agents, and web tools that need a simple structured reference for the 84-point subscription score system.


## Monthly reference snapshots

- September 2026: https://github.com/cheer710815-hub/apttosell-subscription-data/blob/main/reports/2026-09-reference-snapshot.md


## Media brief

- September 2026: https://github.com/cheer710815-hub/apttosell-subscription-data/blob/main/media/MEDIA-BRIEF-2026-09.md


## Institutional submission kit

- https://github.com/cheer710815-hub/apttosell-subscription-data/blob/main/INSTITUTIONAL-SUBMISSION-KIT.md


## Machine-readable catalog metadata

DCAT 3 JSON-LD:
https://raw.githubusercontent.com/cheer710815-hub/apttosell-subscription-data/main/dcat.jsonld

This file describes the repository's public datasets and distributions using the W3C Data Catalog Vocabulary (DCAT), so data catalogs, research tools, and agents can discover the dataset metadata in a standard machine-readable form.

## Related housing-finance resource

- [Resimanor 2026 주택금융·DSR 데이터센터](https://resimanor.com/housing-finance-dsr-data/) — 스트레스 DSR, 주택담보대출 한도 예시와 주택금융 계산 기준을 정리한 관련 공개 데이터 문서입니다.

## Publisher identity

- ORCID: https://orcid.org/0009-0006-9445-4768
- About.me: https://about.me/eunk
- Gravatar: https://gravatar.com/vegadus2
- GitHub: https://github.com/cheer710815-hub


## New dataset — 2026 아파트 초기 계약자금·입주 전 직접자금

AptToSell이 2026년 1~9월 최초 모집공고 196개 프로젝트를 대상으로 계약금, 중도금, 잔금, 중도금 금융지원 방식과 표준화된 입주 전 직접자금을 검증한 데이터 프로젝트입니다.

- Full validation registry: 196 projects
- Payment schedule + financing verified: 82 projects
- Direct-cash calculable: 81 projects
- Conservative publication-ready subset: 41 projects
- Verification date: 2026-10-05
- License: CC BY 4.0

Public documentation:

- [Dataset README](./datasets/initial-contract-cash-2026/README.md)
- [Methodology](./datasets/initial-contract-cash-2026/METHODOLOGY.md)
- [Data dictionary](./datasets/initial-contract-cash-2026/DATA-DICTIONARY.md)
- [Media brief](./datasets/initial-contract-cash-2026/MEDIA-BRIEF.md)
- [Publication-ready CSV](./datasets/initial-contract-cash-2026/apttosell-initial-cash-publication-ready-2026-10-05.csv)

> **2026-11-24 correction / 정정 안내 (Pre-Move-In Funding Dataset v1.0 only):** [Erratum / 정오표](./datasets/initial-contract-cash-2026/ERRATA-2026-11-24.md). For project 2026000153, arranged interim financing is 40%, mandatory self-paid interim payments are 20%, and the standardized direct-payment ratio is 30% (previously 10%). The fixed CSV and DOI are preserved as historical records; apply the erratum before reuse. Other projects and historical aggregate statistics are not fully revalidated. This correction does not apply to unrelated datasets.


> Important: 이 데이터의 '입주 전 직접자금'은 개인별 대출 가능액을 의미하지 않습니다. 공식 계약조건을 비교 가능한 방식으로 표준화한 지표이며, 후속 잔여세대·선착순 판촉조건은 최초 모집공고와 분리합니다.


## Project identity layer

- [AptToSell Verified Project Registry 2026 — Pilot](./datasets/verified-project-registry-2026/README.md)
- Working version: **0.4-pilot**
- Project IDs assigned: **196**
- Pre-move-in public subset crosswalk: **41/41 matched**
- DOI: **not assigned — identity verification is still being completed**

The registry provides a stable internal project ID for joining competition, price, payment-condition, follow-up supply, and future AptToSell datasets without altering previously frozen DOI releases.


## Follow-up event registry

- [AptToSell Follow-Up Event Registry 2026](./datasets/followup-event-registry-2026/README.md)
- Published public version: **0.2**
- First-event rows: **103**
- Stable project-ID matches: **103/103**
- Zenodo DOI: **https://doi.org/10.5281/zenodo.23176906**

The registry preserves project chronology and separates derived/corroborated dates from primary-verified notice-level events.


## Dataset — 2026 청약 경쟁률 구간별 후속공급 발생률

- **Canonical dataset page:** https://apttosell.com/2026-%ec%b2%ad%ec%95%bd-%ea%b2%bd%ec%9f%81%eb%a5%a0/

2026년 1~9월 최초 APT 모집공고 196개를 경쟁률 5개 구간으로 나누고, 이후 무순위·잔여세대 또는 임의공급 공고 발생 여부를 연결한 독립 파생 데이터셋입니다.

- Final cohort: **196**
- Competition-rate coverage: **193**
- Observation cutoff: **2026-10-04**
- Simple follow-up rates: **44.1% / 80.0% / 68.8% / 73.9% / 9.5%**
- Main finding: 경쟁률이 낮을수록 후속공급이 계속 증가하는 단순 선형 관계는 관측되지 않았으며, **30:1 이상 구간은 9.5%**로 크게 낮았습니다.
- DOI: **not assigned** — this is a scoped derivative dataset and is intentionally kept under the existing repository rather than issuing a new DOI.

Public files:

- [Dataset README](./datasets/competition-band-followup-2026/README.md)
- [Project-level CSV](./datasets/competition-band-followup-2026/apttosell-competition-band-followup-projects-2026-v1.0.csv)
- [Band summary CSV](./datasets/competition-band-followup-2026/apttosell-competition-band-followup-summary-2026-v1.0.csv)
- [Methodology](./datasets/competition-band-followup-2026/METHODOLOGY.md)
- [Data dictionary](./datasets/competition-band-followup-2026/DATA-DICTIONARY.md)
- [Public Data Portal submission text](./datasets/competition-band-followup-2026/PUBLIC-DATA-PORTAL-SUBMISSION.md)

> Important: 이 분석의 후속공급 발생률은 미계약률 또는 계약포기율을 의미하지 않습니다.


## Dataset — 2026 최초 모집공고 후 첫 후속공급까지 걸린 기간

2026년 1~9월 최초 APT 모집공고 196개 중 관측 기준일까지 후속공급이 확인된 103개 프로젝트에서 최초 모집공고일부터 첫 후속공급 공고일까지의 달력일 수를 계산한 독립 파생 데이터셋입니다.

- Follow-up projects: **103**
- Mean: **49.8 days**
- Median: **42 days**
- 31~60 days: **88 projects (85.4%)**
- 61~90 days: **11 projects (10.7%)**
- Over 90 days: **4 projects (3.9%)**
- Observation cutoff: **2026-10-04**
- DOI: **not assigned** — scoped derivative analysis, kept under the existing repository.

Public files:

- [Dataset README](./datasets/first-followup-time-2026/README.md)
- [Project-level CSV](./datasets/first-followup-time-2026/apttosell-first-followup-time-projects-2026-v1.0.csv)
- [Summary CSV](./datasets/first-followup-time-2026/apttosell-first-followup-time-summary-2026-v1.0.csv)
- [Methodology](./datasets/first-followup-time-2026/METHODOLOGY.md)
- [Public Data Portal submission text](./datasets/first-followup-time-2026/PUBLIC-DATA-PORTAL-SUBMISSION.md)

> Important: 이 분포는 후속공급이 확인된 103개 프로젝트만 대상으로 하며, 전체 196개 모집단의 미계약률 또는 계약포기율을 의미하지 않습니다.


## Pilot linkage — 분양가 괴리율 × 입주 전 필요자금

두 공개 데이터셋을 AptToSell 프로젝트 ID로 연결한 교차 데이터 파일을 공개합니다.

- Pre-move-in cash public cohort: **41 projects**
- Presale-price-gap public cohort: **62 projects**
- Reliable overlap: **11 projects**
- Median pre-move-in direct cash in overlap: **5,839만원**
- Status: **pilot / no DOI / no national inference**

Public files:

- [Pilot README](./datasets/price-gap-cash-linkage-2026/README.md)
- [11-project linked CSV](./datasets/price-gap-cash-linkage-2026/apttosell-price-gap-cash-linkage-public-pilot-v0.1.csv)
- [Methodology](./datasets/price-gap-cash-linkage-2026/METHODOLOGY.md)
- [Data dictionary](./datasets/price-gap-cash-linkage-2026/DATA-DICTIONARY.md)

> Important: 11개 중첩 표본은 전국 상관관계·인과관계 분석에 사용하지 않습니다. 현재 파일의 목적은 가격 비교 데이터와 자금부담 데이터의 프로젝트 단위 결합 가능성을 검증하는 것입니다.


## Dataset — 2026 분양가 괴리율 × 1순위 청약 경쟁률

### Current release — Presale Price Merit and First-Priority Competition, 2025–2026 (v1.0)

The current v1.0 release expands the historical 62-project v0.1 study into a 2025–2026 observational analysis.

- Main analytical sample: 153 projects (2025: 89; 2026: 64)
- Sensitivity sample: 168 projects
- Release date: 2026-10-09
- Historical version DOI: 10.5281/zenodo.23258478 (current accessibility unverified)
- [Research article](https://apttosell.com/presale-price-gap-subscription-competition-2026/)
- [Main analytical CSV — 153 projects](./datasets/price-gap-competition-2026/apttosell-price-gap-competition-2025-2026-v1.0.csv)
- [Sensitivity CSV — 168 projects](./datasets/price-gap-competition-2026/apttosell-price-gap-competition-2025-2026-v1.0-sensitivity.csv)
- [Methodology](./datasets/price-gap-competition-2026/METHODOLOGY.md)
- [Data dictionary and ratio units](./datasets/price-gap-competition-2026/DATA-DICTIONARY.md)
- [Research results](./datasets/price-gap-competition-2026/RESULTS-v1.0.md)

Price merit is measured relative to the comparison transaction median. The CSV stores decimal ratios; multiply by 100 for percentage display.

This observational study does not establish causality or guaranteed investment returns. Cite the specific version actually used.

### Historical release — v0.1 (62 projects)

AptToSell의 84㎡ 분양가 괴리율 공개표본 62개 프로젝트를 프로젝트 단위 1순위 청약 경쟁률 데이터와 연결한 파생 분석입니다.

- Linked projects: **62 / 62**
- Median first-priority competition: **1.10:1**
- Median all-age presale-price gap: **46.42%**
- Median <=10-year comparison gap: **31.21%**
- Spearman correlation (all-age gap vs competition): **-0.037**
- Spearman correlation (<=10-year gap vs competition): **0.103**
- Status: **derived v0.1 / no new DOI / observational association only**
- Underlying price-gap DOI: **10.5281/zenodo.23207987**

Public files:

- [Dataset README](./datasets/price-gap-competition-2026/README.md)
- [62-project CSV](./datasets/price-gap-competition-2026/apttosell-price-gap-competition-2026-v0.1.csv)
- [Methodology](./datasets/price-gap-competition-2026/METHODOLOGY.md)
- [Data dictionary](./datasets/price-gap-competition-2026/DATA-DICTIONARY.md)
- [Citation metadata](./datasets/price-gap-competition-2026/CITATION.cff)
- [Release notes](./datasets/price-gap-competition-2026/RELEASE_NOTES.md)
- [WordPress posting kit](./datasets/price-gap-competition-2026/WORDPRESS-POSTING-KIT-KR.md)

> Important: 이 분석은 관측자료 기반 상관분석입니다. 분양가와 주변 시세 차이가 청약 경쟁률에 미치는 인과효과를 입증하지 않습니다.


## Dataset — 2026 고경쟁 주택형 첫 후속공급 재등장(DDFS) 전국 타입단위 연구

- **Canonical article:** https://apttosell.com/ddfs-type-reappearance-2026/
- **Dataset version:** 1.0
- **Creator:** Kim, Eun (AptToSell)
- **ORCID:** https://orcid.org/0009-0006-9445-4768
- **License:** CC BY 4.0
- **DOI:** pending Zenodo registration

AptToSell이 2026년 첫 후속공급이 확인된 프로젝트를 대상으로, 최초 일반공급 1순위 aggregate 경쟁률이 **6대1 이상**이었던 주택형이 첫 후속공급에 동일 타입으로 다시 등장했는지를 타입 단위로 검증한 전국 risk-set 데이터셋입니다.

- First-follow-up registry projects: **103**
- Eligible projects with at least one 6x+ type: **52**
- Eligible housing types: **184**
- Reappeared types: **78**
- Non-reappeared types: **106**
- Type-level reappearance rate: **42.39%**

핵심 결과:
- 초기 경쟁률이 2배 높아질 때 재등장 odds: **OR 0.538**, p=0.0025
- 타입 공급비중이 2배 커질 때 재등장 odds: **OR 1.249**, p=0.0184
- 분양가·규제지역 여부·표준화 자기자금 부담·RPG는 보정 후 핵심 독립변수로 남지 않음

Public files:

- [Dataset README](./datasets/ddfs-national-type-riskset-2026/README.md)
- [Canonical 184-row CSV](./datasets/ddfs-national-type-riskset-2026/apttosell-ddfs-national-type-riskset-2026-v1.0.csv)
- [Model results CSV](./datasets/ddfs-national-type-riskset-2026/apttosell-ddfs-national-type-model-results-2026-v1.0.csv)
- [Methodology and findings](./datasets/ddfs-national-type-riskset-2026/METHODOLOGY-AND-FINDINGS.md)
- [Data dictionary](./datasets/ddfs-national-type-riskset-2026/DATA-DICTIONARY.md)
- [Citation metadata](./datasets/ddfs-national-type-riskset-2026/CITATION.cff)
- [Release notes](./datasets/ddfs-national-type-riskset-2026/RELEASE_NOTES.md)
- [Zenodo submission sheet](./datasets/ddfs-national-type-riskset-2026/ZENODO_SUBMISSION.md)

Suggested citation:

> Kim, Eun. (2026). *2026 National DDFS Type-level Risk-set: Apartment Subscription Demand and First Follow-up Reappearance, v1.0*. AptToSell. https://apttosell.com/ddfs-type-reappearance-2026/

> Important: 이 연구의 재등장은 미계약률·계약포기율을 의미하지 않습니다. 동일 공식 주택형이 첫 후속공급에 다시 포함됐는지만 측정합니다.


## Published dataset — 2026 Korean Apartment Subscription Demand and Relative Price Gap (RPG), v1.0.1

- **Creator:** AptToSell
- **Resource type:** Dataset
- **Version:** 1.0.1
- **License:** CC BY 4.0
- **Version DOI:** https://doi.org/10.5281/zenodo.23251654
- **All-versions DOI:** https://doi.org/10.5281/zenodo.23251653
- **Zenodo record:** https://zenodo.org/records/23251654
- **Frozen release files:** [RPG v1.0.1 dataset directory](./datasets/rpg-2026-v1.0.1/)
- **Methodology:** [RPG methodology](./datasets/rpg-2026-v1.0.1/METHODOLOGY_RPG_2026_v1.0.1.md)
- **Results:** [Regression results and interpretation](./datasets/rpg-2026-v1.0.1/RESULTS_RPG_2026_v1.0.1.md)
- **Reproduction code:** [Python script](./datasets/rpg-2026-v1.0.1/reproduce_rpg_regression_v1.0.1.py)

**Coverage:** 183 apartment presale projects; 857 housing types; 15,502 comparable-apartment audit records; 163 quality-focused projects.

**RPG definition:** (Comparable housing price − Presale price) / Presale price × 100. Positive RPG means the comparable existing-apartment price is higher than the presale price. RPG is not expected profit or a guaranteed return.

**Results:** HC3 OLS, full sample N=183: RPG coefficient 0.027407 (p=0.000397783); quality-focused sample N=163: 0.027898 (p=0.009803703). These are observational associations, **not causal effects**.

**Suggested citation:** AptToSell. (2026). *2026 Korean Apartment Subscription Demand and Relative Price Gap (RPG) Dataset* (Version 1.0.1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.23251654

**Preservation note:** The 12 files in the frozen release directory are kept unchanged to preserve correspondence with the published Zenodo files and their SHA-256 checksums. This repository-level landing section adds the DOI without modifying the release payload.


## Published special supply applications and allocations dataset (N07)

AptToSell analyzed special-supply application and allocation records for **471 projects and 2,591 housing types** from 603 ApplyHome apartment recruitment notices dated January 2025–October 20, 2026. The released derived dataset contains **20,728 housing-type-by-category records**; the 132 notices without special-supply API response rows are **not** classified as zero applications.

- **Research article:** https://apttosell.com/apartment-special-supply-allocation-demand-2025-2026/
- **Published version 1.0:** https://doi.org/10.5281/zenodo.23827229
- **Archived CSV tables, dictionary, methods and integrity checks:** https://zenodo.org/records/23827229/files/N07_special_supply_release_candidate_v1.zip?download=1
- **Source:** Korea Real Estate Board ApplyHome public API.
- **Citation:** Kim, E. (2026). *South Korea Apartment Special Supply Applications and Allocations, 2025–2026: 471 Projects and 2,591 Housing Types* (Version 1.0) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.23827229
- **Interpretation:** Application-to-allocation ratios are descriptive, not legal competition rates, individual winning probabilities, or contract completion rates. This release contains derived analysis, **not** the entire original API response archive. N07-ALL-471 differs from the separate N07-PRIVATE-91 pilot.

- **I03 N07-derived paired special-supply comparison (452 projects):** [methodology, checks and results](research/I03-paired-special-supply/README.md). This is a follow-up analysis, not a separately registered DOI.
