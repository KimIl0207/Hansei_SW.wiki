* 목차

  * [MQTT](#mqtt)
  * [초음파 센서](#초음파-센서)
    * [초음파 센서 Publisher](#초음파-센서-publisher)
  * [능동 부저](#능동-부저)
    * [부저 상태 Subscriber](#부저-상태-subscriber)
  * [QoS](#qos)
***
# MQTT
![image](https://github.com/KimIl0207/Hansei_SW/assets/91441630/0befc1ce-5e27-4675-a1b2-65e153905f82)

MQTT(Message Queuing Telemetry Transport)는 저대역폭 환경에서 M2M(Machine to Machine) 원격 측정을 위해 설계된 ISO 표준 발행 구독 기반의 메시징 프로토콜이다.<br>

MQTT의 특징은 다음과 같다.
* 최소한의 리소스가 필요하므로 가볍고 효율적임
* 무수한 디바이스에 연결할 수 있는 확장성
* 신뢰할 수 있는 연결과 소요 시간을 통한 신뢰성
* 손쉬운 암호화와 최신 인증 프로토콜을 사용한 보안
* 다양한 개발언어 클라이언트의 우수한 지원 능력

## publish/subscribe

Pub : 주제(topic)에 발행하는 동작을 나타냅니다.    
Sub : 관심 주제(topic)를 구독(subscribe) 하여 해당 주제로 발행된 메시지를 수신하는 동작을 나타냅니다.

***

# 초음파 센서
![image](https://github.com/KimIl0207/Hansei_SW/assets/91441630/5ee10959-efa9-4ca2-afb5-cfaf0c4383f7)

초음파 센서를 통해 물체와의 거리를 측정할 수 있다. 아래의 코드를 실행 후 센서의 감지 범위에 물체를 이리저리 움직이면 1초 단위로 거리를 측정해 시리얼 모니터에 출력된다.


```C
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
```
![초음파센서 결과값](https://github.com/KimIl0207/Hansei_SW/assets/91441630/83509934-92d5-451b-994e-5bf77955d4e8)


위와 같이 초음파 센서가 거리를 측정하고 그 값을 시리얼 모니터에 출력한다.


---
## 초음파 센서 Publisher


MQTT 통신 관련 기능을 제공해줄 라이브러리를 설치한다.

![publisher](https://github.com/KimIl0207/Hansei_SW/assets/91441630/09d96986-e2c4-4f51-afa3-805ce4fff18f)

설치한 후 아래와 같은 코드를 업로드하여 핸드폰으로 결과를 볼 수 있다.
```C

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

결과를 보기 위한 IoT MQTT Panel 앱을 다운받는다.

![KakaoTalk_20240702_170837377](https://github.com/KimIl0207/Hansei_SW/assets/91441630/e16bbf4e-0955-4d1f-bf78-d7988d562855)

앱 실행 후 초음파센서 패널을 생성한다.

<img src="https://github.com/KimIl0207/Hansei_SW/assets/91441630/5528c5d5-f05c-4130-92ef-fcadb8807d48" width="300" height="600"/>
<img src="https://github.com/KimIl0207/Hansei_SW/assets/91441630/d0ce3c62-ce3e-48f1-a1ed-1607807dab82" width="300" height="600"/>
<img src="https://github.com/KimIl0207/Hansei_SW/assets/91441630/3b501c5d-8e8f-472a-8e76-ae7374a955bd" width="300" height="600"/>
<img src="https://github.com/KimIl0207/Hansei_SW/assets/91441630/bfee6197-4741-46cb-9210-5f36dd359b90" width="300" height="600"/>


패널을 생성 한 후 센서 값을 표시해줄 텍스트 위젯을 생성한다.
 
<img src="https://github.com/KimIl0207/Hansei_SW/assets/91441630/f28a77df-6711-421d-b59f-a0e716642c8f" width="300" height="600"/>
<img src="https://github.com/KimIl0207/Hansei_SW/assets/91441630/c2f1dfe7-6101-40f6-b400-5881ada19517" width="300" height="600"/>


아래와 같이 센서 값이 핸드폰에 출력이 된다.


<img src="https://github.com/KimIl0207/Hansei_SW/assets/91441630/7e1246cd-2d40-4af6-a0c5-e2e8f1e568a8" width="300" height="600"/>


***
# 능동 부저
<img src="https://github.com/KimIl0207/Hansei_SW/assets/91441630/1e3e5879-a521-4355-bb16-b6dd0570d23b" width="300" height="300"/>

부저를 통해 소리를 낼 수 있다. 자체적인 진동체를 가지고 있어서 전원만 들어온다면 소리가 난다.<br>
아래의 코드를 실행하면 장치에 전원이 들어온다.

```C
const int buzzerPin = 2; //led 핀 번호 설정
 
void setup (){
  pinMode (buzzerPin,OUTPUT );//buzzerPin 을 출력으로 설정
}
 
void loop (){
  digitalWrite (buzzerPin, HIGH ); //buzzerPin 에 HIGH 값 쓰기
  delay (500 ); // 0.5 초 기다리기
  digitalWrite (buzzerPin, LOW ); //buzzerPin 에 LOW 값 쓰기
  delay (1000 ); // 1 초 기다리기
}
digitalWrite(buzzerPin, HIGH); : buzzerPin에 HIGH(전압이 가해진 상태)를 설정하여 부저를 켭니다.   
delay(500);: 0.5초 동안 기다립니다.   
digitalWrite(buzzerPin, LOW); : buzzerPin에 LOW(전압이 가해지지 않은 상태)를 설정하여 부저를 끕니다.   
delay(1000); : 1초 동안 기다립니다. 
```

아래와 같이 코드를 실행하면 부저가 일정 간격으로 소리를 내고 멈추기를 반복한다.

https://github.com/KimIl0207/Hansei_SW/assets/91441630/f14b2e4a-df18-4377-bb9f-3d6bfbdf4b6a


***
## 부저 상태 Subscriber

아래의 코드로 부저도 Publisher를 실습해보겠다. 
```C
#include <WiFi.h>
#include <PubSubClient.h>
 
const char* ssid = "sh";
const char* password = "11223344";

const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883 ;
const char * mqttTopic = "user/esp32/buzzer"; // 사용자에 맞게 변경
const int buzzerPin = 2 ; // 부저에 연결된 GPIO 핀 번호
 
WiFiClient espClient;
PubSubClient client(espClient);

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
 
void setup(){
    // 시리얼 통신 초기화
  Serial.begin(115200);
  // Wi-Fi 연결 설정
  setup_wifi();

  client.setServer(mqtt_server, mqttPort);
  client.setCallback(callback);
 
  // 부저 핀을 출력 모드로 설정
  pinMode(buzzerPin,OUTPUT);
}
 
void loop(){
  if(!client.connected()){
    reconnect();
  }
  client.loop();//MQTT 클라이언트를 유지하기 위해 호출
}
 
void callback(char*topic , byte *payload , unsigned int length){
  Serial.print("Receivedmessage: ");
  Serial.print(topic);
  Serial.print(" ");
  for(int i = 0 ; i <length;i++){
    Serial.print((char)payload[i]);
  }
  Serial.println();
 
  if(strcmp(topic, mqttTopic)== 0){
    if(payload[0] == '1'){
     // 부저를 켜는 코드 작성
     digitalWrite(buzzerPin, HIGH); 
    }else if(payload[0] == '0'){
     // 부저를 끄는 코드 작성
     digitalWrite(buzzerPin, LOW); 
    }
  }
}
 
void reconnect(){
  while(!client.connected()){
    Serial.print("Connectingto MQTT Broker...");
   String clientId = "ESP32Client-";
   clientId += String(random(0xffff), HEX);
    if(client.connect(clientId.c_str())){
     Serial.println("Connected to MQTT Broker");
     client.subscribe(mqttTopic);
    }else {
     Serial.print("Failed, rc=");
     Serial.print(client.state());
     Serial.println("Retrying in 5 seconds...");
     delay(5000);
    }
  }
}
```
초음파센서에 부저를 추가하겠다.

<img src="https://github.com/KimIl0207/Hansei_SW/assets/91441630/2b2ae55d-3937-4075-9ed9-cbb5d624c9f8" width="300" height="600"/>
<img src="https://github.com/KimIl0207/Hansei_SW/assets/91441630/3f67fd38-8b7b-4d1d-97cd-b6f2d690b4c8" width="300" height="600"/>

아래와 같이 부저가 생성되면 패널을 생성한다.

<img src="https://github.com/KimIl0207/Hansei_SW/assets/91441630/da9dd6df-4ca7-4277-9e4f-ad9a4439522b" width="300" height="600"/>
<img src="https://github.com/KimIl0207/Hansei_SW/assets/91441630/38b1fef2-427f-478c-b0b8-438816a6bc75" width="300" height="600"/>
<img src="https://github.com/KimIl0207/Hansei_SW/assets/91441630/c8616545-b50c-435e-a147-3c918c0e5374" width="300" height="600"/>

부저 패널의 생성한 뒤 스위치를 이용하여 실행할 수 있다.

https://github.com/KimIl0207/Hansei_SW/assets/91441630/ceb9f532-7524-46bd-84b2-2482cfbe95e3


# QoS
***
 QoS(Quality of Service, 서비스 품질)는 MQTT의 특징 중 하나인 신뢰성과 연관되어 있다. 응용 프로그램, 사용자, 데이터 흐름 등에 우선 순위를 정하여 데이터 전송에 특정 수준의 성능을 보장하기 위한 능력인 QoS Level이 존재한다.
QoS Level은 아래의 3가지로 정의한다.
* QoS 0 : At most once - Fire & Forgot
QoS Level 0에서는 메시지를 전송(Publish)한 뒤, Publish Event를 잊는다. 즉, 전송한 메시지를 관리하지 않기 때문에 한번에 전송이 성공하지 않는다면 재전송 등이 발생하지 않으며 Publish Event가 실패하는 것으로 통신이 마무리 된다.
* QoS 1 : At least once
QoS Level 1에서는 전송(Publish)한 메시지가 최소 1회 전달된다. 일반적인 경우, 1번 메시지를 보내게 되며 Publish를 한 Client는 PUBACK packet을 받음으로써 전송한 메시지가 정상적으로 전달되었음을 알게 된다. 하지만, 메시지를 전송한 Client가 PUBACK을 받지 못하는 경우, Client는 Publish가 실패했다고 판단하여 QoS Level의 기준에 맞춰 다시 한번 메시지를 전송하게 된다. 이 때, 메시지를 수신하는 대상은 동일한 메시지를 2번 전달받게 되는 경우가 발생하기 때문에 QoS Level 1에서는 최소 1번 메시지가 전달되는 상황이 발생한다.
* QoS 2: Exactly once
QoS Level 2에서는 PUBACK의 과정을 3-Way Hand Shaking하여 통신으로 주고받는 메시지가 정확하게 1번만 발생하도록 하였다. QoS Level 1에서는 Publish <-> PUBACK의 이벤트로 메시지의 전송과 전송 완료에 대한 이벤트를 구분하게 되었다. 하지만, QoS Level 2에서는 MQTT Broker가 메시지의 정상 수신 및 발신 여부를 확인함으로써 1회의 통신이 가능하도록 강제하고 있다. Client가 메시지를 Publish 하고, Broker는 이 메시지를 수신자에게 전달한다. Broker는 Client에게 메시지가 전달되었음을 알리는 PUBREC(Publish Recevied) 이벤트를 보낸다. PUBREC 이벤트를 catch한 Client는 다시 Broker에 PUBREL(Publish Release) 메시지를 보내서 Broker에서 저장 중이던 메시지를 삭제한다. 마지막으로 메시지를 정상종료 한 뒤, PUBCOMPLETE 이벤트로 해당 통신을 종료한다.
***