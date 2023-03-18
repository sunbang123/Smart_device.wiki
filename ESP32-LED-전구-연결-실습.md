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

아두이노 보드를 컴퓨터와 연결하여 사용하려면 해당 보드의 드라이버를 설치해야 합니다. 드라이버는 하드웨어와 컴퓨터 간의 통신을 가능하게 해주는 역할을 합니다. 아두이노 보드의 드라이버를 설치하면 컴퓨터는 해당 보드를 인식하고, 아두이노 IDE에서 보드를 사용할 수 있습니다. 따라서, 아두이노 보드를 사용하기 위해서는 드라이버 설치가 필수적입니다.

## 실행 보고서

- 아두이노 보드를 컴퓨터와 연결하여 사용하려면 해당 보드의 드라이버를 설치해야 합니다. 드라이버는 하드웨어와 컴퓨터 간의 통신을 가능하게 해주는 역할을 합니다. 아두이노 보드의 드라이버를 설치하면 컴퓨터는 해당 보드를 인식하고, 아두이노 IDE에서 보드를 사용할 수 있습니다.
따라서, 아두이노 보드를 사용하기 위해서는 드라이버 설치가 필수적입니다.

#### 장치 드라이버 설치
- CP210x USB 드라이버를 [다운로드](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) 해서 운영체제에 맞게 설치합니다.

#### 아두이노에서 지정보드 설정

1-1. 제어판>하드웨어 및 소리>장치관리자 창을 띄운다.

<img src="https://user-images.githubusercontent.com/93497158/224255467-1ab0ddd9-727e-4662-9139-ef1068261994.png" width="700"/>
<br><br>

1-2. 제어판에서 포트 번호(COM)를 확인한 후 IDE에서 Tool>Port>(올바른 포트 번호) 를 선택한다.

<img src="https://user-images.githubusercontent.com/93497158/224255916-88fb7011-6a34-4b21-9697-6573ca449327.png" width="700"/>
<br><br>

1-3. IDE에서 Tools>Bord>ESP32>ESP32 DEV MODULE(장치 모듈)을 선택한다. 

<img src="https://user-images.githubusercontent.com/93497158/224256524-dbf7c132-9952-4225-be19-66711a8e16d2.png" width="700"/>
<br><br>

#### 컴파일링 및 실행

2-1. SELECT 창에 ESP32 DEV MODULE를 선택한 후 -> 버튼을 눌러 컴파일(compile)해준다.

<img src="https://user-images.githubusercontent.com/93497158/224256159-5f9a6ad9-3aeb-4573-9e47-6d5455cb2ba8.png" width="700"/>

<br><br>

2-2. 컴파일링이 진행될동안 장치의 오른쪽 버튼(리셋버튼)을 5초 누른다.

<img src="https://user-images.githubusercontent.com/93497158/224460731-eed3ae6c-719b-4d19-8f21-adef0436958c.jpg" width="700"/>

<br><br>


2-3. 컴파일이 성공하면 아래의 화면처럼 출력이 되는걸 볼 수 있습니다.


## 에러

<img src="https://user-images.githubusercontent.com/93497158/226109062-745f6627-1aba-4f83-acc6-1b80acc81bf6.png" width="700"/>

- 장치의 연결 순서를 잘못했을 때 위와 같은 에러가 발생할 수 있습니다.

## 정상 실행 결과

<img src="https://user-images.githubusercontent.com/93497158/226108429-c28a901e-9c10-4a50-a3c5-64241d17e3df.jpg" width="300"/>

https://user-images.githubusercontent.com/93497158/226108432-39784a2d-afa5-4850-a6ae-2d63738b7817.mp4

