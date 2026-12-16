# 장치 연결과 실행

## GPIO와 동작 기준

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

서보 위치는 기구에 따라 조정해야 합니다. 표시되는 잠금 상태는 제어 명령 기준이며 별도 센서로 실제 잠금을 측정한 값은 아닙니다. 

## 패키지·모델·서버 준비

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
password = getpass('새 도어락 비밀번호 (숫자 6자리): ')
if len(password) != 6 or not password.isdigit():
    raise SystemExit('웹 키패드에는 숫자 6자리 비밀번호를 사용합니다.')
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
