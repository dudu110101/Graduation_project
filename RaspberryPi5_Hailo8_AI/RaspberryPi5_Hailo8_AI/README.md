# PCB 검사 시스템 실행 코드

프로젝트 개요, 담당 역할, 하드웨어 구성과 공개 코드의 동작 범위는 [저장소 루트 README](../../README.md)를 참고하세요.

## 폴더 구성
- `python/main.py`: 프로그램 진입점
- `python/config.py`: 모델·카메라·ROI·GPIO·시리얼 설정
- `python/camera.py`: Picamera2 영상 입력
- `python/detector.py`: Hailo 추론
- `python/inspector.py`: PCB 진입 확인 및 불량 판정
- `python/conveyor.py`: 컨베이어 PWM 제어
- `python/arduino.py`: 분류 결과 시리얼 전송
- `python/display.py`: 검사 화면과 집계 표시
- `python/logger.py`: 로그·불량 이미지 저장
- `arduino/servo_controller.ino`: Arduino Nano 서보 제어
- `model_conversion/`: [모델 변환 안내](model_conversion/README.md)

## 실행
Raspberry Pi의 카메라·GPIO·HailoRT 환경과 모델 HEF 파일을 먼저 준비합니다. 데이터셋과 HEF는 저장소에 포함되지 않습니다.

이 README가 있는 폴더에서:
```bash
python3 -m pip install -r requirements.txt
cd python
python3 main.py
```

`config.py`의 HEF_PATH 기본값은 `/home/pi/Desktop/holy.hef`입니다. 모델·로그·이미지 경로와 `/dev/ttyUSB0` 시리얼 장치를 본인 환경에 맞게 수정합니다. HailoRT는 requirements.txt와 별도로 설치해야 합니다.

## 기본 설정
- 카메라 960×540, 모델 입력 512×512, confidence 0.50
- ROI: (370, 160) ~ (570, 320)
- 파란색 PCB 연속 감지 8프레임 후 정지 검사, 검사 프레임 3개로 판정
- 모터 GPIO 22·23, PWM 75%
- Arduino 9600 baud, 서보 D9·D10·D11

화면에서 `q`를 누르면 종료합니다. 현재 Python은 불량일 때만 제어 결과를 전송하므로 연속 분류 시 정상 명령 및 문 복귀 처리는 루트 README의 구현 범위를 확인하세요.
