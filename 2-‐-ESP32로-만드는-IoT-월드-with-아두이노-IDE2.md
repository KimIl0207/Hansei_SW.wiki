<h1>ESP32</h1>

***
* 목차

  * [ESP 소개](#esp32-소개)
    * [ESP32 Devkit V1의 구성, 키트 구성품](#esp32-devkit-v1의-구성-키트-구성품)

***
# ESP32 소개

![image](https://github.com/KimIl0207/Hansei_SW/assets/35211121/1ea137fd-3eb2-46a6-8f54-d2753f103f3f)

ESP32는 중국 상하이에 본사를 두고 있는 [에스프레시프 시스템즈](https://www.espressif.com/en)(Espressif Systems/乐鑫信息科技)에서 개발한 저전력, 고성능의 마이크로 컨트롤러(SoC, System on a Chip)입니다. 이 칩은 IoT 프로젝트와 관련된 다양한 애플리케이션에 널리 사용되며, 와이파이(Wi-Fi) 및블루투스(Bluetooth) 저전력 기능을 통
합한 연결성을 제공합니다.<br>[ESP8266](https://www.espressif.com/sites/default/files/documentation/0a-esp8266ex_datasheet_en.pdf)의 후속작으로, 더욱 다양한 기능과 강력한 기본 성능을 갖추고 있습니다. 
***
ESP32의 주요 특징
* 듀얼 코어 처리기: 처리 기능의 향상
* 와이파이 및 블루투스 연결: 다양한 무선 통신이 가능
* 낮은 전력 소비: 배터리 수명을 최적화하고 에너지 효율을 높임
* GPIO 및 주변장치 지원: 사용자의 다양한 환경에 적용 가능
* 개발 도구 및 지원: Arduino와 호환 가능
***
ESP32 중에서도 많은 기기들이 있지만, 우리가 사용할 것은 [ESP32-DevKit-V1](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/hw-reference/esp32/user-guide-devkitm-1.html)입니다.
***
## ESP32 Devkit V1의 구성, 키트 구성품
![image](https://github.com/KimIl0207/Hansei_SW/assets/35211121/cdca037b-ce0b-4ef6-b7f8-df352a44be1d)
(더 좋은 이미지가 있으면 첨부 부탁, PDF 파일에 있는거 쓰면 깔끔할거같은데 추출이 안됨)

ESP32 Devkit은 EN, VIN, 3V3, GND 핀 및 입력 전용 핀(34, 35, 36, 39)을 제외한 모든 핀을 디지털 출력으로 사용이 가능합니다.

![Keyestudio-ESP32-DIY-Arduino-C-MicroPythoon-65-42-in-1](https://github.com/KimIl0207/Hansei_SW/assets/35211121/141aa6f5-5f08-4aaf-a49a-bff3e8fb5228)

우리가 사용하는 키트의 구성품과 동일하지는 않지만 사용하는 장치들이 몇 개씩 구성되어 있는 제품의 사진입니다. 어떤 기능을 제공하는지를 대강 파악할 수 있습니다.