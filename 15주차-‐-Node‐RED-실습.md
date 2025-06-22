# 1. Node-RED의 개요
## (1) Node-RED란?
* IBM사에서 사물인터넷(IoT)를 위해 만든 프로그래밍 도구.
* IoT 기기, API(응용 프로그램 인터페이스), 또는 여러 서비스를 시각적으로 쉽게 연결할 수 있음.
## (2) Node-RED의 특징
* 노드(node)를 기본으로 하고 각 노드를 선으로 연결해서 플로우를 만드는 방식
> 노드: 특정 기능을 수행하는 프로그램 묶음.
* 오픈 소스 방식으로 수 천개의 노드가 등록되어 있어 다양한 일 수행 가능.
* IT 기술과 환경이 발전함에 따라 Node-RED의 새로운 노드도 만들어짐. (노드의 확장성)
* 컨트롤러 구현에 가장 적합한 개발 환경.
### 로우코드(Low-code) 개발 방식
* Node-RED는 로우코드 개발 플랫폼. 코드를 적게 작성하고 응용 시스템을 빠르게 만들 수 있는 개발 환경 제공.
* 소프트웨어 전문가가 아닌 사람도 자신의 전문 지식을 기반으로 응용 시스템 개발에 참여할 수 있게 되었습니다.
### 이벤트 드리븐 작동 방식
* Node-RED는 여러 이벤트가 발생하는 노드 여러개를 나열 가능.
## (3) 작동 환경
* 인터넷 브라우저 이용
* Node-RED는 Node.js 환경에서 작동.
    * Node.js: 크롬의 자바스크립트 런타임 엔진을 브라우저가 아닌 일반적인 컴퓨터에서 작동하도록 한 것.
> Node.js를 먼저 설치한 후 Node-RED를 설치.
* 동적 정보 표현을 위해 자바스크립트 인터프리터 언어 사용.
* 대부분의 OS(Operating Ststem, 운영체제)에서 작동.




# 2. Node-RED 실습
## (1) Node-RED 실행 기초 실습
* Node-RED를 실행해보기
### 실습 과정
1. Node.js 홈페이지 접속하여 Node.js 다운로드(주소: https://nodejs.org/ko)
2. 명령 프롬프트(cmd) 실행
3. 명령 프롬프트에 "npm install -g --unsafe-perm node-red" 입력 후 "node-red" 입력

![image](https://github.com/user-attachments/assets/46846416-89c3-47de-b786-4fc1eadfc00e)

![image](https://github.com/user-attachments/assets/da0bae64-0f23-4b7f-85eb-b8dd695d3971)

4. 명령 프롬프트에서 받은 url 실행

![image](https://github.com/user-attachments/assets/5301cf53-18f1-4058-8d86-7f5ba4bfc5af)

### 실행 결과

![image](https://github.com/user-attachments/assets/61a3b8ad-f27f-4d5c-92d2-8e57502ae673)



## (2) inject 노드 실습
* inject 노드: 주입하다의 의미를 가진 노드. 수동 또는 정기적으로 메시지 객체를 발생시켜 전송.
* Node-RED를 이용한 실습해보기
* inject 노드를 이용해 현재 시간을 출력해보기

### inject 노드 타임스탬프
1. 팔레트에서 inject 노드 드래그(드래그 시 timestamp로 바뀜)한 후 debug 노드 드래그
2. 두 노드를 연결한 후 배포하기 클릭

![image](https://github.com/user-attachments/assets/4f84a065-0948-4d4f-8273-b024d97da4f0)

3. 배포한 후 inject 노드 옆에 버튼을 눌러 실행(이때 debug 노드의 옆에 버튼을 눌러 유효화된 상태여야 함.)

### 실행 결과(1)

![image](https://github.com/user-attachments/assets/95cbc8e1-9226-4563-ac85-c1b6a49aa2ce)


### 문자열 메시지 생성
1. 타임스탬프 노드 더블 클릭
2. 출력 값의 형식을 string으로 변환

![image](https://github.com/user-attachments/assets/d886ddc2-0fa5-4f72-84a8-7d9c4e76b711)

3. 문자열 입력한 후 수정 완료

![image](https://github.com/user-attachments/assets/a38c08fd-8802-4bda-816a-4b4b1a81de2f)

4. 다시 '배포하기' 버튼을 클릭하여 실행 및 결과 확인

### 실행 결과(2)
* 우측 아래에 "안녕하세요"가 출력된 것이 결과

![image](https://github.com/user-attachments/assets/eaeaf074-1ba3-4f63-814a-79bf68b62fe0)


### 메시지 자동 생성 설정
1. 노드 수정에서 반복 항목에서 "지정한 시간간격" 선택 후 수정 완료

![image](https://github.com/user-attachments/assets/2aab9d9a-9c5b-417a-8ab8-8e972a3b6626)

2. 다시 '배포하기' 버튼을 클릭하여 실행 및 결과 확인

### 실행 결과
* 1초 간격으로 결과 값이 나오고 있음

![image](https://github.com/user-attachments/assets/fa49ca88-adfa-4266-8b5d-a81073480b08)



## (2)
















