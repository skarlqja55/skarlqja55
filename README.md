# 남기범 | Embedded Software Developer

**Embedded Linux · Firmware · Automation & Control**

기계공학을 바탕으로 센서와 구동 장치의 동작을 이해하고, 펌웨어·통신·운영 화면을 하나의 제어 시스템으로 연결합니다. 팀 프로젝트에서 STM32 기반 입출력 제어와 Raspberry Pi를 활용한 시스템 통합을 경험했습니다. 임베디드 시스템과 산업 자동화에 관심이 있습니다.

- 아주대학교 기계공학과 졸업
- 서울기술교육센터 온디바이스 AI SW 개발자 과정 1기

![C](https://img.shields.io/badge/C-285580?style=flat) ![C++](https://img.shields.io/badge/C%2B%2B-285580?style=flat) ![Python](https://img.shields.io/badge/Python-285580?style=flat) ![STM32](https://img.shields.io/badge/STM32-365E55?style=flat) ![Embedded Linux](https://img.shields.io/badge/Embedded%20Linux-365E55?style=flat) ![OpenCV](https://img.shields.io/badge/OpenCV-365E55?style=flat)

## Featured Projects

| 프로젝트 | 내가 맡은 일 | 사용 기술 |
|---|---|---|
| [음식물쓰레기 관제 시스템](https://github.com/skarlqja55/Project-WasteBinMonitor) | 2인 팀의 프로그래밍 총괄, 하드웨어 제작과 일부 배선. 센서에서 웹 관제·현장 알림까지 이어지는 시스템을 통합했습니다. | STM32F411RE, Arduino, Raspberry Pi, C, TCP, MariaDB, OpenCV |
| [STM32 두더지 잡기](https://github.com/skarlqja55/Project-STM32-WhackAMole) | 4인 팀에서 조이스틱 입력·LCD1602 출력 구현, 스테이지 로직 수정과 모듈 통합·검증을 맡았습니다. | C, STM32 HAL, ADC, I²C, CMake |
| [알약 분류 및 개수 카운팅](https://github.com/skarlqja55/Project-PillClassification) | 2인 팀에서 라벨링·모델 학습을 함께 하고 PySide6 화면 설계와 통합 디버깅을 맡았습니다. | Python, YOLOv8s, OpenCV, PySide6 |

## Tech Stack

프로젝트와 교육 실습에서 사용하거나 학습한 기술입니다.

| 분야 | 경험 |
|---|---|
| 프로그래밍·빌드 | C, C++, Python, CMake |
| MCU·주변장치 | STM32F411, Arduino, ESP8266. GPIO·EXTI, UART·DMA, ADC, 타이머·PWM, I²C로 입력과 출력을 연결했습니다. |
| 임베디드 Linux | Raspberry Pi 커널 빌드와 디바이스 드라이버 실습. 인터럽트, 커널 타이머, `poll`, `ioctl`, 커널 스레드를 실습했고 `mmap`의 기초를 학습했습니다. |
| 통신 | TCP/IP 소켓, `select`, POSIX 스레드(pthread), Bluetooth |
| 비전 | YOLOv8·YOLO11, OpenCV를 이용한 객체 탐지. 알약 프로젝트에서는 웹캠 영상의 클래스별 개수를 셌습니다. |
| GUI·HMI | PySide6, Qt Widgets, Signal/Slot, Qt Charts, SQLite를 이용한 센서 데이터 표시·조회 |
| 엣지 AI 플랫폼 | NVIDIA Jetson 학습 |
| 협업 | Git, GitHub, Jira |

## Technical Practice

- [Practice-EmbeddedLinux](https://github.com/skarlqja55/Practice-EmbeddedLinux) · Raspberry Pi LED/KEY 문자 디바이스 드라이버 실습 개요
- [Practice-STM32](https://github.com/skarlqja55/Practice-STM32) · ADC DMA·LM35 온도 측정과 USART2 Receive-to-Idle DMA 실습 개요
- [Windows C 콘솔 실습](https://github.com/skarlqja55/msvc-project) · [Python 알고리즘 풀이](https://github.com/skarlqja55/coding)

## Currently Learning

- **기초 학습 중** · Yocto의 임베디드 Linux 이미지 구성과 BSP의 역할
- **향후 학습 및 개발 예정** · STM32F446의 FreeRTOS·CAN 제어, Linux SocketCAN, TurtleBot3 Burger, ROS 2·SLAM·Nav2, OMX-AI 로봇팔, 스마트물류 자동화 팀 프로젝트 통합
