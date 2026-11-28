# SEWS — ICU 패혈증 조기 경보 시스템

> **Team.중증예상센터** | PhysioNet/CinC Challenge 2019 데이터 기반 **최근 24시간 관측 → 약 6시간 조기 패혈증 경보** 프로토타입

본 프로젝트는 중환자실(ICU) 환자의 시간별 생체징후 및 검사 수치를 분석해 패혈증 위험도를 조기에 탐지하고, 임상의가 환자 추세와 경보 이력을 확인할 수 있도록 구현한 **연구·과제용 프로토타입**입니다. *(실제 임상 적용이 검증된 의료기기가 아니며, 모델 점수는 패혈증 발생 확률이나 의학적 진단이 아닙니다.)*

---

## 레포지토리 구성

| 저장소 | 역할 | 주요 기술 |
|---|---|---|
| [**AI**](https://github.com/Sepis-SEWS/AI) | 데이터 EDA, 환자 단위 분할, 24h 특징 추출, XGBoost/LSTM 학습·검증·SHAP·Calibration 및 추론 모듈 | Python, PyTorch, XGBoost, scikit-learn, SHAP |
| [**Backend**](https://github.com/Sepis-SEWS/Backend) | FastAPI 기반 추론·대시보드 API 서빙, PhysioNet 2019 변환·검증·일괄 적재 CLI, SQLite 영구 저장 | Python 3.11, FastAPI, Uvicorn, Pydantic, SQLite |
| [**Frontend**](https://github.com/Sepis-SEWS/Frontend) | Streamlit 기반 ICU 통합 모니터, 환자 상세 24시간 추세, 경보 이력 및 확인·조치 기록 UI | Python 3.11, Streamlit |

---

## 시스템 아키텍처

```text
비식별 관측 JSON ─▶ 입력 검증 ─▶ AI LSTM 추론 (최근 24h) ─▶ SQLite 저장
                                                                 ↕
                                         Streamlit 대시보드 ◀─▶ FastAPI
```

- **역할 분리**: Frontend(Streamlit)는 AI 모델 파일을 직접 읽지 않고, 반드시 Backend(FastAPI) HTTP API를 통해서만 데이터 조회·경보 처리·추론 결과를 받아옵니다.
- **데이터 누수 방지**: 환자 ID 기준 분할(Train 25,814 / Validation 6,454 / Test 8,068)을 고정하고, 현재 시점까지의 과거 데이터만 사용해 추론합니다.

---

## 주요 구현 사항

### 1. 입력 변수 (총 16개)
- **활력징후 (7개)**: `HR`, `Temp`, `SBP`, `DBP`, `MAP`, `Resp`, `O2Sat`
- **혈액/임상 검사 (9개)**: `WBC`, `Lactate`, `Creatinine`, `Bilirubin_total`, `Platelets`, `FiO2`, `BUN`, `Glucose`, `pH`

### 2. 위험도 판정 및 경보 정책
- 서빙 모델: 고정 LSTM 모델(`lstm_full_pw10`, 24×64 시퀀스 입력)
- 모델 출력(`0–1`)을 화면 점수(`0–100점`)로 변환하며, 승인 임계값 **`0.2` (20점)** 이상 시 `high` 경보를 생성합니다.
- 관측 이력이 24행 미만인 초기 구간은 예측 불가(`unavailable`)로 구분합니다.

### 3. 잠금 Test 평가 요약 (연구용 고정 평가)
- **AUROC**: `0.8244`
- **AUPRC (AP)**: `0.1319`
- **Brier Score**: `0.0526`
- **Normalized Utility Score**: `0.2977`

---

## 로컬 실행 안내

`AI`, `Backend`, `Frontend` 저장소를 동일한 부모 디렉터리 아래에 나란히 클론한 뒤 실행합니다.

```text
Sepsis-SEWS.Team/
├── AI/
├── Backend/
└── Frontend/
```

- **전체 설치·모델 배치·DB 적재 및 서버 실행**: [Backend README](https://github.com/Sepis-SEWS/Backend#readme)
- **대시보드 데모 모드 및 API 연동 실행**: [Frontend README](https://github.com/Sepis-SEWS/Frontend#readme)
- **모델 학습·검증 파이프라인**: [AI README](https://github.com/Sepis-SEWS/AI#readme)

> **참고**: PhysioNet 2019 원본 데이터(`.psv`) 및 학습된 모델 체크포인트(`.pt`), 전처리 통계 파일은 용량·보안 관리 정책상 GitHub 저장소에 포함되어 있지 않습니다.
