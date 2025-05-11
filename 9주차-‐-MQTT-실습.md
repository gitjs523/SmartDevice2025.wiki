# 1. MQTT 개요
## (1) MQTT란?
* MQTT: Message Queuing Telemetry Transport. 사물 인터넷(IoT)응용 프로그램과 머신 투 머신(Machine-to-Machine) 통신을 위해 고안된 경량 메시지 통신 프로토콜.
* 발행(Publish) 와 구독(Subscribe) 기반으로 동작
* 낮은 대역폭, 높은 신뢰성, 적은 전력 소비가 필요한 환경에 최적화
* 장치는 메시지를 토픽 에 발행하고, 다른 장치들은 해당 토픽을 구독하여 메시지 수신
* 통신은 브로커(Broker)라는 중개 서버 이용
* 사용 예시:
    * 스마트 홈(조명, 온도 제어)
    * 차량 상태 모니터링
    * 웨어러블 기기
## (2) MQTT의 통신 구조
* 통신 구조: [Publisher] → [Broker] → [Subscriber]
    * Publisher: 특정 토픽에 메시지 발행
    * Broker: 메시지를 수신 후 구독자에게 전달
    * Subscriber: 관심 있는 토픽 구독하고 메시지 수신
## (3) MQTT의 특징
1. 경량 프로토콜: 최소한의 네트워크 트래픽
2. 항상 연결 상태 유지: 장기 연결 기반 통신 지원
3. 빠른 반응성: 실시간 데이터 전달 가능
4. 저전력 소모: 배터리 기반 기기에 적합
5. QoS(Quality of Service) 제공: 신뢰성 있는 데이터 전송 설정 가능
6. 확장성: 수백만 개의 디바이스에 연결 가능
## (4) MQTT 관련 용어
* Client: MQTT 통신에 참여하는 장치 또는 프로그램
* Broker: 클라이언트 간 메시지 중계 서버
* Publish: 토픽에 메시지를 보내는 행위
* Subscribe: 특정 토픽에 대해 메시지를 받겠다고 등록하는 행위
* Topic: 메시지를 주고받는 가상의 채널 경로
* Payload: 실제로 전송되는 데이터 내용
* QoS(Quality of Service): 메시지 전송의 신뢰성 수준 설정(예: 0 ~ 2 레벨로 설정)

# 2. MQTT 실습
## (1) 초음파 센서를 이용한 거리 측정
* ESP32, ESP32 확장 쉴드, 초음파 센서 필요
* 실습 목표: 1초 간격으로 물체와 초음파 센서 사이의 거리를 출력
> 사용한 코드

```
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}
```
* 손을 초음파 센서에 가까이 위치해보며 거리 측정
### 실행 결과


https://github.com/user-attachments/assets/45a6d9d2-1635-478b-9d44-3ee6810ec7f2

![image](https://github.com/user-attachments/assets/9cb17866-aa23-4818-a513-3e6fa9d6432f)



## (2) 초음파 센서 데이터 MQTT로 Publish



