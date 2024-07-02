* 목차

  * [MQTT](#mqtt)
  * [초음파 센서](#초음파-센서)
    * [초음파 센서 Pushlisher](#초음파-센서-pushlisher)
  * [능동 부저](#능동-부저)
    * [능동 부저 Subcriber](#능동-부저-subcriber)
---
# MQTT
![image](https://github.com/KimIl0207/Hansei_SW/assets/91441630/0befc1ce-5e27-4675-a1b2-65e153905f82)

* MQTT(Message Queuing Telemetry Transport)는 저대역폭 환경에서 M2M(Machine to Machine) 원격 측정을 위해 설계된 ISO 표준 발행 구독 기반의 메시징 프로토콜이다.<br>
MQTT의 특징으로는 최소한의 리소스가 필요하므로 가볍고 효율적이고, 무수한 디바이스에 연결할 수 있는 확장성, 신뢰할 수 있는 연결과 소요 시간을 통한 신뢰성, 손쉬운 암호화와 최신 인증 프로토콜을 사용한 보안, 다양한 개발언어 클라이언트의 우수한 지원 능력 등이 있다.
---
# 초음파 센서
![image](https://github.com/KimIl0207/Hansei_SW/assets/91441630/5ee10959-efa9-4ca2-afb5-cfaf0c4383f7)

* 초음파 센서를 통해 물체와의 거리를 측정할 수 있다. 아래의 코드를 실행 후 센서의 감지 범위에 물체를 이리저리 움직이면 1초 단위로 거리를 측정해 시리얼 모니터에 출력된다.<br>
XX:XX:XX.XXX(시간) -> 거리: X.XX(cm) X.XX(inch) 형식의 결과가 출력되었다.
---
## 초음파 센서 Publisher

---
# 능동 부저
![image](https://github.com/KimIl0207/Hansei_SW/assets/91441630/b8e25e2e-01da-4d79-a6a4-89c7986ef6e1)

* 부저를 통해 소리를 낼 수 있다. 자체적인 진동체를 가지고 있어서 전원만 들어온다면 소리가 난다.<br>
아래의 코드를 실행하면 장치에 전원이 들어온다.
---
## 능동 부저 Subscriber