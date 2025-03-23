# 1. ESP32의 GPIO
## ESP32의 GPIO란?
* **GPIO (General Purpose Input Output)** : 다목적 입출력 핀, 디지털 신호를 입력받거나 출력할 수 있다. ESP32는 최대 34개의 GIPO 핀을 제공한다.

* GPIO의 주요 역할
    * 디지털 입력 : 버튼 등의 외부 신호를 읽는다.
    * 디지털 출력 : HIGH(1)이나 LOW(0) 신호를 출력한다.
    * 아날로그 입력(ADC) : 가변 저항 등의 아날로그 센서 값을 읽을 수 있다.
    * 아날로그 출력 : PWM 출력 방식으로 LED의 밝기와 모터 속도를 조절한다.
* ESP32 GPIO 핀 구조
    * 대부분의 핀은 EN, VIN, 3V3, GND 핀과 입력 전용핀(34, 35, 36, 39)을 제외하고 자유롭게 사용 가능하다.
    * 입력 전용 핀 : GPIO 34, 35, 36, 39
    * PWM 출력 핀 : GPIO 0~19, 21, 22, 23, 25, 26, 27, 32, 33
    * DAC 출력 핀 : GPIO 25, 26
    * ADC 입력 핀 : ADC1핀 (GPIO 36~39), ADC2핀 (GPIO 0, 2, 4, 12, 13, 14, 15, 25, 26, 27)
> 단, ADC2 핀은 Wi-Fi 사용 시 제한된다.

![](https://private-user-images.githubusercontent.com/29499419/417438642-2db11a90-1007-470e-b983-d68929317173.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDI3MjU3MzUsIm5iZiI6MTc0MjcyNTQzNSwicGF0aCI6Ii8yOTQ5OTQxOS80MTc0Mzg2NDItMmRiMTFhOTAtMTAwNy00NzBlLWI5ODMtZDY4OTI5MzE3MTczLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMjMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzIzVDEwMjM1NVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWNjNDQzZTliY2E0N2JkMjIzZTg3NmI2ZmUzMGVlOGM4YTFiMzkxYmIxNGM2ODNkNzc2OWEyNWE0ZTExOWMyOWEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.JLV7DxYr7wihFsYnfcSPepxz3Naw38EEnIp1xOMjRS8)