# 1. IP 주소 (Internet Protocol Address)
## (1) IP 주소란?
* 컴퓨터 네트워크에서 기기(컴퓨터, 스마트폰 등)를 식별하기 위한 고유의 주소
* IP 주소를 통해 인터넷에서 데이터를 올바른 장치로 전송 가능
* IP 주소로 특정 기기 식별 가능
* IP 주소는 숫자로 이루어지고, IPv4와 IPv6 두 가지 형식 존재
* IPv4: 4개의 숫자 그룹, 각각 0부터 255 사이의 숫자
* IPv6: 16진수로 된 8개의 그룹
## (2) IP 주소의 종류
### 공인 IP 주소(Public IP Address)
* 인터넷 서비스 제공업체(ISP)가 부여하는 주소, 전 세계적으로 고유함
* 인터넷 상에서 데이터 주고받기 위해 사용
### 사설 IP 주소(Private IP Address)
* 가정이나 회사 등 특정 네트워크 내부에서 사용하는 주소, 외부 접근 불가

# 2. ESP32 Web Server 실습2
## (1) DHT 온습도센서 제어
* 실시간으로 온도와 습도 측정해서 시리얼 모니터로 출력하기
* DH11 센서 모듈 이용
> 사용한 코드
```
#include <DHT.h>

#define DHTPIN 18

#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
}

void loop() {
  delay(2000);

  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();

  Serial.print("온도: ");
  Serial.print(temperature);
  Serial.print(" °C, 습도: ");
  Serial.print(humidity);
  Serial.println(" %");
}
```
### 실행 결과
![image](https://github.com/user-attachments/assets/8f9f9fa2-b884-46b4-b4be-661036f07a80)

## (2) DHT11 온습도 표시 웹서버(TEXT 모드)
* 방금 측정한 온도와 습도를 웹서버에서 표시하기
* 주의 사항
    * 필요 시 'charset=utf-8' 이용하기
    * 웹 서버에서 글자 깨짐 현상 발생 시 코드 'request->send(200, "text/plain", msg)'를 'request->send(200, "text/plain; charset=utf-8", msg)' 로 바꾸기

> 사용한 코드
```
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

// Wi-Fi 정보 입력
const char* ssid = "네트워크_SSID";
const char* password = "네트워크_비밀번호";

// DHT 센서 설정
#define DHTPIN 18
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

// 웹서버 객체 생성
AsyncWebServer server(80);

// 온도 읽기 함수
String readDHTTemperature() {
  float t = dht.readTemperature();
  if (isnan(t)) {
    Serial.println("온도 읽기 실패");
    return "--";
  } else {
    Serial.print("온도: ");
    Serial.println(t);
    return String(t);
  }
}

// 습도 읽기 함수
String readDHTHumidity() {
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("습도 읽기 실패");
    return "--";
  } else {
    Serial.print("습도: ");
    Serial.println(h);
    return String(h);
  }
}

void setup() {
  Serial.begin(115200);
  dht.begin();

  // Wi-Fi 연결
  Serial.print("Wi-Fi 연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }
  Serial.println("\nWi-Fi 연결됨. IP 주소:");
  Serial.println(WiFi.localIP());

  // 루트 페이지: 텍스트로 온습도 정보 출력
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    String msg = "=== ESP32 온습도 정보 ===\n";
    msg += "온도: " + readDHTTemperature() + " °C\n";
    msg += "습도: " + readDHTHumidity() + " %\n";
    msg += "\n개별 확인: /temperature 또는 /humidity";
    request->send(200, "text/plain; charset=utf-8", msg);
  });

  // 온도 전용 요청 처리
  server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send(200, "text/plain; charset=utf-8", readDHTTemperature());
  });

  // 습도 전용 요청 처리
  server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send(200, "text/plain; charset=utf-8", readDHTHumidity());
  });

  server.begin();
}

void loop() {
  // 비동기 웹서버: loop 비워둠
}
```
### 실행 결과
![image](https://github.com/user-attachments/assets/3b8fa31e-28f3-4f7c-b474-c38a2a570659)

## (3) DHT11 온습도 표시 웹서버(html, CSS 적용)



