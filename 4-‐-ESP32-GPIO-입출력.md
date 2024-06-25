* 1조(ESP32 GPIO 입출력) - 신승준 박성현 유재웅
### 목차

***

# 디지털 입출력       

***
* 디지털(digital) : 연속적인 아날로그 값을 비연속적인 수치로 표현       
* 디지털 신의 표현 : 1 또는 0의 High/Low  두 가지 상태를 표현      
ex) 스위치 on/off, LED on/off                
          
           

 
  
![image](https://github.com/KimIl0207/Hansei_SW/assets/163230024/2194028e-37dc-418b-9d47-1bd7d0dfbcba)             

***

 # GPIO         

***
## GPIO          
* 정의: GPIO(General Purpose Input Output)의 줄임말,  입력이나 출력을 포함한 동작이 사용자에 의해 제어될 수 있는 디지털 신호 핀           
* 특징: 사용자가 GPIO 핀을 활용해 여러 장치와 연결하여 기능들을 직접 조작하고 제어할 수 있다.           

***          
## ESP32 DEVIT 핀          
![화면 캡처 2024-06-25 123059](https://github.com/KimIl0207/Hansei_SW/assets/163230024/3ac7ef7e-9a2e-44d4-b802-2bca1e1e669d)          
                
* ESP32 DEVKIT에선 EN, VIN, 3V3, GND핀 및 입력 전용핀(34, 35, 36, 39)을 제외한 모든 핀을 디지털 출력으로 사용할 수 있다.               

* DEVKIT은 브레드보드와 전용 확장 실드에 장착할 수 있으며 양 쪽의 GPIO 핀에 점퍼 와이어를 사용해 다양한 모듈들과 장치를 연결하여 다양한 기능을 시도해볼 수 있다.       

***
        
# 아날로그 입력출력   
           
***        
## 아날로그 입력      
**정의**:   마이크로컨트롤러의 핀에서 연속적인 전압값을 읽는 방법            
      
         
**특징**: 
* 연속적인 값으로 표현되며 디지털 신호처럼 단순히 1 or 0 상태로 제한되지 않음       
* esp32에선 기본적으로 12비트 ADC를 사용하여 아날로그 입력값을 디지털 신호로 변환 (0~4095 사이 값으로 전압을 나타낼 수 있다는 것을 의미)                     
* 더 높은 해상도의 아날로그 값 변환을 제공 -> 더욱 정밀한 센서 데이터 처리가 가능함           

***
 ## ADC        
 **정의**: "Analog to Digital Converter"의 줄임말로 아날로그 디지털 변환기를 뜻하며 ADC는 연속적인 아날로그 신호를 0과 1로 구성된 디지털 신호로 바꾸는 장치 또는 회로이다.           
      
**입력 원리** :  Sampling(표본화) ->Quantization(양자화) -> Coding(부호화)                    
       
![image](https://github.com/KimIl0207/Hansei_SW/assets/163230024/9d7f5673-afd4-43e4-a425-c8b776546147)                 
         
아날로그 신호를 일정한 간격으로 샘플링 하는 과정              
           
![image](https://github.com/KimIl0207/Hansei_SW/assets/163230024/64b7cc6b-d109-473b-acbe-d5e48c6d9a40)
             
아날로그 데이터를 수치화 할 수 있는 값으로 근사하여 점으로 표현                   
              
![image](https://github.com/KimIl0207/Hansei_SW/assets/163230024/9814b9aa-319a-4023-abf3-79e01c93a96e)
                
            
 아날로그 신호의 근사치를 2진수의 형태로 회로가 읽고 저장할 수 있도록 디지털 신호로 변환           

***

## ESP32 ADC       

![화면 캡처 2024-06-25 123059](https://github.com/KimIl0207/Hansei_SW/assets/163230024/3c142824-797a-413f-9c72-b3addd82392e)            
           
ESP32는 ADC1 과 ADC2 라는 두 개의 독립적인 ADC모듈을 갖고있다. (서로 다른 채널 및 기능을 지원)        

* ADC1 : 8개의 채널 (0 ~ 7) , GPIO 32~39에 해당          
* ADC2 : 10개의 채널 (0~9), GPIO 0,2,4,12,13,14,15,25,26,27에 해당                

주의:         

Wi-fi 기능이 사용되는 경우 ADC 1 채널만 사용가능              
ESP32의 아날로그 전압은 0V~3.3V, 범위를 벗어나는 경우 손상 가능성-> 외부 전압을 연결하기 전에 출력 전압 범위를 확인        
      


      
    

***
  
## 아날로그 출력        
마이크로 컨트롤러에서 아날로그 출력은 주로 DAC / PWM 방식을 사용하여 구현된다.  (ESP32에선 내장된 DAC가 있으며 아날로그 출력을 제공)           
 
                
 
***           
## DAC VS PWM          
        
![화면 캡처 2024-06-25 133258](https://github.com/KimIl0207/Hansei_SW/assets/163230024/59d3b3a9-defc-4b20-b018-d88e970462d1)                
       
1. **DAC (Digital-to-Analog Converter)**             
 - 디지털 신호를 아날로그 전압 신호로 변환하며 출력             
 - 아날로그 출력을 지원하는 포트가 제한적, 출력값 범위 또한 PWM보다 좁음         
 - 정밀한 아날로그 출력을 위해선 PWM보단 DAC가 적합            
 - 정확한 값을 제공하기에 오디오, 전압 제어 등에 사용          
        
2. **PWM (Pulse Width Modulation)**              
- 디지털 출력을 통해 아날로그 회로를 제어하는 방식  (츌력 핀에 고정된 펄스의 폭을 변경하여 아날로그 값과 유사한 출력을 만드는 기술)       
- 디지털 출력을 지원하는 포트가 많고 출력 대역폭이 높아 활용도 증가    
- LED 밝기 제어 ,모터 속도 제어 등에 사용

       
# 실습[1]
디지털 출력을 사용하여 LED를 켜고 끄는 실습입니다.
    
## 준비물

ESP32, ESP32 확장 실드, LED 모듈, 점퍼 케이블

![image](https://github.com/KimIl0207/Hansei_SW/assets/163229907/864fb35c-4356-4041-b428-81a689924fe4)

## 회로연결

![image](https://github.com/KimIl0207/Hansei_SW/assets/163229907/9c4c7548-051b-4269-9e64-0697816f9bfe)

* 외부 LED 연결 방법

![image](https://github.com/KimIl0207/Hansei_SW/assets/163229907/aed92827-5b11-4c75-929b-01d85969f79d)

## 소스코드
```ruby
const int ledPin = 4; //led 핀 번호 설정     
// setup 함수는 리셋을 누르거나 보드에 전원을 공급할 때 한 번 실행     
void setup(){    
  pinMode(ledPin, OUTPUT);    
}   
  
void loop() { // 반복 실행합니다.    
  digitalWrite(ledPin, HIGH); // LED를 켭니다.    
  delay(1000); // 1초 동안 대기합니다.     
  digitalWrite(ledPin, LOW); // LED를 끕니다.     
  delay(1000); // 1초 동안 대기합니다.       
}
```

* 디지털 출력은 HIGH, LOW로 쓸 수 있습니다
* HIGH로 쓰면 LED가 켜지고, LOW로 쓰면 LED가 꺼집니다.
## 결과 확인

https://github.com/KimIl0207/Hansei_SW/assets/163229907/46d42bd5-7b3f-45dd-a87a-49bbf85fb8d1

* 실행한 결과 LED가 1초 간격으로 켜지고 꺼지는 것을 확인할 수 있습니다.

# 실습[2]
아날로그 출력을 사용하여 LED를 켜고 끄는 실습입니다.

## 준비물

ESP32, ESP32 확장 실드, LED 모듈, 점퍼 케이블

![image](https://github.com/KimIl0207/Hansei_SW/assets/163229907/ba501661-0fce-427b-94df-e0f609389063)

## 회로연결

![image](https://github.com/KimIl0207/Hansei_SW/assets/163229907/9c4c7548-051b-4269-9e64-0697816f9bfe)

* 외부 LED 연결 방법

![image](https://github.com/KimIl0207/Hansei_SW/assets/163229907/aed92827-5b11-4c75-929b-01d85969f79d)

## 소스코드
```ruby
 const int ledPin = 4;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // LED를 점차 밝기 증가.
  for (int i = 0; i <= 255; i++) {
    analogWrite(ledPin, i); // PWM 신호를 사용하여 LED의 밝기를 조절합니다.
    delay(15);
  }
  
  // LED를 점차 밝기 감소.
  for (int i = 255; i >= 0; i--) {
    analogWrite(ledPin, i); // PWM 신호를 사용하여 LED의 밝기를 조절합니다.
    delay(15);
  }
}
```
* 아날로그 출력은 0 ~ 255값을 쓸 수 있습니다.
* analogWrite함수를 쓰면 아두이노와 동일하게 PWM방식으로 출력합니다

## 결과 확인

https://github.com/KimIl0207/Hansei_SW/assets/163229907/ccd024b7-11c2-4482-94cd-3e9c2a75bcb8

* PWM을 통해 LED의 밝기를 조절하여, 코드를 실행하면 LED가 서서히 밝아지고, 서서히 어두워지는 것을 확인할 수 있습니다.

### PWM 이란

PWM(Pulse Width Modulation)은 pulse(파형), width(폭), modulation(변조)의 약자로 펄스 폭 변조를 말하는 것입니다. 이 기술은 주어진 시간 동안 신호의 HIGH(1) 상태와 LOW(0) 상태를 교대하여 아날로그적인 출력을 만들어냅니다. 이를 통해 신호에서 특정 시간 동안의 HIGH(1) 비율을 조절함으로써 아날로그적인 효과를 만들어내는 것입니다. 이 비율을 Duty Cycle이라고 하며, 이를 조절하여 LED의 밝기를 조절하거나 모터의 속도를 제어할 수 있습니다. PWM은 전력을 효율적으로 관리하고 장치를 효과적으로 제어하는 데 사용됩니다. 또한, PWM을 이용하여 LED가 깜빡거리는 것을 인지할 수 없는 주기로 켜고 끄면 LED의 밝기를 조절할 수 있습니다.  
       
![ㅎㅁㅎㅁㅎㅁㅎ](https://github.com/park-02/My_home/assets/163229907/0098b6cb-2bba-41f4-9664-7ddd29a35e61) 
***
# 실습[3]
디지털 입력을 받아 LED를 켜고 끄는 실습
***
## 준비물
![준비물](https://github.com/KimIl0207/Hansei_SW/assets/35211121/2b8e453a-41b9-4818-85bc-0ada2ea0fb35)

ESP32, ESP32 확장 실드, LED 모듈, 버튼 모듈, 점퍼 케이블
***
## 회로 연결
![회로](https://github.com/KimIl0207/Hansei_SW/assets/35211121/c910e37a-3bb0-419a-a6ea-1809773670b2)

ESP32 확장 실드와 LED 모듈, 버튼 모듈을 연결한다.<br>
LED 모듈은 D4와 대응되게, 버튼 모듈은 D33과 대응되도록 연결한다.
각각 S:S, V:+, G:-로 연결해주면 된다.
***
## 소스코드
```ruby
const int buttonPin = 33; // 버튼 핀의 번호
const int ledPin = 4; // LED 핀 번호
int buttonState = 0; // 버튼 상태를 읽기 위한 변수

void setup() {
	// LED 핀을 출력으로 초기화
	pinMode(ledPin, OUTPUT);
	// 푸시버튼 핀을 입력으로 초기화
	pinMode(buttonPin, INPUT);
}

void loop() {
	// 버튼의 상태를 읽습니다.
	buttonState = digitalRead(buttonPin);
	// 버튼이 눌렸는지 확인합니다. 그렇다면 buttonState는 LOW입니다.
	if (buttonState == LOW) {
	// LED 켜기
	digitalWrite(ledPin, HIGH);
}	else {
	// LED 끄기
	digitalWrite(ledPin, LOW);
	}
}
```
버튼을 이용해 디지털 입력을 받고, LED를 조작할 수 있다.<br>
디지털 입력은 HIGH 또는 LOW의 결과 값을 리턴한다. 즉 buttonState 변수는 HIGH 또는 LOW 값을 가지게 된다.<br>
버튼이 눌렸다면 HIGH 상태, 눌리지 않았다면 LOW 상태로 HIGH일 때 LED가 켜지고 LOW일 때 꺼진다.
***
## 결과 확인
https://github.com/KimIl0207/Hansei_SW/assets/35211121/71316eef-6eab-407c-9cc9-02355427ff78

버튼을 누르면 LED가 켜지고, 다시 한번 누르면 꺼지는 것을 확인할 수 있다.
***
# 실습[4]
가변 저항을 사용해 LED의 밝기를 조절하는 실습
***
## 준비물
![준비물2](https://github.com/KimIl0207/Hansei_SW/assets/35211121/c79acd98-d4f8-44b6-b076-2bcf62e60dbd)

ESP32, ESP32 확장 실드, LED 모듈, 가변 저항 모듈, 점퍼 케이블
***
## 회로 연결
![회로2](https://github.com/KimIl0207/Hansei_SW/assets/35211121/9fa0d48e-5dc8-4df5-9cc6-5c78fe9bf6ed)

ESP32 확장 실드와 LED 모듈, 가변 저항 모듈을 연결한다.<br>
LED 모듈은 D4와 대응되게, 가변 저항 모듈은 D34과 대응되도록 연결한다.
각각 S:S, V:+, G:-로 연결해주면 된다.<br>
모듈과 핀 번호가 바뀐 것말고는 동일하다.
***
## 소스코드
```ruby
// 가변저항 모듈은 GPIO 34(아날로그 ADC1_CH6)에 연결
const int potPin = 34;
// LED 모듈은 GPIO 4에 연결
const int ledPin = 4;
// 가변저항 값을 저장하기 위한 변수
int potValue = 0;

void setup() {
    pinMode(potPin, INPUT);
    pinMode(ledPin, OUTPUT);
}

void loop() {
    // 가변저항 값을 읽음
    potValue = analogRead(potPin);
    analogWrite(ledPin, map(potValue, 0, 4095, 0, 255));
    delay(500);
}
```
아날로그 입력은 0-4096의 값을 리턴한다. 즉, 가변 저항의 값을 가지는 potPin 또한 0-4096의 값을 가지게 되는 것이다.<br>
ESP32 Devkit에서 아날로그 입력으로 쓸 수 있는 핀은 좌측 VP-D13, 우측 D4-D15로 꽤 많은 핀을 사용할 수 있다.
***
## 결과 확인
https://github.com/KimIl0207/Hansei_SW/assets/35211121/184de345-7f9d-41ce-81ff-ce38e80e2cdc

모듈을 조작해 입력값을 조절하는 대로 LED의 밝기가 조절되는 것을 확인할 수 있다.