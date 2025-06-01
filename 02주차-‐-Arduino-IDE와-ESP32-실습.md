# 1. Arduino IDE
## 1) IDE란?
1. **IDE** : **Integrated Development Environment**의 약자, 통합 개발 환경이라는 뜻을 가진다. 소프트웨어를 개발하는데 필요한 다양한 도구들을 하나의 인터페이스를 통해 제공하는 소프트웨어이다. 코드 편집기, 컴파일러, 디버거, 빌드 자동화 도구, 버전 관리 도구 등이 포함된다.
2. IDE의 필요성
    * 개발자의 생산성 향상
    * 코드 관리 및 협업 용이
    * 디버깅과 테스트 기능 제공
    * 자동 완성 코드 추천 기능 지원
3. 주요 IDE 
    * Visual Studio Code (VS Code) : 가볍고 확장성이 뛰어난 오픈소스 IDE로, 다양한 프로그래밍 언어와 풍부한 확장 프로그램과 Git을 통합 지원
    * Eclipse : 오랜 역사를 가진 Java 기반의 IDE로, C++, Python 같은 다양한 언어와 플러그인, 확장 기능을 지원
    * PyCharm : Python 개발을 위한 대표적인 IDE로, 강력한 디버깅 및 코드 분석 기능을 제공하고, Jupyter Notebook 통합 지원이 가능
    * Android Studio : Android 앱 개발을 위한 Google 공식 IDE, Kotlin 및 Java 개발을 지원하고 UI(User Interface) 디자인 및 시뮬레이터 기능을 제공
## 2) 아두이노(Arduino) IDE 2.0는 무엇인가?
   1. Arduino 보드를 프로그래밍하기 위한 통합 개발 환경
   2. C와 C++ 기반의 코드 작성과 업로드 기능 지원
   3. 시리얼 모니터 및 디버깅 기능 포함
   4. 다양한 보드 지원 및 라이브러리 활용 가능
   5. 교차개발환경에서도 활용 가능하며, PC에서 코드를 작성 후 아두이노 보드에 업로드하여 실행
***
* 교차 개발 환경(Cross Development Environment) : 개발 환경과 실행 환경이 다른 시스템에서 코드를 작성하고 빌드할 수 있도록 지원하는 개발 환경으로, 일반적으로 임베디드 시스템 개발에서 많이 사용된다. 타겟 시스템에서 직접 개발이 어려울 경우 활용되며, 크로스 컴파일러와 크로스 디버깅 도구를 함께 사용한다.
***
# 2. 아두이노 IDE를 이용한 ESP32 실습
## 1) 실습 전 사전 준비
   1. Arduino IDE 2.0 설치

![스크린샷_16-3-2025_234513_](https://github.com/user-attachments/assets/a482daf5-e828-4b69-ba3b-87d1f1d51eef)

![스크린샷_16-3-2025_234653_](https://github.com/user-attachments/assets/e3db0b7b-6282-4cc6-a1df-3d74c3c42ae1)

   2. ESP32 개발환경 설정을 위해 ESP32 보드 매니저 설정

![화면 캡처 2025-03-16 235051](https://github.com/user-attachments/assets/edc28e54-c55c-4e3b-96dd-988da58d762e)

   3. ESP32 보드 및 포트 선택
       * 보드의 경우 DOIT ESP32 DEVKIT K1를 선택

![화면 캡처 2025-03-16 235449](https://github.com/user-attachments/assets/79d12ba5-457c-4df7-bc70-5d70bd0d8c11)

   4. 시리얼 드라이버(CP210x) 다운로드 (ESP32 보드를 컴퓨터에서 인식시키려면 CP210x USB to UART 드라이버가 필요함)
## 2) Blink 예제
   * Blink 코드 : ESP32 보드의 내장 LED를 깜빡이게 하는 기본적인 코드
   * **실행 방법** : Arduino IDE에서 "파일(File) > 예제(Examples) > 01.Basics > Blink" 선택 후 코드 업로드
## 3) Blink 기본 예제 실습
> 기본적으로 제공된 Blink 예제 코드

    // the setup function runs once when you press reset or power the board
    void setup() {
      // initialize digital pin LED_BUILTIN as an output.
      pinMode(LED_BUILTIN, OUTPUT);
    }

    // the loop function runs over and over again forever
    void loop() {
      digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
      delay(1000);                      // wait for a second
      digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
      delay(1000);                      // wait for a second
    }
> delay(1000)은 1초 동안 지속됨을 의미. 내장 LED가 켜진 상태와 꺼진 상태가 각각 1초씩 유지됨.

https://github.com/user-attachments/assets/43fb039e-164b-49b5-812e-d1df8558f7b0

## 4) Blink 기본 예제 변형 후 추가 실습
1. 점멸 간격 0.5초
> delay(1000)에서 delay(500)으로 변경한 코드
  
    void setup() {
      pinMode(LED_BUILTIN, OUTPUT);
    }

    void loop() {
      digitalWrite(LED_BUILTIN, HIGH);  
      delay(500);                      
      digitalWrite(LED_BUILTIN, LOW);   
      delay(500);                      
    }

https://github.com/user-attachments/assets/7ef2e1f3-4d5e-4ba9-8ab3-62444cd084ff

2. 점멸 간격 2초
> delay(2000)으로 변경한 코드

    void setup() {
      pinMode(LED_BUILTIN, OUTPUT);
    }

    void loop() {
      digitalWrite(LED_BUILTIN, HIGH);  
      delay(2000);                      
      digitalWrite(LED_BUILTIN, LOW);   
      delay(2000);                      
    }

https://github.com/user-attachments/assets/272c7385-7a08-435c-b254-12b38ff1a18d

> delay() 내부에 입력된 값이 커질수록 점멸 속도가 느려지고 작아질수록 점멸 속도가 빨라진다.

3. (보너스) 점멸 간격 0.3초
> delay(300)인 코드

    void setup() {
      pinMode(LED_BUILTIN, OUTPUT);
    }

    void loop() {
      digitalWrite(LED_BUILTIN, HIGH);  
      delay(300);                      
      digitalWrite(LED_BUILTIN, LOW);   
      delay(300);                      
    }

https://github.com/user-attachments/assets/52fcabb8-e10b-44d2-af15-15715d4c3c8c

## 5) 실습 이후 느낀 점
delay()에 입력된 값에 따라 실제 아두이노 보드의 점멸 속도가 변하는 과정을 지켜보는 것이 눈이 부시지만 재밌었다.
다만 실습을 성공할 때까지의 시행착오가 있긴 했다. 학교에서 PC로 실습을 하려했을 때 exit status 101 코드가 계속 떠서 실패했고, 집에 와서 노트북으로 계속 시도했으나 이번에는 exit status 1 이 뜨며 코드 실행에 실패했다. 다행히도 집에있는 데스크탑 PC는 오류 없이 실행되어 실습을 할 수 있었다.

여담으로 깃허브 위키에 동영상 파일을 올리는 데 구글 크롬으로는 영상 재생이 잘 안되고 마이크로소프트 엣지에서는 재생이 문제 없이 되는 것 같다.












