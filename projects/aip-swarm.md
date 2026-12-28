# AIP Swarm

원본 저장소: [spongebobDG/aip-swarm-portfolio](https://github.com/spongebobDG/aip-swarm-portfolio)<br>
개인 기여 case study: [spongebobDG/aip-swarm-case-study](https://github.com/spongebobDG/aip-swarm-case-study)

## 프로젝트 범위

2026년 4월부터 6월까지 5인 팀으로 진행한 ROS 2 기반 산업 감시 로봇 관제 프로젝트입니다. 여러 차량의 상태와 지도·pose, RGB·열화상 결과를 중앙 PC에서 확인하고 수동 제어와 E-Stop 명령을 전달하는 시스템을 구성했습니다.

## 본인 담당

- 카메라·열화상 연동과 인식 결과 처리
- FastAPI·WebSocket 기반 웹 관제 화면 연결
- 서브차량 구동 흐름 정리와 ROS 2 인터페이스 통합
- 통신 계약 문서화와 시연 자료 준비

Nav2·SLAM 전체 설정, 일부 차량의 firmware와 실차 bringup은 팀 시스템이며 개인 구현으로 표시하지 않습니다.

## ROS 2 통신 계약

- 공통 메시지: `FleetHeartbeat`, `FleetStatus`, `OverrideCommand`, `PerceptionAlert`, `PeerPoseArray`
- 제어 우선순위: E-Stop → manual override → coordinator → Nav2
- `twist_mux`로 입력을 중재해 최종 `cmd_vel` 결정
- 차량 heartbeat 누락 시 supervisor/watchdog이 override 기반 E-Stop 요청

## 검증 상태

| 범위 | 상태 |
|---|---|
| Docker simulation | 3대 상태, 지도·pose, 데모 주행, supervisor/simulation **56 tests** 통과 |
| 실차 개별 구동 | 차량별 구동 확인 |
| 실차 3대 동시 구동 | **실패**, 최종 시연에서 메인 차량만 정상 동작 |
| YOLO 현장 정확도·일부 서보 driver 완성도 | 추가 검증 필요 |

## 실패에서 배운 점

차량을 한 대씩 시험한 뒤 합치면 될 것이라고 판단했지만, 세 대가 공유기 하나를 함께 쓰면서 무선 통신이 밀려 제어와 상태 전달까지 지연됐습니다. 카메라 영상은 메인 차량 한 대만 보냈고, 서브 차량은 라이다·위치·상태 데이터를 주고받았습니다. 다시 설계한다면 제어·상태를 영상·라이다와 나눠 먼저 보내고, 영상은 화면에 띄웠을 때만 보내며, 두 번째 차량을 붙이는 시점부터 통합 부하 시험을 진행하겠습니다.
