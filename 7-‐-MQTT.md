* 목차

  * [MQTT](#mqtt)
  * [초음파 센서](#초음파-센서)
    * [초음파 센서 Publisher](#초음파-센서-publisher)
  * [능동 부저](#능동-부저)
    * [능동 부저 Subscriber](#능동-부저-subscriber)
---
# MQTT
![image](https://github.com/KimIl0207/Hansei_SW/assets/91441630/0befc1ce-5e27-4675-a1b2-65e153905f82)

* MQTT(Message Queuing Telemetry Transport)는 저대역폭 환경에서 M2M(Machine to Machine) 원격 측정을 위해 설계된 ISO 표준 발행 구독 기반의 메시징 프로토콜이다.<br>
MQTT의 특징은 다음과 같다.
* 최소한의 리소스가 필요하므로 가볍고 효율적임
* 무수한 디바이스에 연결할 수 있는 확장성
* 신뢰할 수 있는 연결과 소요 시간을 통한 신뢰성
* 손쉬운 암호화와 최신 인증 프로토콜을 사용한 보안
* 다양한 개발언어 클라이언트의 우수한 지원 능력
---
# 초음파 센서
![image](https://github.com/KimIl0207/Hansei_SW/assets/91441630/5ee10959-efa9-4ca2-afb5-cfaf0c4383f7)

* 초음파 센서를 통해 물체와의 거리를 측정할 수 있다. 아래의 코드를 실행 후 센서의 감지 범위에 물체를 이리저리 움직이면 1초 단위로 거리를 측정해 시리얼 모니터에 출력된다.<br>
XX:XX:XX.XXX(시간) -> 거리: X.XX(cm) X.XX(inch) 형식의 결과가 출력되었다.

```C++
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}
---
## 초음파 센서 Publisher
```C++
#include <WiFi.h>          //Wi-Fi 연결 관련 라이브러리
#include <PubSubClient.h>  //MQTT 프로토콜을 사용하기 위한 라이브러리

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "SH";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "qqwweerr";  // 사용하는 WiFi 네트워크 비밀번호

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqttPort);

  pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
  // 트리거 핀 초기화
  pinMode(trigPin, OUTPUT);
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
}

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // 클라이언트가 메시지를 처리하고 서버와 연결 유지
  client.loop();

  long now = millis();
  if (now - lastMsgTime > 1000) {  //1초 간격
    lastMsgTime = now;
    // 초음파 센서 값을 읽어옵니다.
    float sensorValue = readUltrasonicSensor();
    char sensorString[8];
    dtostrf(sensorValue, 1, 2, sensorString);
    client.publish("user1/esp32/ultra", sensorString);
  }
}

float readUltrasonicSensor() {
  // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 에코 핀에서 펄스의 지속 시간을 측정합니다.
  pinMode(echoPin, INPUT);
  float duration = pulseIn(echoPin, HIGH);

  // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
  float distance = duration * 0.0343 / 2.0;

  return distance;
}
```
---
# 능동 부저
![image](https://github.com/KimIl0207/Hansei_SW/assets/91441630/b8e25e2e-01da-4d79-a6a4-89c7986ef6e1)

* 부저를 통해 소리를 낼 수 있다. 자체적인 진동체를 가지고 있어서 전원만 들어온다면 소리가 난다.<br>
아래의 코드를 실행하면 장치에 전원이 들어온다.
---
## 능동 부저 Subscriber