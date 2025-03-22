# IDE

## 1. IDE란?
IDE(통합 개발 환경, Integrated Development Environment)는 소프트웨어 개발을 효율적으로 할 수 있도록 다양한 도구를 통합한 프로그램이다.

![IDE 개요](https://ctf-cci-com.imgix.net/6xveqlnVeoYOOYv6uNFgxp/217367d036f52cae5e5caea2f015adef/ide-overview.ong.png?ixlib=rb-3.2.1&w=2000&auto=format&fit=max&q=60)

### IDE의 주요 기능
- **코드 편집기 (Code Editor)**: 코드 작성 및 자동 완성, 구문 강조 기능 제공
- **디버거 (Debugger)**: 코드 실행 중 버그를 찾고 수정할 수 있도록 지원
- **컴파일러/인터프리터 (Compiler/Interpreter)**: 소스 코드를 실행 가능한 형태로 변환
- **빌드 자동화 (Build Automation)**: 코드 빌드를 자동화하여 개발 시간을 단축
- **버전 관리 통합 (Version Control Integration)**: Git과 같은 버전 관리 시스템과 연동 가능

## 2. 대표적인 IDE 종류

### 1) 범용 IDE
- **Visual Studio Code (VS Code)**: 가볍고 확장성이 뛰어난 무료 IDE
- **JetBrains IntelliJ IDEA**: Java 개발에 최적화된 강력한 기능 제공
- **Eclipse**: Java 및 여러 언어를 지원하는 오픈소스 IDE
- **NetBeans**: Java, PHP, HTML5 등 다양한 언어 지원

### 2) 특정 언어에 특화된 IDE
- **PyCharm**: Python 개발에 특화된 IDE
- **Android Studio**: 안드로이드 앱 개발을 위한 공식 IDE
- **Xcode**: macOS 및 iOS 앱 개발을 위한 애플의 공식 IDE
- **Arduino IDE**: 아두이노 개발을 위한 간단한 IDE

## 3. IDE 사용의 장점
- **생산성 향상**: 코드 자동 완성, 디버깅 도구, 코드 분석 기능 제공
- **버그 감소**: 정적 분석 및 실시간 오류 감지를 통해 코드 품질 향상
- **편리한 환경 제공**: Git 연동, 패키지 관리, 플러그인 확장 기능 지원
- **초보자 친화적**: 기본적인 코드 템플릿 제공 및 GUI 기반의 설정 지원

## 4. IDE vs 텍스트 편집기

| 비교 항목    | IDE       | 텍스트 편집기         |
| -------- | --------- | --------------- |
| 코드 자동 완성 | O         | 일부 지원 (플러그인 필요) |
| 디버깅 기능   | O         | X               |
| 빌드 및 실행  | O         | X               |
| 버전 관리 연동 | O         | 일부 지원           |
| 속도 및 가벼움 | 상대적으로 무거움 | 가벼움             |

---

# 아두이노

## 1. 아두이노란?
아두이노(Arduino)는 오픈소스 하드웨어 및 소프트웨어 플랫폼으로, 전자 회로를 쉽게 개발하고 프로그래밍할 수 있도록 설계된 마이크로컨트롤러 보드이다.

![아두이노](https://images.squarespace-cdn.com/content/v1/5f4fc1d00dea6b17b03f63ad/1613610070709-1IF1A6I1W246K9U3NB1P/Screen+Shot+2021-02-17+at+18.00.37.png)

### 아두이노의 특징
- **오픈소스 하드웨어**: 누구나 설계를 참고하고 수정 가능
- **쉬운 프로그래밍**: C/C++ 기반의 간단한 코드 작성
- **다양한 센서 및 모듈 지원**: LED, 모터, 온도 센서 등 연결 가능
- **확장 가능성**: 여러 보드 및 추가 모듈(쉴드) 활용 가능

## 2. 주요 아두이노 보드 종류
- **Arduino Uno**: 가장 많이 사용되는 보드, 초보자에게 적합
- **Arduino Mega**: 더 많은 핀과 메모리를 제공, 대형 프로젝트에 적합
- **Arduino Nano**: 소형 프로젝트에 적합한 크기
- **Arduino Due**: 고성능 32비트 프로세서를 탑재한 보드

## 3. 아두이노 개발 환경

### 1) **Arduino IDE**
아두이노 개발을 위한 공식적인 IDE로, 간단한 인터페이스와 기본적인 코드 템플릿을 제공한다.

### 2) **기타 개발 도구**
- **PlatformIO**: VS Code와 연동 가능, 확장된 기능 제공
- **Ardublock**: 블록 코딩을 이용한 프로그래밍 지원

## 4. 아두이노의 활용 분야
- **스마트 홈**: 자동 조명, 온도 조절 시스템 등
- **IoT(사물인터넷) 프로젝트**: 센서를 이용한 데이터 수집 및 모니터링
- **로봇 공학**: 로봇 제작 및 제어
- **예술 및 미디어**: 인터랙티브 아트, 사운드 반응형 프로젝트

---

# 실습 기록: Arduino IDE 2.0 설치 및 ESP32 개발환경 설정

## 1. 강의 개요
- **주제**: Arduino IDE 2.0 설치 및 ESP32 개발환경 설정
- **목표**: Arduino IDE 설치, ESP32 보드 설정 및 기본 프로그램(Blink) 업로드
- **준비물**: 컴퓨터, ESP32 보드, USB 케이블

## 2. 실습 과정

1. **Arduino IDE 2.0 다운로드 및 설치**
   - [Arduino 공식 사이트에서 다운로드](https://www.arduino.cc/en/software) 후 설치 진행
   - 기본 설정으로 설치

![image](https://github.com/user-attachments/assets/d8610870-90b2-4091-a91b-3ba33857f20d)

2. **ESP32 보드 설정**
   - 아두이노 실행 후 **File > Preferences**  
   - 추가 보드 관리자 URL 추가  
     ```
     https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
     ```
![image](https://github.com/user-attachments/assets/1c1bcaff-226d-4f98-a1c7-1021ee02ef6a)

   - 보드 매니저에서 'esp32 by Espressif Systems' 설치  

![image](https://github.com/user-attachments/assets/4f28cffb-8db8-4971-933e-95b353a57fa3)

   - **상단 툴바에서 "보드 선택" 클릭**
   - **"DOIT ESP32 DEVKIT V1"** 선택 (기본 ESP32 개발보드)

![image](https://github.com/user-attachments/assets/87ba1182-e9eb-4776-828a-6abe0ddb9e44)


3. **CP210x USB to UART 드라이버 설치**  
   - [Silicon Labs 공식 사이트](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)에서 CP210x 드라이버 다운로드  
   - 운영체제에 맞는 버전 선택 후 설치 진행  

![image](https://github.com/user-attachments/assets/bcf335c0-5ec8-4e9e-99d7-64df2d04688e)

   - 설치 후 장치 관리자에서 **포트(COM & LPT)** 항목에 **"Silicon Labs CP210x USB to UART Bridge"**가 나타나는지 확인  

4. **Blink 예제 실행**
   - `파일 > 예제 > 01.Basics > Blink` 선택  
   - ESP32 보드에 업로드 후 실행

![image](https://github.com/user-attachments/assets/13239d55-baf8-424c-8e5c-fa724fbf2be5)

## 3. 실습 중 발생한 문제 및 해결 과정

### 1) 포트 인식 실패 문제
**3월 12일**
- 개인 노트북에 ESP32 보드 연결 후, 장치 관리자에서 포트 확인 실패
- 다른 포트로 변경 시도했으나 여전히 인식되지 않음
- 숨겨진 장치 및 기타 장치에서도 확인되지 않음

![image](https://github.com/user-attachments/assets/26ea8b2e-dfa5-445e-8875-7a5e969720bc)

- 아두이노 및 드라이버 삭제 후 모든 설치 과정 재시도, 실패
- 드라이버 다른 버전 설치 시도, 실패

![image](https://github.com/user-attachments/assets/251b960e-cec2-48ad-83f8-4014e86815b2)

- 학교 공용 컴퓨터로 이동하여 같은 과정 반복, 실패
- 개인 데스크톱 컴퓨터로 이동하여 같은 과정 반복, 실패

![image](https://github.com/user-attachments/assets/a22757b9-0627-45cf-bfa2-bda5ade340c3)

- 케이블 교체 및 C타입 포트 사용 시도, 실패
- 보드 불량 가능성이 높다고 판단

![케이블 수정2](https://github.com/user-attachments/assets/6293f312-6390-4e16-8104-8fe09b8f182a)


**3월 13일**
- 실습에 성공했던 공용 컴퓨터 두 대에서 추가 시도했으나 인식 실패
- 보드 불량 가능성이 더 높아짐
- ESP보드 교체 예정

✅ **결론**: ESP32 보드 불량 가능성이 높으며, 새로운 보드로 교체 후 다시 실습 예정


**3월 19일**
- esp32의 확장 보드의 포트가 불량
- esp32의 본체 포트에 꽂으니 해결

***
# 4. 실습
## 1. 실습 목표
아두이노 기본 예제인 블링크(Blink) 실습을 통해 LED 점멸을 구현

## 2. 회로 연결
- **LED 모듈**
  - S(신호): D13
  - VCC(전원): 5V
  - GND(접지): GND

## 3. 코드 작성
```cpp
void setup() {
  pinMode(13, OUTPUT); // D13 핀을 출력 모드로 설정
}

void loop() {
  digitalWrite(13, HIGH); // LED ON
  delay(1000);            // 1초 대기
  digitalWrite(13, LOW);  // LED OFF
  delay(1000);            // 1초 대기
}
```

## 4. 실습 영상

https://github.com/user-attachments/assets/0f16844f-3ff8-4671-904c-1434da5f866e





