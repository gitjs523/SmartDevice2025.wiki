# 1. NTP(Network Time Protocol) 개요
## (1) NTP란?
* NTP는 컴퓨터 시스템이 인터넷을 통해 정확한 시간을 동기화할 수 있도록 도와주는 통신 프로토콜
* 국제 표준 시간(UTC)을 기준으로 여러 장치들이 동일한 시각을 유지하도록 함
## (2) NTP의 작동 원리
1. ESP32와 같은 디바이스가 인터넷상의 NTP 서버에 현재 시간 요청
2. 서버는 응답으로 정확한 UTC 시간 전송
3. ESP32가 수신하여 내부 시간 보정
## (3) NTP 사용 조건 및 주의사항
* 인터넷 연결 필요
* 처음 부팅 후 NTP 응답 대기 시간이 몇 초 걸릴 수 있음
* 타임존 처리는 코드 상에서 별도의 로직 필요 (한국 시간은 UTC+9)

# 2. OLED 디스플레이와 I2C 인터페이스
## (1) OLED(Organic Light Emitting Diode) 디스플레이란?
* OLED는 전류가 흐를 때 자체적으로 빛을 내는 유기 발광 다이오드
* OLED의 장점
    * 백라이트가 필요하지 않아 더 얇음
    * 전력 소모가 적음
    * 밝고 선명한 화질 구현
## (2) OLED의 특징
* 크기: 일반적으로 0.96인치, 1.3인치, 1.5인치 등이 널리 사용
* 해상도: 128 X 64, 128 X 32 해상도가 대표적
* 색상: 단색(흰색, 파랑 등) 또는 컬러 OLED가 있음
> 단색: 한 가지 빛깔
## (3) I2C(Inter-Integrated Circuit) 인터페이스란?
* I2C는 마이크로컨트롤러(ESP32 등)와 주변 장치(OLED, 센서 등)를 연결하는 직렬 통신 프로토콜
* 한 개의 마스터(ESP32)가 여러 개의 슬레이브(OLED)를 2개의 라인(SDA, SCL)으로 제어
    * SDA (Serial Data): 데이터 전송 라인
    * SCL (Serial Clock): 클럭 신호 라인
    * 통신 속도: 표준 모드(100kHz), 패스트 모드(400kHz) 등
## (4) 통신 원리
1. ESP32는 SDA/SCL 라인을 통해 OLED에 명령과 데이터 전송
2. OLED는 받은 데이터를 디스플레이에 출력
3. I2C 주소(기본값 0x3C)로 슬레이브 식별

# 3. NTP 서버를 활용한 ESP32 OLED 디스플레이 실습
* 프로젝트 실습 개요: ESP32를 사용하여 NTP(Network Time Protocol) 서버에서 시간을 가져오고, OLED 디스플레이에 현재 시간을 표시하는 디지털 시계를 제작한다.
## (1) OLED 디스플레이 설정 및 글자 출력 실습
* 입력된 글자를 OLED 디스플레이로 출력하기
* 필요한 라이브러리: Adafruit SSD1306 라이브러리, Adafruit GFX 라이브러리
* 제공 받은 코드를 이용하여 OLED 디스플레이를 초기화
> 사용한 코드
```
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Hello, World!");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("Hello, World");

  display.display();
  delay(2000);
}

```
### 실행 결과
* 제공 받은 코드로 실행한 결과

![KakaoTalk_20250601_220125078](https://github.com/user-attachments/assets/71bc67a9-945b-455b-9dcc-d1579326ca9b)

## (2) NTP 서버 연결하여 시간 출력 실습
* NTP 서버에 연결하여 한국의 현재 시간을 받아 OLED 디스플레이로 출력하기
> 사용한 코드
```
#include <WiFi.h>  // WiFi 통신을 위한 라이브러리
#include <time.h>  // 시간과 관련된 함수를 위한 라이브러리

#include <Adafruit_GFX.h>      // 디스플레이를 위한 그래픽 라이브러리
#include <Adafruit_SSD1306.h>  // SSD1306 OLED 디스플레이를 위한 라이브러리
// SSD1306 디스플레이 객체 초기화
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);

const char* ssid = "your_wifi_ssid";          // 여기에 사용하는 WiFi 네트워크 이름 (SSID)을 입력하세요
const char* password = "your_wifi_password";  // 여기에 사용하는 WiFi 네트워크 비밀번호를 입력하세요

int GMTOffset = 60 * 60 * 9;  // 시간 오프셋 설정, 한국은 UTC/GMT +9입니다.
int daylightOffset = 0;       // 국가에서 서머타임을 사용하는 경우 오프셋 값을 설정하세요.

const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };  // 요일 이름 배열

void setup() {
  Serial.begin(115200);  // 디버깅을 위한 시리얼 통신 시작

  // SSD1306 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("SSD1306 초기화 실패"));
    while (1)
      ;  // 디스플레이 초기화에 실패하면 프로그램 실행 중지
  }

  delay(2000);                  // 2초 동안 대기
  display.clearDisplay();       // 디스플레이 지우기
  display.setTextSize(1);       // 텍스트 크기를 1로 설정
  display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
  display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

  WiFi.begin(ssid, password);  // 제공된 SSID와 비밀번호를 사용하여 WiFi 네트워크에 연결
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println("Connected to Wi-Fi!");
  // 시간 설정을 위한 NTP 서버 설정
  configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
}


void loop() {

  // 현재 시간 가져오기
  time_t rawtime = time(nullptr);
  struct tm* timeinfo = localtime(&rawtime);

  // 시리얼 모니터에 날짜 출력
  Serial.print(timeinfo->tm_mday);
  Serial.print("/");
  Serial.print(timeinfo->tm_mon + 1);
  Serial.print("/");
  Serial.print(timeinfo->tm_year + 1900);

  Serial.print(" ");

  // 시리얼 모니터에 시간 출력
  Serial.print("Time: ");
  Serial.print(timeinfo->tm_hour);
  Serial.print(":");
  Serial.print(timeinfo->tm_min);
  Serial.print(":");
  Serial.println(timeinfo->tm_sec);

  // OLED 디스플레이 초기화
  display.clearDisplay();
  display.setTextSize(3);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);

  // 시간 출력
  if (timeinfo->tm_hour < 10)
    display.print("0");
  display.print(timeinfo->tm_hour);

  display.print(":");

  if (timeinfo->tm_min < 10)
    display.print("0");
  display.print(timeinfo->tm_min);

  display.print(":");

  // 초 출력
  display.setTextSize(2);
  display.setCursor(102, 5);

  if (timeinfo->tm_sec < 10)
    display.print("0");
  display.print(timeinfo->tm_sec);

  // 날짜 출력
  display.setTextSize(1);
  display.setCursor(0, 25);
  display.print(timeinfo->tm_mday);
  display.print("/");
  display.print(timeinfo->tm_mon + 1);
  display.print("/");
  display.print(timeinfo->tm_year + 1900);

  display.print(" ");
  display.print(weekDays[timeinfo->tm_wday]);

  // 디스플레이에 표시
  display.display();

  delay(1000);
}
```
### 실행 결과
* 현재 한국 시간을 정확히 출력하는 시계가 만들어졌다.

![KakaoTalk_20250601_224957757](https://github.com/user-attachments/assets/e698bfd1-b70f-4988-8518-0c914f12bc2b)








