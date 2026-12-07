# Analysis: 부산 청년 유출 분석

> [Data-Job-Guide](../README.md) 저장소의 선행 작업인 **부산 청년 유출 분석**(BOAZ 27기 데이터 시각화 1차 프로젝트 · DX Challenge 2026 Big Data 공모전) 자료입니다.

주제 **「인재 배출과 기업 수요의 엇갈린 결 — 부산 지역 청년 유출 원인 분석」**

## Key Findings

- 부산은 해마다 대졸자 3.6만 명을 배출하지만, 부산 채용공고의 **90.8%**는 대졸을 따로 찾지 않음
- 대졸 · 신입 · 정규직을 모두 만족하는 공고는 **3.2%(816건)**
- 부산에 남으면 월 **37.7만 원**을 덜 받고, 주거비가 싼 점을 빼도 격차의 86%가 남음
- 자세한 숫자와 쓰면 안 되는 숫자는 [`../EDA/숫자표_검증완료.md`](../EDA/숫자표_검증완료.md)

## Folder Structure

```
├── data/              원본 데이터 (GOMS 원자료 제외 — 재배포 금지)
│   ├── 채용공고/       직접 크롤링 25,135건의 집계표 (원본 공고는 미포함 — data/채용공고/설명.md)
│   ├── 취업통계/       교육부·KEDI 졸업자 취업통계 2024
│   ├── 고용24/         구인구직통계 월간 12개 (2025.08~2026.07)
│   ├── 인구이동/       국내인구이동통계 2022~25 + 수도권 20년 특별분석
│   ├── goms/          대졸자직업이동경로조사 2016~19 (⚠️ 원자료는 저장소에 없음 — 루트 README 참고)
│   ├── 산업임금/       전국사업체조사·사업체노동력조사 (KOSIS)
│   └── 부산데이터/     부산 Big-데이터웨이브 청년정책 + 시행계획 원문
│
├── build/             재현 스크립트 (원자료 → 결과 전부 재생성)
├── out/               분석 결과 CSV · 핵심은 대시보드_13계열.csv
├── docs/              보조 문서 — docs/README.md
└── 선행작업_부산EDA/   초기 EDA 폴더 (Big-데이터웨이브 6종 · 성별격차 분석 포함)
```

## Related Docs

| 목적 | 문서 |
|---|---|
| 전처리를 어떻게 했나 | [`../EDA/전처리_과정.md`](../EDA/전처리_과정.md) |
| 쓸 수 있는 숫자 / 쓰면 안 되는 숫자 | [`../EDA/숫자표_검증완료.md`](../EDA/숫자표_검증완료.md) |
| 대시보드 시안 | [`../EDA/대시보드.html`](../EDA/대시보드.html) |
| 이 폴더 문서 안내 | [`docs/README.md`](docs/README.md) |

## Reproduce

원본 공고는 연락처 · 재배포 문제로 저장소에 포함하지 않습니다. 공고를 쓰는 스크립트(`core_table.py` · `mismatch.py` · `build13.py` 등)는 [`../크롤링/`](../크롤링/README.md)의 수집 코드로 `data/채용공고/부산_공고_분석용.csv`를 다시 만든 뒤 돌립니다.

```bash
python3 build/parse_worknet.py        # 고용24 12개월 파싱
python3 build/core_table.py           # 직종별 수요·공급
python3 build/mismatch.py             # 배출 vs 수요
python3 build/parse_migration.py      # 인구이동
python3 build/goms_pool.py            # GOMS 4코호트 풀링
python3 build/build13.py              # 13계열 통합 테이블 ★
python3 build/housing.py              # 주거비 실측 (임금 격차 반론 검증)
```
