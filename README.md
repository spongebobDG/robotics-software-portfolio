# Robotics Software Portfolio

김대건의 로봇 소프트웨어 프로젝트를 문제, 해결, 검증 결과, 한계 순서로 정리한 저장소입니다. 코드와 영상은 각 프로젝트 저장소에 있습니다.

> Project write-ups covering ROS 2 mobile robots, vision-guided arms, and embedded devices, with results and limitations for each.

| [TurtleBot Fleet Ops](https://github.com/spongebobDG/turtlebot-fleet-ops) | [Dobot Vision Sorter](https://github.com/spongebobDG/dobot-vision-sorter) |
|---|---|
| <img src="https://raw.githubusercontent.com/spongebobDG/turtlebot-fleet-ops/main/screenshot/demo-goal.gif" alt="목적지로 이동하는 TurtleBot3와 웹 관제 지도" width="250"> | <img src="https://raw.githubusercontent.com/spongebobDG/dobot-vision-sorter/main/assets/demo.gif" alt="블록을 집어 분류함에 옮기는 Dobot" width="250"> |
| 웹에서 지정한 목적지로 이동하는 TurtleBot3 | 카메라로 블록을 구분해 옮기는 로봇 팔 |

| [Camping Safe Guard](https://github.com/spongebobDG/Camping-Safe-Guard) | [ROS 2 Custom AGV](https://github.com/spongebobDG/ros2-custom-agv) |
|---|---|
| <img src="https://raw.githubusercontent.com/spongebobDG/Camping-Safe-Guard/main/docs/images/demo.gif" alt="가스 농도에 따라 경보가 바뀌는 시연" width="250"> | <img src="https://raw.githubusercontent.com/spongebobDG/ros2-custom-agv/main/docs/media/agv-demo.gif" alt="직접 제작한 AGV의 실내 주행" width="250"> |
| 일산화탄소를 감지해 웨어러블로 알리는 장치 | 직접 제작한 2륜 AGV의 실기 주행 |

## 프로젝트

| 프로젝트 | 구성 | 주요 결과 |
|---|---|---|
| [TurtleBot Fleet Ops](projects/turtlebot-fleet-ops.md) | 개인, 부트캠프 우수상 | 통신 단절 후 **0.301–0.305초** 안에 정지, **600초 순찰 11바퀴** 오류 0건 |
| [Camping Safe Guard](projects/camping-safe-guard.md) | 4인 팀장, KCC 2026 제1저자 | 모델 **174.2KB → 18.8KB**, 실기기에서 단계별 경보 시연 |
| [Dobot Vision Sorter](projects/dobot-vision-sorter.md) | 개인 | 직접 만든 데이터셋으로 학습, 실기기 선별 **64.7초** |
| [ROS 2 Custom AGV](projects/ros2-custom-agv.md) | 차량 직접 제작 | EKF 센서 융합, SLAM, Nav2 연결, 실기 주행 영상 |
| [Robot Arm Vision](projects/aip-robotarm-vision.md) | 개인 | 4축 조그 **5분 18초** 동안 1초 이상 통신 끊김 0건 |
| [AIP Swarm](projects/aip-swarm.md) | 5인 팀 | 웹 관제·카메라·서브 차량 담당, 3대 동시 구동은 무선 통신 지연으로 실패 |
| [sLLM Mission Gate](https://github.com/spongebobDG/sllm-mission-gate) | 개인, 시뮬레이션(SITL) | 문장 명령을 sLLM이 임무로 변환, 코드 검사와 사람 승인 후 왕복 비행 |
| [RobotOps Dashboard](projects/ros2-robotops-dashboard.md) | 개인, 모의 데이터 | 장애 로그 진단과 MLflow·Grafana 운영 구성, 테스트 46개 |

AIP Swarm에서 맡은 부분과 팀이 만든 부분의 경계는 [기여 정리](projects/aip-swarm-case-study.md)에 있습니다.

## 먼저 볼 글

- [LiDAR 데이터가 안 들어온 원인을 배선까지 추적한 과정](https://github.com/spongebobDG/turtlebot-fleet-ops/blob/main/docs/case-studies/lds02-scan-data-recovery.md)
- [ESP32에 올라가지 않던 LSTM을 1D-CNN으로 바꾼 이유](https://github.com/spongebobDG/Camping-Safe-Guard/blob/main/docs/case-studies/lstm-to-1dcnn.md)
- [웨어러블 경보 지연을 없앤 과정](https://github.com/spongebobDG/Camping-Safe-Guard/blob/main/docs/case-studies/wearable-alert-latency.md)
- [로봇 3대 동시 구동이 실패한 이유](https://github.com/spongebobDG/aip-swarm-portfolio#최종-시연에서-배운-것)

## 작업 방식

1. 통신이 끊기거나 AI가 틀려도 로봇이 스스로 멈추도록 안전 기능을 아래쪽 장치에 둡니다.
2. 범위를 벗어난 좌표는 비슷한 값으로 바꾸지 않고 거부합니다.
3. 문제가 생기면 토픽, 프로세스, 포트, 배선 순서로 범위를 좁힙니다.
4. 실제 로봇, 시뮬레이션, 모의 데이터 결과를 구분해서 적습니다.

## 사용 기술

| 분야 | 내용 |
|---|---|
| 로봇 | ROS 2 Humble, Nav2, SLAM Toolbox, AMCL, TF2 |
| 언어 | Python, C++ |
| 장비 | TurtleBot3, Dobot Magician Lite, Raspberry Pi 4, ESP32, LiDAR, 열화상 카메라 |
| 비전·AI | OpenCV, YOLOv8, TensorFlow Lite Micro |
| 통신 | UART, MQTT, ESP-NOW, WebSocket |
| 운영 | Ubuntu 22.04, Docker, FastAPI, GitHub Actions |

DYNAMIXEL은 OpenCR을 통해 사용해 봤습니다. SDK 직접 제어와 `ros2_control` 하드웨어 인터페이스는 아직 실기기에서 구현하지 않았습니다.
