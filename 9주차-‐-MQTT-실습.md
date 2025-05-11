# 1. MQTT 개요
## 1-1. MQTT란?
* MQTT: Message Queuing Telemetry Transport. 사물 인터넷(IoT)응용 프로그램과 머신 투 머신(Machine-to-Machine) 통신을 위해 고안된 경량 메시지 통신 프로토콜.
* 발행(Publish) 와 구독(Subscribe) 기반으로 동작
* 낮은 대역폭, 높은 신뢰성, 적은 전력 소비가 필요한 환경에 최적화
* 장치는 메시지를 토픽 에 발행하고, 다른 장치들은 해당 토픽을 구독하여 메시지 수신
* 통신은 브로커(Broker)라는 중개 서버 이용
## 1-2. MQTT의 통신 구조
* 통신 구조: [Publisher] → [Broker] → [Subscriber]
    * Publisher: 특정 토픽에 메시지 발행
    * Broker: 메시지를 수신 후 구독자에게 전달
    * Subscriber: 관심 있는 토픽 구독하고 메시지 수신
## 1-3. MQTT의 특징
1.
2.
3.
4.
5.
6.
7.







## 1-4. MQTT 관련 용어
* Client: MQTT 통신에 참여하는 장치 또는 프로그램
* Broker: 클라이언트 간 메시지 중계 서버
* Publish: 토픽에 메시지를 보내는 행위
* Subscribe: 특정 토픽에 대해 메시지를 받겠다고 등록하는 행위
* Topic: 메시지를 주고받는 가상의 채널 경로
* Payload: 실제로 전송되는 데이터 내용
* QoS(Quality of Service): 메시지 전송의 신뢰성 수준 설정(예: 0 ~ 2 레벨로 설정)