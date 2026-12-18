# Day0 DeepLabCut 분석: acclimation 완료 시점(잠복기)

NP5102 Final Report 제2부 2번(DeepLabCut을 이용한 행동 분석)의 분석 코드임.

## 질문
shelter 바깥에서 출발한 마우스는 얼마 만에 shelter 안에 들어와 입구 쪽을 내다보며 acclimation을 끝내는가?

## 구성
| 파일 | 내용 |
|---|---|
| `Pipeline/1.DLC_pipeline_Labeling.ipynb` | DeepLabCut 프레임 추출, 레이블링, 학습 데이터셋 생성, 모델 학습 |
| `Pipeline/2.DLC_pipeline_Analysis.ipynb` | 모델 학습·평가, 영상 분석, 예측 필터링, 라벨 영상 생성 |
| `Pipeline/9.Acclimation_Latency_Day0.ipynb` | 추적 좌표로 잠복기를 계산하고 그림·CSV를 만드는 노트북 (실행 결과 포함) |

## 잠복기 계산 방법 (9번 노트북)
- 사용 부위: `neck`(몸통 위치), `nose`, `R_ear`, `L_ear`(머리 방향)
- 전처리: likelihood < 0.6 → NaN → 선형 보간(연속 결측 15프레임 이하) → 7프레임 이동 평균
- acclimation 구간: `neck`이 shelter ROI 안에 있고, 머리 축(귀 중점 → nose)이 입구 방향(shelter 중심 → 아레나 중심)과 ±45° 이내인 상태가 연속 1초 이상 지속
- 잠복기: 세션 첫 프레임부터 첫 구간의 시작 프레임까지의 시간(s). 구간이 한 번도 없으면 censored
- 민감도: 지속 시간 0 / 1 / 3초 × 각도 30 / 45 / 60°
- 임계값은 노트북 설정 셀에서 바꿀 수 있고, 분석할 마리는 `INCLUDE_IDS`로 정함

## 결과 요약 (Day0, n = 10)
잠복기 평균 346.1 ± 53.0초(SEM), 중앙값 370.9초, 범위 90.2–617.6초. censored 개체 없음.

## 실행 환경과 데이터
- Python 3, numpy, pandas, matplotlib, opencv-python, Jupyter
- 1·2번 노트북은 DeepLabCut(PyTorch 엔진)이 필요함
- 원본 영상과 DeepLabCut 출력은 용량 때문에 포함하지 않음. 노트북은 로컬 경로(`E:\OSH\...`)를 쓰므로 다시 실행하려면 설정 셀의 경로를 바꿔야 함
- 마리별 추적 좌표 CSV는 보고서에 별도로 첨부함
