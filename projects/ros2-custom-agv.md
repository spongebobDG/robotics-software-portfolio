# ROS 2 Custom AGV

원본 저장소: [spongebobDG/ros2-custom-agv](https://github.com/spongebobDG/ros2-custom-agv)

## 해결하려던 문제

직접 제작한 2륜 AGV의 휠 엔코더, IMU, LiDAR를 ROS 2로 연결해 위치 추정, 지도 작성, 자율주행까지 이어지게 하는 프로젝트입니다.

## 시스템과 기술

- Raspberry Pi 4, ESP32, 휠 엔코더, IMU, YDLidar TG-15
- ROS 2 Humble, robot_localization EKF, SLAM Toolbox, Cartographer, Nav2, CycloneDDS
- 시뮬레이션: Ignition Fortress

## 해결한 문제

| 문제 | 해결 |
|---|---|
| 바퀴가 미끄러지면 위치가 틀어짐 | 엔코더는 속도, IMU는 회전 속도, LiDAR는 위치를 맡도록 나눠 EKF로 합침 |
| LiDAR 측정 실패값 0이 장애물로 인식됨 | 유효 범위 밖의 값을 무한대로 바꾸는 필터 추가 |
| 여러 노드가 같은 좌표 변환을 발행 | EKF 한 곳에서만 발행하도록 정리 |
| 시뮬레이션과 외부 RViz의 시간이 달라 초기 위치 설정 실패 | 시각을 변환해 전달하는 중계 노드 추가 |

## 검증 결과

- 실기 주행 영상 2분 51초 공개, 후반에 외부 장애물 투입
- ROS 2 Humble 패키지 빌드 통과, 설정 파일 자동 검사

## 한계

- 위치 정확도, Nav2 목표 도달 성공률은 측정하지 않았습니다.
- 구동부 드라이버와 URDF 등 관련 패키지는 저장소에 포함되지 않아 전체 시스템을 그대로 재현할 수는 없습니다.
