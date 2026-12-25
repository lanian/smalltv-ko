# SmallTV 한글판

SmallTV(ESP8684, SDC2 보드)에 올리는 [smalltv-mod](https://github.com/giovi321/smalltv-mod)의 한글판 펌웨어예요(원본 3.19.1을 바탕으로 했어요). 화면과 설정 페이지가 한국어이고, 새 버전이 나오면 기기가 여기에서 받아 스스로 설치해요.

원본을 만든 분이나 제조사와는 관계없는 비공식 버전이에요.

## 지금 버전

<!-- latest -->
- 버전: **1.1.1**
- 파일: [smalltv-ko-1.1.1-c2-sdc2.bin](firmware/smalltv-ko-1.1.1-c2-sdc2.bin) (1,566,256바이트)
- SHA-256: `16c84173047512be48c1d2ef25a2929cf3adb6e0eb593b949de25fdec37721c7`
- 소스: [smalltv-ko-1.1.1-source.tar.gz](source/smalltv-ko-1.1.1-source.tar.gz)
<!-- /latest -->

바뀐 점은 [버전 기록](VERSIONS.md)에 있어요.

## 들어 있는 것

- 한글 화면과 한국어 설정 페이지, 테마 시계와 한국어 날짜, 음력
- 날씨, 비와 눈 예고(언제, 얼마나), 어제와 기온 비교, 해 뜨고 지는 시각, 기상청 특보, 미세먼지
- 버스 도착 정보: 광주, 화순, 그 밖에 국토교통부(TAGO)에 있는 도시
- 사진 액자
- Home Assistant(MQTT), WireGuard, 휴대폰 핫스팟으로 쓰기

기상청, 에어코리아와 버스(화순 제외)는 [공공데이터포털](https://www.data.go.kr)에서 받은 본인의 인증키가 있어야 나와요.

## 설치하기

**SDC2 보드 전용이에요.** 겉모습이 같아도 안에 든 보드가 다른 제품이 있고, 다른 보드에 올리면 화면이 켜지지 않을 수 있어요. 제조사 설정 페이지의 업데이트 화면이 `SDC2`로 시작하는 파일만 받는다고 하면 이 보드예요. 자세한 구별법은 [원본의 안내](https://giovi321.github.io/smalltv-mod/getting-started/hardware/)에 있어요.

처음 한 번만 아래 방법으로 올리면, 다음 버전부터는 기기가 알아서 설치해요.

### 제조사 펌웨어에서 바꾸기

제조사의 업데이트 화면은 이 파일을 바로 받지 못해요. 그래서 같은 보드에서 도는 다른 공개 펌웨어(가상화폐 시세 시계)인 [CAW Clock](https://github.com/caw7777/caw-clock)의 설치 프로그램을 한 번 거쳐요. 케이블은 필요 없어요.

> **제조사 펌웨어로는 되돌리기 어려워요.** 3번에서 저장 공간의 배치가 바뀌고, 제조사 펌웨어는 따로 받을 수 있는 곳이 없어요. 되돌릴 수 있게 하려면 먼저 기판에 시리얼 어댑터를 연결해서 백업해 두어야 해요.

1. 기기가 제조사 펌웨어로 집 WiFi(2.4GHz)에 연결되어 있는지 확인하세요. 설치 프로그램이 인터넷에서 파일을 받아요.
2. [CAW Clock의 최신 릴리스](https://github.com/caw7777/caw-clock/releases/latest)에서 `SDC2-CAW-Clock-Installer-<버전>.bin`을 받으세요. 파일 이름은 바꾸지 마세요.
3. 제조사 설정 페이지의 **Firmware Update (OTA)** 화면에서 그 파일을 올리세요. 화면에 진행 상태가 나오고 몇 분 걸려요. **INSTALLING**이 보이는 동안에는 전원을 빼지 마세요.
4. CAW Clock이 켜지면 화면에 나오는 주소를 여세요. **System** 탭의 **Install a file**에서, 위의 "지금 버전"에서 받은 한글판 `.bin` 파일을 올리세요.
5. 기기가 재시작하고 화면에 **설정 모드**가 나와요. 휴대폰으로 `SmallTV-Setup` WiFi에 연결하고 `http://192.168.4.1`을 여세요.
6. **WiFi** 탭에서 **네트워크 찾기**로 집 WiFi를 고르고 비밀번호를 넣은 뒤 **저장하고 연결 (재시작)** 버튼을 누르세요.

3번에서 1분쯤 뒤에 **Failed**가 나오면, 제조사 화면을 움직이는 그림(GIF)이 없는 것으로 바꾸고 다시 올려 보세요.

이 순서는 [원본의 설치 안내](https://giovi321.github.io/smalltv-mod/getting-started/flashing/#the-sdc2-board)와 [CAW Clock의 설치 안내](https://github.com/caw7777/caw-clock/blob/main/INSTALL.md#d-from-the-factory-firmware-sdc2)를 따른 것이에요. 시리얼로 백업하고 설치하는 방법도 원본의 안내에 있어요.

### 영문 smalltv-mod에서 바꾸기

1. 위의 "지금 버전"에서 `.bin` 파일을 받으세요.
2. 기기 설정 페이지의 **System** 탭에 있는 **Manual update (OTA)** 카드에 올리세요. 설정은 그대로 남아요.

### 설치한 다음

처음 쓰는 기기는 **날씨** 탭의 특보를 볼 지역과 미세먼지 측정소가 광주 동구로 되어 있어요. 사는 곳으로 바꾸세요.

## 자동 업데이트

기기는 하루 한 번 이 저장소를 보고, 새 버전이 있으면 새벽 4시쯤 받아서 설치해요. 재시작하고 1~3분쯤 걸려요.

켜 둔 기능이 메모리를 많이 써서 도중에 확인할 수 없는 기기는, 새벽 4시쯤 하루 한 번 재시작해서 확인해요. 새 버전이 없으면 1분 안팎에 원래 화면으로 돌아와요.

- **바꾸거나 끄기**: 설정 페이지의 **시스템** 탭 **GitHub에서 업데이트**에서 시각을 바꾸거나, 알림만 받거나, 끌 수 있어요.
- **데이터**: 확인에 하루 10~20KB, 설치할 때 1.5MB쯤 써요.
- **안전장치**: 받은 파일이 여기에 적힌 SHA-256과 다르면 설치하지 않아요. 새 버전이 계속 멈추면 전 버전으로 되돌아가요.
- **이 저장소로 보내는 것**: 없어요. 파일을 받을 때 GitHub에 기기의 인터넷 주소와 펌웨어 이름(`smalltv-mod`)이 보일 뿐이에요.

## 되돌리기

[firmware 폴더](firmware)에서 앞선 버전을 받아 **수동 업데이트 (OTA)** 카드에 올리세요. 다시 저절로 올라가지 않게 하려면 먼저 자동 업데이트를 끄세요. 영문 원본으로 돌아가려면 [원본의 릴리스](https://github.com/giovi321/smalltv-mod/releases)에서 `smalltv-mod-firmware-c2-sdc2.bin`을 받아 올리면 돼요.

## 라이선스와 출처

아무 보증이 없어요. 설치는 본인의 책임으로 해 주세요.

- 원본 smalltv-mod: giovi321, [WTFPL](https://github.com/giovi321/smalltv-mod/blob/main/LICENSE)
- 한글 글꼴: Neo둥근모(Eunbin Jeong)를 고쳐 만든 것, 숫자 글꼴: Inter. 둘 다 SIL Open Font License 1.1
- 날씨: [Open-Meteo](https://open-meteo.com) (CC BY 4.0), 기상청. 미세먼지: 한국환경공단 에어코리아
- 함께 들어간 라이브러리의 저작권과 라이선스: [LICENSES.txt](LICENSES.txt)
- 소스와 빌드 방법: [source 폴더](source)
