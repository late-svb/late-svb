# 안녕하세요, 이도성입니다

디지털 회로 설계와 <b>검증(Verification)</b>을 공부하고 있습니다. Verilog/SystemVerilog로 RTL을 설계하고, FPGA에 구현하고, UVM 기반 테스트벤치로 검증하는 과정을 경험했습니다. 특히 제약 조건 기반 랜덤 검증과 Scoreboard·Coverage로 설계의 정확성을 확인하는 검증 분야에 관심이 있습니다. STM32(NUCLEO-F411RE)로 타이머 인터럽트·FreeRTOS 기반 임베디드 펌웨어를 만들었고, 라즈베리파이 5에서 객체 검출 모델을 직접 학습·배포하는 On-Device AI 프로젝트도 수행했습니다.

일부 프로젝트는 설계 방식을 검토하고 코드를 작성할 때 AI 도구를 활용했습니다.

## Tech Stack

| 분류 | 기술 |
| --- | --- |
| HDL / Verification | Verilog, SystemVerilog, UVM 1.2 |
| Embedded | C, STM32 HAL, FreeRTOS (CMSIS-RTOS v1) |
| Protocol | AMBA APB, UART, I2C |
| Tools | Xilinx Vivado, Synopsys VCS, Synopsys Verdi, STM32CubeMX, STM32CubeIDE |
| AI / Vision | Python, OpenCV, MediaPipe, Ultralytics YOLOv8, ONNX, LiteRT(TFLite), Flask, Google Colab |
| Board | Digilent Basys3 (Artix-7) + OV7670 카메라, STM32 NUCLEO-F411RE, Raspberry Pi 5 |

## Projects

### Digital Design & Verification

| Project | Description | Key Points |
| --- | --- | --- |
| [Basys3_AIR_LOCK](https://github.com/late-svb/Basys3_AIR_LOCK) | OV7670 카메라 비접촉 종이 키패드 도어락, 전 기능 RTL 구현 (7인) | 좌표 판단 담당: 좌표→키 변환, 42프레임(0.7초) 머무르기·재입력 방지 FSM, 100 MHz 타이밍 만족 |
| [RV32I_MultiCycle_APB_UVM](https://github.com/late-svb/RV32I_MultiCycle_APB_UVM) | RV32I Multi-Cycle CPU + AMBA APB Bus(BRAM) 설계 및 UVM 검증 (4인, 최종 프로젝트) | APB Bus 연동 담당: 메모리 주소 배치, CPU–APB Requester 연결 / 팀 결과: UVM 랜덤 100만 회 FAIL 0 |
| [FIFO_UVM_Verification](https://github.com/late-svb/FIFO_UVM_Verification) | 동기식 FIFO 설계 및 UVM 검증 (개인) | 랜덤 4,000회, Pass 2,016 / Fail 0, Functional Coverage 100% |
| [Basys3_UART_FIFO_Sensor](https://github.com/late-svb/Basys3_UART_FIFO_Sensor) | UART·FIFO 기반 스톱워치/시계 + SR04·DHT11 센서 통합 (2인) | ASCII Sender 담당: 시간·센서 값을 문자열로 변환해 FIFO로 전송 / 팀 결과: PC 명령 제어, WNS -2.676 → +3.25 ns |
| [Basys3_Stopwatch_Watch](https://github.com/late-svb/Basys3_Stopwatch_Watch) | Basys3 스톱워치 & 시계 (2인) | Stopwatch 기록 기능 담당: 24비트 × 5칸 시프트 레지스터로 기록 저장/조회 |

### Embedded (STM32)

| Project | Description | Key Points |
| --- | --- | --- |
| [STM32_FreeRTOS_RC_Car](https://github.com/late-svb/STM32_FreeRTOS_RC_Car) | FreeRTOS 자율주행·블루투스 수동 주행 RC카 (2인) | 자율 주행 FSM·초음파 3개 측정 담당, 정지 후 측정·판단으로 직각 코너 통과, Task 스택 부족 해결 |
| [STM32_Cargo_Elevator](https://github.com/late-svb/STM32_Cargo_Elevator) | 스텝모터·포토센서 3층 화물용 엘리베이터 (2인) | Elevator Driver 담당, HOMING·상승·하강 FSM, UART 바이너리 패킷(체크섬) 제어 |
| [STM32_StepMotor_Analog_Clock](https://github.com/late-svb/STM32_StepMotor_Analog_Clock) | 스텝모터 3개 아날로그 시계 + 스톱워치 (개인) | 절대 위치 방식으로 비정수 step 오차 제거, 1 ms tick 1 step 분산 구동 |

### AI / Vision (On-Device AI)

| Project | Description | Key Points |
| --- | --- | --- |
| [RPi5_Driver_Monitoring_System](https://github.com/late-svb/RPi5_Driver_Monitoring_System) | 라즈베리파이 5 + 웹캠 졸음·부주의 운전 감지 (4인, 최종 프로젝트) | MediaPipe + 직접 학습 YOLOv8n 8클래스, 9가지 판정, ≈13 FPS, mAP50 0.989, 11.6 MB |
| [RPi5_YOLO_RockPaperScissors](https://github.com/late-svb/RPi5_YOLO_RockPaperScissors) | LiteRT YOLO 가위바위보 2인 대결 게임 (개인) | Letterbox·NMS 직접 구현, P1/P2 구분, 카운트다운 FSM, 점수 누적 |

## Contact

- GitHub: [late-svb](https://github.com/late-svb)
