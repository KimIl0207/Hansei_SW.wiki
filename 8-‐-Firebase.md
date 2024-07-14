* 목차

  * [Firebase란?](#firebase란)
  * [Firebase 프로젝트 세팅](#firebase-프로젝트-세팅)
  * [실습](#실습)
    * [LED 제어](#led-제어)
    * [빛 감지 센서](#빛-감지-센서)
    * [빛 감지 센서값 데이터 로깅](#빛-감지-센서값-데이터-로깅)
***
# Firebase란?
![image](https://github.com/user-attachments/assets/a86e4470-8fc9-4cc5-92b3-62bb48799f3c)

Firebase는 구글에서 제공하는 모바일 및 웹 애플리케이션 개발 플랫폼이다. 다양한 개발 도구 및 서비스들을 통해 애플리케이션 개발 및 관리를 용이하게 해준다.

주요 기능들로는,

* 실시간 데이터베이스
  * 실시간으로 데이터를 동기화 할 수 있는 NoSQL 데이터베이스
  * 클라이언트 간의 데이터 업데이트를 즉시 반영.
* Firebase Firestore
  * 보다 유연하고 확장 가능한 NoSQL 클라우드 데이터베이스
  * 실시간 데이터 동기화와 강력한 쿼리 기능 제공
* 인증
  * 이메일, 비밀번호, 전화번호, 소셜 미디어 계정으로 사용자 인증 기능 제공
  * 안전하고 간편한 사용자 로그인 구현
* 호스팅
  * 정적 웹사이트 및 애플리케이션을 빠르고 쉽게 호스팅 할 수 있는 서비스
  * 전 세계적으로 배포되는 CDN(Content Delivery Network)으로 빠른 로딩 시간 제공
* 클라우드 함수(Firebaes Cloud Functions)
  * 서버리스 환경에서 백엔드 코드를 실행 할 수 있는 기능
  * 애플리케이션 이벤트에 따라 자동으로 트리거 되는 서버리스 함수
* 알림(Firebase Cloud Functions)
  * 안드로이드, iOS 및 웹 애플리케이션에 푸시 알림을 전송하는 서비스
  * 사용자 참여도와 리텐션을 높이는 데 도움
* 분석(Firebase Analytics)
  * 사용자의 행동을 분석하고, 애플리케이션의 성능 및 사용자 참여도를 측정하는 도구
  * 데이터를 통해 사용자 경험을 개선하고 비즈니스 목표를 달성하는 데 유용
* 애플리케이션 품질 모니터링
  * Firebase Crashlytics : 실시간으로 애플리케이션의 크래시 보고서를 제공
  * Firebase Performance Monitoring : 애플리케이션의 성능 문제를 추적하고 해결하는 도구
* 이외에도 머신러닝, 원격 구성, 테스트 랩, A/B테스트 등 다양한 도구 제공

등의 기능들이 있다. (원문 - chatGPT 답변)

# Firebase 프로젝트 세팅
이제 Firebase 이용을 위해 프로젝트를 생성해보자.   

1. [Firebase 콘솔](https://console.firebase.google.com/)에서 구글 아이디로 로그인을 하자. 그 후 "프로젝트 만들기" 버튼을 누른다.
![스크린샷 2024-05-21 143506](https://github.com/KimIl0207/SmartDevice/assets/163235003/58618a00-eafd-4b00-aef0-df9a38b9fe76)   

2. 프로젝트 이름을 입력 후 안내에 따라서 계속 진행한다.
![스크린샷 2024-05-21 143533](https://github.com/KimIl0207/SmartDevice/assets/163235003/a07e5ab8-9115-45d8-9a09-0a92facdab9b)   
![스크린샷 2024-05-21 143544](https://github.com/KimIl0207/SmartDevice/assets/163235003/1cbda9a4-4b46-4b5d-8c1e-79727e1b199b)   

3. "빌드 - Realtime Database" 로 이동 후 "데이터베이스 만들기" 버튼을 클릭
![스크린샷 2024-05-21 144616](https://github.com/KimIl0207/SmartDevice/assets/163235003/6ddd488d-1310-491f-81ab-c56bda134154)
![스크린샷 2024-05-21 144626](https://github.com/KimIl0207/SmartDevice/assets/163235003/a2808ca9-0a17-4908-95fe-bfcf5e0ea960)   

4. 데이터베이스 서버 위치 설정 및 테스트 모드로 사용 설정을 해주자.
![스크린샷 2024-05-21 144728](https://github.com/KimIl0207/SmartDevice/assets/163235003/09bc0fb5-e425-4b07-a570-8dc991763e14)   
![스크린샷 2024-05-21 144735](https://github.com/KimIl0207/SmartDevice/assets/163235003/d7400c30-9aca-4228-b320-a07572b04620)   

5. 데이터베이스 URL을 복사해서 어디 한 곳에 따로 적어두고, 2번째 사진처럼 읽기, 쓰기 규칙을 설정해준다.
![스크린샷 2024-05-21 144747](https://github.com/KimIl0207/SmartDevice/assets/163235003/d3808889-2672-4551-9c51-1618cfe5ead7)
![스크린샷 2024-05-21 144900](https://github.com/KimIl0207/SmartDevice/assets/163235003/e0f762d3-746d-4389-ac45-75b378b597b9)   

6. Firebase 콘솔의 "빌드 - Authentication"으로 가서 "시작하기" 버튼을 눌러주자.
![스크린샷 2024-05-21 144927](https://github.com/KimIl0207/SmartDevice/assets/163235003/a613a500-0850-45b2-98ea-22438b38a6e0)
![스크린샷 2024-05-21 144952](https://github.com/KimIl0207/SmartDevice/assets/163235003/6778a18d-5794-413a-a40e-297419655a4a)

7. 로그인 방법을 "익명" 방식으로 들어가서 사용 설정을 On 해준 후 저장 클릭
![스크린샷 2024-05-21 145011](https://github.com/KimIl0207/SmartDevice/assets/163235003/ed2dbcc7-fac4-45e0-b57c-6faffcceb33a)
![스크린샷 2024-05-21 145025](https://github.com/KimIl0207/SmartDevice/assets/163235003/703fb7a5-4c62-4c05-b83b-0c1929455ec4)   

8. 프로젝트 설정으로 이동하여 일반 탭에 있는 웹 API키를 복사해두자.
![스크린샷 2024-05-21 145048](https://github.com/KimIl0207/SmartDevice/assets/163235003/be499700-9d80-485b-8171-d14e00931292)
![스크린샷 2024-05-21 145103](https://github.com/KimIl0207/SmartDevice/assets/163235003/9a818a9d-525c-4016-bf60-e58b16b4dc29)   

이렇게 하면 프로젝트 세팅 완료다.

# *실습*
## LED 제어
첫번째 실습은 Firebase를 통한 LED 제어이다. 우선 라이브러리부터 설치하자.
![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/6ffcff4e-c52f-493c-bdc4-ea6f14399e3d)   
현재 가장 최신 버전에서 설치 에러가 있다고 한다. 예제와 같은 4.3.10버전을 설치 해주자.

아래는 소스코드이다.   
```C++
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"
#define FIREBASE_AUTH "your_firebase_auth"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.RTDB.setInt(&firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.RTDB.getInt(&firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}
```
당연하지만, Firebase설정에 있는 코드들은 자신의 것으로 바꿔줘야한다. FIREBASE_HOST는 데이터베이스 경로, FIREBASE_AUTH는 웹API 키로 바꿔주자. (데이터베이스 경로의 https://는 없애야 한다.)

https://github.com/KimIl0207/SmartDevice/assets/163235003/95019c52-aafd-4b01-a2ef-f6aa6cf0185a

Firebase의 실시간 데이터베이스의 ledState값에 따라 내장 LED가 켜지고 꺼짐을 알 수 있다. (1 : 켜기, 0 : 끄기)
## 빛 감지 센서
다음으로는 빛 감지 센서 모듈을 이용해보자. 우선 간단한 사용부터 해볼 것이다.
```C++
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
모듈 연결은 다음과 같이 해주자.
![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/51d7f86c-153b-47c5-b859-64308038aab1)   

연결 후 실행시켜보면,

https://github.com/KimIl0207/SmartDevice/assets/163235003/abdc09c8-0570-4599-9e97-8468336840e3

잘 작동하는 것을 확인할 수 있다.
# 빛 감지 센서값 데이터 로깅
그러면 이제 Firebase에 이 값을 로깅하는 법을 알아보자. 우선 소스코드
```C++
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"
#define FIREBASE_AUTH "your_firebase_auth"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"


// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

/// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org";

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 20초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
  time_t now;
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    //Serial.println("Failed to obtain time");
    return (0);
  }
  time(&now);
  return now;
}

void setup() {
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();
  configTime(0, 0, ntpServer);

  // API 키 할당 (필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL 할당 (필수)
  config.database_url = FIREBASE_HOST;

  Firebase.reconnectWiFi(true);
  fbdo.setResponseSize(4096);

  /* 회원 가입 */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
  config.token_status_callback = tokenStatusCallback;

  // 토큰 생성 최대 재시도 횟수 할당
  config.max_token_generation_retry = 5;

  // Firebase 인증 및 설정과 함께 라이브러리 초기화
  Firebase.begin(&config, &auth);
}

void loop() {

  // Send new readings to database
  if (Firebase.ready() && signupOK
      && (millis() - sendDataPrevMillis > timerDelay
          || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // 현재 타임스탬프 가져오기
    timestamp = getTime();
    Serial.print("time: ");
    Serial.println(timestamp);

    parentPath = databasePath + "/" + String(timestamp);

    json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
    json.set(timePath, String(timestamp));
    Serial.println("Set json... ");
    if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
      Serial.println("ok");
    else
      Serial.println(fbdo.errorReason());
  }
}
```
위 코드를 무작정 실행할 건 아니고, 앱 등록을 먼저 할 것이다. 새로운 프로젝트 생성은 위에 설명을 따라 만들고(이름은 ESP32-LIGHT-SENSOR), 아래 과정을 따라 웹 앱 등록을 해 줄 것이다.

1. 새로 만든 프로젝트의 개요창에서 웹 앱 아이콘을 눌러준다.
![스크린샷 2024-05-21 155617](https://github.com/KimIl0207/SmartDevice/assets/163235003/bbe07778-4842-4acb-8061-8a78a25e130d)   

2. 이름을 지어주고 버튼을 눌러준 후, 그 다음 과정에서는 "Use a <script>tag"로 설정한다. 그 때 아래에 나오는 script는 복사해둔다. 나중에 html 파일 작성 시 사용할 것이다.
![스크린샷 2024-05-21 155653](https://github.com/KimIl0207/SmartDevice/assets/163235003/d71223c1-fbec-4a59-b2de-6af86c2db310)
![스크린샷 2024-05-21 155709](https://github.com/KimIl0207/SmartDevice/assets/163235003/5ebb686d-311b-4206-8c17-201a487ef944)   

다음은 프로젝트의 소스코드이다.
 ```html
<!DOCTYPE html>
<html lang="en">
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
    <!-- Firebase SDK 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>

    <!-- 필요한 Firebase 기능만 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-auth.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

    <script>
    // 웹 앱의 Firebase 구성
    const firebaseConfig = {
        apiKey: "Your API key",
        authDomain: "Your auth domain",
        databaseURL: "Your database url",
        projectId: "Your project ID",
        storageBucket: "Your storage bucket",
        messagingSenderId: "Your messaging sender ID",
        appId: "Your app ID"
    };

    // Firebase 초기화
    firebase.initializeApp(firebaseConfig);

    // 인증과 데이터베이스 참조 생성
    const auth = firebase.auth();
    const db = firebase.database();
    </script>
</head>
<body>
    <!-- 차트를 위한 컨테이너 -->
    <div>
        <div id="chart_div"></div>
    </div>
    <div>
        <div id="gauge_div"></div>
    </div>
    <script type="text/javascript"
            src="https://www.gstatic.com/charts/loader.js"></script>
    <script>
        // 현재 차트 패키지 로드
        google.charts.load('current', {
        packages: ['corechart', 'line', 'gauge'],
        });
		    // API가 로드되었을 때 콜백 함수 설정
    google.charts.setOnLoadCallback(drawChart);

    function drawChart() {
    // 기본 값으로 데이터 객체 생성
    let data = google.visualization.arrayToDataTable([
    ['Time', 'Light Sensor'],
    ["00:00", 0],
    ]);

    let gauge_data = google.visualization.arrayToDataTable([
    ['Light Sensor'],
    [0],
    ]);

    // 제목, 색상 등이 포함된 옵션 객체 생성
    let options = {
    max: 2048, //4096,
    hAxis: {
    //textPosition: 'none',
    },
    vAxis: {

    },
    };

    // 차트 그리기
    let chart = new google.visualization.LineChart(
    document.getElementById('chart_div')
    );
    chart.draw(data, options);

    let gauge_chart = new google.visualization.Gauge(
        document.getElementById('gauge_div')
    );
    gauge_chart.draw(gauge_data, options);

    // 데이터베이스 경로
    var dbPath = 'room1';

    // 데이터베이스 참조
    var dbRef = firebase.database().ref(dbPath);

    // 표시할 최대 데이터 행 수
    let maxDatas = 50;

    // 최신 측정값 가져와서 차트에 표시 (표시되는 측정값 수는 chartRange 값에 해당)
    dbRef.orderByKey().limitToLast(maxDatas).on('child_added', snapshot =>{
    var jsonData = snapshot.toJSON(); // 예: {lightsensor: 2502, timestamp:1641317355}

    // 값 저장
    var lightsensor = Number(jsonData.lightsensor);
    var timestamp = epochToDateTime(jsonData.timestamp);

    // 차트에 값 표시
    if (data.getNumberOfRows() > maxDatas) {
    data.removeRows(0, data.getNumberOfRows() - maxDatas);
    }
    data.addRow([timestamp, lightsensor]);
    chart.draw(data, options);

    gauge_data.setValue(0, 0, lightsensor);
    gauge_chart.draw(gauge_data, options);
    });
    }
    // 에포크 Time을 JavaScript Date 객체로 변환
    function epochToJsDate(epochTime){
    return new Date(epochTime*1000);
    }

    // Time을 사람이 읽을 수 있는 형식 (HH:MM)으로 변환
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
위 코드에서 firebaseCofig 안에 요소들은 아까 위에서 웹 앱 생성 시 나왔던 스크립트를 복붙해주자. 

이후 소스코드를 업로드 한 후 실행시키면,
![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/cba4945f-b9af-44f0-8d3a-5be35f6c0340)
![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/aec78d6a-7d95-4928-a3d2-567b6dec53f7)   
첫번째 사진은 20초마다 room1 폴더에 새로운 노드가 생기는 것이고, 두번째 사진은 index.html 파일을 실행시켰을 때 나오는 화면이다. 다음 단계로 넘어가보도록 하자.   
## Firebase 웹 앱 호스팅
이번엔 Firebase 웹 앱을 어디서나 접속하여 조회할 수 있도록 웹 사이트 호스팅을 해 볼 것이다.

1. [Firebase CLI](https://firebase.google.com/docs/cli?hl=ko)를 설치해주도록 하자.
![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/1bd154a3-129f-4190-a6f4-9f6bcdc9a16d)   

2. 다운로드 받은 파일을 열려고 할 때 경고문구가 나타나고 실행 버튼은 온데간데 없을텐데, 이 땐 안내 문구 아래에 추가 정보 버튼을 누르면 실행 버튼이 나타난다.
![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/dfbde1f6-249d-4538-8d3e-1bb1d80188fa)

3. 실행을 하면 Firebase 프롬프트 창과 함께 뭐라뭐라 뜨는데, ? Allow 어쩌고는 정보 수집 권한에 동의 하냐는 내용이니 각자 알아서 yes나 no를 쳐서 넘겨주자. 그러면 로그인 웹사이트가 나올 것이고, 로그인을 해주면 Firebase 프롬프트를 사용할 수 있게 된다. 
![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/03efaa49-c013-4cb2-b836-a48c011c5b60)
 
4. 이제 프롬프트창에 순서대로 "cd" - "d:" - "mkdir project" - "cd project" - "cd"를 입력하여 프로젝트 폴더를 생성해주자. 
![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/0544af19-4ad2-4ea3-ae19-bdd02ba12cd8)   
(힘들다)

5. firebaes projects:list 명령어를 입력하여 프로젝트 리스트를 확인해준다.
![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/548a1e09-0c84-46dd-b043-34142e83a5c4)
6. firebase init 명령어를 실행하여 프로젝트 및 호스팅 설정을 진행해준다. 입력 순서는 다음과 같다.
  - 첫 질문 : Yes
  - 두번째 질문 : 방향키로 Hosting 선택 후 스페이스 바 누르고 엔터
  - 세번째 질문 : Use an existing project 선택 후 엔터
  - 네번째 질문 : 방향키로 우리가 사용할 프로젝트 선택 후 엔터
  - 그 뒤에 질문 : 기본값을 사용할 것이므로 그냥 엔터 엔터 엔터
![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/85bbc042-8933-4ce9-8e48-1557d8354ab8)   

7. 아까 작성한 index.html 파일을 우리가 만든 project폴더 안에 있는 public 폴더에 복사해준다.
![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/5ca13160-6758-466e-bf89-98b1e88e0069)

8. firebase deploy 명령어를 입력하여 웹 앱 호스팅을 시작해준다.
![스크린샷 2024-05-21 164721](https://github.com/KimIl0207/SmartDevice/assets/163235003/c8520c2e-7551-4823-bd77-5398d4a6649d)

위 과정을 다 했다면 이제 Hosting URL을 입력해 우리가 만든 웹 앱을 인터넷 어디서든 볼 수 있게 된다.
![image](https://github.com/KimIl0207/SmartDevice/assets/163235003/52c30249-2d20-4549-a0f9-7eb49be62566)   
(휴대폰에서도 잘 들어가지는 모습)