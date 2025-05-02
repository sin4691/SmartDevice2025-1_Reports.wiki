📌 1. 통신 프로토콜 개요
🌐 주요 프로토콜
HTTPS: 보안이 적용된 HTTP. SSL/TLS 기반.

MQTT: IoT에 최적화된 경량 메시징 프로토콜.

비동기 구조 (Pub/Sub)

**중간 서버(Broker)**를 통해 통신

데이터 손실 가능성을 줄이기 위한 QoS 설정 지원

🔐 HTTPS 보안 개념
평문(Plaintext)을 암호화하여 전송 (Ciphertext)

암호화 키(T)를 공유해야 해독 가능

대칭 키 문제점: 키 분배 시 보안 위협 발생

공개 키 방식(RSA 등): 키 분배 문제 해결 가능, 전자서명 가능

🔑 2. MQTT 개념 요약
🧱 핵심 구성요소
Broker (중개 서버): mosquitto.org 등 사용 가능

Publisher: 데이터를 발행하는 측 (ex. 센서)

Subscriber: 데이터를 구독하는 측 (ex. 앱, PC)

Topic: 메시지를 구분하는 고유 경로

Payload: 전달되는 메시지 내용 (실제 값)

📡 MQTT 메시지 흐름
디바이스(ESP32)가 거리 데이터를 센서로 측정

client.publish(topic, payload) 방식으로 Broker에 전송

앱(예: MQTT Dashboard)이 해당 Topic을 subscribe 하여 값 수신