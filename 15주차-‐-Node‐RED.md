# 📌  강의 요약

## 1. Node-RED 개요
- IBM이 개발한 **오픈소스 서버 측 프로그래밍 도구**
- Node.js 기반에서 동작하며, **시각적 프로그래밍 방식**을 제공 (드래그 앤 드롭)
- **IoT 애플리케이션의 프로토타입 개발**에 매우 유용함

## 2. 주요 특징
- **노드(Node)** 단위 구성, 노드들을 연결해 **Flow**라는 하나의 프로그램 단위를 형성
- 기본 제공 노드 + 다양한 오픈소스 노드(2600개 이상, 현재는 더 많음)
- **GUI(그래픽 유저 인터페이스) 기능**: 대시보드로 데이터 시각화 가능
- **딥러닝 기능 노드**도 존재하여 AI 프로젝트에도 활용 가능

## 3. 활용 사례
- **센서 모니터링 및 액추에이터 제어** 등 IoT 서버 역할 수행
- 외부 API 연동, 오픈 API 통신, 데이터 시각화
- **간단한 자바스크립트 코드** 작성 필요할 수 있음

## 4. 개발 환경
- Node.js 기반 → 자바스크립트 사용
- **로코드(Low-code) 방식**으로 코딩 비숙련자도 접근 가능
- 다양한 OS 지원: Windows, Linux, Raspberry Pi 등
- **브라우저에서 직접 개발 및 대시보드 확인 가능**

## 5. 실습 및 설치
- 수업에서는 **ESP32** 디바이스와 PC를 서버로 사용
- 설치는 제공된 링크 참고하여 개별적으로 진행
- IoT 통신에는 **MQTT 프로토콜** 사용 → Mosquitto 브로커 설치 예정

## 6. 결론 및 장점
- 빠른 프로토타입 제작에 적합: **타당성 검증용으로 유리**
- 자바스크립트는 C++ 유사, 초급 수준만 알면 충분
- **졸업 프로젝트, 소규모 팀 개발**에 매우 적합
- 라즈베리파이 활용 시 저렴하고 효율적

---

# 실습

### 1. [node.js](https://nodejs.org/ko) 설치

![image](https://github.com/user-attachments/assets/976d8da7-261e-4eaf-90d7-b068fa7202c2)

### 2. cmd 실행 후 node-red 입력, URL 실습 페이지 실행

![image](https://github.com/user-attachments/assets/583681ec-6586-4479-a9f4-0fe28553b563)

### 3. inject와 debug 노드를 가져와 연결

![image](https://github.com/user-attachments/assets/f500b64c-1733-42da-8364-bfab803512a4)

### 4. 노드로 정보 변경(타입선택 및 반복설정 가능)

![image](https://github.com/user-attachments/assets/4fc9196b-21e6-48cd-b4d7-c848cbe374f1)

![image](https://github.com/user-attachments/assets/417ca511-e4e6-473c-8f52-42b6c14f05f1)

![image](https://github.com/user-attachments/assets/0e2d8ed5-72a4-42a5-a447-8e06dd524dd9)

![image](https://github.com/user-attachments/assets/1f8514b9-4a80-4630-8aca-71f5969f59c3)

### 5. 실습결과

![image](https://github.com/user-attachments/assets/e1314415-ef81-407f-ac14-5a251bef2ba7)


***

# 실습2. 메시지 객체 출력

### 1. 메시지 객체 생성

![image](https://github.com/user-attachments/assets/153e1118-8271-48f7-bee2-eb705e2271ca)

![image](https://github.com/user-attachments/assets/8b9d1fea-5652-473c-8153-1caf2bfc5bd8)

### 2. 실습결과

![image](https://github.com/user-attachments/assets/3a52c4ef-2dd2-4d35-a5cd-86cb0b579192)

***

# 실습3. 각 속성값 전달

### 1. 노드 설정 및 디버그 추가

![image](https://github.com/user-attachments/assets/ed8683b1-d2a5-4790-b6df-5e384c38b85a)

![image](https://github.com/user-attachments/assets/34c32758-a2f5-42d0-8705-21e7c7b61588)

![image](https://github.com/user-attachments/assets/b938a10e-e014-4dc6-b037-dec43aea0071)

![image](https://github.com/user-attachments/assets/380c8f9d-2821-4f7f-866a-168401f08a6a)

![image](https://github.com/user-attachments/assets/2f703612-5e13-461e-aae6-65e6f76c7cfe)

### 2. 실습결과

![image](https://github.com/user-attachments/assets/1faf8b60-5124-46d4-ac47-1894bfa4966f)

***

# 실습4. function 노드

### 1. 노드 및 디버그 설정

![image](https://github.com/user-attachments/assets/d9be55e3-5524-4578-bbb6-b732b54bba1c)

![image](https://github.com/user-attachments/assets/c518419e-072e-4438-8210-7b102a827112)

### 2. 함수 설정

![image](https://github.com/user-attachments/assets/2553dd39-948d-4aba-b819-f18a859c2b75)

### 3. 실습결과

![image](https://github.com/user-attachments/assets/cf7e4b9a-8eb2-457c-ae26-9ea9e1ed4589)

***

# 실습5. 덧셈처리

### 1. 노드 및 함수 설정

![image](https://github.com/user-attachments/assets/b854ab95-d216-4f30-9ba7-9dbbf1be27f3)

![image](https://github.com/user-attachments/assets/340ce6d9-6322-45c1-9ceb-24739a999f5d)

### 2. 실습결과

![image](https://github.com/user-attachments/assets/a4feebe9-84b9-41b8-b685-4f2697f19bbe)