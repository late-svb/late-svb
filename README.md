# 안녕하세요, 이도성입니다

디지털 회로 설계와 **검증(Verification)**을 공부하고 있습니다. Verilog/SystemVerilog로 RTL을 설계하고, FPGA에 구현하고, UVM 기반 테스트벤치로 검증하는 과정을 경험했습니다. 특히 제약 조건 기반 랜덤 검증과 Scoreboard·Coverage로 설계의 정확성을 확인하는 검증 분야에 관심이 있습니다. 이와 함께 라즈베리파이 5에서 객체 검출 모델을 직접 학습·배포하는 On-Device AI 프로젝트도 수행했습니다.

## Tech Stack

| 분류 | 기술 |
| --- | --- |
| HDL / Verification | Verilog, SystemVerilog, UVM 1.2 |
| Protocol | AMBA APB, UART |
| Tools | Xilinx Vivado, Synopsys VCS, Synopsys Verdi |
| AI / Vision | Python, OpenCV, MediaPipe, Ultralytics YOLOv8, ONNX, LiteRT(TFLite), Flask, Google Colab |
| Board | Digilent Basys3 (Artix-7), Raspberry Pi 5 |

## Projects

### Digital Design & Verification

| Project | Description | Key Points |
| --- | --- | --- |
| [RV32I_MultiCycle_APB_UVM](https://github.com/late-svb/RV32I_MultiCycle_APB_UVM) | RV32I Multi-Cycle CPU + AMBA APB Bus(BRAM) 설계 및 UVM 검증 (4인, 최종 프로젝트) | APB Requester/Completer 담당, 랜덤 100만 회 FAIL 0, Coverage 100%, 누적합 55 RAM 저장 확인 |
| [FIFO_UVM_Verification](https://github.com/late-svb/FIFO_UVM_Verification) | 동기식 FIFO 설계 및 UVM 검증 (개인) | 랜덤 4,000회, Pass 2,016 / Fail 0, Functional Coverage 100% |
| [Basys3_UART_FIFO_Sensor](https://github.com/late-svb/Basys3_UART_FIFO_Sensor) | UART·FIFO 기반 스톱워치/시계 + SR04·DHT11 센서 통합 (2인) | PC ASCII 명령 제어, FIFO 백프레셔, 나눗셈 제거로 Negative Slack 해결 |
| [Basys3_Stopwatch_Watch](https://github.com/late-svb/Basys3_Stopwatch_Watch) | Basys3 스톱워치 & 시계 (2인) | 시프트 레지스터 기반 기록 5개 저장/조회, Moore·Mealy 혼합 FSM |

### AI / Vision (On-Device AI)

| Project | Description | Key Points |
| --- | --- | --- |
| [RPi5_Driver_Monitoring_System](https://github.com/late-svb/RPi5_Driver_Monitoring_System) | 라즈베리파이 5 + 웹캠 졸음·부주의 운전 감지 (4인, 최종 프로젝트) | MediaPipe + 직접 학습 YOLOv8n 8클래스, 9가지 판정, ≈13 FPS, mAP50 0.989, 11.6 MB |
| [RPi5_YOLO_RockPaperScissors](https://github.com/late-svb/RPi5_YOLO_RockPaperScissors) | LiteRT YOLO 가위바위보 2인 대결 게임 (개인) | Letterbox·NMS 직접 구현, P1/P2 구분, 카운트다운 FSM, 점수 누적 |

## Contact

- GitHub: [late-svb](https://github.com/late-svb)
