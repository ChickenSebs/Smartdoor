# Smart Guard Home

## 현관에서 일어난 일을 인증·장치·기록으로 연결하기

Raspberry Pi 4에 USB 카메라와 센서를 연결해 방문자의 접근을 감지하고, 얼굴 또는 비밀번호 인증 결과에 따라 도어락을 제어하는 프로젝트입니다. 관리자 웹에서는 현관 영상과 장치 상태, 출입·보안 기록을 함께 확인합니다.

**Raspberry Pi 4 · Python · Flask / Socket.IO · OpenCV · YOLOv8 / YuNet / SFace · SQLite**

## 세 가지 상황으로 보는 동작

### 등록 사용자가 도착했을 때

초음파 센서로 접근을 확인하고 카메라 프레임에서 얼굴을 찾습니다. YOLOv8의 검출 영역, YuNet의 정렬 정보, SFace의 특징 벡터를 이용해 등록 사용자와 비교합니다. 인증되면 서보를 개방 위치로 이동하고 출입 기록을 남긴 뒤 잠금 위치로 복귀합니다.

같은 사람이 현관 앞에 계속 서 있을 때 얼굴이 반복 검출돼도 매번 문을 열지 않도록 접근 단위의 인증·개방 상태와 장치 동작 중 여부를 관리합니다.

### 비밀번호를 입력하거나 실내에서 문을 열 때

도어락 웹의 비밀번호는 서버에서 저장된 해시와 비교합니다. 실내 스위치와 관리자 웹의 원격 개방 요청도 도어락 제어 흐름에 연결했습니다. 관리자가 웹에서 개방할 때도 도어락 비밀번호를 확인합니다.

### 방문자가 인증되지 않거나 초인종을 눌렀을 때

미인증 접근이 지속되면 LED·부저로 경고하고 사진과 보안 이벤트를 기록합니다. 비밀번호 3회 연속 실패도 별도의 이벤트로 관리합니다. 초인종은 부저 알림과 관리자 화면의 라이브 영상 팝업으로 전달하며, 초인종만으로는 사진을 별도 저장하지 않습니다.

## 얼굴 검출과 사용자 등록의 구분

| 과정 | 사용 방법 |
| --- | --- |
| 검출 | YOLOv8로 카메라 영상의 얼굴 영역 찾기 |
| 정렬·특징 추출 | YuNet·SFace로 비교할 얼굴 특징 만들기 |
| 인증 | 저장된 사용자 특징과 비교하고 연속 인식 상태 확인 |
| 등록·보강 | 별도 웹에서 얼굴 사진을 수집해 특징을 저장·추가 |

사용자를 등록할 때마다 YOLO 모델을 재학습하는 방식은 아닙니다. 등록 서버와 통합 서버는 같은 웹캠을 사용할 수 있으므로 등록을 마친 뒤 등록 서버를 종료하고 통합 서버를 실행합니다.

## 코드의 책임

| 파일 | 담당하는 일 |
| --- | --- |
| [app.py](app.py) | 웹 API, 영상 스트리밍, 인증·개방·상태 이벤트 연결 |
| [face_engine.py](face_engine.py) | 얼굴 검출, 특징 비교와 인식 이벤트 |
| [face_register.py](face_register.py) | 신규 얼굴 등록과 기존 데이터 보강 |
| [door_hardware.py](door_hardware.py) | 서보·스위치·초인종·부저 제어 |
| [security_hardware.py](security_hardware.py) | 거리 기반 접근·종료 판단, RGB LED와 경고 |
| [database.py](database.py) | 사용자·비밀번호 설정·출입·보안 기록 저장 |
| [templates/admin.html](templates/admin.html) | 상태·영상·원격 개방·기록 조회 화면 |
| [templates/doorlock.html](templates/doorlock.html) | 비밀번호 입력과 처리 결과 표시 |

서버는 Flask-SocketIO로 상태와 이벤트를 관리자 화면에 전달합니다. SQLite에서는 설정·등록 사용자·출입 기록·보안 이벤트를 구분하고, 관련 사진이나 출입 기록을 이벤트와 연결합니다.

## 장치 연결과 기준값

GPIO 번호는 BCM 기준입니다.

| 장치 | GPIO |
| --- | --- |
| 서보 | 13 |
| 실내 스위치 / 초인종 | 21 / 20 |
| 부저 | 14 |
| 초음파 TRIG / ECHO | 23 / 24 |
| RGB LED R / G / B | 17 / 27 / 22 |

- 접근 기준: **20cm 이내**
- 접근 종료: **25cm 밖에서 2초 지속**
- 미인증 접근 경고: **10초**
- 도어락 개방 유지: **2초**
- 서보 명령 위치: 잠금 `-0.5`, 개방 `0.5`

서보 위치는 기구에 따라 조정해야 합니다. 표시되는 잠금 상태는 제어 명령 기준이며 별도 센서로 실제 잠금을 측정한 값은 아닙니다. 일부 이벤트 문구에 남은 5초 표기와 실제 10초 감지 기준은 후속 정합성 점검 항목입니다.

## Raspberry Pi에서 준비하기

기존 실행 환경의 정확한 패키지 버전 정보가 없어 `requirements.txt`는 버전을 고정하지 않았습니다.

```bash
sudo apt install python3-venv python3-opencv python3-gpiozero python3-lgpio
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

`models/`를 만들고 `yolov8n-face.pt`, `yunet.onnx`, `sface.onnx`를 준비합니다. 모델과 실제 얼굴 데이터는 이 저장소에 포함하지 않습니다.

새 DB를 초기화하고 본인이 사용할 비밀번호를 입력합니다.

```bash
python database.py
python - <<'PY'
from getpass import getpass
from database import set_doorlock_password
password = getpass('새 도어락 비밀번호 (최소 4자리): ')
if password != getpass('비밀번호 확인: '):
    raise SystemExit('비밀번호가 일치하지 않습니다.')
set_doorlock_password(password)
PY
```

얼굴 등록과 통합 서버 실행은 순서대로 진행합니다.

```bash
# 등록: http://<Pi-IP>:5004
SMARTGUARD_CAMERA=0 python face_register.py

# 등록 서버 종료 후 실행
SMARTGUARD_CAMERA=0 python app.py
```

도어락은 `/doorlock`, 관리자는 `/admin`에서 접근하며 통합 서버 기본 포트는 `5000`입니다. `SMARTGUARD_PORT`, `SMARTGUARD_CAMERA`, `SMARTGUARD_SECRET_KEY`로 해당 설정을 지정할 수 있습니다.

## 현재 범위와 다음 단계

이 프로젝트는 인증 결과와 물리 장치, 웹 상태, 기록을 연결하는 데 초점을 맞췄습니다. 현재 PC에서는 Python 구문과 공개용 파일 구성을 확인했으며, 실제 GPIO·카메라·모델 동작은 Raspberry Pi 환경의 검증이 필요합니다.

관리자·등록 서버의 별도 로그인, 실제 문 잠금 센서, 사진·영상 위조 대응, 두 서버의 카메라 공유 구조는 추가 개선 대상입니다. 현재 구현은 신뢰할 수 있는 로컬 환경에서 검증하는 구성이며 운영용 출입 보안 제품으로 검증된 상태는 아닙니다.
