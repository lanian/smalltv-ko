# Home Assistant

[← 처음으로](../README.md)

Home Assistant에서 만든 화면을 MQTT로 보내 기기에 띄우고, 다른 프로그램에서 알림을 보낼 수 있어요.

<p><img src="../images/homeassistant.png" width="560" alt="네 가지 화면. 보낸 화면 1: 창문 열기, 안 26.4, 밖 21.8. 보낸 화면 2: 오늘 쓴 전기 4.2kWh. 보낸 알림: 빨래 끝, 세탁기를 열어 주세요. 받은 화면이 없을 때: 화면을 기다리는 중."></p>

<sub>컴퓨터에서 기기와 같은 그리기 코드로 그렸고, 화면의 내용은 지어낸 것이에요.</sub>

## 화면 보내기 (MQTT)

1. 설정 페이지의 **Home Assistant** 탭에 브로커의 주소와 포트를 넣고 **설정 저장**을 누르세요. 집 안 네트워크에 있는 브로커여야 해요.
2. **화면** 탭의 모드를 **Home Assistant**로 고르거나 [순환](screen.md)에 넣으세요.
3. `smalltv/<기기 이름>/screen/<아무 이름>`에 화면을 JSON으로 보내세요. **retain**을 켜야 해요.

그림의 둘째 화면은 이렇게 보낸 거예요.

```json
{"bg":"#101826","draw":[
 {"t":"icon","x":120,"y":18,"s":3,"c":"#ffd166","a":"c","v":"plug"},
 {"t":"text","x":120,"y":104,"s":2,"c":"#b8c4d6","a":"c","v":"오늘 쓴 전기"},
 {"t":"text","x":120,"y":134,"s":6,"c":"#ffffff","a":"c","v":"4.2"},
 {"t":"text","x":120,"y":192,"s":2,"c":"#b8c4d6","a":"c","v":"kWh"}]}
```

- 화면은 8개까지이고, 하나에 2KB까지예요. 여러 개면 정한 시간마다 바뀌어요. 글자 한 줄은 한글 21자쯤까지예요.
- 같은 주소에 빈 메시지를 retain으로 보내면 그 화면이 지워져요.
- 기기의 밝기도 Home Assistant에 저절로 나타나서 바꿀 수 있어요.
- 쓸 수 있는 그림과 Home Assistant 블루프린트는 [원본의 안내](https://giovi321.github.io/smalltv-mod/features/ha/)(영문)에 있어요.

## 알림 보내기 (HTTP)

같은 네트워크에서 요청 하나를 보내면 알림이 떴다가 원래 화면으로 돌아가요. 그림의 셋째 화면은 이렇게 보낸 거예요.

```bash
curl -X POST http://smalltv-desk.local/api/notify \
  -H 'Content-Type: application/json' \
  -d '{"title":"빨래 끝","label":"세탁기를 열어 주세요","color":"#58e880","headline":true}'
```

- `type`: `info`, `warning`, `alert`. 색과 그림이 달라져요.
- `ttl`: 띄워 두는 시간. 2~120초예요.
- `headline`: `true`면 제목이 크게 나와요.
- 설정 페이지에 비밀번호를 정했다면 `--digest -u admin:비밀번호`를 붙이세요.

## 알아 둘 점

- 브로커와의 연결은 암호화되지 않아요. 인터넷에 열린 브로커는 쓰지 마세요.
- 브로커 주소가 없으면 화면이 주소를 넣으라고 하고, 순환에서는 건너뛰어요.
- 주소를 비워 두면 이 기능이 꺼지고 메모리를 쓰지 않아요. 켜면 3KB쯤, 화면 하나마다 5KB쯤 써요.
