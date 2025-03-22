# ESP32 GPIO 및 전자회로 개요

## 1. GPIO 개념 및 역할
- GPIO(General Purpose Input/Output)는 범용 입력 및 출력 핀을 의미하며, 마이크로컨트롤러나 SoC(System on Chip)에서 사용됨.
- 디지털 신호와 아날로그 신호를 입출력할 수 있으며, 센서 및 액추에이터와 인터페이스하는 중요한 역할을 함.
- ESP32는 내장된 Wi-Fi, Bluetooth 기능을 포함하며 GPIO 핀을 통해 다양한 외부 장치를 제어 가능.

## 2. ESP32의 GPIO 핀 구성
- ESP32는 여러 GPIO 핀을 제공하며, 핀마다 고유한 역할이 있음.
- 주요 GPIO 핀:
  - **PWM 출력 가능 핀**: 0~19, 21~23, 25~27, 33번 핀.
  - **아날로그 입력 핀 (ADC1, ADC2)**:
    - ADC1: 36, 37, 38, 39번 핀.
    - ADC2: 0, 2, 4, 12, 13, 25번 핀.
  - **I2C 통신 핀**: SDA, SCL 핀 사용 가능.
  - **UART 통신 핀**: TX, RX 핀 지원.
  - **SPI 통신 핀**: MOSI, MISO, SCK 핀 지원.
  - **전원 핀**:
    - 3.3V (3V3) 공급 핀
    - 5V (VIN) 공급 핀
    - GND (그라운드)

## 3. GPIO 설정 및 사용
- GPIO 핀은 입력 또는 출력 모드로 설정해야 함.
- 예제 코드 (LED 출력 및 버튼 입력):
  ```cpp
  const int ledPin = 4;
  const int buttonPin = 33;
  
  void setup() {
      pinMode(ledPin, OUTPUT);
      pinMode(buttonPin, INPUT);
  }
  
  void loop() {
      int buttonState = digitalRead(buttonPin);
      digitalWrite(ledPin, buttonState);
  }
  ```
  - `pinMode(핀번호, 모드)`로 핀을 설정 (OUTPUT: 출력, INPUT: 입력).
  - `digitalRead(핀번호)`: 디지털 입력 읽기.
  - `digitalWrite(핀번호, 값)`: 디지털 출력 설정.

## 4. 저항의 역할과 회로 설계
- **저항의 기본 역할**
  - 전류의 흐름을 조절하고 회로 보호.
  - LED 보호를 위해 직렬 저항 필수 (전류 제한 역할).
  - 전자회로에서 저항을 적절히 배치하여 안정적인 동작 보장.
- **옴의 법칙 (Ohm's Law)**
  - `V = IR` (전압 = 전류 × 저항)
  - 예: LED 보호 저항 값 계산 (5V 전원, LED 순방향 전압 3.2V, 전류 30mA)
    ```
    R = (5V - 3.2V) / 30mA = 60Ω
    ```
  - 보통 330Ω ~ 1kΩ 저항을 사용하여 LED 보호.

## 5. 풀업 저항(Pull-up)과 풀다운 저항(Pull-down)
- **풀업 저항 (Pull-up Resistor)**
  - 입력 핀이 일정한 HIGH 상태를 유지하도록 5V 또는 3.3V에 연결.
  - 버튼이 눌리지 않았을 때 HIGH, 눌렸을 때 LOW.
- **풀다운 저항 (Pull-down Resistor)**
  - 입력 핀이 LOW 상태를 유지하도록 GND에 연결.
  - 버튼이 눌리지 않았을 때 LOW, 눌렸을 때 HIGH.
- 일반적으로 10kΩ 저항을 사용하여 안정적인 입력 신호 유지.

## 6. GPIO 활용 및 확장
- **ESP32 GPIO 확장 방법**
  - 점퍼 와이어 및 확장 보드를 활용하여 여러 개의 센서 및 액추에이터 연결 가능.
  - 확장 실드(Shield) 사용 시 배선 방향을 주의해야 함 (역전 연결 시 고장 위험).
- **외부 전원 사용 고려사항**
  - 모터 등 고출력 장치를 사용할 경우 별도의 전원 공급이 필요할 수 있음.
  - USB 전력만으로 부족한 경우 5V 전원 어댑터 사용.


***

# 실습

# ESP32 GPIO 실습 보고서

## 1. 디지털 출력 (LED 제어)
🔹 **실습 목표**
ESP32의 디지털 출력을 이용하여 LED를 켜고 끄는 실습을 진행합니다.

🔹 **회로 연결**
- **LED 모듈**
  - S(신호): D4
  - VCC(전원): 3.3V
  - GND(접지): GND

![image](https://github.com/user-attachments/assets/493d474a-173d-4493-b2bf-bd2a5d700e92)


🔹 **코드 작성**
```cpp
const int ledPin = 4; // D4 핀에 LED 연결

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH); // LED ON
  delay(1000);
  digitalWrite(ledPin, LOW);  // LED OFF
  delay(1000);
}
```

🔹 **실습 영상**

https://github.com/user-attachments/assets/89b97899-6b6c-48bb-a06a-cce9ca012d20



## 2. 디지털 입력 (버튼 제어)
🔹 **실습 목표**
버튼 입력을 통해 LED를 제어하는 실습을 진행합니다.

🔹 **회로 연결**
- **LED 모듈**
  - S: D4
  - VCC: 3.3V
  - GND: GND
- **버튼 모듈**
  - S: D33
  - VCC: 3.3V
  - GND: GND

![image](https://github.com/user-attachments/assets/d952a55f-f5b8-4e2d-8dcc-d749d6e18e3a)


🔹 **코드 작성 (버튼을 누를 때 LED가 켜지는 코드)**
```cpp
const int ledPin = 4;
const int buttonPin = 33;
int buttonState = 0;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  buttonState = digitalRead(buttonPin);
  digitalWrite(ledPin, buttonState);
}
```

🔹 **실습 영상**

https://github.com/user-attachments/assets/f6532ca4-ce85-4002-a28f-d84aac7f40cd




🔹 **코드 작성 (버튼을 누르지 않을 때 LED가 켜지고, 누르면 꺼지는 코드)**
```cpp
const int ledPin = 4;
const int buttonPin = 33;
int buttonState = 0;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  buttonState = digitalRead(buttonPin);
  digitalWrite(ledPin, !buttonState);
}
```

🔹 **실습 영상**

https://github.com/user-attachments/assets/c1bcddb5-3461-426c-adb4-ce2a165ab6ba


