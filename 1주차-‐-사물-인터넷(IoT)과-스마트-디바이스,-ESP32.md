# 1. 사물인터넷(IoT)
## (1) 사물인터넷이란?
* '사물'과 '인터넷'이 합쳐진 단어로, 사물에 센서와 통신 기능을 내장하여 인터넷에 연결해 데이터를 주고받을 수 있는 기술
* **Internet of Things**의 약자인 **IoT**라고도 불림
## (2) 사물인터넷의 구조와 동작 원리
**사물인터넷의 구성**
 1. 센서와 액츄에이터
     * 다양한 환경 변화를 통해 데이터 수집. 데이터가 클라우드에 도달 시 작업 수행
 2. 네트워크 연결
     * 네트워크에 연결해 데이터 통신
 3. 데이터 처리 및 분석
     * 데이터가 클라우드에 넘어가면 소프트웨어가 처리
 4. 사용자 인터페이스(User Interface)
     * 새롭게 가공된 데이터를 문자 메세지나 알림 등을 통해 전달, 시각화 및 제어
***
![](https://private-user-images.githubusercontent.com/29499419/413509185-3257a6ee-1e1f-4336-b7f4-d51fbac0be11.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDIxMTUwMDQsIm5iZiI6MTc0MjExNDcwNCwicGF0aCI6Ii8yOTQ5OTQxOS80MTM1MDkxODUtMzI1N2E2ZWUtMWUxZi00MzM2LWI3ZjQtZDUxZmJhYzBiZTExLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzE2VDA4NDUwNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWJjNDM0NDUxM2UzMzU0YTI1NTIwZjk5ZjAxZjYwMzliNDBkYjgxNWM2NjM5MTlhODU4YWQ2MWUxMDI2OTRlMGUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.njM0QI82hDKKPJUGE_uqhk1OJmVsAaBFZjChdWoemZA)
***
**사물인터넷의 동작 원리**
 1. 데이터 수집
     * 기기에 내장된 센서로 주변 환경 데이터를 측정 및 수집
 2. 데이터 전송
     * 수집된 데이터를 기기에 내장된 통신 기능을 통해 네트워크에 연결하여 데이터 전달
 3. 데이터 처리
     * 클라우드에 도달한 데이터를 분석하고 저장
 4. 데이터 분석 결과 활용
     * 분석된 데이터를 기반으로 사용자 인터페이스에 결과 전달
## (2) 사물인터넷의 예시
 1. 스마트 홈: TV, 냉장고, 도어락
 2. 스마트 시티: 신호등, 주차장, 응급 지원
 3. 헬스케어: 스마트 워치, 헬스 모니터링
 4. 스마트 팩토리: 자동화 공장, 실시간 모니터링, 통합 제조 시스템
 5. 스마트 팜: 토양 수분 및 화학 성분 센서, 자동 수분 및 비료 공급 시스템
# 2. 스마트디바이스(Smart Device)
## (1) 스마트디바이스란?
* 사물인터넷 IoT의 구성 요소 중 하나
* 네트워크에 연결이 가능하고 센서, 프로세서, 엑츄에이터가 내장되어 데이터 수집 및 제어를 수행하는 디바이스
* 실시간으로 데이터 처리
* 사용자에게 자동화 기능을 제공하여 편의성 향상
* 예시: 스마트폰, 스마트 워치, 로봇 청소기
## (2) 스마트디바이스의 역할
1. 데이터 수집
    * 내장된 센서를 통해 환경 정보 측정
2. 데이터 처리
    * 측정된 데이터를 내장된 마이크로프로세서를 통해 기본적인 처리 과정 수행
3. 제어
    * 데이터 처리 결과에 기반하여 액츄에이터를 통해 물리적 동작 수행
4. 통신
    * 내장된 통신 장비로 네트워크에 연결하여 데이터 송수신
> IoT 시스템의 기초를 형성
## (3) 스마트디바이스의 구성 요소
1. **센서**
    * 환경 정보를 감지하고 측정하는 장치
    * 온도, 습도, 조도, 거리 등을 측정
2. **마이크로프로세서**
    * 측정된 데이터의 처리와 제어를 담당하는 장치
    * 준비된 프로그램 코드 실행하고 센서와 액츄에이터를 제어
    * 스마트디바이스의 두뇌 역할
3. **통신 모듈**
    * 네트워크에 연결하여 데이터를 송수신하는 장치
    * 주요 통신 방식: Wi-Fi, Bluetooth, Zigbee, LoRa
    * 스마트디바이스를 다른 기기나 클라우드와 연결
4. **액츄에이터(Actuator)**
    * 얻은 데이터를 기반으로 물리적 동작을 수행하는 장치
    * 전동 모터, LED, 스피커, 제어기, 감속기 등의 동작 수행
## (4) 사물 인터넷과 스마트디바이스의 장단점
* **장점**
    * 실시간으로 데이터 처리
    * 사용자의 편의성 향상
    * 작업의 자동화와 효율성 증대
* **단점**
    * 시스템의 보안 문제에 취약
    * 네트워크에 대한 의존성 증가
    * 시스템 구축을 위한 높은 초기 비용
# 3. ESP32
## (1) ESP란?
* ESP8266으로 유명한 Espressif Systems에서 개발한 저전력, 고성능 마이크로컨트롤러(SoC) 제품군으로 IoT 프로젝트에 적합
* Wi-Fi 및 Bluetooth 지원
* 듀얼 코어 프로세서
* 다양한 GPIO를 지원

***

![](https://private-user-images.githubusercontent.com/29499419/417000852-97d1bc6b-666d-454d-abe2-1204afcd2d72.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDIxMTUxNTUsIm5iZiI6MTc0MjExNDg1NSwicGF0aCI6Ii8yOTQ5OTQxOS80MTcwMDA4NTItOTdkMWJjNmItNjY2ZC00NTRkLWFiZTItMTIwNGFmY2QyZDcyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzE2VDA4NDczNVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTMwN2RlYjM3ZDFhN2I3OTZmZjYyYTNiNmFlNGY5YzdhMjVhMWZjZTRlZWI2NTdhYTM5NTFmYjM0NzViODNkNzAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.oe1t4qo-fAAw7AQAH9vTcc2G3LZu3NIpnwv71EkB9jA)

***

## (2) ESP32의 구성
* GPIO 핀 (디지털, 아날로그 지원)
* Wi-Fi와 Bluetooth 모듈
* USB-UART 인터페이스(CP2102)
* 전압 조절기(3.3V)
## (3) ESP32의 개발 도구
* 개발 환경(IDE)
    * Arduino IDE
    * ESP-IDF(Espressif 공식 개발 환경)
    * MicroPython (Python 개발 가능)
    * PlatformIO (VS Code 확장 기능)
## (4) ESP32로 실행할 수 있는 프로젝트
1. 스마트홈 자동화
    * 온습도 센서 기반 자동 제어
    * IoT 조명 시스템
2. 실시간 데이터 모니터링
    * 클라우드 연동 센서 데이터 수집
    * 웹 대시보드 활용
3. 스마트 농업
    * 토양 센서 기반 자동 급수 시스템

    








