# SEWS · ICU 패혈증 조기 경보 시스템

**Team.중증예상센터** · 중환자실(ICU) 시간별 관측 → 패혈증 위험 점수 → 경보 확인·조치 기록

시간별 활력징후·검사 수치로 패혈증 발병 **약 6시간 전 조기 경보**를 목표로 한 연구용 프로토타입입니다. 최종 모델은 **v2-16 Personal XGBoost**입니다.

[PhysioNet/CinC Challenge 2019](https://physionet.org/content/challenge-2019/1.0.0/)
[결과 화면](#결과-화면) · [모델 평가](#모델-평가) · [트러블슈팅](#트러블슈팅) · [로컬 실행](#로컬-실행) · [재현성](#재현성) · [팀원별 역할](#팀원별-역할)

[검증 환자 12명 재생 및 Docker Compose](https://github.com/Sepis-SEWS/Backend/blob/main/DEMO.md) · [FastAPI 엔드포인트](https://github.com/Sepis-SEWS/Backend#역할-분리) · [과제 기술 리포트](https://github.com/Sepis-SEWS/Backend/blob/main/TECHNICAL_REPORT.md)

## 주요 기능

| 기능 | 핵심 구현 |
| --- | --- |
| 조기 경보 | **v2-16 XGBoost** · 원본 변수 40개(ICULOS 포함) · 최근 24시간 특징·누적 관측 이력 · Warning `0.05864` · Alert `0.10339` 이상 · 24행 미만 계산 불가 |
| ICU 통합 모니터 | 환자·고위험·미확인 경보 집계 · 환자 검색 · 담당자·위험 단계 필터 |
| 환자 상세 | 최근 24시간 위험 점수·활력징후·검사 추세 · 결측·예측 불가 표시 · 부분 SOFA · TreeSHAP Waterfall |
| 모델 보정 | Validation Calibration Curve · 보정 전후 Brier·ECE |
| 경보 대응 | 모델 경보·수동 경보 이력 · 경보 확인 · 평가·조치 기록 · API 모드 SQLite 저장 |

화면 점수는 **연구용 모델 점수(0–100점)**이며, 임상 진단과 발생 확률 산정에는 사용하지 않습니다.

## 결과 화면

Streamlit **합성 데이터 데모** 캡처 · 합성 환자 24명 · 경보 4건

[![통합 모니터 · 환자 및 위험도 요약](https://raw.githubusercontent.com/Sepis-SEWS/.github/main/profile/assets/monitor.webp)](https://github.com/Sepis-SEWS/.github/blob/main/profile/assets/monitor.webp)

| 환자 상세 | 경보 이력 |
| --- | --- |
| [![환자 상세 · 위험 점수와 24시간 추세](https://raw.githubusercontent.com/Sepis-SEWS/.github/main/profile/assets/patient.webp)](https://github.com/Sepis-SEWS/.github/blob/main/profile/assets/patient.webp) | [![경보 이력 · 경보 목록과 평가·조치 기록](https://raw.githubusercontent.com/Sepis-SEWS/.github/main/profile/assets/alerts.webp)](https://github.com/Sepis-SEWS/.github/blob/main/profile/assets/alerts.webp) |

**시연 순서** · 통합 모니터 → 환자 `P-2041` 상세 → 경보 확인 → 평가·조치 저장

### XAI · v2-16 TreeSHAP

Streamlit **환자 상세 → 위험도 판단 근거** · 합성 관측값을 입력한 v2-16 XGBoost의 실제 추론 결과

[![v2-16 TreeSHAP 위험도 판단 근거 화면 · 특징별 상승·하락 기여도와 원본 관측](https://raw.githubusercontent.com/Sepis-SEWS/.github/main/profile/assets/xai.webp)](https://github.com/Sepis-SEWS/.github/blob/main/profile/assets/xai.webp)

- **빨간색 / 파란색** · 해당 시점의 모델 출력을 높인 / 낮춘 특징
- **원본 관측** · 기여 특징의 관측 구간·건수·첫 값·최근 값

### 검증 환자 재생 · 낮음에서 경보까지

PhysioNet Validation 환자 12명의 과거 관측을 재생한 API 모드입니다. 대표 사례는 ICU 45시간에 낮음, 46시간에 Warning, 49시간에 Alert가 됐습니다. 이 사례의 첫 경보는 Challenge 라벨 기준 발병 시각보다 **2시간** 앞섰습니다. [12명 재생과 발표 순서](https://github.com/Sepis-SEWS/Backend/blob/main/DEMO.md#발표-순서)

| 45시간 · 낮음 | 46시간 · Warning | 49시간 · Alert |
| --- | --- | --- |
| ![45시간 관측의 낮음 단계](https://raw.githubusercontent.com/Sepis-SEWS/.github/main/profile/assets/replay-low.webp) | ![46시간 관측의 Warning 단계](https://raw.githubusercontent.com/Sepis-SEWS/.github/main/profile/assets/replay-warning.webp) | ![49시간 관측의 Alert 단계](https://raw.githubusercontent.com/Sepis-SEWS/.github/main/profile/assets/replay-alert.webp) |

경보 대응 화면에서 **경보 발생 시점**의 점수와 TreeSHAP 기여도를 확인할 수 있습니다.

![검증 재생에서 발생한 경보의 점수와 TreeSHAP Waterfall](https://raw.githubusercontent.com/Sepis-SEWS/.github/main/profile/assets/replay-alert-shap.webp)

## 저장소 · 기술 스택

```mermaid
flowchart LR
    PSV[PhysioNet PSV] --> Replay[검증 환자 재생 CLI]
    ZIP[v2-16 추론 ZIP] --> Replay
    ZIP --> API[FastAPI · 체크섬 검증 후 모델 로드]
    Replay --> DB[(SQLite · 관측·예측·경보)]
    DB <--> API
    API <--> UI[Streamlit 대시보드]
```

| 저장소 | 역할 | 기술 |
| --- | --- | --- |
| [AI](https://github.com/Sepis-SEWS/AI#readme) | 데이터 분석 · 환자 단위 분할 · 모델 학습·검증 · 추론 | Python · PyTorch · XGBoost · scikit-learn · SHAP |
| [Backend](https://github.com/Sepis-SEWS/Backend#readme) | 관측 변환·적재 · 모델 서빙 · 환자·경보 API · 기록 저장 | FastAPI · Pydantic · Uvicorn · SQLite |
| [Frontend](https://github.com/Sepis-SEWS/Frontend#readme) | ICU 모니터 · 환자 상세 · 경보 워크플로 · 합성 데이터 데모 | Streamlit · Plotly · HTTPX |

## 모델 평가

**최종 모델 · v2-16 Personal XGBoost** · 환자 40,336명 · Train 25,814 / Validation 6,454 / Test 8,068 · 환자 단위 분할 · 현재·과거 관측만 사용

| 지표 | v2-16 Validation | v2-16 고정 Test | 팀 목표 | 상태 |
| --- | ---: | ---: | ---: | --- |
| AUROC | 0.8808 | **0.8636** | ≥ 0.82 | 최종 모델 5-Fold 미측정 |
| AUPRC (AP) | 0.2051 | **0.1971** | ≥ 0.40 | 미달 |
| Brier Score (보정 후) | 0.02156 | **0.02201** | ≤ 0.15 | 달성 |
| 정규화 Utility Score | 0.2061 | **0.2438** | — | 후속 개선 지표 |

- **평가 범위** · AUROC·AP·Brier는 예측 가능 시점 기준(Test 6,149명·135,693시점) · Test는 v1에서 사용한 코호트 재사용. [Validation 결과](https://github.com/Sepis-SEWS/AI/blob/main/reports/final_v2/validation.json) · [Test 결과](https://github.com/Sepis-SEWS/AI/blob/main/reports/final_v2/test.json)
- **경보 정책** · Validation 특이도 95% 이상 조건으로 선택한 원시 임계값 `0.10338947921991348` · Utility는 초기 23행을 경보 없음으로 처리한 전체 환자 시간축 기준. [평가 정책](https://github.com/Sepis-SEWS/AI/blob/main/reports/final_v2/policy.json)

- **탐색** · XGBoost·LSTM·앙상블 비교 · 초기 LSTM 환자 단위 5-Fold 교차검증. [교차검증 결과](https://github.com/Sepis-SEWS/AI/blob/main/reports/lstm_group5fold_summary.json)
- **AP 개선 제약** · 예측 가능 Test 시점 양성률 **2.50%** · 원본 Set A/B Lactate 결측률 **96.6–98.3%** · 핵심 검사 관측 부족. [Set A/B 데이터 분석](https://github.com/Sepis-SEWS/AI/blob/main/reports/set_ab_eda.csv)
- **평가 기준** · AP는 시간별 점수의 정밀도·재현율 평가 · **PhysioNet Utility**는 조기 경보 보상, 지연·미탐·오경보 감점. [공식 평가 방식](https://physionet.org/content/challenge-2019/1.0.0/#evaluation)
- **후속 방향** · Utility 개선 · Validation에서 임계값·경보 정책 비교 · 잠금 Test 유지.

### Validation PR 곡선과 모델 보정

[![v2-16 Validation 정밀도·재현율 곡선](https://raw.githubusercontent.com/Sepis-SEWS/AI/main/reports/final_v2/pr_curve.png)](https://github.com/Sepis-SEWS/AI/blob/main/reports/final_v2/pr_curve.png)

Platt 보정 후 Validation Brier는 **0.02154 → 0.02156**, ECE는 **0.00202 → 0.00329**로 두 지표 모두 소폭 악화했습니다. [보정 결과와 구간별 예측 건수](https://github.com/Sepis-SEWS/AI/blob/main/reports/final_v2/dashboard_metrics.json)

![Streamlit 모델 보정 화면의 Validation 보정 전후 곡선과 Brier·ECE](https://raw.githubusercontent.com/Sepis-SEWS/.github/main/profile/assets/validation-calibration.webp)

### CPU 추론 지연

Apple M5에서 localhost HTTP로 24시간 입력을 단건 처리했습니다. 워밍업 10회 후 순차 요청 100회의 평균은 **27.66 ms**, P95는 **30.50 ms**였습니다. 4코어급 Linux 조건은 별도 측정이 필요합니다. [측정 원자료](https://github.com/Sepis-SEWS/AI/blob/main/reports/final_v2/latency_local.json) · [측정 조건](https://github.com/Sepis-SEWS/Backend/blob/main/TECHNICAL_REPORT.md#6-cpu-추론-지연)

## 트러블슈팅

### 1. ICU 데이터 결측과 입력 변수 선택

- **문제** · 변수별 측정 빈도 차이 · 24시간 추세 확보의 어려움
- **원인** · Set A/B 환자별 평균 결측률 · 심박수 **8.3–13.8%** · 평균동맥압 **10.9–16.6%** · 젖산 **96.6–98.3%**. [결측률 분석](https://github.com/Sepis-SEWS/AI/blob/main/reports/set_ab_eda.csv)
- **해결** · 초기 16변수 실험 **활력징후 7개 + 검사·임상 변수 9개** · 고빈도 활력징후의 시간별 추세 · 저빈도 검사의 최근 측정 횟수·마지막 측정 후 경과 시간
- **결과** · XGBoost 비교 · 동일 환자 분할·하이퍼파라미터 · 측정 이력 특징 추가 후 **Validation AP 0.0772 → 0.0923**. [비교 실험](https://github.com/Sepis-SEWS/AI/blob/main/reports/xgboost_missingness_full.json)

### 2. AUPRC 개선 한계와 Utility 우선순위

- **문제** · AUPRC 목표 **0.40** 미달
- **원인** · 예측 가능 Test 시점의 양성 비율 **2.50%** · 핵심 검사 결측 · 희소한 양성 신호
- **해결** · 클래스 가중치·시계열 특징·앙상블·입력 변수 확장 비교 · AUPRC 지속 추적 · 후속 경보 정책은 **PhysioNet Utility Score 우선** · 조기 탐지·미탐·오경보 반영. [PhysioNet 평가 방식](https://physionet.org/content/challenge-2019/1.0.0/#evaluation)
- **결과** · 동일 평가 코호트의 LSTM → v2-16 비교 · **AP 0.1319 → 0.1971** · 각 모델의 고정 임계값에서 **정규화 Utility 0.2977 → 0.2438** · 후속 과제는 Validation 기준 임계값·경보 정책 비교. [LSTM 평가](https://github.com/Sepis-SEWS/AI/blob/main/reports/final_test_evaluation.json) · [v2-16 평가](https://github.com/Sepis-SEWS/AI/blob/main/reports/final_v2/test.json)

## 로컬 실행

### 1. 합성 데이터 데모

**Python 3.11 · Git** · Frontend 단독 실행 · 모델 가중치·원본 데이터 불필요

```bash
git clone https://github.com/Sepis-SEWS/Frontend.git
cd Frontend
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
SEWS_MODE=demo .venv/bin/python -m streamlit run app.py
```

브라우저에서 [127.0.0.1:8501](http://127.0.0.1:8501) 접속. 경보 확인·조치 기록은 데모 세션에 저장됩니다.

### 2. 검증 환자 재생 시연

AI·Backend·Frontend를 같은 상위 폴더에 두고 검증 환자 12명으로 재생합니다. 조기 경보 사례, 오경보, 무경보, 관측 부족을 확인할 수 있습니다. [Compose와 Python 실행 절차](https://github.com/Sepis-SEWS/Backend/blob/main/DEMO.md)

## 재현성

- **고정 모델 ZIP** · v2-16 XGBoost와 전처리 통계, Platt 보정기, 경보 정책을 묶었습니다. 로드 시 모델과 보정기의 SHA-256을 확인합니다. [추론 패키지](https://github.com/Sepis-SEWS/AI/blob/main/dist/sews-v2-16-inference.zip) · [로드 코드](https://github.com/Sepis-SEWS/AI/blob/main/src/inference/predict_v2.py)
- **Parquet 특징 행렬** · 고정 v2-16의 변환을 사용해 Train·Validation 특징을 각각 내보낼 수 있습니다. [내보내기 절차](https://github.com/Sepis-SEWS/Backend/blob/main/DEMO.md#제출-근거-재생성)
- **MLflow 실험 기록** · 저장된 튜닝 결과 72건을 MLflow에 소급 등록하는 스크립트를 제공합니다. [등록 스크립트](https://github.com/Sepis-SEWS/AI/blob/main/src/training/import_mlflow.py)

## 팀원별 역할

| GitHub | 담당 영역 | 주요 업무 |
| --- | --- | --- |
| [@Han0615](https://github.com/Han0615) | AI 모델링 | 시계열 특징 설계 · 모델 학습 · 환자 단위 교차검증 |
| [@handahyun](https://github.com/handahyun) | 데이터·백엔드 | PhysioNet 변환·검증 · SQLite 적재 · FastAPI 연동 |
| [@kyungjunn](https://github.com/kyungjunn) | 프론트엔드·XAI | ICU 대시보드 · 경보 확인·조치 화면 · 시연 화면 구성 · SHAP 기반 모델 예측 설명 |
| [@mooonu](https://github.com/mooonu) | 성능 평가·경보 정책 | 성능 지표 분석 · Utility 기반 임계값 비교 · 발표 결과 정리 |
