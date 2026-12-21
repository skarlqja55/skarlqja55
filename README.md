<picture>
  <source media="(max-width: 540px)" srcset="assets/banner-mobile.png">
  <img src="assets/banner.png" alt="NAM GI BEOM | Embedded Software Developer | Firmware · Embedded Linux · Automation &amp; Control" width="1400">
</picture>

## About Me

기계공학을 바탕으로 센서와 구동 장치의 동작을 이해하고, **펌웨어·통신·운영 화면을 하나의 제어 시스템으로 연결**합니다. 팀 프로젝트에서 STM32 기반 입출력 제어와 Raspberry Pi·TOPST 기반 NPU 추론 환경 구성 및 검증을 경험했습니다. 임베디드 시스템과 산업 자동화에 관심이 있습니다.

- 아주대학교 기계공학과 졸업
- 서울기술교육센터 온디바이스 AI SW 개발자 과정 1기 (2027.02.15 수료 예정)

## Featured Projects

### 🗑️ 음식물쓰레기 관제 시스템

Arduino로 쓰레기통 3개의 적재량을 측정해 Raspberry Pi로 전송하고, 웹 관제와 STM32 현장 알림을 연동했습니다. OpenCV로 모형 지도에 수거 경로를 표시합니다.

- **담당** · 2인 팀의 프로그래밍 총괄, 하드웨어 제작과 일부 배선. 센서에서 웹 관제·현장 알림까지 이어지는 시스템을 통합했습니다.
- **기술** · STM32F411RE, Arduino, Raspberry Pi, C, TCP, MariaDB, OpenCV

[Project-WasteBinMonitor](https://github.com/skarlqja55/Project-WasteBinMonitor)

<img src="https://raw.githubusercontent.com/skarlqja55/Project-WasteBinMonitor/main/docs/images/route-demo.jpg" alt="실제 모형의 웹캠 영상 위에 OpenCV로 표시한 A → C 수거 경로" width="480">

### Pathfinder — NPU 기반 보행 경로 안내 시스템

Raspberry Pi 5에서 TOPST AI-G의 YOLOv8s 기반 사람 검출 결과와 D3-G의 OpenCV 기반 바닥 검출 결과(장애물 영역)를 통합하여 A* 기반 경로를 생성하고, 사람 검출·응답 오류·지연 시 경로 표시를 제한하는 보행 보조 시제품입니다.

- **공식 담당 역할** · Pi160 Core (4인 팀 프로젝트). 프로젝트 문서 v4(2026.12.21) 기준 담당 범위는 다음과 같습니다.
  - FR-01: 동일 BEV-CAM JPEG를 AI-G·D3-G 두 보드에 전송
  - FR-04: 동일 프레임의 D3-G 바닥 검출 결과에서 장애물 영역을 구성하고 A* 경로 탐색
  - FR-05: 사람·오래된 입력·잘못된 응답 발생 시 경로 숨김, 정상 결과 쌍 3회 연속 수신 후 표시 재개
  - FR-08: Restart 기반 새 세션 및 프레임 번호 초기화
  - FR-12: 순수 Core의 Replay 재현성 검증
- **본인 수행 경험** · BEV-CAM 설치·촬영, Raspberry Pi 5–TOPST AI-G 네트워크 연결 및 SSH/SCP 이미지 전송, YOLOv8s NPU 사람 검출 스모크 테스트, 테스트 이미지 수집·공유. Core의 상세 구현은 팀 전체 결과물입니다.
- **기술** · Python, Embedded Linux, Raspberry Pi 5, TOPST NPU, TCP/IP, YOLOv8s, OpenCV, A* (팀 시스템 기준)

[Project-Athena / Pathfinder](https://github.com/Ljunh23/Project-Athena/tree/main/topst-rebuild) · [팀 Navigation Core 설계](https://github.com/Ljunh23/Project-Athena/tree/main/topst-rebuild/src/topst_nav/core)

<img src="assets/pathfinder-demo.jpg" alt="팀 발표용 MOCK 시연 화면: 격자에 장애물과 START–GOAL 우회 경로를 표시한 카메라 영상" width="480">

*팀 시연 영상 42초 장면 — 모의(MOCK) 주행 화면이며, 실제 로버 주행 제어를 구현한 결과는 아닙니다.*

<img src="assets/pathfinder-route-gate.jpg" alt="팀 발표자료의 사람 검출 시 경로 표시 차단 및 재계획 화면 비교" width="480">

*팀 발표자료 8쪽 — 사람 검출 시 경로 숨김과 재계획 예시.*

### 🎮 STM32 두더지 잡기

STM32에서 버튼 7개와 LED로 두더지 잡기 게임을 구현했습니다. 조이스틱과 LCD1602로 메뉴를 조작하며, 점수·사운드·순위 기록을 제공합니다.

- **담당** · 4인 팀에서 조이스틱 입력·LCD1602 출력 구현, 스테이지 로직 수정과 모듈 통합·검증을 맡았습니다.
- **기술** · C, STM32 HAL, ADC, I²C, CMake

[Project-STM32-WhackAMole](https://github.com/skarlqja55/Project-STM32-WhackAMole)

<img src="https://raw.githubusercontent.com/skarlqja55/Project-STM32-WhackAMole/main/docs/game-board.jpg" alt="STM32 보드, LCD1602, 버튼 7개와 LED를 배선한 게임 시제품" width="480">

### 💊 알약 분류 및 개수 카운팅

웹캠 영상에서 세 종류의 알약을 검출해 개수를 집계합니다. 하루 섭취 수량을 입력하면 화면에 며칠분인지 표시합니다.

- **담당** · 2인 팀에서 라벨링·모델 학습을 함께 하고 PySide6 화면 설계와 통합 디버깅을 맡았습니다.
- **기술** · Python, YOLOv8s, OpenCV, PySide6

[Project-PillClassification](https://github.com/skarlqja55/Project-PillClassification)

<img src="https://raw.githubusercontent.com/skarlqja55/Project-PillClassification/main/main_screen.png" alt="웹캠 영상과 알약 유형별 개수 및 예상 일수를 표시하는 PySide6 실행 화면" width="480">

## Tech Stack

프로젝트 및 교육 과정에서 사용한 주요 기술입니다.

### Languages

<img src="assets/badges/c.png" alt="C" width="56" height="29"> <img src="assets/badges/cpp.png" alt="C++" width="77" height="29"> <img src="assets/badges/python.png" alt="Python" width="98" height="29">

### Embedded & Firmware

<img src="assets/badges/stm32.png" alt="STM32" width="95" height="29"> <img src="assets/badges/linux.png" alt="Embedded Linux" width="167" height="29"> <img src="assets/badges/raspberry-pi.png" alt="Raspberry Pi" width="140" height="29"> <img src="assets/badges/arduino.png" alt="Arduino" width="104" height="29"> <img src="assets/badges/esp8266.png" alt="ESP8266" width="110" height="29">

- **MCU·주변장치** · STM32F411, Arduino, ESP8266. GPIO·EXTI, UART·DMA, ADC, 타이머·PWM, I²C로 입력과 출력을 연결했습니다.
- **임베디드 Linux** · Raspberry Pi 커널 빌드와 디바이스 드라이버 실습. 인터럽트, 커널 타이머, `poll`, `ioctl`, 커널 스레드를 실습했고 `mmap`의 기초를 학습했습니다.

### Communication

<img src="assets/badges/tcp-ip.png" alt="TCP/IP" width="93" height="29"> <img src="assets/badges/uart.png" alt="UART" width="85" height="29"> <img src="assets/badges/i2c.png" alt="I²C" width="66" height="29"> <img src="assets/badges/bluetooth.png" alt="Bluetooth" width="118" height="29">

- TCP/IP 소켓, `select`, POSIX 스레드(pthread), Bluetooth

### AI & GUI

<img src="assets/badges/yolo.png" alt="YOLO" width="85" height="29"> <img src="assets/badges/opencv.png" alt="OpenCV" width="104" height="29"> <img src="assets/badges/jetson.png" alt="NVIDIA Jetson" width="148" height="29"> <img src="assets/badges/qt.png" alt="Qt" width="63" height="29"> <img src="assets/badges/pyside6.png" alt="PySide6" width="105" height="29"> <img src="assets/badges/sqlite.png" alt="SQLite" width="94" height="29">

- **비전** · YOLOv8·YOLO11, OpenCV를 이용한 객체 탐지. 알약 프로젝트에서는 웹캠 영상의 클래스별 개수를 셌습니다.
- **GUI·HMI** · PySide6, Qt Widgets, Signal/Slot, Qt Charts, SQLite를 이용한 센서 데이터 표시·조회
- **엣지 AI 플랫폼** · TOPST AI-G의 YOLOv8s NPU 추론 및 Raspberry Pi 연동, NVIDIA Jetson 학습

### Development Tools

<img src="assets/badges/git.png" alt="Git" width="67" height="29"> <img src="assets/badges/github.png" alt="GitHub" width="97" height="29"> <img src="assets/badges/cmake.png" alt="CMake" width="94" height="29"> <img src="assets/badges/jira.png" alt="Jira" width="70" height="29">

## Currently Learning

- Yocto 기반 임베디드 Linux 이미지 구성 및 BSP
- C++ 시스템 통합, CAN·ROS 2 기반 스마트 물류 자동화 프로젝트 (개발 중)
