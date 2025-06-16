## 1. IoT 시스템 구성 요소

- **디바이스 (Device)**: 수업 시간에 직접 제작하는 부품. 예: 센서, 보드 등
- **네트워크 (Network)**: 데이터 송수신을 위한 인프라
- **서비스 (Service)**: 데이터를 저장하고 분석하는 백엔드 플랫폼

## 2. 클라우드 서비스의 역할

- **IoT 클라우드**는 서비스를 쉽게 구현할 수 있는 환경 제공
- 대표적인 IoT 전용 클라우드:
  - Arduino IoT Cloud
  - AWS IoT Core
  - Google Cloud IoT
  - Microsoft Azure IoT

### 장점
- 실시간 데이터 처리
- 보안, 확장성 (Scalability)
- 빠른 개발 및 배포 가능

## 3. 엣지 컴퓨팅 (Edge Computing)

- 데이터를 **디바이스 자체**에서 처리하는 기술
- 이유:
  - 클라우드 부하 분산
  - 지연 시간 감소
  - AI 연산의 효율성 증가
  - 개인정보 보호

## 4. IoT 서비스 개발 환경

- 오픈소스 기반 플랫폼:
  - **Node-RED**
  - **ThingsBoard**
- 코드 없는 개발 (코드리스 개발):
  - 블록 코딩 기반의 IoT 서비스 구성
  - 대표 예: IBM Node-RED

***

# 실습 
### 준비물
- ESP32
- ESP32 확장 실드
- DHT11 온습도 센서
- LED 모듈
- 회로연결

![image](https://github.com/user-attachments/assets/9e7e53cd-0cb5-458f-ad44-b2343206fb0b)

***

### 1. [아두이노 클라우드](https://app.arduino.cc/)에 들어가 로그인

![image](https://github.com/user-attachments/assets/2eedcd62-368d-4b48-9c7f-e3ed53403203)

### 2. Thing tab 에서 "CREATE THING" 클릭

![image](https://github.com/user-attachments/assets/f3ea3c0c-918a-44fe-a923-4297b02bc867)

![image](https://github.com/user-attachments/assets/40888d24-e168-4d0c-be54-ed667da2d226)

### 3．프로젝트명 설정 및 add클릭

![image](https://github.com/user-attachments/assets/dac83c8b-1a12-4333-936d-134c026a939e)

### 4．LED 상태를 제어하기 위한 led_state 변수 추가
led_state 변수 추가

![image](https://github.com/user-attachments/assets/6095e5da-bcb0-44a0-95d5-0c80ca2fe565)

temperature변수 추가

![image](https://github.com/user-attachments/assets/403e796d-54a6-4bd6-a58e-848346d6740c)

### 5．“Associated Device” 섹션에서 “Select Device” 버튼을 클릭

![image](https://github.com/user-attachments/assets/9011913a-8562-4eee-8139-0597fbebcf46)

### 6. “SET UP NEW DEVICE”를 선택한 뒤, “Set up a 3rd Party device”를 클릭

![image](https://github.com/user-attachments/assets/d11b95b3-0e0a-4b31-b7f3-6199efeaf5f7)

![image](https://github.com/user-attachments/assets/0e4cec13-da22-4aa7-b6a3-0b2e242ed005)

### 7. ESP32를 선택하고 드롭다운 메뉴에서 “DOIT ESP32 DEVKIT V1”을 선택

![image](https://github.com/user-attachments/assets/0277f500-7fff-4107-a14a-dc9603be4bee)

### 8. Device의 이름을 정하고 다음으로 진행

![image](https://github.com/user-attachments/assets/5bdaeeda-97fa-4630-881c-8e8905598468)

### 9. “Security Key”는 이 화면에서만 조회할 수 있으므로 반드시 메모

![image](https://github.com/user-attachments/assets/5c6764f8-2351-44bd-9062-22bb89793e97)

### 10. Network” 섹션에서 “Configure”버튼을 클릭

![image](https://github.com/user-attachments/assets/f51457be-4ac9-45ae-91c2-8fc39ed99358)

### 11. 네트워크 이름, 네트워크 암호 및 “Security Key”를 입력

![image](https://github.com/user-attachments/assets/0cc5038f-a076-438f-97f0-49661d810931)

### 12. “Sketch” 탭

![image](https://github.com/user-attachments/assets/bacf42bc-3222-4c8f-b53a-a4cb0ae10a9b)

### 13. USB 포트를 읽지 못할 경우 아래 사진처럼 LEARN MORE을 클릭하여 Arduino Cloud Agent를 설치

![image](https://github.com/user-attachments/assets/42fb08cd-e862-431f-84df-cd22b99e41c5)

![image](https://github.com/user-attachments/assets/96a54848-10bf-4574-99dd-91d1faed925f)

### 14. 코드 입력

```CPP
#include "thingProperties.h"
#include "DHT.h"

int led_pin = 23;
int dh11_pin = 13;

DHT dht(dh11_pin, DHT11);

void setup() {
  pinMode(led_pin, OUTPUT);
  dht.begin();
  // Initialize serial and wait for port to open:
  Serial.begin(9600);
  // This delay gives the chance to wait for a Serial Monitor without blocking if none is found
  delay(1500);

  // Defined in thingProperties.h
  initProperties();

  // Connect to Arduino IoT Cloud
  ArduinoCloud.begin(ArduinoIoTPreferredConnection);

  /*
     The following function allows you to obtain more information
     related to the state of network and IoT Cloud connection and errors
     the higher number the more granular information you’ll get.
     The default is 0 (only errors).
     Maximum is 4
  */
  setDebugMessageLevel(2);
  ArduinoCloud.printDebugInfo();
}

void loop() {
  ArduinoCloud.update();
  // Your code here
  // Read temperature as Celsius (the default)
  temperature = dht.readTemperature();

  // Check if any reads failed and exit early (to try again).
  if (isnan(temperature)) {
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }
  
  Serial.print(F("Temperature: "));
  Serial.println(temperature);
  
  delay(1000);
}

/*
  Since LedState is READ_WRITE variable, onLedStateChange() is
  executed every time a new value is received from IoT Cloud.
*/
void onLedStateChange()  {
  // Add your code here to act upon LedState change
  Serial.print("LED state is changed : ");
  Serial.println(led_state);
  if (led_state) {
    digitalWrite(led_pin, HIGH);
  }
  else {
    digitalWrite(led_pin, LOW);
  }
}
```

### 15. 대시보드 설정 및 실행 확인

![image](https://github.com/user-attachments/assets/15e41691-4f32-4a5e-8e3c-49523116142f)

![image](https://github.com/user-attachments/assets/df2fffa3-937a-43c7-bdd8-ad2f6381de5e)

![image](https://github.com/user-attachments/assets/f971aa21-9a34-4ca5-aa2e-c2c2540c1f61)

![image](https://github.com/user-attachments/assets/8922f163-8eac-493e-b065-8984bba12215)

![image](https://github.com/user-attachments/assets/b60fcb54-6c2f-4810-8ddd-f53f600c11d0)

### 16. 결과 확인

https://github.com/user-attachments/assets/78d69280-d917-44f2-81fe-a0102203a96e


 