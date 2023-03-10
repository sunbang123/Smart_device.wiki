
# ESP32 Blink 과제

## 진행 방법
1. 제어판>하드웨어 및 소리>장치관리자 창을 띄운다.

![스크린샷(9)](https://user-images.githubusercontent.com/93497158/224255467-1ab0ddd9-727e-4662-9139-ef1068261994.png)

COM 번호를 확인한 후 아두이노에서 Tool>Port>(올바른 COM 번호) 를 눌러준다.

![스크린샷(10)](https://user-images.githubusercontent.com/93497158/224255916-88fb7011-6a34-4b21-9697-6573ca449327.png)

Tools>Bord>ESP32>ESP32 DEV MODULE을 선택한다. 

![스크린샷(12)](https://user-images.githubusercontent.com/93497158/224256524-dbf7c132-9952-4225-be19-66711a8e16d2.png)

SELECT 창에 ESP32 DEV MODULE를 선택한 후 -> 버튼을 눌러 컴파일(compile)해준다.

![스크린샷(11)](https://user-images.githubusercontent.com/93497158/224256159-5f9a6ad9-3aeb-4573-9e47-6d5455cb2ba8.png)

컴파일링이 진행될동안 장치의 오른쪽 버튼을 5초 누른다.
![KakaoTalk_20230310_165821671](https://user-images.githubusercontent.com/93497158/224257303-f01b9aa9-88b2-462d-b71d-9f90cb7d00fd.jpg)

컴파일이 성공하면 아래의 화면처럼 출력이 되는걸 볼 수 있습니다.

![아두이노](https://user-images.githubusercontent.com/93497158/224256820-8082baf9-ff0d-4355-9396-7518b5d076a0.png)


## 코드
```
int LED_BUILTIN = 2;
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(1000);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(1000);                      // wait for a second
}
```


## 결과

https://user-images.githubusercontent.com/93497158/224254799-c2e6c606-3bf0-4f1d-aa26-e4459cd131a6.mp4

