# 데이터

## 출처

**RentTheRunway Clothing Fit Dataset**
- 제공: UCSD McAuley Lab
- 다운로드: https://mcauleylab.ucsd.edu/public_datasets/data/datasets.html
- 파일: `renttherunway_final_data.json.gz` (약 30MB)

> Misra, R., Wan, M., & McAuley, J. (2018). Decomposing fit semantics for product size recommendation in metric spaces. *RecSys 2018*.

원본 파일은 GitHub 웹 업로드 한도(25MB)를 넘어서 `data/raw/`에 두 조각(`renttherunway_final_data.json.gz.part1`, `.part2`)으로 나눠 넣었다. 노트북이 실행될 때 두 조각을 순서대로 이어 붙여 원본을 그대로 복원한다. 조각을 단순히 이어 붙인 것이라 내용은 원본과 바이트 단위로 같다.

## 원본 규모

- 리뷰 192,544건 · 사용자 105,508명 · 상품 5,850개
- 착용 결과: 맞음 142,058 · 작음 25,779 · 큼 24,707
- 체형: hourglass 55,349 · athletic 43,667 · pear 22,135 · petite 22,131 · full bust 15,006 · straight & narrow 14,742 · apple 4,877

## 사용한 변수

| 구분 | 원본 변수 | 가공 후 | 비고 |
| --- | --- | --- | --- |
| 고객 정보 | height | height_cm | 피트·인치 → cm |
| | weight | weight_kg | lbs → kg |
| | bust size | bust_band, cup_num | 밴드 숫자 + 컵을 순서 숫자로 (aa=0 … j=11) |
| | age | age | |
| 체형 | body type | body_type | 고객이 직접 선택, 7종 |
| 옷 정보 | category | category | 500건 미만 종류는 other로 묶음 |
| | size | size | |
| 결과 | fit | label | 작음 0 · 맞음 1 · 큼 2 |
| 리뷰 | review_text | review_text | 보조 분석(리뷰 부위 추출)에만 사용 |

## 전처리 기준

- 체형, 착용 결과, 옷 종류, 사이즈가 빈 행만 삭제
- 키·몸무게·가슴 사이즈·나이 결측은 남겨 두고 LightGBM이 처리
- 나이 15\~80세, 키 140\~200cm 범위 밖의 값은 값이 있을 때만 제거
- 몸무게 36kg 미만은 입력 오류로 보고 결측 처리, 리뷰 글까지 같은 중복은 삭제
- 결과: 192,544건 → 177,524건 (체형별 잔존 비율 99.7~99.9%)

## 이 폴더의 파일

| 파일 | 내용 |
| --- | --- |
| `raw/renttherunway_final_data.json.gz.part1`, `.part2` | 원본 데이터를 두 조각으로 나눈 파일 |
| `split_users.csv` | user_id별 학습(train)·보정(cal)·시험(test) 배정. 시드 42, 사람 단위 60/20/20 |
| `train_folds.csv` | 학습용 사용자의 5-fold 배정. 상품별 작음·큼 비율을 out-of-fold로 계산할 때 사용 |

두 파일이 있으면 노트북을 다시 돌려도 논문과 같은 분할로 결과를 재현할 수 있다.
