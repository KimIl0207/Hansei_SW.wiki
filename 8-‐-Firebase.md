* 목차

  * [Firebase란?](#firebase란)
  * [Firebase 프로젝트 세팅](#firebase-프로젝트-세팅)
***
# Firebase란?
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