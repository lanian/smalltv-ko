# SmallTV 한글판

SmallTV(ESP8684, [SDC2 보드](#어떤-기기에-쓰나요))에 올리는 [smalltv-mod](https://github.com/giovi321/smalltv-mod)의 한글판 펌웨어예요(원본 3.19.1을 바탕으로 했어요). 화면과 설정 페이지가 한국어이고, 새 버전이 나오면 기기가 여기에서 받아 스스로 설치해요.

원본을 만든 분이나 제조사와는 관계없는 비공식 버전이에요.

그림을 누르면 그 기능의 자세한 설명이 열려요.

<p>
<a href="guide/weather.md"><img src="images/menu-weather.png" width="150" alt="날씨: 지금 기온과 비 소식, 나흘 예보가 나온 기기 화면"></a>
<a href="guide/bus.md"><img src="images/menu-bus.png" width="150" alt="버스 도착: 버스 세 대의 노선과 남은 시간이 나온 기기 화면"></a>
<a href="guide/calendar.md"><img src="images/menu-calendar.png" width="150" alt="일정과 D-day: 26분 뒤 팀 회의와 그 뒤의 일정, 엄마 생신 D-3이 나온 기기 화면"></a>
<a href="guide/photo.md"><img src="images/menu-photo.png" width="150" alt="사진 액자: 노을 그림 위에 날짜와 시각이 나온 기기 화면"></a>
<a href="guide/clock.md"><img src="images/menu-clock.png" width="150" alt="테마 시계: 요일, 시각, 양력과 음력 날짜가 나온 기기 화면"></a>
<a href="guide/screen.md"><img src="images/menu-screen.png" width="150" alt="화면과 순환: 밝은 배경으로 나온 버스 도착 화면"></a>
<a href="guide/homeassistant.md"><img src="images/menu-homeassistant.png" width="150" alt="Home Assistant: 창문을 열라는 말과 안팎의 기온이 나온 기기 화면"></a>
<a href="guide/connect.md"><img src="images/menu-connect.png" width="150" alt="WiFi와 핫스팟: 휴대폰 핫스팟을 기다리는 기기 화면"></a>
<a href="guide/update.md"><img src="images/menu-update.png" width="150" alt="자동 업데이트: 새 버전을 47% 받은 기기 화면"></a>
<a href="guide/devices.md"><img src="images/menu-devices.png" width="150" alt="내 기기: 집에 있는 SmallTV 네 대의 목록"></a>
<a href="guide/settings.md"><img src="images/menu-settings.png" width="150" alt="설정 페이지: 상태 탭의 첫 부분"></a>
</p>

<sub>그림은 기기와 같은 그리기 코드로 컴퓨터에서 그린 것이고, 기기를 찍은 사진은 아니에요. 날씨, 버스, 일정, 이름, 주소는 지어낸 값이에요.</sub>

## 어떤 기기에 쓰나요

작은 상자 모양의 SmallTV 가운데 **SDC2 보드가 든 제품 전용**이에요. 같은 상자에 다른 보드를 넣은 제품도 팔려서, 겉모습만으로는 구별할 수 없어요.

<p>
<img src="images/device-sdc2.jpg" width="31%" alt="기기: 화면이 달린 검은색 정육면체 상자">
<img src="images/board-sdc2-front.jpg" width="31%" alt="보드 앞면: 가운데에 작은 네모 칩(ESP8684), 그 오른쪽에 26MHz 부품, 위에 화면 연결 단자, 아래에 USB-C 단자">
<img src="images/board-sdc2-back.jpg" width="31%" alt="보드 뒷면: IO0부터 IO18까지 적힌 시험용 자리와, 오른쪽에 G, 9, E, 3V3, TX, TX라고 적힌 단자 여섯 개">
</p>

<sub>왼쪽부터 기기, 보드 앞면, 보드 뒷면. 기기 화면에 나온 것은 영문 원본의 테마이고 한글판이 아니에요. 사진: Gablspul(기기), ozunisemono-byte(보드), [원본 smalltv-mod 3.19.1의 안내](https://github.com/giovi321/smalltv-mod/blob/v3.19.1/docs/src/content/docs/getting-started/hardware.md)에서 가져왔어요.</sub>

**열지 않고 확인하기**: 제조사 설정 페이지의 업데이트 화면이 `SDC2`로 시작하는 파일만 받는다고 하면 이 보드예요.

**열어서 확인하기**

- **SDC2 보드**: 사진처럼 가운데에 작은 네모 칩(ESP8684)이 있고, USB-C 단자 옆에는 큰 칩이 없어요. 이 USB-C는 전원만 받아요.
- **다른 보드**: USB-C 단자 옆에 다리가 16개인 `CH340C` 칩이 있으면 맞지 않아요.

다른 보드에 올리면 화면이 켜지지 않을 수 있어요. 다른 제품과의 구별법은 [원본의 안내](https://giovi321.github.io/smalltv-mod/getting-started/hardware/)(영문)에 있어요.

## 지금 버전

<!-- latest -->
- 버전: **1.6.2**
- 파일: [smalltv-ko-1.6.2-c2-sdc2.bin](firmware/smalltv-ko-1.6.2-c2-sdc2.bin) (1,536,672바이트)
- SHA-256: `bddbf75da20b86238c1257ee0f16c963e2d47de9f1494d32f195fa4dfe9d8f3a`
- 소스: [smalltv-ko-1.6.2-source.tar.gz](source/smalltv-ko-1.6.2-source.tar.gz)
<!-- /latest -->

바뀐 점은 [버전 기록](VERSIONS.md)에 있어요.

## 들어 있는 것

- **[날씨](guide/weather.md)**: 지금 날씨, 시간별 날씨, 미세먼지, 비와 눈 예고(언제, 얼마나), 기상청 특보
- **[버스 도착](guide/bus.md)**: 광주, 화순, 그 밖에 국토교통부(TAGO)에 있는 도시. 나갈 시간도 알려 줘요
- **[일정과 D-day](guide/calendar.md)**: 구글 캘린더의 다음 일정까지 남은 시간과 다가오는 D-day. 음력 생일도 넣을 수 있어요
- **[사진 액자](guide/photo.md)**: 휴대폰의 사진을 넣고, 그 위에 시계를 보여 줘요
- **[테마 시계](guide/clock.md)**: 한국어 날짜와 음력. 설정 페이지에서 버튼으로 테마를 받고, 여러 개를 저절로 바꿀 수 있어요
- **[화면과 순환](guide/screen.md)**: 여러 화면을 번갈아 보기, 밝은 배경과 어두운 배경, 야간 모드
- **[Home Assistant](guide/homeassistant.md)**: 직접 만든 화면(MQTT)과 알림 보내기
- **[WiFi와 핫스팟](guide/connect.md)**: 휴대폰 핫스팟으로만 쓰기, WireGuard
- **[자동 업데이트](guide/update.md)**: 새 버전을 스스로 받아 설치하고, 문제가 있으면 되돌려요
- **[내 기기](guide/devices.md)**: 집에 있는 다른 SmallTV의 이름과 버전을 한눈에 보기
- **[설정 페이지](guide/settings.md)**: 휴대폰으로 여는 한국어 설정 페이지, 비밀번호, 백업

기상특보, 미세먼지, 버스(화순 제외)는 공공데이터포털에서 받은 본인의 인증키가 있어야 나와요. 무료이고, [인증키 받기](guide/key.md)에 순서가 있어요.

## 설치하기

**SDC2 보드 전용이에요.** 먼저 [어떤 기기에 쓰나요](#어떤-기기에-쓰나요)에서 내 기기가 맞는지 확인하세요.

처음 한 번만 아래 방법으로 올리면, 다음 버전부터는 기기가 알아서 설치해요.

### 제조사 펌웨어에서 바꾸기

제조사의 업데이트 화면에 파일 하나를 올리면, 기기가 최신 한글판을 여기에서 받아 스스로 설치해요. 케이블은 필요 없고, 기기에 저장된 집 WiFi도 그대로 이어받아요.

> **제조사 펌웨어로는 되돌리기 어려워요.** 설치하면서 저장 공간의 배치가 바뀌고, 제조사 펌웨어는 따로 받을 수 있는 곳이 없어요. 되돌릴 수 있게 하려면 먼저 기판에 시리얼 어댑터를 연결해서 [백업](https://giovi321.github.io/smalltv-mod/getting-started/flashing/#the-sdc2-board)해 두어야 해요.

1. 기기가 제조사 펌웨어로 집 WiFi(2.4GHz)에 연결되어 있는지 확인하세요.
2. [SDC2-smalltv-ko-installer-1.bin](installer/SDC2-smalltv-ko-installer-1.bin)을 받으세요. 파일 이름은 바꾸지 마세요.
3. 제조사 설정 페이지의 **Firmware Update (OTA)** 화면에서 그 파일을 올리세요.
4. 기기 화면에 **1/3 시험 받기**, **2/3 저장**, **3/3 바꾸기**가 차례로 나와요. 몇 분 걸려요. **2/3부터는 전원을 뽑지 마세요.**
5. 한글판이 켜지면 화면에 설정 페이지의 주소가 나와요. 휴대폰이나 컴퓨터에서 그 주소를 여세요. 주소는 보여 줄 화면을 고를 때까지 계속 나와 있어요.

<p><img src="images/install.png" width="640" alt="1/3 시험 받기: 받은 만큼의 퍼센트와 아직 바뀐 것이 없다는 말. 2/3 저장: 전원을 뽑지 말라는 말. 한글판이 켜졌을 때: 네트워크 이름과 설정 페이지의 주소"></p>

**잘 안 될 때**

- **업로드가 1분쯤 뒤에 Failed로 끝나면**: 제조사 화면을 움직이는 그림(GIF)이 없는 것으로 바꾸고 다시 올려 보세요.
- **화면에 "WiFi가 필요해요"가 나오면**: 휴대폰으로 `SmallTV-Install` WiFi에 연결하고(비밀번호는 기기 화면에 있어요) `http://192.168.4.1`을 열어 집 WiFi를 골라 주세요. WPA3만 쓰는 공유기에는 연결하지 못해요.
- **"설치하지 못했어요"가 나오면**: 30초 뒤에 제조사 화면으로 돌아가요. 1/3에서 멈췄으면 바뀐 것이 없어요. 2/3에서 멈췄으면 기기에 넣어 둔 그림이 지워졌을 수 있어요. 인터넷을 확인하고 3번부터 다시 해 보세요.
- **전원이 끊겼으면**: 다시 켜면 이어서 하거나 제조사 화면이 나와요. 다만 **3/3 바꾸기**가 나온 1초 안쪽에 끊기면 기기가 켜지지 않고, 시리얼 어댑터로만 살릴 수 있어요.

설치 프로그램은 [CAW Clock](https://github.com/caw7777/caw-clock)의 것을 바탕으로 만들었어요. 하는 일과 시험한 내용은 [소스](source/smalltv-ko-installer-1-source.tar.gz)의 README에 있어요.

- 크기: 657,136바이트
- SHA-256: `5e1b30e9354a44fffd44ef995da4a01c08e8f4a76c1277238d1a6b00d43ee41b`

### 영문 smalltv-mod에서 바꾸기

1. 위의 "지금 버전"에서 `.bin` 파일을 받으세요.
2. 기기 설정 페이지의 **System** 탭에 있는 **Manual update (OTA)** 카드에 올리세요. 설정은 그대로 남아요.

### 설치한 다음

1. **날씨** 탭의 **기기 위치**에서 시도와 시군구를 고르고 **날씨 받기**를 켜세요. 특보를 볼 지역과 미세먼지 측정소도 함께 정해져요.
2. **화면** 탭의 **모드**에서 볼 화면을 고르세요. 그 화면에 더 필요한 것(인증키, 정류장, 테마)이 있으면 바로 아래에 나와요. 테마 시계는 **시계** 탭의 **기본 테마 받기**를 한 번 누르면 쓸 수 있어요.
3. **설정 저장**을 누르세요.

영문 smalltv-mod에서 바꿨다면 **시계** 탭에서 시간대를 `Asia/Seoul`, 시계 언어를 **한국어**로 바꾸세요. 새 기기는 처음부터 이렇게 되어 있어요.

## 자동 업데이트

기기는 하루 한 번 이 저장소를 보고, 새 버전이 있으면 새벽 4시쯤 받아서 설치해요. 재시작하고 1~3분쯤 걸려요. 시각을 바꾸거나 끄는 방법, 쓰는 데이터, 안전장치는 [자동 업데이트](guide/update.md)에 있어요.

**1.1.1까지의 버전**은 새 버전을 받다가 메모리가 모자라 멈출 수 있어요. 자꾸 멈추면 위의 "지금 버전"에서 파일을 받아 **수동 업데이트 (OTA)** 카드에 한 번 올려 주세요. 1.2.1부터는 나눠 받고 이어받아요.

## 되돌리기

[firmware 폴더](firmware)에서 앞선 버전을 받아 **수동 업데이트 (OTA)** 카드에 올리세요. 다시 저절로 올라가지 않게 하려면 먼저 자동 업데이트를 끄세요. 영문 원본으로 돌아가려면 [원본의 릴리스](https://github.com/giovi321/smalltv-mod/releases)에서 `smalltv-mod-firmware-c2-sdc2.bin`을 받아 올리면 돼요.

## 라이선스와 출처

아무 보증이 없어요. 설치는 본인의 책임으로 해 주세요.

- 원본 smalltv-mod: giovi321, [WTFPL](https://github.com/giovi321/smalltv-mod/blob/v3.19.1/LICENSE)
- 기기와 보드 사진: Gablspul, ozunisemono-byte. 원본 smalltv-mod 3.19.1(WTFPL)의 안내에 실린 사진이에요
- 한글 글꼴: Neo둥근모(Eunbin Jeong)를 고쳐 만든 것, 숫자 글꼴: Inter. 둘 다 SIL Open Font License 1.1
- 설치 프로그램: CAW Clock의 SDC2 설치 프로그램(Piotr Kochan, CAW Clock contributors, MIT)을 고쳐 만든 것
- 날씨: [Open-Meteo](https://open-meteo.com) (CC BY 4.0), 기상청. 미세먼지: 한국환경공단 에어코리아
- 함께 들어간 라이브러리의 저작권과 라이선스: [LICENSES.txt](LICENSES.txt)
- 소스와 빌드 방법: [source 폴더](source)
