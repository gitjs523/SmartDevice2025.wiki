# 1. PWM
## (1) PWM이란?
* PWM(Pulse Width Modulation)
    * 펄스 폭 변조라는 의미
    * 디지털 신호를 일정한 비율로 조절하여 아날로그 출력처럼 동작시키는 기법
    * ESP32는 16채널의 PWM 출력 지원, 주로 LED 밝기 조절, 모터 속도 제어, 오디오 신호 생성 등에 사용
## (2) PWM의 특징
* LEDC(Low Energy Digital Controller) 모듈 사용
* 최대 16채널 지원
* 분해능 조정 가능 (1 ~ 16 비트 가능, 기본 8비트 사용, 256 단계 조절 가능)
* 주파수 범위: 1Hz ~ 40MHz
* 모든 GPIO 핀에서 PWM 출력 가능 (GPIO 34 ~ 29 핀은 입력 전용)
* PWM 신호는 일정한 주기로 ON/OFF를 반복하는 디지털 신호, 듀티 사이클에 따라 평균 출력 전압이 결정됨
* 듀티 사이클(Duty Cycle): ON 상태의 비율
    1. 0%: 항상 꺼짐 (출력 0%)
    2. 50%: ON/OFF 동일 (출력 평균값 50%)
    3. 100%: 항상 켜짐 (출력 최대)

![](https://private-user-images.githubusercontent.com/29499419/426831591-88f5f08d-e1f8-44b2-b0eb-360571f7d76a.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDMzMzYyNDksIm5iZiI6MTc0MzMzNTk0OSwicGF0aCI6Ii8yOTQ5OTQxOS80MjY4MzE1OTEtODhmNWYwOGQtZTFmOC00NGIyLWIwZWItMzYwNTcxZjdkNzZhLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMzAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzMwVDExNTkwOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTY5Yzg5YjY2MjBiNWNlYTRmMzA5MjcwMzBhNzU5YzFlMjQ4M2NmMzIyZjhjZGI5NzExMTExYmIwMWEwNzUxM2UmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.6LKn7tf9rB6Mea-EcLI-GqqMM_AaxXPy0s-NgFjQ0uE)

![](https://private-user-images.githubusercontent.com/29499419/426831607-cdbcd5db-a548-444c-8adf-af87d34459b2.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDMzMzYyNDksIm5iZiI6MTc0MzMzNTk0OSwicGF0aCI6Ii8yOTQ5OTQxOS80MjY4MzE2MDctY2RiY2Q1ZGItYTU0OC00NDRjLThhZGYtYWY4N2QzNDQ1OWIyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMzAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzMwVDExNTkwOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTQ4ZmZmYmIxMmM1NTUxMjNkZTM2N2MyZjVhNGRlZWFjZjM2ZGQwOGJhZTk0M2E3OTEzZmZhZmFmMDUzMTJiODEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.fBx3LDnWh8R7htwvHTSoI4_O34Fj4Yxhu9S57LsTVhY)

![](https://private-user-images.githubusercontent.com/29499419/426831698-1091a332-ca6b-4e61-861f-285098b998aa.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDMzMzYyNDksIm5iZiI6MTc0MzMzNTk0OSwicGF0aCI6Ii8yOTQ5OTQxOS80MjY4MzE2OTgtMTA5MWEzMzItY2E2Yi00ZTYxLTg2MWYtMjg1MDk4Yjk5OGFhLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMzAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzMwVDExNTkwOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWI5NmE2YWUzYzc2N2QxZGIxOWVkOTJmOGY0Yjk5NTBiOTc4MGFlMzg1ODk1NzE5OTU4NmExYzU0NGFiNWMwZDMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.iQcEBPWeR6u_a0pcwLflPxUQIFiRHM0_CgAhBeyUexY)
# 2. ADC
## (2) ADC란?
* ADC(Analog-to-Digital Converter): 아날로그-디지털 변환기
* 아날로그 신호(전압)을 디지털 값으로 변환하는 장치
* ESP32는 최대 18개의 ADC 입력 채널 제공
* 센서 데이터 측정, 신호 처리, 전압 감지 등 사용
## (3) ADC의 특징
* ADC1: 8개 채널 (GPIO 32-GPIO 39 핀)
* ADC2: 10개 채널 (GPIO 0, 2, 4, 12, 13, 14, 15, 25, 26, 27 핀)
* 분해능(Resolution): 기본 12비트(0~4095 값 출력, 설정 가능)
* 입력 전압 범위: 기본 0 ~ 3.3V (조정 가능)
* 노이즈 영향이 크므로(아날로그의 특징) 평균값 필터링 필요
* ADC1 채널은 Wi-Fi 동작과 무관하게 사용 가능
* ADC2 채널은 Wi-Fi 사용 시 충돌 발생 가능
* GPIO 34~ 39는 입력 전용







