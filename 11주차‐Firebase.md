# 📘 스마트 디바이스 과목 정리

---

## 1. IoT 아키텍처 개요

IoT 시스템은 다음 3계층 구조로 구성됩니다:

1. **디바이스 계층**: 센서, 액추에이터, 마이크로컨트롤러 (예: ESP32)
2. **네트워크 계층**: Wi-Fi, Bluetooth, LTE, 5G 등
3. **서비스 계층**: 클라우드, 빅데이터, AI, 웹서비스 등

---

## 2. 디바이스 계층 – ESP32 중심

- **ESP32**: 저전력 MCU + Wi-Fi + Bluetooth 지원
- **주요 구성 요소**:
  - 센서 (CDS, 온습도 등)
  - 액추에이터 (LED, 모터 등)
  - I/O 인터페이스 (GPIO, ADC, I2C, SPI 등)

---

## 3. 네트워크 기술 요약

| 기술 | 설명 |
|------|------|
| Wi-Fi | ESP32의 기본 연결 수단 |
| Bluetooth | 단거리 통신에 사용 |
| LTE / 5G | 모바일 IoT 확장 가능성 |
| NTP | 시간 동기화 (Network Time Protocol) |

---

## 4. 서비스 계층 – Firebase 중심

- **Firebase 활용 이유**:
  - 실시간 데이터 처리 (RTDB)
  - 서버 관리 없이 백엔드 구현 가능
  - 웹 호스팅 제공
  - 인증, 통계, API 제공

- **활용 예시**:
  - 센서값 수집 및 저장
  - 명령 전송을 통한 LED 제어
  - 웹 기반 시각화 (HTML + JS)

***

# 실습 1 Firebase를 통한 LED 컨트롤

### 1. 프로젝트 만들기

![image](https://github.com/user-attachments/assets/e494c35e-d2f5-4d49-966c-f2b854749c11)

***

![image](https://github.com/user-attachments/assets/1180ae82-25a9-4320-9976-47eea45ff752)

***

![image](https://github.com/user-attachments/assets/a2bc10c3-910f-46a6-a565-33d45fe97c60)

***

### 2. 데이터베이스 설정

![image](https://github.com/user-attachments/assets/8b60dc83-2bb4-47ff-a664-8cbff93be8e3)

***


![image](https://github.com/user-attachments/assets/87841fd7-39a5-4c25-8334-8655b778eb4b)

***

![image](https://github.com/user-attachments/assets/b5cbe542-5795-4e34-b374-d2dce7a796f9)

***

![image](https://github.com/user-attachments/assets/cf7c27cb-d90e-4eec-9860-ddfb76391779)

***

### 3. false를 true 로

![image](https://github.com/user-attachments/assets/14e8eb4b-4910-40bf-bba7-2df95f01ad36)

***

### 4. Authentication 설정

![image](https://github.com/user-attachments/assets/fb08fbfd-c502-4fa1-bf86-7f0f7c4df3f5)

***

![image](https://github.com/user-attachments/assets/45133f28-64f4-41f1-af76-b8c05adb957a)

***

![image](https://github.com/user-attachments/assets/2b147d4e-b2d3-4493-8ac9-5c696a216802)

***

### 5.API키 복사

![image](https://github.com/user-attachments/assets/57370cea-2bc6-47f6-949c-367ebc5f10fc)

***

### 6. 라이브러리 FirebaseClient by Mobizt 설치

![image](https://github.com/user-attachments/assets/a4735543-341a-4b96-b769-b4aef4d0304b)

***

### 7. 코드작성

``` cpp
#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <time.h>
#include <FirebaseClient.h>

WiFiClientSecure ssl_client;
using AsyncClient = AsyncClientClass;
AsyncClient aClient(ssl_client);

FirebaseApp app;
RealtimeDatabase database;

template<typename T>
bool setValue(String path, T value) {
    return database.set<T>(aClient, path, value);
}
#define LED_PIN 2
#define WIFI_SSID ""
#define WIFI_PASSWORD ""
#define DATABASE_URL ""
#define API_KEY ""

void process_data(AsyncResult &aResult);
void auth_debug_print(AsyncResult &aResult);


UserAccount user(API_KEY);
AsyncResult databaseResult;
String defaultErrorMessage;

void setup()
{
    Serial.begin(115200);
    pinMode(LED_PIN, OUTPUT);

    setupWifi(WIFI_SSID, WIFI_PASSWORD);
    setupTime("pool.ntp.org");
    checkDNS();
    setFirebase();

    Serial.println("waiting for ready...");
    while (!app.ready()) {}

    Serial.print("initializing ledState...");
    if (setValue<int>("/ledState", 0))
        Serial.println("succesful");
    else
        Serial.println("failed");
}
void loop()
{ 
    Serial.println("[loop] 루프 진입");
    app.loop();
    if (app.ready())
    {
        int ledState = getValue<int>("/ledState");
        Serial.print("현재 LED 상태: ");
        Serial.println(ledState);

        if (ledState)
            digitalWrite(LED_PIN, HIGH);
        else
            digitalWrite(LED_PIN, LOW);
    }
    process_data(databaseResult);
    delay(100);
}

void setupWifi(String ssid, String password)
{
    delay(10);
    Serial.println("");
    Serial.print("연결 중인 Wi-Fi: ");
    Serial.println(ssid);

    WiFi.begin(ssid, password);

    while (WiFi.status() != WL_CONNECTED)
    {
        // delay(500);
        Serial.print(".");
    }
    Serial.println("");

    Serial.println("Wi-Fi 연결됨");
    Serial.println("IP 주소: ");
    Serial.println(WiFi.localIP());
}
void setFirebase()
{
    Firebase.printf("Firebase Client v%s\n", FIREBASE_CLIENT_VERSION);
    ssl_client.setInsecure();

    Serial.println("Initializing app...");
    signup(aClient, app, getAuth(user), auth_debug_print, "🔐 authTask");
    app.getApp<RealtimeDatabase>(database);  
    database.url(DATABASE_URL);            
}

void setupTime(const char *ntpURL)
{
    configTime(0, 0, ntpURL);
    Serial.println("Synchronizing time");
    time_t now;
    while (time(nullptr) < 100000)
    {
        delay(500);
        now = time(nullptr);
        Serial.print(ctime(&now));
    }
    Serial.println("\nTime synchronized");
    Serial.print(ctime(&now));
}
/* void setupTimeManual(int timeValue)
{
  time_t fixedTime = timeValue;
  struct timeval now = { .tv_sec = fixedTime };
  settimeofday(&now, nullptr);
  Serial.println("\nTime synchronized");
} */
void checkDNS()
{
    IPAddress ip;
    if (WiFi.hostByName("firebase.googleapis.com", ip))
    {
        Serial.print("Firebase API IP: ");
        Serial.println(ip);
    }
    else
    {
        Serial.println("DNS lookup failed for firebase.googleapis.com");
    }
}

template<typename T>
T getValue(String path)
{
    Serial.println("[getValue] 호출됨");
    T value = database.get<T>(aClient, path);

    Serial.println("[getValue] 응답 완료");

    if (aClient.lastError().code() != 0) {
        Serial.println("[getValue] 에러 발생!");
        Serial.printf("Error, msg: %s, code: %d\n", aClient.lastError().message().c_str(), aClient.lastError().code());
    }

    Serial.print("[getValue] 최종 값: ");
    Serial.println(value);

    return value;
}


void process_data(AsyncResult &aResult)
{
    // Exits when no result available when calling from the loop.
    if (!aResult.isResult())
        return;
    if (aResult.isEvent())
        Serial.printf("Event task: %s, msg: %s, code: %d\n", aResult.uid().c_str(), aResult.eventLog().message().c_str(), aResult.eventLog().code());
    if (aResult.isDebug())
        Serial.printf("Debug task: %s, msg: %s\n", aResult.uid().c_str(), aResult.debug().c_str());
    if (aResult.isError())
        Serial.printf("Error task: %s, msg: %s, code: %d\n", aResult.uid().c_str(), aResult.error().message().c_str(), aResult.error().code());
    if (aResult.available())
        Serial.printf("task: %s, payload: %s\n", aResult.uid().c_str(), aResult.c_str());
}
void auth_debug_print(AsyncResult &aResult)
{
    if (aResult.isEvent())
        Firebase.printf("Event task: %s, msg: %s, code: %d\n", aResult.uid().c_str(), aResult.eventLog().message().c_str(), aResult.eventLog().code());
    if (aResult.isDebug())
        Firebase.printf("Debug task: %s, msg: %s\n", aResult.uid().c_str(), aResult.debug().c_str());
    if (aResult.isError())
        Firebase.printf("Error task: %s, msg: %s, code: %d\n", aResult.uid().c_str(), aResult.error().message().c_str(), aResult.error().code());
}
```

***

### 8. 결과

https://github.com/user-attachments/assets/29f160f3-45f5-4d5c-9974-4499a7936619

***

# 실습 2 조도센서

![image](https://github.com/user-attachments/assets/aa07c57f-ff83-46f4-b2e5-e130d97ad4b6)

### 1. 코드작성
```cpp
int sensorPin = 34;
int value = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  value = analogRead(sensorPin);

  Serial.println(value);

  delay(500);
}
```

2. 결과

https://github.com/user-attachments/assets/a2f94cae-0452-423b-ad63-39666e9b01a7

***

# 실습 3 Firebase에 조도와 현재시간 업로드

### 1. 코드 작성
```cpp
#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <time.h>
#include <FirebaseClient.h>

template<typename T>

#define WIFI_SSID ""
#define WIFI_PASSWORD ""

#define DATABASE_URL ""
#define API_KEY ""

void process_data(AsyncResult& aResult);
void show_status(bool status);
void auth_debug_print(AsyncResult& aResult);

WiFiClientSecure ssl_client;
using AsyncClient = AsyncClientClass;
AsyncClient aClient(ssl_client);

UserAccount user(API_KEY);
FirebaseApp app;
RealtimeDatabase Database;
AsyncResult databaseResult;

String databasePath = "/room1";
String sensorPath = "lightsensor";
String timePath = "timestamp";

int sensorPin = 34;
time_t now;

void setup()
{
    Serial.begin(115200);

    setupWifi(WIFI_SSID, WIFI_PASSWORD);
    setupTime("pool.ntp.org");
    setFirebase();

    Serial.println("waiting for ready...");
    while (!app.ready()) {}

    Serial.println("setup() is done");
}
void loop()
{
    app.loop();
    if (app.ready())
    {
        int timestamp = time(&now);

        String parentPath = databasePath + "/" + String(timestamp);
        String arr[] = {
            write(sensorPath, String(analogRead(sensorPin))),
            write(timePath, String(timestamp))
        };
        object_t json = wrap(2, arr);

        if (Database.set<object_t>(aClient, parentPath, json)){}
        else
        {
            Serial.print("update failed: ");
            Serial.println(parentPath);
            Serial.println(json);
        }
    }
    delay(10000);
}

void setupWifi(String ssid, String password)
{
    delay(10);
    Serial.println("");
    Serial.print("연결 중인 Wi-Fi: ");
    Serial.println(ssid);

    WiFi.begin(ssid, password);

    while (WiFi.status() != WL_CONNECTED)
    {
        // delay(500);
        Serial.print(".");
    }
    Serial.println("");

    Serial.println("Wi-Fi 연결됨");
    Serial.println("IP 주소: ");
    Serial.println(WiFi.localIP());
}
void setFirebase()
{
    Firebase.printf("Firebase Client v%s\n", FIREBASE_CLIENT_VERSION);
    ssl_client.setInsecure();

    Serial.println("Initializing app...");
    signup(aClient, app, getAuth(user), auth_debug_print, "🔐 authTask");
    app.getApp<RealtimeDatabase>(Database);
    Database.url(DATABASE_URL);
}
void setupTime(const char* ntpURL)
{
    configTime(0, 0, ntpURL);
    Serial.println("Synchronizing time");
    while (time(nullptr) < 100000)
    {
        delay(500);
        now = time(nullptr);
        Serial.print(ctime(&now));
    }
    Serial.print("\nTime synchronized: ");
    Serial.println(ctime(&now));
}

String write(String key, String data)
{
    key = "\"" + key + "\"";
    data = "\"" + data + "\"";
    return key + ":" + data;
}
object_t wrap(int length, String arr[])
{
    String str = arr[0];
    for (int i = 1; i < length; i++)
    {
        str += ", " + arr[i];
    }
    return object_t("{" + str + "}");
}
void auth_debug_print(AsyncResult &aResult)
{
    if (aResult.isEvent())
        Firebase.printf("Event task: %s, msg: %s, code: %d\n", aResult.uid().c_str(), aResult.eventLog().message().c_str(), aResult.eventLog().code());
    if (aResult.isDebug())
        Firebase.printf("Debug task: %s, msg: %s\n", aResult.uid().c_str(), aResult.debug().c_str());
    if (aResult.isError())
        Firebase.printf("Error task: %s, msg: %s, code: %d\n", aResult.uid().c_str(), aResult.error().message().c_str(), aResult.error().code());
}
```

***

### 2. 결과

![image](https://github.com/user-attachments/assets/62477c90-09e9-4f65-8c9a-aee5c1af32a2)


***

# 실습 4 HTML을 통한 시간별 조도 그래프

### 1. 앱 추가

![image](https://github.com/user-attachments/assets/8f56d938-8ed6-4e1f-a8e7-7e55100c81ab)

***

### 2.앱 등록

![image](https://github.com/user-attachments/assets/d9d1e588-af3f-4283-8b5a-62396a11779c)

***

### 3. 앱 설정

![image](https://github.com/user-attachments/assets/929da690-cd14-4a3b-b9fa-aca3c886b6ff)

***

### 4. 코드작성(메모장에 index.html 로 저장)

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8" />
    <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
    <meta http-equiv="Pragma" content="no-cache" />
    <meta http-equiv="Expires" content="0" />
    <title>ESP 데이터 기록 Firebase 앱</title>
    <style>
        #chart_div {
            width: 1200px;
            height: 500px;
        }
        #gauge_div {
            height: 300px;
        }
        div {
            display: table;
            margin-right: auto;
            margin-left: auto;
        }
    </style>

    <!-- Firebase SDK (v8 방식) -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

    <script>
      const firebaseConfig = {
        apiKey: "AIzaSyBS--TERURGIuUY902P0vXrwi-N-jx8NsQ",
        authDomain: "esp32-led-a8553.firebaseapp.com",
        databaseURL: "https://esp32-led-a8553-default-rtdb.firebaseio.com",
        projectId: "esp32-led-a8553",
        storageBucket: "esp32-led-a8553.appspot.com",
        messagingSenderId: "450034958020",
        appId: "1:450034958020:web:d861ece4eb112ce4769391"
      };
      firebase.initializeApp(firebaseConfig);
    </script>
</head>
<body>
    <div>
        <div id="chart_div"></div>
    </div>
    <div>
        <div id="gauge_div"></div>
    </div>

    <script src="https://www.gstatic.com/charts/loader.js"></script>
    <script>
        google.charts.load('current', {
            packages: ['corechart', 'line', 'gauge']
        });
        google.charts.setOnLoadCallback(drawChart);

        function drawChart() {
            let data = google.visualization.arrayToDataTable([
                ['Time', 'Light Sensor'],
                ["00:00", 0],
            ]);

            let gauge_data = google.visualization.arrayToDataTable([
                ['Label', 'Value'],
                ['Light', 0]
            ]);

            let options = {
                max: 2048,
                hAxis: {},
                vAxis: {}
            };

            let chart = new google.visualization.LineChart(
                document.getElementById('chart_div')
            );
            chart.draw(data, options);

            let gauge_chart = new google.visualization.Gauge(
                document.getElementById('gauge_div')
            );
            gauge_chart.draw(gauge_data, options);

            var dbRef = firebase.database().ref('room1');
            let maxDatas = 50;

            dbRef.orderByKey().limitToLast(maxDatas).on('child_added', snapshot => {
                var jsonData = snapshot.val();
                var lightsensor = Number(jsonData.lightsensor);
                var timestamp = epochToDateTime(jsonData.timestamp);

                if (data.getNumberOfRows() > maxDatas) {
                    data.removeRows(0, data.getNumberOfRows() - maxDatas);
                }
                data.addRow([timestamp, lightsensor]);
                chart.draw(data, options);

                gauge_data.setValue(0, 1, lightsensor);
                gauge_chart.draw(gauge_data, options);
            });
        }

        function epochToJsDate(epochTime){
            return new Date(epochTime * 1000);
        }

        function epochToDateTime(epochTime) {
            var epochDate = new Date(epochToJsDate(epochTime));
            var dateTime =
                ("00" + epochDate.getHours()).slice(-2) +
                ":" +
                ("00" + epochDate.getMinutes()).slice(-2);
            return dateTime;
        }
    </script>
</body>
</html>

```

***

5. 결과

![image](https://github.com/user-attachments/assets/fb62de22-e7d2-4af6-8eeb-446c135271d7)

***

# 실습 5
### 1. [CLI](https://firebase.google.com/docs/cli?hl=ko) 다운

![image](https://github.com/user-attachments/assets/8750510d-53c8-49e0-8cb5-0c0acf3eeba3)

***

### 2. 설정
![image](https://github.com/user-attachments/assets/fe4ce18f-ad7e-4b4c-ba8e-41107e306454)
![image](https://github.com/user-attachments/assets/8858a337-d582-4f67-bb54-263b9479ecf5)

***

### 3. 결과

![image](https://github.com/user-attachments/assets/1e1e8ece-a831-4456-9dc3-2aa615e5fe70)

