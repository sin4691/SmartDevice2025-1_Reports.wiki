## ✅ 1. 통신 프로토콜 개요

###  주요 프로토콜
- **HTTPS**: SSL/TLS 기반 보안 HTTP 프로토콜
- **MQTT**: 경량 메시지 프로토콜 (IoT에 최적화)
  - Pub/Sub 구조 (비동기)
  - 중간 서버인 **Broker** 필요
  - 데이터 손실 방지를 위한 QoS 설정 가능

###  HTTPS와 암호화 개념
- **Plaintext**: 암호화되지 않은 원문
- **Ciphertext**: 암호화된 데이터
- **Key(T)**: 암/복호화에 사용되는 열쇠
- **문제점**: 대칭키 방식은 키 분배가 핵심 이슈
- **해결책**: 공개키 기반 암호화(RSA 등) 사용
- **공개키 장점**: 전자서명, 인증서 시스템 가능

---

##  2. MQTT 구조 및 용어

###  구성요소
| 용어           | 의미                                 |
|----------------|--------------------------------------|
| Broker         | 중개 서버 (mosquitto.org 등 사용)     |
| Publisher      | 데이터를 발행하는 주체 (센서 등)       |
| Subscriber     | 데이터를 구독하는 주체 (앱, PC 등)     |
| Topic          | 메시지 경로 (ex. `u1/ultra`)         |
| Payload        | 전송 데이터 내용 (ex. 거리값, "1")     |

###  메시지 흐름
1. 센서가 측정한 값을 Publisher가 MQTT로 전송
2. Subscriber가 해당 Topic을 구독하여 데이터 수신

---

# 실습

## 1.초음파 센서를 이용한 거리 측정

### 준비물
* ESP32
* ESP32 확장 쉴드
* 초음파 센서

![image](https://github.com/user-attachments/assets/25405b96-eda3-412e-8ebc-4777c764fb2c)

### 1)코드작성

``` cpp
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀
long duration;          // 초음파가 물체에 반사되어 돌아오는 데 걸린 시간 (단위: 마이크로초)
float distanceCm;       // 측정된 거리 (단위: 센티미터)
float distanceInch;     // 측정된 거리 (단위: 인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (컴퓨터와 ESP32 간의 통신속도 설정)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력 모드로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력 모드로 설정
}
void loop() {
  digitalWrite(trigPin, LOW);           // 먼저 트리거 핀을 LOW로 초기화
  delayMicroseconds(2);                 // 2마이크로초 동안 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀을 HIGH로 설정하여 초음파 발사
  delayMicroseconds(10);                // HIGH 상태를 10마이크로초 동안 유지
  digitalWrite(trigPin, LOW);           // 초음파 발사를 마치고 다시 LOW로 설정

  duration = pulseIn(echoPin, HIGH);     // echo 핀에서 HIGH 신호가 유지되는 시간 측정
  distanceCm = duration * 0.034/2; 
  distanceInch = distanceCm * 0.393701; 

  Serial.print("Distance: ");
  Serial.print(distanceCm);
  Serial.print("(cm)  ");
  Serial.print(distanceInch);
  Serial.println("(inch)");

  delay(1000);
}
```

***

### 2)결과 확인

![image](https://github.com/user-attachments/assets/c17e7721-349d-4834-9683-43afe4939a3f)


***

## 2.초음파 센서 데이터 MQTT로 Publish
### 준비사항
* 라이브러리 설치: [PubSubClient by Nick O’Leary] 설치

### 주요 설정
* WiFi 정보 설정: SSID, PASSWORD 수정
* MQTT 서버 주소 설정
* MQTT Client 객체 생성
* 고유한 Client ID 생성 후 서버 연결
### 데이터 Publish
* 초음파 센서 값을 "user1/esp32/ultra" 토픽으로 Publish

### 1) "PubSubClient by Nick O’Leary" 라이브러리 설치
![image](https://github.com/user-attachments/assets/2dc5fc12-a7d5-4c07-ab54-8911160ce0a4)


***
### 2) 코드작성

``` cpp
#include <WiFi.h>          // Wi-Fi 연결용 라이브러리
#include <PubSubClient.h>  // MQTT 통신용 라이브러리

const char* ssid = "Your_SSID";          // 연결할 Wi-Fi SSID (이름)
const char* password = "Your_Password";  // Wi-Fi 비밀번호

const int trigPin = 12;  // 초음파 센서 트리거 핀 (ESP32의 D12)
const int echoPin = 14;  // 초음파 센서 에코 핀 (ESP32의 D14)

const char* mqtt_server = "test.mosquitto.org"; // MQTT 브로커 서버 주소
const int mqttPort = 1883; // MQTT 기본 포트 (1883)

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);         // 시리얼 통신 시작
  setup_wifi();                 // Wi-Fi 연결 시도
  client.setServer(mqtt_server, mqttPort); // MQTT 브로커 정보 설정

  pinMode(echoPin, INPUT);       // 에코 핀 입력 설정
  pinMode(trigPin, OUTPUT);      // 트리거 핀 출력 설정
  digitalWrite(trigPin, LOW);    // 트리거 핀 초기화 (LOW)
  delayMicroseconds(2);          // 약간의 대기
}

void setup_wifi() {
  delay(10);
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password); // Wi-Fi 연결 시작

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);               // 0.5초마다 상태 확인
    Serial.print(".");         // 연결 진행 표시
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.print("IP 주소: ");
  Serial.println(WiFi.localIP()); // 할당된 IP 주소 출력
}

void reconnect() {
  while (!client.connected()) {        // MQTT 연결이 안 되어 있으면
    Serial.print("MQTT 연결 시도 중...");
    String clientId = "ESP32Client-";   // 클라이언트 ID를 랜덤 생성
    clientId += String(random(0xffff), HEX);

    if (client.connect(clientId.c_str())) {  // 연결 시도
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());     // 실패 상태 코드 출력
      Serial.println(" 5초 후 다시 시도");
      delay(5000);                      // 5초 후 재시도
    }
  }
}

void loop() {
  if (!client.connected()) {  // MQTT 연결이 끊어졌으면
    reconnect();              // 재연결
  }
  client.loop();              // 클라이언트 통신 유지 (수신 등 처리)

  long now = millis();        // 현재 시간(밀리초) 읽기
  if (now - lastMsgTime > 1000) {  // 1초 경과했으면
    lastMsgTime = now;
    
    float sensorValue = readUltrasonicSensor();  // 초음파 센서 읽기
    char sensorString[8];                        // 문자열 버퍼
    dtostrf(sensorValue, 1, 2, sensorString);     // float 값을 문자열로 변환 (소수점 2자리)
    
    client.publish("user1/esp32/ultra", sensorString); // "user1/esp32/ultra" 토픽으로 Publish
  }
}

float readUltrasonicSensor() {
  digitalWrite(trigPin, HIGH);  // 트리거 핀 HIGH
  delayMicroseconds(10);        // 10μs 동안 유지
  digitalWrite(trigPin, LOW);   // 트리거 핀 LOW로 끄기

  pinMode(echoPin, INPUT);      // 에코 핀 입력모드
  float duration = pulseIn(echoPin, HIGH);  // echo 핀 HIGH 지속시간 측정

  float distance = duration * 0.0343 / 2.0;  // 거리(cm) 계산
  return distance;
}

```

***

### 3) MQTT PC 클라이언트 설치

![image](https://github.com/user-attachments/assets/4b0b60db-333f-4ac9-85f2-80ca934a058d)

***

### 4) MQTT Explorer설정

![image](https://github.com/user-attachments/assets/618461fc-26fa-49c8-a48d-cdee1b6a2bcb)

***

### 5) 결과 확인
CONNECT후 "user1/esp32/ultra","user1","esp32" 등으로 검색

![image](https://github.com/user-attachments/assets/863ce691-8cb8-439d-b875-041ed8096d71)

https://github.com/user-attachments/assets/84109121-8284-4946-9037-f253e61ac96a


센서 거리 값 변화
* 천장: 137.01
* 스마트폰: 14.70
* 스마트폰(밀착): 5.57

***

## 3. 능동 부저 제어
### 준비물
* ESP32
* ESP32 확장 쉴드
* 능동 부저
### 회로 연결

| ESP32 핀 | 부저 핀 | 설명             |
|----------|---------|------------------|
| D2       | S       | 신호선 (GPIO 제어용) |
| 5V       | Vcc     | 전원 공급용 (5V)     |
| GND      | GND     | 접지 (Ground)       |


![434684033-70c6569d-b0a5-4d70-862c-cbd452f63cf3](https://github.com/user-attachments/assets/6909d868-dcb4-4126-b3de-1baf6d48c268)

### 1) 코드작성
``` cpp
const int buzzerPin = 2; //led 핀 번호 설절
 
void setup (){
  pinMode (buzzerPin,OUTPUT );//buzzerPin 을 출력으로 설정
}
 
void loop (){
  digitalWrite (buzzerPin, HIGH ); //buzzerPin 에 HIGH 값 쓰기
  delay (500 ); // 0.5 초 기다리기
  digitalWrite (buzzerPin, LOW ); //buzzerPin 에 LOW 값 쓰기
  delay (1000 ); // 1 초 기다리기
}
```

***

### 2) 결과확인

https://github.com/user-attachments/assets/74b9d25e-9983-450c-9ff3-26d469753550

***

## 4. 능동 부저 Subscriber

### 1) 코드 작성
``` cpp
#include <WiFi.h>
#include <PubSubClient.h>

const char* ssid = "your_wifi";
const char* password = "your_pw";

const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;
const char* mqttTopic = "user1/esp32/buzzer";

const int buzzerPin = 2;

WiFiClient espClient;
PubSubClient client(espClient);

void setup() {
  Serial.begin(115200);
  
  pinMode(buzzerPin, OUTPUT); // 부저 핀 설정

  setup_wifi();
  client.setServer(mqtt_server, mqttPort);
  client.setCallback(callback);
}

void setup_wifi() {
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("Wi-Fi 연결됨");
}

void reconnect() {
  while (!client.connected()) {
    Serial.print("MQTT 연결 중...");
    String clientId = "ESP32Client-" + String(random(0xffff), HEX);
    if (client.connect(clientId.c_str())) {
      Serial.println("연결 성공");
      client.subscribe(mqttTopic);  
    } else {
      Serial.print("연결 실패, rc=");
      Serial.print(client.state());
      Serial.println(" 다시 시도 중...");
      delay(5000);
    }
  }
}

void callback(char* topic, byte* payload, unsigned int length) {
  if (strcmp(topic, mqttTopic) == 0) {
    if (length > 0 && payload[0] == '1') {
      digitalWrite(buzzerPin, HIGH); // 부저 켜기
    } else if (length > 0 && payload[0] == '0') {
      digitalWrite(buzzerPin, LOW);  // 부저 끄기
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  client.loop();  // MQTT 통신 유지
}

```

***

### 2) MQTT Explorer 설정

![image](https://github.com/user-attachments/assets/d99178e0-8e9c-4e01-b237-a25a8ddb3ce0)

***
### 3) TOPIC 설정

![image](https://github.com/user-attachments/assets/b2ab4e0e-e557-469c-a3fe-ff4a0ca90826)

***

### 4) 결과확인

https://github.com/user-attachments/assets/28012a44-d46d-4351-8bc7-b7fed6925b7b

