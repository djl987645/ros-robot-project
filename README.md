# ROS Robot Project: 고진감래 (Go-Jin-Gam-Rae)

**OpenAI Gym-Gazebo 기반 로봇 강화학습 — 기초캡스톤디자인**

## 개요
ROS(Robot Operating System)와 Gazebo 시뮬레이터, OpenAI Gym을 연동한 로봇 강화학습(Reinforcement Learning) 프로젝트. 다양한 로봇 플랫폼(ARIA C, MARA, Erle-Copter, Erle-Rover, Cartpole)에서 강화학습 에이전트를 학습시키는 환경을 구축.

## 기술 스택
- 언어: **Python 3**
- 프레임워크: **ROS** (Robot Operating System), **Gazebo** (3D Simulator)
- 라이브러리: **OpenAI Gym**, Q-Learning
- 도구: Docker, Makefile, Bash

## 주요 구성

### gym-gazebo 환경
- OpenAI Gym 인터페이스로 Gazebo 로봇 시뮬레이터를 제어
- ROS topic/service를 통한 센서 데이터 수집 및 액추에이터 제어
- Docker 컨테이너 기반 실행 환경

### 강화학습 예제
- **ARIA C**: Pick & Place 작업 (Random Policy)
- **MARA**: 3-DOF 매니퓰레이터 제어 (Side/Top View)
- **Erle-Copter**: 호버링 제어 (Q-Learning)
- **Erle-Rover**: LIDAR 기반 미로 탐색 (Q-Learning)
- **Gazebo Cartpole**: 카트폴 균형 제어 (Random/V1/V2)

## 폴더 구조
- `[고진감래]_소스코드.zip` — 프로젝트 전체 소스코드 압축본
- `gym-gazebo/` — Gym-Gazebo 통합 환경
  - `Dockerfile` — 실행 환경 컨테이너
  - `entrypoint.sh` — 컨테이너 진입점
  - `Makefile` — 빌드 및 실행 스크립트
  - `README.md` — 환경 설명
  - `bin/render.py` — 시각화 렌더러
  - `examples/` — 각 로봇별 강화학습 예제

## 실행 방법
```bash
# Docker 빌드
cd gym-gazebo
docker build -t gym-gazebo .
# 실행 (Cartpole 예제)
docker run --rm gym-gazebo python examples/gazebo_cartpole/gazebo_cartpole_random.py
```

## 배운 점 / 강조점
- ROS와 Gazebo 시뮬레이터의 통합 환경 구축 경험
- OpenAI Gym 인터페이스를 통한 강화학습 환경 설계
- Docker 컨테이너 기반 ROS 개발 환경 구성
- 다양한 로봇 모델(드론, 로버, 매니퓰레이터) 제어 경험
- Q-Learning 기반 강화학습 에이전트 구현
