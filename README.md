<div align="center">

# 서장우 (Jangwoo Seo)

**Physical AI & Robotics Engineer** — *Sim-to-Real · Reinforcement Learning · Mobile Manipulation · ROS 2*

7년간 화학공학 R&D(Lab-to-Pilot 연속 공정 설비 구축·다변수 제어) 경험을 바탕으로,<br/>
**시뮬레이션(Isaac Sim · MuJoCo)에서 학습한 정책을 실물 로봇 하드웨어로 전이하는 Physical AI 시스템**을 만듭니다.

[![Email](https://img.shields.io/badge/Email-shouttt1320%40naver.com-03C75A?style=flat-square&logo=maildotru&logoColor=white)](mailto:shouttt1320@naver.com)
[![GitHub](https://img.shields.io/badge/GitHub-shouttt1320-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shouttt1320)

</div>

---

## Featured Projects

### 1. [SO-101 Dual-Cam Active Search & Sim-to-Real Manipulation](https://github.com/shouttt1320/DualCamSO101_Sim_to_real_Project)
> NVIDIA Isaac Sim 디지털 트윈 ↔ 실물 6-DOF SO-101 로봇 암 Zero-Shot 파지 및 백본 Ablation

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/shouttt1320/DualCamSO101_Sim_to_real_Project/main/docs/media/sim_active_search_demo.gif" alt="Isaac Sim Active Search Demo" width="100%"/>
      <br/><sub><b>Isaac Sim</b> — 능동 탐색 & State-ACT 픽앤플레이스</sub>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/shouttt1320/DualCamSO101_Sim_to_real_Project/main/docs/media/real_sim2real_demo.gif" alt="Real Robot Sim-to-Real Demo" width="100%"/>
      <br/><sub><b>Real SO-101</b> — Zero-Shot 실물 자율 파지 전이</sub>
    </td>
  </tr>
</table>

- **문제 해결**: 600-패치 원본 이미지 입력 ACT 정책이 시뮬레이션 배경·조명·화각 차이에 과적합되던 문제를 **(1) 실물 4장면 기반 카메라 기하 자동 정렬**, **(2) 정보 병목 분리(8-D 히트맵 특징 + 14-D `State-ACT`)**, **(3) 치팅 폴백 제거 & 4겹 서보 안전장치**로 해결
- **정량 성과**:
  - 카메라 기하 정렬: 좌/우 그리퍼 IoU `0.436 → 0.774` / `0.206 → 0.635`
  - 14-D `State-ACT` (`9.87M` params): 18포인트 시뮬 벤치마크 **파지 `16/18 (88.9%)` · 안착 `13/18 (72.2%)`** 및 실물 정면 근거리 큐브 자율 파지 첫 성공
  - 인식 백본 Ablation (`DINOv2 vs ResNet-18`): `ResNet-18 Frozen` 실물 평균 오차 **`15.7px`**(1위) · 빈 책상 오탐 `0건` · 양안 추론 `2.83ms` (DINOv2 대비 `1.5x`)
- **Tech Stack**: `NVIDIA Isaac Sim` `PyTorch` `State-ACT` `DINOv2` `ResNet-18` `Feetech STS3215`

---

### 2. [SO-101 Dual-Cam Pick-and-Place RL (MuJoCo PPO)](https://github.com/shouttt1320/SO101_DualCam_RL)
> 양안 스테레오 관측 기반 MuJoCo 강화학습 환경 구축 및 Reward v2 설계로 성공률 `40% → 90%` 달성

<p align="center">
  <img src="./assets/rl_pick_place_demo.gif" alt="SO-101 MuJoCo PPO Pick-and-Place Demo" width="95%"/>
  <br/><sub><b>MuJoCo PPO (Reward v2)</b> — Overview / Left Wrist / Right Wrist 실시간 평가 시연</sub>
</p>

- **문제 해결**: 바닥 파지는 20/20 성공하지만 상자 상공(`z > 0.08m`)에서 정체하는 `S4_hover_high`(실패의 50%) 원인을 분석해 **(1) Stage 4 z-게이트(`cube_z <= 0.10m`)**, **(2) Hover-proof 성공 보너스(`300 + 2.6 * remaining_steps`)**, **(3) 일방향 하강 래칫(`_min_release_z`) & 단발성 드롭 패널티**, **(4) 선형 LR 감쇠 + `target_kl=0.03`**을 도입
- **정량 성과**:
  - 독립 평가(`seed=0..19`, 바닥 시작): 성공률 **`40.0% (8/20) → 90.0% (18/20)`** (`S4_hover_high` **`6건 → 0건`** 완전 해소)
  - 공식 평가(`seed=123`, 10 eps): **`50.0% → 90.0%`** / `EvalCallback(n=20)` 최고 **`100.0%`**, 최종 **`95.0%`**
- **Tech Stack**: `MuJoCo` `Gymnasium` `Stable-Baselines3 (PPO)` `PyTorch` `Reward Shaping`

---

### 3. [SWEEPICK — 3D Visual SLAM, Precision Docking & VLM/YOLO Object Servoing](https://github.com/shouttt1320/Dapier_project_visaul_slam)
> 이동형 양팔로봇(TurtleBot3 Waffle Pi) 기반 자율주행 · 5cm 초근접 도킹 · 자연어/비전 물체 접근 통합 시스템

<table>
  <tr>
    <td align="center" width="52%">
      <img src="./assets/sweepick_mission_control.png" alt="Qwen2.5-VL + YOLO 3D Mission Control UI" width="100%"/>
      <br/><sub><b>Mission Control UI</b> — Qwen2.5-VL + YOLOv8 정밀 접근 & ROS 2 헬스 모니터</sub>
    </td>
    <td align="center" width="48%">
      <img src="./assets/sweepick_vslam_rviz.png" alt="RTAB-Map 3D Visual SLAM RViz" width="100%"/>
      <br/><sub><b>Pure 3D Visual SLAM</b> — RTAB-Map 3D 포인트 클라우드 & Nav2 맵핑</sub>
    </td>
  </tr>
</table>

- **핵심 구현**:
  - **Pure 3D Visual SLAM & 3D 기즈모 티칭**: RTAB-Map + Nav2 기반 실내 3D 지도 작성 및 RViz 인터랙티브 웨이포인트/도킹 스테이션 등록
  - **정밀 도킹 & 바닥 물체 서보잉**: Dual ArUco 마커 + 범퍼 센서 기반 `5cm` 초근접 도킹 FSM 및 Qwen2.5-VL(3B)/YOLOv8 기반 3단 하이브리드 Depth 정밀 접근 제어
  - **베이스-로봇팔 통합 연동**: 이동 베이스와 양팔 매니퓰레이터 간 비동기 핸드셰이크 및 통합 원격 관제 대시보드 구축
- **Tech Stack**: `ROS 2` `RTAB-Map` `Nav2` `Qwen2.5-VL` `YOLOv8` `ArUco` `OpenCV` `TurtleBot3`

---

### 4. [JDAMR-Cube — ROS 2 Mobile Robot Hardware, Firmware & 2D SLAM](https://github.com/shouttt1320/JDAMR_cube)
> Raspberry Pi 4 (ROS 2 Humble) ↔ ESP32 하위 제어기 통합 펌웨어 및 엔코더 오도메트리 보정 SLAM

<table>
  <tr>
    <td align="center" width="38%">
      <img src="./assets/jdamr_cube_hw.jpg" alt="JDAMR-Cube Real Robot Hardware" width="100%"/>
    </td>
    <td valign="top" width="62%">
      <ul>
        <li><b>상·하위 제어기 통합 아키텍처</b>: Raspberry Pi 4(ROS 2 Humble)와 Waveshare ESP32 Robot Controller Board 간 양방향 시리얼 통신 프로토콜, Watchdog 및 OLED 상태 모니터링 펌웨어 구현</li>
        <li><b>오도메트리 정밀 보정 & TF2 단일화</b>: 12-bit 자기 엔코더 오도메트리 오차를 수학적으로 피팅·보정하고 <code>odom → base_link → laser</code> TF 트리를 단일화해 2D LiDAR SLAM 안정화</li>
        <li><b>Tech Stack</b>: <code>ROS 2 Humble</code> <code>C++ / Arduino (ESP32)</code> <code>Raspberry Pi 4</code> <code>2D LiDAR SLAM</code> <code>TF2</code></li>
      </ul>
    </td>
  </tr>
</table>

---

## Core Engineering Stack

| 영역 | 주요 기술 및 적용 경험 |
| :--- | :--- |
| **Simulation & Sim-to-Real** | `NVIDIA Isaac Sim` · `MuJoCo` · `Gazebo` · 카메라 기하 자동 정렬 · Domain Randomization · Zero-Shot 실기 배포 |
| **RL & Imitation Learning** | `PyTorch` · `PPO (SB3)` · `ACT / State-ACT` · `DINOv2` · `ResNet-18` · Reward Shaping & Ablation 실험 설계 |
| **ROS 2 & Perception / SLAM** | `ROS 2 Humble` · `RTAB-Map (3D Visual SLAM)` · `Nav2` · `TF2 / EKF` · `OpenCV` · `YOLOv8` · `Qwen2.5-VL` · `ArUco` |
| **Hardware & Embedded** | `SO-101 (Feetech STS3215)` · `TurtleBot3` · `ESP32 (C++)` · `Raspberry Pi 4` · 시리얼 통신 · 하드웨어 안전장치 |
| **Process R&D & Automation** | 화학공학 Lab-to-Pilot 연속 공정 7년 · 다변수 설비 최적화 · `Python` 공정 데이터 파이프라인 자동화 |

---

## More Projects & Archive

| Repository | 설명 | 핵심 키워드 |
| :--- | :--- | :--- |
| [**Robot_Arm_Project**](https://github.com/shouttt1320/Robot_Arm_Project) | SO-101 6-DOF 로봇팔 + 듀얼 RGB 카메라 기반 ACT 모방학습 전체 운영 가이드 (텔레옵 · 수집 · 학습 · 배포) | `SO-101` `ACT` `Imitation Learning` |
| [**so101_imitation_learning**](https://github.com/shouttt1320/so101_imitation_learning) | PyTorch 기초부터 ACT 단계별 구현, SO-101 캘리브레이션, MuJoCo 양팔 로봇 모방학습 실습 | `PyTorch` `MuJoCo` `ACT` |
| [**Shoe_classifier**](https://github.com/shouttt1320/Shoe_classifier) | 신발 3종(슬리퍼·크록스·운동화) 데이터 수집, Custom CNN & ResNet 전이학습, 실시간 웹캠 추론(AMP) | `PyTorch` `ResNet` `Computer Vision` |
| [**ros2_study**](https://github.com/shouttt1320/ros2_study) | ROS 2 커스텀 인터페이스, URDF(`my_arm_description`), 모터 제어, LiDAR, OpenCV 트래커 실습 | `ROS 2` `URDF` `OpenCV` |
| [**deepthink_car_mini**](https://github.com/shouttt1320/deepthink_car_mini) | 카메라 이미지 인식 기반 자율주행 미니자동차 제어 실습 | `Python` `OpenCV` `Autonomous Driving` |

---

## Background

- **DAPIER Physical AI & 로봇 부트캠프** 수료 — ROS 2 · 3D Visual SLAM · MuJoCo/Gazebo · 양팔 로봇 모방학습 통합 프로젝트 수행
- **화학공학 R&D 연구원 (7년)** — CJ제일제당 · 원익머트리얼즈 · KIST (UST 청정연료 화학공학 석사)
  - Lab-to-Pilot 연속 반응 공정 구축 및 다변수 최적화, Python 기반 사업장 공정 데이터 자동화
  - 등록 특허 2건 (`KR102604948B1`, `KR102357131B1`) · SCI급 학술지 논문 2편 (*Chemical Engineering Journal*, *Catalysis Today*)
