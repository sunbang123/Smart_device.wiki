# 실습 보고서

#### 실습 순서

1. LED - ground - p22 - 저항 연결
2. 업로드, 컴파일링
3. 휴대폰 블루투스와 이름이 설정된 ESP 블루투스 장치와 연결
4. Serial BlueTooth Terminal 어플리케이션에 업로드된 코드를 커넥팅 함.
4. 어플리케이션 Terminal에 'o' 데이터를 전송해서 LED를 켜고 'x' 데이터를 전송해서 LED를 끔.

- 준비물 : LED, ESP32, 브래드보드, 점퍼선 1개

#### 업로드 컴파일링

```
#include "BluetoothSerial.h"
#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
#error Bluetooth is not enabled! Please run `make menuconfig` to and enable it
#endif
BluetoothSerial SerialBT;
#define LED2 22
void setup() {
    Serial.begin(115200);
    SerialBT.begin("ESP32test_sy");
    Serial.println("The device started, now you can pair it with bluetooth!");
    pinMode(LED2, OUTPUT);
    }
  void loop() {
    if (Serial.available()) {
      SerialBT.write(Serial.read());
    }
    if (SerialBT.available()) {
      char txt = SerialBT.read();
      Serial.write(txt);
    if(txt == 'o'){
      digitalWrite(LED2, HIGH);
    } else if(txt == 'x'){
      digitalWrite(LED2, LOW);
    }
  }
  delay(20);
}
```

#### 사용된 함수

- #include "BluetoothSerial.h": 이 라이브러리는 ESP32의 Bluetooth 시리얼 통신을 제어하는 함수들을 제공함.
- #if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED) ): Bluetooth가 활성화되어 있는지 확인하는 조건문. Bluetooth가 비활성화되어 있다면 컴파일 에러를 발생시킴.
- BluetoothSerial SerialBT;: BluetoothSerial 객체를 생성함. 이 객체를 통해 ESP32와 Bluetooth 시리얼 통신을 수행할 수 있음.
- Serial.begin(115200);: 시리얼 통신 시작. 통신 속도는 115200 bps로 설정됨.
- SerialBT.begin("ESP32test_sy");: Bluetooth 시리얼 통신을 시작, Bluetooth 장치의 이름을 "ESP32test_sy"로 설정하고 블루투스로 검색할 때 사용됨.
- pinMode(LED2, OUTPUT);: LED2 핀을 출력 모드로 설정. 이 핀은 LED를 제어하는데 사용됨.
- if (Serial.available()) {...}: 시리얼 통신으로 데이터를 수신할 수 있는지 확인하는 조건문. 데이터가 수신되면, 해당 데이터를 Bluetooth 시리얼 통신으로 전송함.
- if (SerialBT.available()) {...}: Bluetooth 시리얼 통신으로 데이터를 수신할 수 있는지 확인하는 조건문. 데이터가 수신되면, 해당 데이터를 시리얼 통신으로 전송. 데이터가 'o'인 경우 LED2를 HIGH로, 'x'인 경우 LED2를 LOW로 설정하여 LED를 제어함.
- delay(20);: 20ms의 딜레이를 추가. 이는 루프가 너무 빠르게 실행되는 것을 방지하기 위해 추가, 불필요한 CPU 자원 소모를 줄임.

#### 회로도

<img src="https://user-images.githubusercontent.com/93497158/231953504-2614e5fc-e5ca-4ad1-8ea8-84c6c3a93a2e.jpg" width="700"/>

## 실행 결과

<img src="https://user-images.githubusercontent.com/93497158/231953622-68f75008-84e2-441c-b6cd-700462200c87.jpg" width="700"/>
<img src="https://user-images.githubusercontent.com/93497158/231953617-2e823719-7452-4519-b776-7ad1fae1ea5c.jpg" width="700"/>
