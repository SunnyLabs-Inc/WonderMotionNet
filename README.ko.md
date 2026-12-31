# WonderMotionNet-527

[English](README.md) · [써니랩스 공식 소개](https://wondrbrix.com/ko/product/wondermotionnet/) · [모델 카드와 가중치](https://huggingface.co/SunnyLabs/WonderMotionNet-527)

WonderMotionNet은 스마트폰 카메라 한 대로 최대 네 명의 자세를 추정하는 **9.79MB 모바일 모델**입니다. 써니랩스가 원더브릭스 모션 게임을 위해 개발했고, 서울대공원 그라운드플래닛 체험 부스에 적용했습니다. 각 플레이어의 손목과 발목 등 신체 17개 지점을 찾습니다.

## 공개 파일

[Hugging Face 배포본](https://huggingface.co/SunnyLabs/WonderMotionNet-527/tree/main)에는 Google MoveNet MultiPose Lightning을 기반으로 개발한 가중치와 모델 그래프가 들어 있습니다. 전체 시스템을 재현하는 데 필요한 네이티브 디코더, 학습 코드와 게임 앱은 포함하지 않습니다. 이 저장소는 소개 문서를 제공합니다.

[ZIP 다운로드](https://huggingface.co/SunnyLabs/WonderMotionNet-527/resolve/main/WonderMotionNet-527.zip?download=true) · [모델 파일의 Apache 2.0 라이선스](https://huggingface.co/SunnyLabs/WonderMotionNet-527/blob/main/LICENSE) · [수정 사항과 출처](https://huggingface.co/SunnyLabs/WonderMotionNet-527/blob/main/NOTICE)

## 갤럭시 S22 성능 비교

네 사람이 한 화면에 들어오면 각자 작게 보이고 팔과 다리가 겹칠 수 있습니다. 이때 사람을 얼마나 잘 찾는지와 얼마나 빠르게 처리하는지를 함께 측정했습니다.

| 평가 항목 | MediaPipe Pose Landmarker Lite | MoveNet MultiPose Lightning (256px) | WonderMotionNet-527 |
|---|---:|---:|---:|
| COCO 자세 추정 AP ↑ | 7.73 | 21.41 | **26.97** |
| 4인 F1 ↑ | 25.87% | 45.84% | **65.25%** |
| 저화질 4인 F1 ↑ | 9.92% | 26.40% | **43.46%** |
| 4인 추론 시간 p95 ↓ | 37.96 ms | 31.52 ms | **15.24 ms** |

MoveNet 256px 대비 4인 F1은 상대적으로 **42% 높았고** p95 추론 시간은 **52% 짧았습니다**. F1은 놓친 사람과 잘못 찾은 사람을 함께 반영합니다. 네 명을 모두 찾은 사진의 비율과는 다릅니다. p95는 추론 100회 중 95회가 그 시간 안에 끝났다는 뜻입니다.

- **이미지 평가**에서 AP는 COCO val2017 이미지 5,000장으로 측정했습니다. 4인 F1은 그중 네 명이 등장하는 150장과 해상도를 낮추고 압축한 사본에서 신체 13개 지점을 기준으로 평가했습니다. 개발 과정에도 활용한 데이터이며 모델별 입력 크기와 CPU·GPU 구성이 달라 결과는 참고용입니다.
- **처리 속도 평가**에서는 운동 영상 7개의 152프레임을 10분간 반복했습니다. 초당 30회씩 총 18,000회 모두 다음 입력 전에 응답했습니다. 빈 응답도 포함하며 촬영, 게임 로직, 화면 표시 시간은 제외했습니다. 이 시험에서 배터리 온도 상승은 관찰되지 않았습니다. 시스템별 충전 조건이 달라 발열을 직접 비교하기는 어렵습니다.

세부 실행 환경과 추가 결과는 [모델 카드](https://huggingface.co/SunnyLabs/WonderMotionNet-527)에서 확인할 수 있습니다.
