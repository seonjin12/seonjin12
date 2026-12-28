# 안녕하세요, 이선진입니다

숫자가 맞지 않는 곳을 찾고, **왜 틀렸는지 근거까지 설명하는** 데이터 작업을 합니다.
Python과 SQL로 데이터를 대사하고 검증하며, 정산·빌링 직무를 준비하고 있습니다.

## 대표 프로젝트

### [BILLING CHECK](https://github.com/seonjin12/BILLING_CHECK): B2B 클라우드 청구·정산 오류 탐지 시스템

[![BILLING CHECK 검증 현황 화면](https://raw.githubusercontent.com/seonjin12/BILLING_CHECK/main/docs/images/01_overview.png)](https://github.com/seonjin12/BILLING_CHECK)

계약·요율·사용량·청구·결제 데이터를 교차 검증해 청구 오류를 찾고, 정정 금액과 고객에게 설명할 근거를 만듭니다.

- 12개월 청구서 **1,250건**을 원천 데이터로 다시 계산하고, 규칙 9개로 오류와 원인을 구분
- 일부러 넣은 오류 **68건을 모두 탐지**, 정상 청구서를 오류로 잘못 찾은 경우 0건 (직접 설계한 가상 데이터 기준)
- 규칙을 만들 때 생각하지 않은 오류 90건으로 다시 시험해, **전혀 못 찾던 오류를 40건에서 10건으로** 줄임
- 정정 40건 중 **32건은 고객이 문의하지 않은 오류**를 먼저 찾은 것
- 정정 요청자와 승인자를 분리하고, 원본 청구서는 그대로 둔 채 변경 이력을 따로 기록

`Python` `pandas` `PostgreSQL` `Docker` `Streamlit` `Plotly` `pytest`

### [서울시 상권·인구 분석](https://github.com/seonjin12/mini-project): 공공데이터 3종 결합과 이상치 탐지

상가·인구·사업체 공공데이터를 MariaDB에 적재하고, 자치구별 상가 밀도를 비교했습니다.

- 상가 수는 강남구가 6만 6천여 개로 중구(2만 4천여 개)보다 많지만, 인구 1만 명당으로는 **중구 약 2,111개, 강남구 약 1,199개**로 순위가 뒤집힘
- 중구·종로구의 튀는 값을 오류로 보고 지우지 않고, 도심 업무지구의 특성으로 해석

`Python` `pandas` `SQL` `MariaDB` `seaborn`

## 기술

| 분야 | 사용해 본 도구 |
|---|---|
| 데이터 처리 | Python, pandas, SQL |
| 데이터베이스 | PostgreSQL, MariaDB |
| 시각화·화면 | Streamlit, Plotly, seaborn |
| 테스트·환경 | pytest, Docker, Git |
