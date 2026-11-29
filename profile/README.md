# SEWS · ICU 패혈증 조기 경보 시스템

**Team.중증예상센터** · 중환자실(ICU) 시간별 관측 → 패혈증 위험 점수 → 경보 확인·조치 기록

최근 **24시간**의 활력징후·검사 수치로 패혈증 발병 **약 6시간 전 조기 경보**를 목표로 한 연구용 프로토타입입니다. 

[PhysioNet/CinC Challenge 2019](https://physionet.org/content/challenge-2019/1.0.0/)
[결과 화면](#결과-화면) · [모델 평가](#모델-평가) · [트러블슈팅](#트러블슈팅) · [로컬 실행](#로컬-실행) · [팀원별 역할](#팀원별-역할)

## 주요 기능

| 기능 | 핵심 구현 |
| --- | --- |
| 조기 경보 | 시간별 관측 16개 변수 · 최근 24시간 LSTM 추론 · 모델 출력 `0.2`(화면 20점) 이상 경보 · 관측 24행 미만은 계산 불가 |
| ICU 통합 모니터 | 환자·고위험·미확인 경보 집계 · 환자 검색 · 담당자·위험 단계 필터 |
| 환자 상세 | 최근 24시간 위험 점수·활력징후·검사 추세 · 결측·예측 불가 표시 |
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

## 저장소 · 기술 스택

```text
PhysioNet PSV → JSON 변환·검증 → LSTM 추론 → SQLite
                                              ↕
                                  Streamlit ↔ FastAPI
```

| 저장소 | 역할 | 기술 |
| --- | --- | --- |
| [AI](https://github.com/Sepis-SEWS/AI#readme) | 데이터 분석 · 환자 단위 분할 · 모델 학습·검증 · 추론 | Python · PyTorch · XGBoost · scikit-learn · SHAP |
| [Backend](https://github.com/Sepis-SEWS/Backend#readme) | 관측 변환·적재 · 모델 서빙 · 환자·경보 API · 기록 저장 | FastAPI · Pydantic · Uvicorn · SQLite |
| [Frontend](https://github.com/Sepis-SEWS/Frontend#readme) | ICU 모니터 · 환자 상세 · 경보 워크플로 · 합성 데이터 데모 | Streamlit · Plotly · HTTPX |

## 모델 평가

**고정 LSTM `lstm_full_pw10` (24×64)** · 환자 40,336명 · Train 25,814 / Validation 6,454 / Test 8,068 · 환자 단위 분할 · 현재·과거 관측만 사용

| 지표 | 잠금 Test | 팀 목표 | 상태 |
| --- | ---: | ---: | --- |
| AUROC | **0.8244** | ≥ 0.82 | 달성 |
| AUPRC (AP) | **0.1319** | ≥ 0.40 | 미달 |
| Brier Score | **0.0526** | ≤ 0.15 | 달성 |
| 정규화 Utility Score | **0.2977** | — | 후속 개선 지표 |

AUROC·AP·Brier는 **예측 가능 시점** 기준입니다. Utility는 초기 24행 미만 구간을 경보 없음으로 처리한 **전체 환자 시간축**, 고정 임계값 `0.2` 기준입니다. [잠금 Test 결과](https://github.com/Sepis-SEWS/AI/blob/main/reports/final_test_evaluation.json) · [평가 정책](https://github.com/Sepis-SEWS/AI/blob/main/reports/final_evaluation_policy_locked.json)

- **탐색** · XGBoost·LSTM·앙상블 비교 · 환자 단위 5-Fold 교차검증. [교차검증 결과](https://github.com/Sepis-SEWS/AI/blob/main/reports/lstm_group5fold_summary.json)
- **AP 개선 제약** · 예측 가능 Test 시점 양성률 **2.50%** · 원본 Set A/B Lactate 결측률 **96.6–98.3%** · 핵심 검사 관측 부족. [Set A/B 데이터 분석](https://github.com/Sepis-SEWS/AI/blob/main/reports/set_ab_eda.csv)
- **평가 기준** · AP는 시간별 점수의 정밀도·재현율 평가 · **PhysioNet Utility**는 조기 경보 보상, 지연·미탐·오경보 감점. [공식 평가 방식](https://physionet.org/content/challenge-2019/1.0.0/#evaluation)
- **후속 방향** · Utility 개선 · Validation에서 임계값·경보 정책 비교 · 잠금 Test 유지.

## 트러블슈팅

### 1. 결측이 많은 ICU 데이터에서 입력 변수 선택

- **문제** · 활력징후와 검사값의 측정 빈도가 달라, 모든 변수에서 같은 수준의 24시간 추세를 얻기 어려웠습니다.
- **원인** · Set A/B의 환자별 평균 결측률은 심박수 **8.3~13.8%**, 평균동맥압 **10.9~16.6%**, 젖산 **96.6~98.3%**였습니다. 활력징후는 자주 기록됐지만, 주요 검사는 관측이 드물었습니다. [결측률 분석](https://github.com/Sepis-SEWS/AI/blob/main/reports/set_ab_eda.csv)
- **해결** · 기본 모델에 **활력징후 7개와 검사·임상 변수 9개**를 사용했습니다. 자주 측정되는 활력징후는 **시간별 추세**에 활용하고, 드물게 측정되는 검사에는 **최근 측정 횟수와 마지막 측정 후 경과 시간**을 특징으로 추가했습니다.
- **결과** · 같은 환자 분할과 하이퍼파라미터를 사용한 XGBoost 비교에서, 측정 이력 특징을 추가하자 **Validation AP가 0.0772에서 0.0923으로 상승**했습니다. [비교 실험](https://github.com/Sepis-SEWS/AI/blob/main/reports/xgboost_missingness_full.json)

### 2. AUPRC 개선 한계와 평가 우선순위 조정

- **문제** · 여러 모델과 특징 조합을 비교했지만 AUPRC 목표 **0.40**에 도달하지 못했습니다.
- **원인** · 예측 가능한 Test 시점의 양성 비율은 **2.50%**였고, 젖산 등 핵심 검사값의 결측률이 높았습니다. 관측 정보가 제한된 상황에서 정밀도를 유지하며 더 많은 양성 시점을 찾아내기 어려웠습니다.
- **해결** · 클래스 가중치, 시계열 특징, 앙상블, 입력 변수 확장을 비교했습니다. 현재 데이터에서 확인한 개선 폭을 바탕으로 AUPRC는 계속 추적하고, 후속 경보 정책은 **조기 탐지·미탐·오경보를 반영하는 PhysioNet Utility Score**에 우선순위를 두기로 했습니다. [PhysioNet 평가 방식](https://physionet.org/content/challenge-2019/1.0.0/#evaluation)
- **결과** · 같은 평가 코호트에서 **AP는 0.1319 → 0.1971로 상승**했지만 **정규화 Utility는 0.2977 → 0.2438로 하락**했습니다. 위험 점수의 순위가 개선돼도 각 모델의 고정 임계값에서 경보 성과까지 함께 좋아지지는 않았습니다. 다음 단계는 **Validation에서 경보 임계값과 경보 정책을 비교해 Utility를 높이는 것**입니다. [기본 LSTM 평가](https://github.com/Sepis-SEWS/AI/blob/main/reports/final_test_evaluation.json) · [v2-16 평가](https://github.com/Sepis-SEWS/AI/blob/main/reports/final_v2/test.json)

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

### 2. 모델·API 연동

합성 데이터 데모 설치 후 `Frontend/`의 상위 폴더에 `AI/`, `Backend/`를 추가합니다.

```bash
git clone https://github.com/Sepis-SEWS/AI.git
git clone https://github.com/Sepis-SEWS/Backend.git
```

- **모델 파일 별도 준비** · `AI/models/lstm_full_pw10_best.pt` · `AI/models/lstm_preprocessing_stats.json` · 잠금 정책과 체크섬 일치 필요.
- **관측 데이터** · AI 저장소의 `data/data-sepsis/training/` 아래 `training_setA/`, `training_setB/` 사용. [PhysioNet 원본 데이터](https://physionet.org/content/challenge-2019/1.0.0/#accessing-the-data)

**터미널 1 · Backend 설치 → 세트별 50명 변환·검증·적재 → API 실행**

```bash
cd Backend
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt -r ../AI/requirements.txt
export SEWS_AI_REPO_ROOT="$(pwd)/../AI"
export SEWS_DATABASE_PATH="$(pwd)/data/sews.sqlite"
.venv/bin/python -m tools.physionet2019.run --limit 50
.venv/bin/python -m uvicorn main:app --host 127.0.0.1 --port 8000 --workers 1 --no-access-log
```

[`/health`](http://127.0.0.1:8000/health)에서 `model_ready=true` 확인. 전체 데이터 적재·PowerShell 명령은 [Backend 실행 가이드](https://github.com/Sepis-SEWS/Backend#실행).

**터미널 2 · 상위 폴더에서 Frontend API 모드 실행**

```bash
cd Frontend
SEWS_MODE=api API_BASE_URL=http://127.0.0.1:8000 .venv/bin/python -m streamlit run app.py
```

브라우저에서 [127.0.0.1:8501](http://127.0.0.1:8501) 접속. 데모가 실행 중이라면 같은 포트를 사용하므로 먼저 종료합니다.


## 팀원별 역할

| GitHub | 담당 영역 | 주요 업무 |
| --- | --- | --- |
| [@Han0615](https://github.com/Han0615) | AI 모델링 | 시계열 특징 설계 · 모델 학습 · 환자 단위 교차검증 |
| [@handahyun](https://github.com/handahyun) | 데이터·백엔드 | PhysioNet 변환·검증 · SQLite 적재 · FastAPI 연동 |
| [@kyungjunn](https://github.com/kyungjunn) | 프론트엔드·XAI | ICU 대시보드 · 경보 확인·조치 화면 · 시연 화면 구성 · SHAP 기반 모델 예측 설명 |
| [@mooonu](https://github.com/mooonu) | 성능 평가·경보 정책 | 성능 지표 분석 · Utility 기반 임계값 비교 · 발표 결과 정리 |
