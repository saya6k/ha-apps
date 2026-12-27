# Kodi

> **실험적 버전입니다.** Raspberry Pi 5 한 대와 1080p SDR TV에서만 확인했습니다. 로드맵은
> 저장소의 [PLAN.md](https://github.com/saya6k/ha-app-kodi/blob/main/PLAN.md)를
> 참고하세요.

Home Assistant OS(Raspberry Pi 5)에서 Kodi를 실행하는 앱입니다.

## 요구 사항

- Home Assistant OS 18.x, Raspberry Pi 5 (`raspberrypi5-64`, aarch64)
- TV에 연결된 HDMI 케이블 (영상/오디오, HDMI-CEC 리모컨)
- 미디어 파일은 `/media` 또는 `/share`에 두고 Kodi에서 소스로 추가합니다.

## 옵션

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `audio_device` | (비움) | ALSA 출력 장치(패스스루 포함)(예: `hdmi:CARD=vc4hdmi0,DEV=0`). 비우면 연결된 HDMI 자동 감지, 연결된 포트가 없으면 `vc4hdmi0` |
| `webserver` | `false` | Kodi HTTP/JSON-RPC 서버 사용 (`webserver_password` 필수) |
| `webserver_port` | `8080` | Kodi HTTP/JSON-RPC 포트 |
| `webserver_password` | (비움) | 웹 서버 비밀번호(사용자명은 `kodi`). 웹 서버를 켰는데 비어 있으면 앱이 시작되지 않습니다 |
| `log_level` | `info` | 앱 로그 수준 (`debug`, `info`) |

위 옵션은 앱이 시작할 때마다 Kodi 설정에 다시 적용됩니다. Kodi 화면에서 같은 항목을
바꿔도 다음 시작 때 옵션 값으로 돌아갑니다. 그 밖의 Kodi 설정(하드웨어 디코딩, 해상도,
자막, HDMI-CEC 등)은 Kodi 화면에서 바꾸며 앱이 건드리지 않습니다.

Kodi의 "다른 앱에서 원격 제어 허용"(EventServer와 인증 없는 9090 포트)은 보안상 앱이
시작할 때마다 끕니다.

TV는 Kodi가 처음 찾은 연결된 HDMI 포트에 출력됩니다. HDMI 포트는 하나만 연결하세요.

## 보안 주의

이 앱은 보호 모드를 켠 채로 실행되며, 화면·디코더·CEC·HDMI 오디오·입력 장치만
사용합니다. 하지만 호스트 네트워크를 쓰고 `/media`와 `/share`를 쓰기 가능으로 마운트합니다.
Kodi 웹 서버에 접근할 수 있는 사람은 Kodi 애드온을 설치해 **이 앱 안에서 임의의 코드를
실행하고 해당 폴더의 파일을 바꾸거나 지울 수** 있습니다.

- 웹 서버에는 강한 비밀번호를 쓰세요. 웹 서버는 평문 HTTP로 동작하므로 비밀번호가
  LAN에 그대로 전송되고, 앱 옵션과 Kodi 설정(HA 백업 포함)에도 평문으로 저장됩니다.
  다른 곳에 쓰는 비밀번호를 재사용하지 마세요.
- 신뢰할 수 없는 Kodi 애드온 저장소는 추가하지 마세요.
- Kodi에서 UPnP나 AirPlay 수신을 켜면 같은 네트워크의 누구나 비밀번호 없이 재생할 수
  있습니다. 기본값은 꺼짐입니다.

## Home Assistant 연동

웹 서버를 켠 뒤 Home Assistant에서 Kodi 통합을 **직접 추가**하세요(자동 발견은 아직
지원하지 않습니다). 호스트는 Home Assistant 주소, 포트는 `webserver_port`, 사용자명은
`kodi`, 비밀번호는 `webserver_password`입니다. 마지막 "WebSocket 포트" 단계는 **비워 두고**
진행하세요. 인증 없는 9090 포트를 열지 않기 때문에 통합은 HTTP 폴링으로 동작합니다.

TV만 끄고 켜려면 Kodi에 `script.cec.control` 같은 CEC 애드온을 설치하고
`kodi.call_method`로 실행하세요. TV를 꺼도 Kodi는 계속 실행되며, 재생을 시작해도 꺼진
TV가 저절로 켜지지는 않습니다.

## 데이터와 네트워크 저장소

- 설정은 앱 설정 폴더 `/app_configs/<저장소>_kodi`에 저장됩니다. Kodi 설정, 플러그인·애드온·스킨별
  설정, 미디어 소스, 즐겨찾기, 키맵 등입니다. HA 백업에 포함되고, 앱을 제거할 때 설정 폴더도
  지우도록 고르지 않으면 다시 설치했을 때 그대로 쓰입니다.
- 라이브러리 DB(시청 기록 포함), 애드온과 스킨 자체, 썸네일은 앱 데이터에 저장됩니다. 앱을 재시작하거나
  업데이트해도 유지되지만, 앱을 제거하면 지워집니다.
- HA 백업에는 설정과 라이브러리 DB가 들어갑니다. **애드온과 스킨 자체는 들어가지 않으므로** 백업을
  복원한 뒤 다시 설치하세요. 설정은 남아 있습니다. 썸네일은 Kodi가 다시 받습니다.
- 0.1.0에서 업데이트하면 첫 시작 때 설정을 이 폴더로 옮깁니다. 0.1.0으로 되돌리려면 업데이트 전
  백업을 복원하세요.
- 설정 폴더는 Samba나 SSH 앱으로 열 수 있습니다. 파일은 앱을 멈춘 뒤에 고치세요. 웹 서버 비밀번호,
  네트워크 공유 계정, 애드온 로그인 정보가 평문으로 들어 있으니 접근할 수 있는 사람과 앱을 제한하세요.
- `/media`와 `/share`가 마운트됩니다.
- Home Assistant에서 **설정 → 시스템 → 저장소 → 네트워크 저장소 추가**로 만든 마운트 중
  용도가 **Media**인 것은 `/media/<이름>`, **Share**인 것은 `/share/<이름>` 경로로
  Kodi에서 바로 보입니다. 자격 증명은 Home Assistant(Supervisor)가 관리하므로 Kodi에
  따로 입력할 필요가 없습니다. Kodi의 파일 관리자/소스 추가에서 해당 경로를 선택하세요.
- 용도가 **Backup**인 마운트는 백업 전용이라 `/media`·`/share`에 노출되지 않습니다.
  Kodi 미디어로 쓰려면 같은 공유를 Media 또는 Share 용도로 추가하세요.

## 알려진 제약

- Raspberry Pi 5는 HEVC/H.265만 하드웨어 디코딩하며 H.264는 소프트웨어
  디코딩입니다. 4K H.264, Dolby Vision 등은 재생되지 않거나 성능이 부족할 수 있습니다.
- HA OS 호스트 콘솔/다른 앱과 DRM·CEC·ALSA 장치를 공유하므로 첫 버전은 실험적입니다.
- Kodi가 실행되는 동안 Home Assistant는 Kodi가 쓰는 HDMI로 소리를 낼 수 없습니다. Kodi를
  정지하면 원래대로 돌아옵니다. USB 스피커 등 다른 오디오 장치는 영향을 받지 않습니다.
- 리모컨의 전원 키가 Kodi로 전달되면 HDMI-CEC로 TV를 끄거나 켭니다. Kodi는 계속 실행됩니다.
- Home Assistant의 **HDMI-CEC 통합**을 쓰고 있다면 같은 CEC 어댑터를 두고 충돌합니다.
  둘 중 하나만 사용하세요.
- HA OS는 HDMI 콘솔에 로그인 없이 `ha` CLI를 띄웁니다. Kodi에서 USB 키보드로 입력한
  키가 이 콘솔에도 전달될 수 있는지는 아직 확인 중입니다. 확인 전에는 USB 키보드 대신
  CEC 리모컨이나 원격 앱을 쓰세요.
- Kodi는 XBMC Foundation의 상표입니다. 이 앱은 독립적인 커뮤니티 프로젝트이며
  XBMC Foundation, Kodi, Home Assistant와 제휴하거나 보증받지 않습니다.
