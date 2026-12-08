# 모방학습 기반 로봇 배송 정책

정확 탐색으로 생성한 최적 행동을 학습하는 다중 모델 배송 정책을 개발하고, BFS Oracle을 기준으로 미관측 격자 환경에서 성능을 검증한 프로젝트입니다.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=for-the-badge&logoColor=black) ![XGBoost](https://img.shields.io/badge/XGBoost-0066B3?style=for-the-badge) ![LightGBM](https://img.shields.io/badge/LightGBM-64A853?style=for-the-badge) ![OR-Tools](https://img.shields.io/badge/OR--Tools-4285F4?style=for-the-badge)

> 개인 학습 프로젝트 (8×8 합성 격자 시뮬레이션) | 탐색 알고리즘, 학습 데이터 구성, 모델링, 정책 설계 및 평가 전 과정 수행

## 주요 결과

| 검증 항목 | 결과 |
|---|---|
| 미관측 격자 시뮬레이션 평가 | 1,200개 레이아웃, 4,800개 에피소드 |
| 배송 성공률 | **100% (4,800/4,800)** |
| 최단 경로 달성률(BFS Oracle 기준) | **94.48% (4,535/4,800)** |
| 타임아웃 | **0건** |

[최종 Holdout 평가 결과](evidence/final_holdout_metrics.json)

모든 성능은 8×8 격자 시뮬레이션 환경에서 측정했습니다.

## 개인 개발 범위

- BFS 계열 탐색 알고리즘 구현 및 수리 최적화를 포함한 정확 Solver 6종 비교
- 단방향 BFS 대비 양방향 BFS 탐색 확장 노드 42.74% 감소 확인
- 최적 행동 기반 학습 데이터 구성 및 레이아웃 단위 교차검증
- 머신러닝 모델 8종 비교 후 Logistic Regression, Extra Trees, CatBoost 앙상블 선정
- 로봇 중심 상대 공간 특징 및 반복 이동 억제 정책 설계
- E001~E024 실험, 독립 Holdout 평가 및 자동화 테스트

## 처리 흐름

```mermaid
flowchart LR
    A["정확 탐색"] --> B["학습 데이터"]
    B --> C["모델 학습"]
    C --> D["Rollout 평가"]
    D --> E["정책 확정"]
    E --> F["Final Holdout"]
```

이 환경에서는 BFS로 최단 경로를 정확하게 계산할 수 있습니다. 본 프로젝트에서는 정확한 정답을 계산할 수 있는 환경을 활용해 모방학습 정책의 일반화 성능과 평가 방법을 검증했습니다.

여러 모델의 행동 확률을 결합하는 정책의 설계와 선정 과정을 검증 대상으로 삼았기 때문에, 단일 모델은 비교 기준으로 유지하고 최종 정책은 다중 모델 앙상블로 구성했습니다.

BFS는 학습용 최적 행동 생성과 사후 경로 채점의 기준인 Oracle로 사용했으며, 최종 정책의 행동 선택에는 사용하지 않았습니다.

## 핵심 문제 해결

- **모델 선택 기준 변경:** OOF Log Loss가 개선된 앙상블도 실제 Rollout 배송 성공률은 Logistic Regression보다 낮았습니다. 이에 배송 성공률을 우선하는 정책 선택 기준으로 변경했습니다.
- **반복 이동 억제:** 동일한 모델 가중치를 유지하고 방문 이력에 대한 페널티를 적용해 개발용 Validation 200건의 배송 성공률을 73.5%에서 100%로 개선했습니다.
- **학습 데이터 및 특징 개선:** 최적 행동 기반 데이터 재구성과 로봇 중심 상대 공간 특징을 포함한 후속 실험에서 동일 개발용 Test의 최단 경로 달성률을 76.31%에서 95.06%까지 높였습니다.
- **독립 평가:** 최종 정책, 평가기 및 입력 데이터 해시를 결과 확인 전에 커밋으로 고정하고, 무결성 검증 후 미관측 레이아웃에서 공식 평가를 한 번 수행했습니다.

[실험별 개선 과정 및 평가 결과](docs/EVALUATION.md)

## 상세 문서

| 문서 | 내용 |
|---|---|
| [탐색 알고리즘](docs/SEARCH_ALGORITHMS.md) | 정확 Solver 비교, 탐색 효율 및 정확성 검증 |
| [모델링](docs/MODELING.md) | 학습 데이터, 모델 비교, 특징 설계 및 앙상블 |
| [실험 및 평가](docs/EVALUATION.md) | 교차검증, 개발 실험 및 최종 Holdout |
| [행동 선택 정책](docs/inference_policy.md) | 최종 앙상블 및 행동 선택 의사코드 |
| [공개 검증 자료](evidence/README.md) | 최종 정책 설정과 평가 집계 |

## 공개 범위

이 저장소는 비공개 원본 프로젝트의 설계 과정과 실험 결과를 정리한 개인 포트폴리오입니다. 개발 당시 기록한 자동화 테스트 114개 통과 결과와 공개 가능한 정책 설정 및 평가 집계를 제공합니다.

원본 시뮬레이션 데이터, 학습된 모델 가중치 및 전체 구현 코드는 포함하지 않습니다. 시뮬레이션 평가 결과는 실제 로봇 운영 성능과 구분합니다.
