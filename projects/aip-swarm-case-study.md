# AIP Swarm Case Study

공개 case study: [spongebobDG/aip-swarm-case-study](https://github.com/spongebobDG/aip-swarm-case-study)

## 해결하려던 문제

ROS 2 기반 군집 순찰 프로젝트에서 여러 차량의 상태와 카메라 정보를 중앙에서 확인하고, 서브 차량이 명령에 따라 움직일 수 있는 기능을 구현했습니다.

## 본인 기여

- 카메라 비전 파이프라인
- 웹 관제 화면과 서버 기능
- 서브 차량 구동 연동

## 공동·팀 시스템

Gazebo, Nav2, FastDDS, `gz_ros2_control`, 열화상 순찰 등 전체 시스템은 팀 결과입니다. 해당 영역의 존재와 인터페이스는 설명할 수 있지만 개인 구현으로 주장하지 않습니다.

## 기여 추적의 한계

원본 저장소의 다수 커밋이 공용 `AIP Team` 저자로 기록되어 개인별 commit count만으로 기여를 증명하기 어렵습니다. 따라서 공개 문서에서는 담당 기능과 팀 시스템의 경계를 명시합니다.

## 한계와 다음 개선

- 전체 팀 코드는 [aip-swarm-portfolio](https://github.com/spongebobDG/aip-swarm-portfolio)에 공개했습니다.
- 실차 3대 동시 구동은 무선 대역폭 문제로 실패했습니다.
