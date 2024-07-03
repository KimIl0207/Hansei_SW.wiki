
**실습 예제**

* 간단한 웹 서버

* web server를 활용한 활용한 내부 LED 점등
  * web server를 활용한 활용한 내부 LED 점등
  * web server를 활용한 활용한 내부 LED 점등2

* web server를 활용한 DH11 온습도 표시
  * 아두이노 IDE만을 사용한 온습도 표시
  * web server를 활용한 DH11 온습도 표시

* 외부 접속 web서버 'Ngrok'을 활용한 DH11 온습도 표시

***

# 실습예제

## 간단한 웹 서버

(코드)

```C
#include <WiFi.h>       //Wi-Fi 라이브러리를 포함합니다.
#include <WebServer.h>  // WebServer 라이브러리를 포함합니다.

const char* ssid = "SK_WiFiGIGA088B";    // 연결할 Wi-Fi의 SSID를 입력합니다.
const char* password = "1702094758";     // Wi-Fi의 비밀번호를 입력합니다.
// 포트 번호80을 사용하여 WebServer 객체를 생성합니다.
WebServer server(80);

void handleRoot() {
  //"/" 경로에 대한 요청을 처리하는 핸들러 함수입니다.
  server.send(200, "text/plain", "HellofromESP32!");
}

void setup() {
  Serial.begin(115200); // 시리얼 통신을 초기화합니다.

  WiFi.begin(ssid, password); // WiFi에 연결합니다.
  Serial.println("Connected to WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }
  //"/" 경로에 대한 요청을 handleRoot() 함수로 처리합니다.
  server.on("/", handleRoot);
  // Wi-Fi 연결이 완료될 때까지 대기합니다.
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("WiFi connected.");
  Serial.println("IP address:");
  Serial.println(WiFi.localIP()); // Wi-Fi의 로컬IP 주소를 출력합니다.

  server.begin(); // 서버를 시작합니다.
}

void loop() {
  server.handleClient(); // Client의 요청을 처리합니다.
}
```
> Wi-Fi 연결 후 IP 주소 받기

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/4932c938-0e94-4186-89b1-c88fd3451383)

> 간단한 웹 서버 실행 결과

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/6db95c52-f7bf-48a2-b2bd-363fe319d65c)



## web server를 활용한 활용한 내부 LED 점등 (1)

이번 예제는 ESP32의 내장 LED를 제어하는 웹페이지를 구현하는 실습이다.

> 코드를 작성하고 실행하기 이전에, ESPAsyncWebSrv 라이브러리를 설치해준다.

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/23e0e4a4-8a81-447d-8a04-5c0b5efd675d)

(코드)

```C
// Import required libraries
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>

const char* ssid = "전성재의 iPhone";          // WiFi 네트워크 이름
const char* password = "banted132564!";  // WiFi 비밀번호

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <style>
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  </style>
</head>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
</html>
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var){
  //Serial.println(var);
  if(var == "STATE")
  {
    return output2State;
  }
  if(var == "BUTTON"){
    String buttons = "";
    
    if (output2State == "off")
    {
      buttons += "<p><a href=\"/2/on\"> \
                  <button class=\"button\">ON</button></a></p>";
    }
    else
    {
      buttons += "<p><a href=\"/2/off\"> \
                  <button class=\"button button2\">OFF</button></a></p>";
    }
    return buttons;
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);
  
  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
  
  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on 
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  
  // Start server
  server.begin();
}

void loop() {
}
```

(출력)

디버깅에 성공하면 시리얼 모니터에 뜨는 IP를 브라우저 주소 입력창에 작성하면 된다.

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/d17bc3dd-9e7e-46bb-93c0-bfbcbd5364d8)

> On 일때

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/56602e3d-3780-4f33-bba4-445e8aee68c5)

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/9834fc99-4953-45f4-a161-d9d44eb4b676)


>Off 일때

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/3f775f33-abf9-47ca-b3e0-862d9b7aa7a2)

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/1ee3a4aa-e994-4292-9c89-95ce9d037abb)



***

## web server를 활용한 활용한 내부 LED 점등2 (2)

> 코드를 작성하고 실행하기 이전에, ESPAsyncWebServer 라이브러리를 설치해준다.

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/2d04194b-14e1-4bc4-beaa-f7be75d12eb3)

(코드)

```C
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>

const char* ssid = "전성재의 iPhone";          // WiFi 네트워크 이름
const char* password = "banted132564!";  // WiFi 비밀번호

String output2State = "off";  // GPIO 핀의 초기 상태
const int output2 = 2;        // GPIO 핀 번호

AsyncWebServer server(80);    // 서버 포트 설정

void setup() {
  Serial.begin(115200);
  pinMode(output2, OUTPUT);   // GPIO 핀을 출력으로 설정
  digitalWrite(output2, LOW); // 초기 상태를 LOW로 설정

  // WiFi에 연결
  WiFi.begin(ssid, password);
  Serial.print("WiFi 연결 중");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.print("연결된 WiFi 네트워크: ");
  Serial.println(WiFi.SSID());
  Serial.print("IP 주소: ");
  Serial.println(WiFi.localIP());

  // 루트 경로 설정
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request) {
    String message = "GPIO 2 현재 상태: " + output2State;
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  // GPIO 핀 ON 설정 경로
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    String message = "GPIO 2 변경됨: ON";
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  // GPIO 핀 OFF 설정 경로
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    String message = "GPIO 2 변경됨: OFF";
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  server.begin();  // 웹 서버 시작
}

void loop() {
}
```

디버깅에 성공하면 시리얼 모니터에 뜨는 IP를 브라우저 주소 입력창에 작성하면 된다.

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/53a1a4c2-98e9-4039-9a67-14d8b5ffda15)

> 연결화면

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/c2113cff-1f49-4d88-8c31-d0bb7846d82a)

> On 설정시 모습

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/6d6417ce-a497-4eb6-96cf-4586a7b19713)

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/3b62df15-faed-4bb3-a8db-a818837a590c)

> Off 설정 시 모습

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/38c2d805-88b1-4a6d-bd7f-ea7ccffa98ff)

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/ba010a27-5907-46cc-8794-d6b7b4267d00)



***

## web server를 활용한 DH11 온습도 표시 (3)

> 이번 실습의 준비물과 연결법을 먼저 알아보자
> 이번 실습은 아두이노 IDE만을 사용한 온습도 표시와 web server를 활용한 DH11 온습도 표시를 진행 할 것이다.

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/00489231-271d-4b14-bb54-81eeb9401e77)

해당 사진에 나온듯이 보드에 DH11 센서를 연결하여 준비해주자.

실습 코드를 작성하기 전에 DHT sensor library를 설치해주자

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/290d1a01-6fb6-4796-8d4b-0387dc43b0a0)

## 아두이노 IDE만을 사용한 온습도 표시

(코드)

```C
#include <DHT.h>

#define DHTPIN 18          // DHT11 센서에 연결된 핀 번호
#define DHTTYPE DHT11     // DHT 센서 유형

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
}

void loop() {
  delay(2000);  // 2초마다 센서 값을 읽습니다.

  // 온도 및 습도 값 읽기
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();

  // 센서 값 출력
  Serial.print("온도: ");
  Serial.print(temperature);
  Serial.print(" °C, 습도: ");
  Serial.print(humidity);
  Serial.println(" %");
}
```

컴파일 이후 이런 화면이 출력된다면 성공이다.

> 온습도 센서에 입김을 불었을 때 표시값이 사진처럼 달라지는지 확인해보자

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/29106623-1dce-43e7-937c-93c1b410b1c3)


***

## web server를 활용한 DH11 온습도 표시

> 웹서버를 이용한 온습도 실습 이전에 먼저 아두이노 IDE 자체만으로 실행해보자

(코드)

```C
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

const char* ssid = "전성재의 iPhone";          // WiFi 네트워크 이름
const char* password = "banted132564!";  // WiFi 비밀번호

#define DHTPIN 18     // DHT 센서에 연결된 디지털 핀
#define DHTTYPE DHT11    

// 온습도 센서 객체 생성
DHT dht(DHTPIN, DHTTYPE);

// 80번 포트에서 AsyncWebServer 객체 생성
AsyncWebServer server(80);

// DHT 온도 읽기 함수
String readDHTTemperature() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  // 기본값으로 섭씨로 온도 읽기
  float t = dht.readTemperature();
  // 화씨로 온도 읽으려면 매개 변수를 true로 설정
  //float t = dht.readTemperature(true);
  // 읽기 실패 시 조기에 종료하고 다시 시도합니다.
  if (isnan(t)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(t);
    return String(t);
  }
}

// DHT 습도 읽기 함수
String readDHTHumidity() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(h);
    return String(h);
  }
}

// 인덱스 HTML 페이지
const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE HTML>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" 
    href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" 
    integrity=
    "sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" 
    crossorigin="anonymous">
  <style>
    html {
      font-family: Arial;
      display: inline-block;
      margin: 0px auto;
      text-align: center;
    }
    h2 { font-size: 3.0rem; }
    p { font-size: 3.0rem; }
    .units { font-size: 1.2rem; }
    .dht-labels {
      font-size: 1.5rem;
      vertical-align: middle;
      padding-bottom: 15px;
    }
  </style>
</head>
<body>
  <h2>ESP32 DHT Server</h2>
  <p>
    <i class="fas fa-thermometer-half" style="color:#059e8a;"></i>
    <span class="dht-labels">온도</span>
    <span id="temperature">%TEMPERATURE%</span>
    <sup class="units">&deg;C</sup>
  </p>
  <p>
    <i class="fas fa-tint" style="color:#00add6;"></i>
    <span class="dht-labels">습도</span>
    <span id="humidity">%HUMIDITY%</span>
    <sup class="units">&percnt;</sup>
  </p>
</body>
<script>
setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/temperature" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 온도 값을 업데이트합니다.
      document.getElementById("temperature").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/temperature", true);
  xhttp.send();
}, 2000); // 2초 간격으로 업데이트합니다.

setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/humidity" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 습도 값을 업데이트합니다.
      document.getElementById("humidity").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/humidity", true);
  xhttp.send();
}, 2000); //2초 간격으로 업데이트합니다.
</script>
</html>
)rawliteral";

// 플레이스홀더를 DHT 값으로 대체하는 함수
String processor(const String& var){
  if(var == "TEMPERATURE"){
    return readDHTTemperature();
  }
  else if(var == "HUMIDITY"){
    return readDHTHumidity();
  }
    return String();
}

void setup(){
  // 디버깅용 시리얼 포트 설정
  Serial.begin(115200);

  dht.begin();

  // Wi-Fi 연결
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Wi-Fi에 연결 중...");
}

// ESP32 로컬 IP 주소 출력
Serial.println(WiFi.localIP());

// 루트(/) 웹 페이지 라우팅
server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/html", index_html, processor);
});

// "/temperature" 엔드포인트에 대한 GET 요청 처리
server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTTemperature().c_str());
});

// "/humidity" 엔드포인트에 대한 GET 요청 처리
server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTHumidity().c_str());
});

// 서버 시작
server.begin();
}

void loop(){

}
```

시리얼 모니터에서 아래와 같이 IP 주소가 나타난다면 연결 성공!

![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/c438d063-6396-404e-a04f-47d6f3d622af)


해당 값들은 본인의 DH11 센서가 넘겨주는 값을 이미지로 산출해준다.

최대 2초정도의 시간 사이클마다 값이 새로고침 되는 것을 확인 할 수 있었다.

이번에도 역시 입김을 불어 값이 변화하는지 확인해보고 다음과 같이 값이 변화한다면 이번 실습은 모두 성공적으로 마무리 할 수 있다.


![image](https://github.com/KimIl0207/Hansei_SW/assets/163997749/c3ba038f-0893-49f9-bfe4-73dfc8567e38)


***


