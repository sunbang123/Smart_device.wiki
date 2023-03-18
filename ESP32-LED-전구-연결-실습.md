## 코드

```
int LED_BUILTIN = 22; // 내장 LED가 연결된 디지털 핀 번호를 상수 22로 설정합니다.
// 리셋을 누르거나 보드에 전원을 공급할 때 설정 기능이 한 번 실행됩니다.
void setup() {
  // 디지털 핀 LED 초기화_출력으로 내장됨.
  pinMode(LED_BUILTIN, OUTPUT);
}

// 루프문을 통해서 LED가 켜졌다 꺼졌다를 계속 반복하도록 합니다.
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // LED를 켭니다(HIGH는 전압 레벨)
  delay(1000);                      // 지연시간 1초
  digitalWrite(LED_BUILTIN, LOW);   // 전압을 낮게 하여 LED를 끕니다.
  delay(1000);                      // 지연시간 1초
}
```

#### 사용된 함수
 - setup() : 내장 LED가 연결된 디지털 핀을 출력으로 설정합니다.
 - loop() : 내장 LED를 켭니다.;를 사용하여 합니다.
 - delay(1000) : 1초 동안 대기합니다.


## 실행 보고서

아두이노 보드를 컴퓨터와 연결하여 사용하려면 해당 보드의 드라이버를 설치해야 합니다. 드라이버는 하드웨어와 컴퓨터 간의 통신을 가능하게 해주는 역할을 합니다. 아두이노 보드의 드라이버를 설치하면 컴퓨터는 해당 보드를 인식하고, 아두이노 IDE에서 보드를 사용할 수 있습니다. 따라서, 아두이노 보드를 사용하기 위해서는 드라이버 설치가 필수적입니다. 드라이버설치

## 에러

<img src="https://user-images.githubusercontent.com/93497158/226109062-745f6627-1aba-4f83-acc6-1b80acc81bf6.png" width="700"/>

- 장치의 연결 순서를 잘못했을 때 위와 같은 에러가 발생할 수 있습니다.

## 정상 실행 결과

<img src="https://user-images.githubusercontent.com/93497158/226108429-c28a901e-9c10-4a50-a3c5-64241d17e3df.jpg" width="300"/>

https://user-images.githubusercontent.com/93497158/226108432-39784a2d-afa5-4850-a6ae-2d63738b7817.mp4

