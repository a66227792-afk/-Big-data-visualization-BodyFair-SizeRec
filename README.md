# 확률 보정과 Conformal Prediction을 활용한 체형별 의류 착용 결과 예측의 신뢰도 개선

**Probability Calibration and Conformal Prediction for Reliable Clothing Fit Prediction Across Body Types**

조민서, 신윤수, 문지훈 · 덕성여자대학교 데이터사이언스학과
2026 한국디지털산업학회 추계학술대회 발표 논문

---

## 연구 배경

온라인으로 옷을 살 때 가장 흔한 불만은 사이즈가 맞지 않는 것이다. 같은 사이즈를 사더라도 체형에 따라 작게 느끼기도 하고 크게 느끼기도 한다. 그래서 신체·의류 정보로 '작음 / 맞음 / 큼'을 예측하고, 이 예측을 믿을 수 있는 정보로 제공하는 것이 중요하다.

문제는 전체 성능이 좋아 보여도 모두에게 믿을 만한 예측이라고 보기 어렵다는 점이다. 리뷰의 약 74%가 '맞음'인 데이터에서는 '맞음'만 잘 맞혀도 전체 성능이 높게 나온다. 그 사이에 '작음'과 '큼', 즉 실제로 사이즈 때문에 곤란했던 사람들의 예측은 자주 틀릴 수 있다. 또 가장 가능성 높은 결과 하나만 보여 주면 AI가 얼마나 확신하는지, 다른 결과가 나올 가능성은 없는지 알기 어렵다.

이 연구는 다음 두 가지를 확인한다.

- AI가 말하는 확률이 실제 정답률과 일치하는가 (확률 보정)
- 가능한 착용 결과를 묶음으로 제시할 때, 체형·착용 결과와 관계없이 정답이 목표 비율만큼 포함되는가 (Conformal Prediction)

## 데이터

[RentTheRunway Clothing Fit Dataset](https://mcauleylab.ucsd.edu/public_datasets/data/datasets.html) (UCSD McAuley Lab)

- 미국 의류 대여 서비스 Rent the Runway 고객이 옷을 입어본 뒤 남긴 리뷰 192,544건
- 고객 정보(키, 몸무게, 가슴 사이즈, 나이), 체형(7종, 고객이 직접 선택), 옷 정보(종류, 사이즈), 착용 결과(작음 / 맞음 / 큼)
- 전처리 후 177,524건 사용

자세한 내용은 [`data/README.md`](data/README.md) 참고.

## 연구 방법

**2.1 데이터 및 모델 학습**
- 신체 치수 단위 통일, 필수 정보의 결측·이상값 처리, 중복 리뷰 제거 → 177,524건
- 같은 고객의 기록이 여러 집합에 섞이지 않도록 **고객 단위**로 학습·보정·시험 집합을 6:2:2로 분할
- 입력: 신체 정보 + 의류 정보 + 상품별 착용 경향(작음·큼 비율, 리뷰 수, 평균 대비 대여 사이즈 차이)
- 모델: 신체·의류 정보의 비선형 관계와 상호작용을 반영할 수 있는 LightGBM, 소수 클래스('작음', '큼')를 위해 클래스 가중치 적용

**2.2 예측 확률 보정 및 기준값 설정**
- 클래스 가중치 때문에 과장된 확률을 실제 정답률에 맞게 조정
  - 학습 데이터의 클래스 비율(작음 13.4%, 맞음 73.9%, 큼 12.8%)로 사전확률 복원
  - Temperature Scaling 적용
  - 기대 보정 오차(ECE)로 평가
- 보정된 확률로 Conformal Prediction 예측집합 구성, 목표 정답 포함률 90%
- **공통 기준값** 하나를 쓰는 방식과 **체형·착용 결과별 기준값**(7종 × 3종 = 21개)을 쓰는 방식 비교
- 평가 지표: 정답 포함률(실제 결과가 예측집합에 들어간 비율), 평균 예측집합 크기(제시된 후보 수)

## 주요 결과

### 2.3 확률 보정 결과

전체 ECE는 0.149에서 0.003으로 줄었고, 체형별 ECE도 0.136\~0.163에서 0.004\~0.033으로 낮아졌다.

| 보정 단계 | 전체 ECE | 체형별 ECE |
| --- | --- | --- |
| 보정 전 | 0.149 | 0.136~0.163 |
| 사전확률 복원 | 0.006 | 0.005~0.030 |
| 사전확률 복원 + TS | 0.003 | 0.004~0.033 |

보정 전에는 예측 확률 60\~87% 구간의 실제 정답률이 42\~51%에 그쳤지만, 보정 후에는 신뢰도 곡선이 완전 보정 기준선에 가까워졌다.

![그림 1. 예측 확률 보정 전후의 신뢰도 곡선](visualization/figures/fig1_reliability_curve.png)

### 2.4 체형·착용 결과별 기준값 적용 결과

공통 기준값은 전체 포함률 90%를 충족했지만, 결과별로 나눠 보면 '맞음'은 100%, '작음'과 '큼'은 63.4%에 그쳤다. 리뷰의 74%를 차지하는 '맞음'이 나머지의 낮은 포함률을 가린 것이다.

| 정답 포함률 | 공통 기준값 | 체형·착용 결과별 기준값 |
| --- | --- | --- |
| 전체 | 90.2% | 90.0% |
| 작음 | 63.4% | 90.8% |
| 맞음 | 100.0% | 89.8% |
| 큼 | 63.4% | 90.4% |
| 체형별 '작음'·'큼' | 59~71% | 87~94% |

![그림 2. 기준값 설정 방식에 따른 착용 결과별 정답 포함률](visualization/figures/fig2_coverage_by_outcome.png)

다만 그 대가로 평균 예측집합 크기는 1.51개에서 2.07개로 늘었다. 체형별 차이도 일부 남아 있어 모든 체형이 목표를 똑같이 충족했다고 보기는 어렵다.

## 결론

- 확률 보정으로 예측 확률과 실제 정답률의 일치도가 높아졌다.
- 체형·착용 결과별 기준값을 적용하자 공통 기준값에서 낮았던 '작음'과 '큼'의 포함률이 목표 수준에 가까워졌다.
- 전체 포함률만 볼 것이 아니라 체형·착용 결과별 포함률을 함께 평가해야 한다.
- 기존 모델을 다시 학습하지 않고 적용할 수 있고, 예측집합 크기를 착용 결과의 불확실성 지표로 쓸 수 있다.
- 한계: 평균 집합 크기가 늘었고, 실제 사이즈 선택이나 반품 감소 효과는 검증하지 않았다. 앞으로 포함률을 유지하면서 집합 크기를 줄이는 방법과 외부 데이터에서의 재현성을 살펴볼 계획이다.

## 웹 시연

**👉 [웹 시연 바로가기](https://bodyfit-demo.streamlit.app/)**

학회 발표에서 연구 결과를 직접 체험할 수 있도록 Streamlit으로 웹 시연을 만들었다.

**사이즈 추천 체험**
- 키·몸무게·나이·체형·가슴 사이즈·옷 종류·주문 사이즈를 입력하면 보정된 '작음 / 맞음 / 큼' 확률과 두 기준값 방식의 추천 후보가 나온다.
- 같은 몸 크기에서 체형만 바꿨을 때 후보가 어떻게 달라지는지 표로 비교할 수 있다.
- 아래 예시에서 공통 기준값은 '맞음' 하나만 제시하지만, 체형·착용 결과별 기준값은 '작음 또는 맞음 또는 큼'을 제시한다. 이 조건에서는 어떤 결과든 나올 수 있다는 불확실성을 숨기지 않고 보여 주는 것이다.

![사이즈 추천 체험 화면](visualization/demo/demo_size_recommendation.png)

**연구 결과 대시보드**
- 비교할 체형을 골라 체형별 정답 포함률과 평균 후보 수를 두 기준값 방식으로 비교할 수 있다.
- 체형별 작은 옷·큰 옷 재현율과 작은 옷 리뷰에서 언급된 신체 부위도 함께 볼 수 있다. 이 두 그래프는 논문에 싣지 않은 보조 분석이다.

![연구 결과 대시보드 화면](visualization/demo/demo_dashboard.png)

**직접 실행하기**

```bash
cd code/demo
pip install -r requirements.txt
streamlit run app.py
```

Python 3.12~3.14에서 실행을 확인했고, 웹 배포(Streamlit Community Cloud)는 Python 3.12로 설정했다. `requirements.txt`가 Python 버전에 맞는 pandas·scikit-learn 버전을 자동으로 고른다.

브라우저에서 `http://localhost:8501`이 열린다. 시연에 필요한 모델(`model_v2.pkl`)과 설정값(`params.json`)이 모두 `code/demo/`에 들어 있어서, 원본 데이터 없이도 바로 실행할 수 있다.

## 폴더 구조

```
.
├── README.md
├── requirements.txt
├── data/
│   ├── README.md                 # 데이터 출처, 다운로드 방법, 변수 설명
│   ├── raw/
│   │   ├── renttherunway_final_data.json.gz.part1   # 원본 데이터 조각 1
│   │   └── renttherunway_final_data.json.gz.part2   # 원본 데이터 조각 2 (노트북이 자동으로 합침)
│   ├── split_users.csv           # 고객 단위 학습/보정/시험 배정 (재현용)
│   └── train_folds.csv           # 상품 특성 계산용 5-fold 배정 (재현용)
├── code/
│   ├── 01_preprocess_model_calibration_conformal.ipynb   # 논문 2.1~2.4 전체 재현
│   ├── 02_build_demo_files.ipynb                         # 웹 시연용 모델·설정값 생성
│   └── demo/
│       ├── app.py                # Streamlit 웹 시연
│       ├── requirements.txt      # 시연 실행용 패키지 (버전 고정)
│       ├── model_v2.pkl          # 학습된 LightGBM
│       ├── params.json           # 보정 온도, 사전확률, 기준값
│       ├── item_stats.csv        # 상품별 착용 경향
│       ├── conformal_coverage.csv    # 체형별 포함률·후보 수 (대시보드)
│       ├── recall_by_bodytype.csv    # 체형별 재현율 (대시보드, 보조 분석)
│       └── review_body_parts.csv     # 리뷰 언급 부위 (대시보드, 보조 분석)
└── visualization/
    ├── figures/
    │   ├── fig1_reliability_curve.png     # 논문 그림 1
    │   └── fig2_coverage_by_outcome.png   # 논문 그림 2
    ├── tables/
    │   ├── table1_ece_by_step.csv         # 논문 표 1
    │   ├── conformal_coverage.csv         # 체형별 포함률·후보 수
    │   ├── paper_reproduction_check.csv   # 논문 수치 18개 재현 확인 결과
    │   ├── settings.json                  # 온도 T, 사전확률, 21개 기준값
    │   ├── ece_before_after.csv           # 체형별 보정 전후 ECE
    │   ├── set_size_distribution.csv      # 체형별 후보 수 분포
    │   ├── paper_results.xlsx             # 위 결과표를 시트별로 묶은 파일
    │   └── versions.txt                   # 실행에 쓴 라이브러리 버전
    ├── demo/                     # 웹 시연 화면 캡처
    └── presentation.pdf          # 학회 발표자료
```

## 실행 방법

**1. 환경 준비**

```bash
git clone https://github.com/a66227792-afk/-Big-data-visualization-BodyFair-SizeRec.git
cd ./-Big-data-visualization-BodyFair-SizeRec
pip install -r requirements.txt
```

검증한 환경: 아무것도 설치되지 않은 새 가상환경에서 `requirements.txt`만 설치하고 노트북을 처음부터 실행해, 아래 모든 경우에 모델 나무 수 64개와 논문 수치 18개 일치를 확인했다.

| 환경 | pandas | scikit-learn | 결과 |
| --- | --- | --- | --- |
| Python 3.11 / 3.12 / 3.13 | 2.2.3 | 1.6.1 | 18개 중 18개 일치 |
| Python 3.14 | 2.3.3 | 1.7.2 | 18개 중 18개 일치 |
| Google Colab | 2.2.3 | 1.6.1 | 18개 중 18개 일치 |
| CPU 스레드 1·2·4·8·16개 | 2.2.3 | 1.6.1 | 18개 중 18개 일치 |

- Python 3.14에는 pandas 2.2.3, scikit-learn 1.6.1의 설치 파일이 없어서, `requirements.txt`가 Python 버전에 맞는 버전을 자동으로 고른다.
- 공통: numpy 2.4.6, lightgbm 4.6.0
- `setuptools`: 한글 글꼴 패키지(koreanize-matplotlib)가 Python 3.12 이상에서 필요로 한다.
- `openpyxl`: 결과표를 엑셀 파일로 저장할 때 쓴다.

**2. 데이터 준비**

원본 `renttherunway_final_data.json.gz`(약 30MB)는 GitHub 웹 업로드 한도 때문에 `data/raw/`에 두 조각(`.part1`, `.part2`)으로 나눠 올렸다. 노트북을 실행하면 두 조각을 이어 붙여 원본을 자동으로 복원하므로 따로 받을 필요가 없다. 조각 파일이 없을 때만 [UCSD McAuley Lab](https://mcauleylab.ucsd.edu/public_datasets/data/datasets.html) 공개 주소에서 다운로드를 시도한다.

**3. 노트북 실행**

```bash
cd code
jupyter nbconvert --to notebook --execute --inplace 01_preprocess_model_calibration_conformal.ipynb
```

또는 Jupyter·Colab에서 `01_preprocess_model_calibration_conformal.ipynb`를 열어 위에서부터 순서대로 실행한다. 로컬에서는 레포 폴더를 자동으로 찾고, Colab에서는 첫 번째 셀의 `BASE`를 레포를 올린 드라이브 경로로 바꾸면 된다. 일반 노트북 CPU 기준으로 전체 실행에 1분이 채 걸리지 않는다.

- 시드를 42로 고정했고 고객 분할 명단(`data/split_users.csv`)과 5-fold 배정(`data/train_folds.csv`)을 함께 제공하므로 어떤 컴퓨터에서도 논문과 같은 결과가 나온다.
- fold 배정은 scikit-learn의 GroupKFold로 만들었는데, 리뷰 수가 같은 고객의 순서가 CPU 종류에 따라 달라질 수 있다. 그래서 노트북은 저장된 배정 파일을 읽어 쓰고, 파일이 없을 때만 새로 만든다.
- 예측 확률은 `outputs/predictions/`에 저장된다. 다시 만들 수 있고 용량이 커서 레포에는 올리지 않았다.
- 그림은 `visualization/figures/`에, 표는 `visualization/tables/`에 저장된다.
- 마지막 7장에서 논문의 수치 18개를 저장된 결과로 다시 계산해 논문 값과 비교하고, `visualization/tables/paper_reproduction_check.csv`로 저장한다.

## 논문과 코드 대응표

논문의 각 분석·표·그림이 어느 코드에서 나오는지 정리했다. 노트북 장 번호는 `code/01_preprocess_model_calibration_conformal.ipynb` 기준이다.

| 논문 | 내용 | 노트북 위치 | 결과 파일 |
| --- | --- | --- | --- |
| 2.1 | 전처리 (192,544건 → 177,524건) | 1장 데이터 전처리 | `data/cleaned_data.csv` |
| 2.1 | 고객 단위 6:2:2 분할 | 1장 | `data/split_users.csv` |
| 2.1 | LightGBM 학습 (신체·의류 정보, 클래스 가중치) | 2장 모델 학습 | `outputs/predictions/*_pred_raw.csv` |
| 2.2 | 사전확률 복원 + Temperature Scaling | 3장 확률 보정 | `visualization/tables/settings.json` |
| 2.2 | Conformal Prediction (공통 / 체형·착용 결과별 기준값) | 4장 기준값 설정 | `outputs/predictions/test_pred_calibrated.csv` |
| 2.3, 표 1 | 확률 보정 단계별 전체·체형별 ECE | 6-1 | `visualization/tables/table1_ece_by_step.csv` |
| 2.3, 그림 1 | 보정 전후 신뢰도 곡선 | 6-2 | `visualization/figures/fig1_reliability_curve.png` |
| 2.4, 그림 2 | 기준값 방식별 착용 결과 정답 포함률 | 6-3 | `visualization/figures/fig2_coverage_by_outcome.png` |
| 2.4 | 체형별 '작음'·'큼' 포함률 범위, 평균 후보 수 | 6-4 | `visualization/tables/conformal_coverage.csv` |
| 전체 | 논문 수치 18개와 코드 결과 비교 | 7장 | `visualization/tables/paper_reproduction_check.csv` |

체형·착용 결과별 기준값의 '큼' 포함률은 실제 값이 90.35%(4,380/4,848)이며, 논문에는 0.9035를 한 번 더 반올림한 90.4%로 표기했다. 7장 비교표에는 이 항목을 '반올림 표기 차이'로 표시했다.

## 인용

```
조민서, 신윤수, 문지훈. (2026). 확률 보정과 Conformal Prediction을 활용한 체형별 의류 착용 결과 예측의 신뢰도 개선.
2026 한국디지털산업학회 추계학술대회.
```

## 사사

이 연구는 정부(과학기술정보통신부)의 재원으로 한국연구재단의 지원을 받아 수행된 연구임 (과제번호: RS-2025-00516023).
