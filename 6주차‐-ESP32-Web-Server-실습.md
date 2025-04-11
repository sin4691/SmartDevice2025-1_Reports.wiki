## 📶 Wi-Fi 모드 설명

### 1. Station Mode (STA 모드)
- ESP32가 클라이언트로 Wi-Fi에 접속
- 일반적인 네트워크 참여 방식
- 실습에서 주로 사용하는 모드

### 2. Access Point Mode (AP 모드)
- ESP32가 공유기처럼 동작
- 스마트폰 등 디바이스가 직접 접속 가능
- 초기 설정(S SID/비밀번호 입력)에 유용

---

## 🌐 네트워크 통신 개요

- **802.11**: Wi-Fi의 IEEE 표준
- **IP 주소**: 공인 IP vs 사설 IP
- **DNS**: 도메인을 IP로 변환
- **HTTP**: 클라이언트-서버 간 통신 규약
- **HTML**: 웹페이지 구성 마크업 언어

---
# 실습
## 1. 간단한 웹 사이트 구축
###  1.코드 입력

```cpp
#include <WiFi.h>
#include <WebServer.h>  

const char* ssid = "yourssid";
const char* password = "yourpassword";

WebServer server(80); // 포트 80번으로 서버 개설
void handleRoot() {
  server.send(200, "text/plain", "Hello from ESP32!");
}
void setup(){
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  Serial.println("Connected to WiFi");

  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }
  server.on("/", handleRoot);

  Serial.println("");
  Serial.println("WiFi connected.");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());

  server.begin();
}
void loop() {
  server.handleClient();
}

```



### 2.연결 성공

![image](https://github.com/user-attachments/assets/0cab3cd8-d2ef-4a00-b458-132b8d5d7ab1)



### 3.실습 결과

![aasdas](https://github.com/user-attachments/assets/1bd8a792-384e-4f05-bdd6-0887928fc3b2)

***

## ✅ Wi-Fi 연결 실패 원인 및 해결(with chatGPT)

- 📡 **문제**: ESP32가 5GHz Wi-Fi 및 핫스팟에 연결되지 않음
- ❌ ESP32는 **5GHz 대역 미지원** → 연결 시도 실패
- ✅  2.4GHz로 변경 후 **정상 연결됨**
- ✅ 와이파이보다 핫스팟이 실습하기 더 수월함
- ✅ 그래도 안될 시 방화벽 잠시 해제

### 💡 정리
> **ESP32는 2.4GHz SSID만 지원함!**  
> 공유기 연결 시 반드시 **2.4GHz SSID를 선택**해야 함
> 핫스팟 추천
> 방화벽 잠시 해제
***
## 2.내장 LED를 제어하는 웹서버
### 1. 필수 라이브러리 설치

![image](https://github.com/user-attachments/assets/29eb4bb6-276c-4451-91c5-904504810c0a)



### 2. 코드 작성

```cpp
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>

const char* ssid = "ssid";
const char* password = "password";
String output2State = "off";
const int output2 = 2;
AsyncWebServer server(80);


const char index_html[] PROGMEM = R"rawliteral(
  <!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
<style>
  html { 
    font-family: Helvetica; 
    display: inline-block; 
    margin: 0px auto; 
    text-align: center; 
  }

  .button { 
    background-color: #4CAF50;  /* 초록색 */
    border: none;
    color: white;
    padding: 16px 40px;
    text-decoration: none;
    font-size: 30px;
    margin: 2px;
    cursor: pointer;
  }

  .button2 { 
    background-color: #555555;  /* 회색 (OFF 버튼용) */
  }
</style>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>

)rawliteral";
String processor(const String& var) {
  if (var == "STATE") return output2State;

  if (var == "BUTTON") {
    if (output2State == "off") {
      return "<p><a href=\"/2/on\"><button class=\"button\">ON</button></a></p>";
    } else {
      return "<p><a href=\"/2/off\"><button class=\"button button2\">OFF</button></a></p>";
    }
  }

  return String();
}

void setup(){
  Serial.begin(115200);
delay(3000);
pinMode(output2, OUTPUT);
digitalWrite(output2, LOW);
WiFi.begin(ssid, password);
while (WiFi.status() != WL_CONNECTED) {
  delay(1000);
  Serial.print(".");
}

Serial.println(WiFi.localIP());


  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  server.begin();
}
void loop() {
}

```



### 3. 실습 결과

![test2](https://github.com/user-attachments/assets/4d6f40b8-8595-49c2-b898-9073ff06a20d)


### 4. 실습 영상

https://github.com/user-attachments/assets/e2a9bfc6-ad3d-4105-b94c-d65ba5451917


