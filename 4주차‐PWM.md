## 1️⃣ 기본 개념 정리

### 🔹 디지털 입력/출력
- 디지털 출력: 0 또는 1 (ON/OFF)
- 디지털 입력: 외부 신호를 0/1로 인식
- 보호 회로: Pull-up / Pull-down 저항 필요

### 🔹 아날로그 입력 (ADC)
- 아날로그 → 디지털 변환
- ESP32 기본 해상도: **12비트 (0~4095)**

### 🔹 아날로그 출력
- **PWM (Pulse Width Modulation)**
- **DAC (Digital to Analog Converter)**

---

## 2️⃣ PWM 개념 요약

### ✔️ 원리
- 디지털 신호를 빠르게 ON/OFF → 아날로그 효과
- **LED 밝기 조절**, **모터 제어**에 사용

### ✔️ 용어 정리
| 용어 | 설명 |
|------|------|
| Duty Cycle | 한 주기 중 High 비율 (%) |
| Frequency  | 주파수 (Hz) |
| Resolution | 출력 단계 수 (ex. 8비트 = 256단계) |

![image](https://github.com/user-attachments/assets/45cf8891-1464-44f1-a3f3-2eed63058960)

![image](https://github.com/user-attachments/assets/b180cf8f-684a-4210-8afb-2ae343e2fb4f)

![image](https://github.com/user-attachments/assets/30763081-ae63-4024-b17e-86bf5f205f45)


### ✔️ ESP32 PWM
- 최대 16채널 (채널 0~15)
- 거의 모든 GPIO에서 PWM 사용 가능
- 주요 함수: `ledcSetup()`, `ledcAttachPin()`, `ledcWrite()`

### 💡 PWM 코드 예시
```cpp
ledcSetup(0, 5000, 8);         // 채널0, 5kHz, 8비트 해상도
ledcAttachPin(4, 0);           // GPIO 4번에 채널0 할당
ledcWrite(0, 127);             // Duty Cycle 50% 출력
```

***

# 실습
5. 아날로그 출력 (PWM)
![image](https://github.com/user-attachments/assets/bab40f07-a652-4bdf-8f93-ddfbefa2c71a)

## 🔹 실습 목표
PWM 출력을 이용하여 LED 밝기를 조절하는 실습을 진행합니다.

## 🔹 회로 연결
LED 모듈
S: D4
VCC: 3.3V
GND: GND

![image](https://github.com/user-attachments/assets/6da8120c-7a44-441d-b0a8-44924593e7fd)


## 🔹 코드 작성
```cpp
const int ledPin = 4;     
const int freq = 5000;      
const int resolution = 8;     
void setup() {
  ledcAttach(ledPin, freq, resolution);
}

void loop() {
  for (int brightness = 0; brightness <= 255; brightness++) {
    ledcWrite(ledPin, brightness); 
    delay(10);
  }

  for (int brightness = 255; brightness >= 0; brightness--) {
    ledcWrite(ledPin, brightness); 
    delay(10);
  }
}

}

void loop() {
  digitalWrite(ledPin, HIGH);
  delay(1000);
  digitalWrite(ledPin, LOW);  
  delay(1000);
}
```
## 🔹 실습 영상

https://github.com/user-attachments/assets/51b4c6a2-f112-4f0b-9099-4d1701a4902b



# 6. 아날로그 입력 (가변 저항)

![image](https://github.com/user-attachments/assets/f2a29425-3c9d-46e8-a710-12bab33ddf9b)

## 🔹 실습 목표
가변 저항 값을 읽어 LED 밝기를 조절하는 실습을 진행합니다.

## 🔹 회로 연결
LED 모듈
S: D4
VCC: 3.3V
GND: GND
가변 저항 모듈
S: D34
VCC: 3.3V
GND: GND

![image](https://github.com/user-attachments/assets/d9283c6a-66dc-49d0-a589-bd00120fd036)

```cpp
const int potPin = 34; 
const int ledPin = 4;   

void setup() {
  ledcAttach(ledPin, 5000, 8); 
}

void loop() {
  int potValue = analogRead(potPin);
  int brightness = map(potValue, 0, 4095, 0, 255);
  ledcWrite(ledPin, brightness);
  delay(10);
}
```

https://github.com/user-attachments/assets/48a1a354-0cc8-472a-90fb-981dacd7679f

