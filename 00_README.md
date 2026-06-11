# 해군 AI 경진대회 — 프롬프트 세트 사용 가이드

## 구성
| 파일 | 용도 | 우선순위 | 사용 시점 |
|------|------|---------|----------|
| 01_data_structure_check.md | 데이터 구조 점검 코드 생성 | ★★★ | 대회 시작 직후 0~10분 |
| 02_audio_eda.md | 오디오 EDA 노트북 생성 | ★★★ | 10분~1시간 |
| 03_cv_leakfree.md | 누수 방지 CV 분할 코드 | ★★★ | EDA 직후 (모델링 전 필수) |
| 04_features_lofar_demon.md | 통계+LOFAR+DEMON 피처 추출 | ★★★ | CV 확정 후 |
| 05_baseline_lgbm.md | LGBM/CatBoost 베이스라인 | ★★★ | 피처 추출 후 (첫 제출용) |
| 06_baseline_cnn_mel.md | Mel CNN 베이스라인 | ★★★ | LGBM과 병렬 진행 |
| 07_submission_validator.md | 제출 파일 자동 검증 | ★★★ | 첫 제출 전 반드시 |
| 08_ast_wav2vec_finetune.md | AST/Wav2Vec2 fine-tune (주력) | ★★ | 베이스라인 안정화 후 |
| 09_dual_branch_ensemble.md | Mel+LOFAR 듀얼브랜치 + 앙상블 최적화 | ★★ | Tier1 완료 후 |
| 10_task_variants.md | 태스크 변형 대응 4종 (이상탐지/잡음제거/시계열) | ★★ | 예상 밖 주제 출제 시 |
| 11_team_ops.md | 실험관리 시트 + 역할분담 + 시간예산 | ★★ | 대회 시작 전 공유 |
| 12_report_writeup.md | 발표/보고서 방법론 정리 | ★ | 마지막 3시간 |

## 사용 방법
1. 각 파일의 "===== 프롬프트 시작 =====" 아래 부분을 그대로 복사해 AI에 붙여넣기
2. [입력] 섹션의 placeholder({...})를 실제 대회 데이터 정보로 채우기
3. 마스터 프롬프트(AI_Prompt_UATR_Naval_v1.md)를 먼저 주입한 세션에서 사용하면 효과 최대

## 당일 권장 순서 (28.5h)
0~10분: 01번으로 구조 파악 -> 10분~1h: 02번 EDA -> 1h: 03번 CV 확정
-> 1~3h: 04+05번으로 LGBM 첫 제출 (07번으로 검증) -> 3~9h: 06번 CNN + 08번 AST 병렬
-> 9h~: 09번 앙상블 -> 막판: 12번 보고서

## 절대 원칙 (모든 프롬프트 공통)
- 세그먼트 랜덤 split 금지, 녹음/선박 단위 GroupKFold
- 의사결정은 녹음 단위 집계 점수 기준
- seed 고정, 실험 로그 기록, placeholder 없는 완전한 코드만 채택
