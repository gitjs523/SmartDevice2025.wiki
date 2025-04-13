# 1. ESP32 Wi-Fi 모드
ESP32는 강력한 Wi-Fi 기능을 내장하여 무선 네트워크에 연결하거나 자체적으로 Wi-Fi 네트워크를 생성하여 웹서버 기능을 구현할 수 있다. **STA 모드(Station 모드)와 AP 모드(Access Point 모드)** 두 가지가 있다.
## (1) STA 모드 (Station 모드)
### 개념과 특징
* ESP32가 Wi-Fi 클라이언트(사용자 기기)로 동작함
* 집이나 회사에 기존에 있던 Wi-Fi 공유기에 연결됨
* 연결된 상태에서 인터넷 사용 및 다른 장치들과 네트워크 내 통신 가능
* 로컬 IP 주소를 공유기로부터 할당받음
* 인터넷과 연결된 웹서버 구축 시 주로 사용
* 활용 예: 웹서버, 클라우드 연결
## (2) AP 모드 (Access Point 모드)
### 개념과 특징
* ESP32가 Wi-Fi 공유기 역할을 수행
* 스마트폰, 태블릿 등 ESP32가 아닌 다른 기기가 ESP32에 직접 연결
* 인터넷 없이 작동 가능 (로컬 통신 전용), Wi-Fi 없는 외부 환경에서 ESP32 직접 제어 가능
* SSID 및 비밀번호 사용자가 직접 설정 가능
* 연결된 장치는 ESP32에서 제공하는 웹 페이지 및 서비스에 접근 가능
* 활용 예: 로컬 제어, 오프라인 제어
## (3) STA + AP 동시 모드 (혼합 모드)
* ESP32는 STA + AP 모드 동시 지원이 가능
* 다른 Wi-Fi에 연결되면서도 자체 네트워크를 열 수 있음
* ESP32를 중간 다리 역할로 활용할 때 유용함

# 2. ESP32 웹서버 실습
* 웹서버는 클라이언트(브라우저)의 요청을 받아 웹페이지를 제공하는 역할을 수행
* ESP32는 간단한 웹서버를 구동해 다양한 센서 정보 제공 및 제어가 가능
## (1) 간단한 웹서버 구축 실습
* 실습 전 주의사항
    * 스마트폰의 핫스팟을 이용하여 ESP32를 AP에 연결하고 동시에 같은 스마트폰의 브라우저로 ESP32 웹서버에 접속은 안될 수 있다.
    * 노트북, ESP32를 스마트폰으로 실행한 동일한 핫스팟에 연결한다.
> 사용한 코드
```
#include <WiFi.h>
#include <WebServer.h>

const char* ssid = "YourSSID";
const char* password = "YourPassword";

WiFiServer server(80);

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println(WiFi.localIP());
  server.begin();
}

void loop() {
  WiFiClient client = server.available();
  if (client) {
    client.println("Hello from ESP32!");
    delay(10);
    client.stop();
  }
}
```

![image](https://github.com/user-attachments/assets/0c8f50c9-0d2e-4769-9966-5959f8b0ec40)

![image](https://github.com/user-attachments/assets/ead904a4-d7c7-4d7f-992c-e98d135272f2)

## (2) 내장 LED를 제어하는 웹서버 실습
* 필요 라이브러리: ESPAsyncWebServer (dvarrel 제작)
* HTML 파일에 %STATE%, %BUTTON%을 사용해 LED 상태 실시간 표시
* 상태에 따라 버튼과 텍스트 자동 갱신





