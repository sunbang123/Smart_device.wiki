## 실행 보고서

#### 아두이노에서 지정보드 설정

1-1. 제어판>하드웨어 및 소리>장치관리자 창을 띄운다.

1-2. 제어판에서 포트 번호(COM)를 확인한 후 IDE에서 Tool>Port>(올바른 포트 번호) 를 선택한다.

1-3. IDE에서 Tools>Bord>ESP32>ESP32 DEV MODULE(장치 모듈)을 선택한다. 

#### 컴파일링 및 실행

2-1. SELECT 창에 ESP32 DEV MODULE를 선택한 후 -> 버튼을 눌러 컴파일(compile)해준다.

2-2. 컴파일링이 진행될동안 장치의 오른쪽 버튼(전원공급 버튼)을 5초 누른다.

2-3. 컴파일이 성공하면 아래의 화면처럼 출력이 되는걸 볼 수 있습니다.

<img src="https://user-images.githubusercontent.com/93497158/226109475-e5d0feb6-a0e2-41fb-8f4d-595bc4a7726a.png" width="700"/>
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


## 에러

<img src="https://user-images.githubusercontent.com/93497158/226109062-745f6627-1aba-4f83-acc6-1b80acc81bf6.png" width="700"/>

- 장치의 연결 순서를 잘못했을 때 위와 같은 에러가 발생할 수 있습니다.
- 전기 회로를 구성할 때 GND 핀들은 전기 회로에서 전압을 조절하거나 전기 신호를 처리합니다.
- GND 회로가 올바르게 연결되어 있는지 확인 합니다. (LED -, -, GND)

</br></br>

<img src="https://user-images.githubusercontent.com/93497158/226109525-e6cfe4f8-c259-4337-adc9-0e9d4371e116.jpg" width="700"/>
</br></br>

- GND는 아두이노 보드의 그라운드(Ground)를 의미합니다. 그라운드는 전기 회로에서 전하가 흐르는 기준점으로, 전기적으로 중립적인 지점입니다.
</br></br>

- LED의 +극 방향이 올바르게 연결되었는지 확인 합니다. (긴 부분이 +, 짧은 부분이 -)
- 또한, LED 22 핀에 회로가 적절하게 연결되었는지 확인 합니다. (GPIO22, 저항, LED +)

<img src="https://user-images.githubusercontent.com/93497158/226108429-c28a901e-9c10-4a50-a3c5-64241d17e3df.jpg" width="300"/>


## 정상 실행 결과


https://user-images.githubusercontent.com/93497158/226108432-39784a2d-afa5-4850-a6ae-2d63738b7817.mp4

