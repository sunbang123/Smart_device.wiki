-> 브레드보드 사용법
-> LED는 극성이 있음
-> 330옴 저항을 직렬로 연결
-> 저항을 직렬로 연결하는 이유는?
-> 120 옴을 연결하면 무엇이 달라지나?

## 실행 보고서

#### 아두이노에서 지정보드 설정

1-1. 제어판>하드웨어 및 소리>장치관리자 창을 띄운다.

1-2. 제어판에서 포트 번호(COM)를 확인한 후 IDE에서 Tool>Port>(올바른 포트 번호) 를 선택한다.

1-3. IDE에서 Tools>Bord>ESP32>ESP32 DEV MODULE(장치 모듈)을 선택한다. 

#### 컴파일링 및 실행

2-1. SELECT 창에 ESP32 DEV MODULE를 선택한 후 -> 버튼을 눌러 컴파일(compile)해준다.

2-2. 컴파일링이 진행될동안 장치의 오른쪽 버튼(전원공급 버튼)을 2초 누른다.

2-3. 컴파일이 성공하면 아래의 화면처럼 출력이 되는걸 볼 수 있습니다.

<img src="https://user-images.githubusercontent.com/93497158/227434778-d48dcf90-c587-44d6-addd-7e098eb8ca73.png" width="700"/>
</br></br>

#### 코드

```
int LED_BUILTIN = 22; // 내장 LED가 연결된 디지털 핀 번호를 상수 22로 설정합니다.
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000);                    
  digitalWrite(LED_BUILTIN, LOW); 
  delay(1000);                    
}
```

#### 사용된 함수
 - setup() : 내장 LED가 연결된 디지털 핀을 출력으로 설정합니다.
 - digitalWrite(LED_BUILTIN, HIGH/LOW) : 내장 LED를 켭니다.
 - delay(1000) : 1초 동안 대기합니다.


#### 에러

장치의 연결 순서를 잘못했을 때 컴파일 스케치가 안되는 에러가 발생합니다. 저항의 금색 띠가 위로 가도록 연결합니다. LED의 +극 방향이 틀렸을때 에러가 발생합니다. 긴 부분이 +, 짧은 부분이 - 이므로 +방향을 저항 옆 칸에 꽂아줍니다. 또한, LED 22 핀에 회로가 적절하게 연결되었는지 확인 합니다. (GPIO22, 저항, LED +)


</br></br>

## 아두이노 핀보드

<img src="https://user-images.githubusercontent.com/93497158/226109525-e6cfe4f8-c259-4337-adc9-0e9d4371e116.jpg" width="700"/>
</br></br>

#### 설명

아두이노 핀보드는 아두이노 마이크로컨트롤러에서 사용되는 다양한 핀들을 관리하고 사용할 수 있게 해주는 보드입니다. 아두이노 핀보드는 대부분의 경우 직사각형 모양을 하며, 이 모양 안에 다양한 핀들이 위치하고 있습니다. GND는 아두이노 보드의 그라운드(Ground)를 의미합니다. 그라운드는 전기 회로에서 전하가 흐르는 기준점으로, 전기적으로 중립적인 지점입니다. 전기 회로를 구성할 때 GND 핀들은 전기 회로에서 전압을 조절하거나 전기 신호를 처리합니다.
</br></br>

<img src="https://user-images.githubusercontent.com/93497158/227433855-87e1d8cf-e4a9-4a11-8161-a21af40e51d9.jpg" width="700"/>

## 정상 실행 결과


https://user-images.githubusercontent.com/93497158/227442631-962a3173-79f8-4be5-a45d-a4614e641ac3.mp4
