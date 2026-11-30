# YOLOv8s·Raspberry Pi 기반 PCB 자동 검사 시스템

컨베이어로 이송되는 PCB를 촬영해 핀 휨·부품 누락·납땜 불량을 검사하고, 결과에 따라 분류하는 졸업작품입니다. Raspberry Pi 5와 Hailo-8에서 영상을 분석하고 Arduino Nano로 분류용 서보모터를 제어합니다.

## 프로젝트 정보
- 기간: 2026.03.02 ~ 2026.06.02 / 4명
- 사용 기술: Python, YOLOv8s, OpenCV, Picamera2, HailoRT, Raspberry Pi 5, Arduino Nano, GPIO PWM, USB 시리얼
- [시연 영상](https://youtu.be/XaB9PcQhab8)

## 주요 기능
- PCB 영상 입력과 불량 검출, 정상·불량 유형별 결과 집계
- Python 모니터링 화면에 검출 결과와 불량 이미지 표시
- USB 시리얼로 불량 유형을 전달하고 서보모터 3개로 분류문 제어
- L9110S와 TT 모터를 이용한 컨베이어 구동
- 검사 로그 및 불량 이미지 저장

정상 판정은 별도 정상 객체 클래스가 아니라 검사 프레임의 불량 검출 결과를 기준으로 합니다. 기구 설계에서 정상 PCB는 분류문을 닫은 경로로 끝단까지 이송하고, 불량 PCB는 해당 분류문 아래 경사로로 배출합니다.

## 담당 역할 — 정원형
- YOLOv8s 불량 검출 모델 학습 및 검사 프로그램 적용
- Raspberry Pi·Hailo 기반 영상 검사와 Arduino 서보 제어 연동
- 모터·서보 제어 회로 및 PCB 분류 경로 설계
- 조명·카메라 위치·이송 조건 조정과 검사 성능 비교

## 처리 흐름
카메라 → Raspberry Pi 5 / Hailo-8 → 불량 판정 → Arduino Nano → 서보 분류

### 현재 공개 코드의 동작
ROI의 파란색 비율로 PCB 진입을 확인합니다. 8프레임 연속 감지 시 컨베이어를 정지하고, 3개 검사 프레임의 검출 결과로 판정한 후 재가동합니다. 연속 이송 검사 실험과 이 저장소의 정지 검사 동작은 구분해서 보아야 합니다.

## 저장소 구조
실행 코드는 `RaspberryPi5_Hailo8_AI/RaspberryPi5_Hailo8_AI/` 아래에 있습니다.

- `python/`: 카메라·추론·판정·화면·모터·시리얼 제어
- `arduino/servo_controller.ino`: 분류 서보 제어
- `model_conversion/`: 모델 변환 자료
- `requirements.txt`: Python 의존성
- `total.png`: 구성 이미지

## 실행 방법
1. Raspberry Pi에 카메라·Hailo 드라이버와 HailoRT Python 환경을 구성합니다.
2. 학습한 모델의 HEF 파일을 준비합니다. 데이터셋과 HEF 파일은 저장소에 포함되지 않습니다.
3. Arduino Nano에 `arduino/servo_controller.ino`를 업로드합니다.
4. `python/config.py`에서 모델·로그 경로, 시리얼 포트, GPIO, ROI를 실제 환경에 맞게 수정합니다.
5. Python 의존성을 설치한 뒤 실행합니다.

```bash
git clone https://github.com/dudu110101/Graduation_project.git
cd Graduation_project/RaspberryPi5_Hailo8_AI/RaspberryPi5_Hailo8_AI
python3 -m pip install -r requirements.txt
cd python
python3 main.py
```

HailoRT는 requirements.txt와 별도로 설치합니다. 카메라·GPIO 라이브러리도 Raspberry Pi OS와 드라이버 환경에 맞게 준비합니다. 화면에서 `q`를 누르면 종료합니다.

## 기본 설정
| 항목 | 값 |
| --- | --- |
| 카메라 / 모델 입력 | 960×540 / 512×512 |
| 검출 임계값 | 0.50 |
| 컨베이어 PWM | 75% |
| 모터 GPIO | 22, 23 |
| Arduino 통신 | /dev/ttyUSB0, 9600 baud |
| 서보 핀 | D9, D10, D11 |

Arduino는 `BENT`, `MISSING`, `SOLDER`, `GOOD` 명령을 처리합니다. 현재 Python main.py는 불량일 때만 결과를 송신하며, 정상 시 GOOD 명령이나 분류문 복귀 명령을 별도로 보내지 않습니다. 연속 분류 시 복귀 동작은 별도 확인이 필요합니다.
