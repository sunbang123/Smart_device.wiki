## 실행 보고서

#### 브래드보드 사용법

1-1. 브래드보드 위의 연결점 구조 파악

1-2. 전원 공급 연결: 전원 공급 라인에 USB를 연결하고, 전원과 그라운드를 이용해 회로를 구성한다.

1-3. 전자 부품 연결: 전자 부품은 브래드보드의 연결점에 꽂는다.

1-4. 회로 구성: 전원 공급 연결과 전자 부품 연결을 이용해 회로를 구성한다.

1-5. 전원 공급 종료: 실험이 끝난 후에는 전원 공급을 종료한다.

#### 컴파일링 및 실행

2-1. SELECT 창에 ESP32 DEV MODULE를 선택한 후 -> 버튼을 눌러 컴파일(compile)해준다.

2-2. 컴파일링이 진행될동안 장치의 오른쪽 버튼(전원공급 버튼)을 2초 누른다.

#### 코드

```
int led1 = 22;  // LED 22의 핀 번호를 변수에 저장
int led2 = 23;  // LED 23의 핀 번호를 변수에 저장

void setup() {
  pinMode(led1, OUTPUT);
  pinMode(led2, OUTPUT);
}

void loop() {
  digitalWrite(led1, HIGH);
  digitalWrite(led2, LOW);
  delay(1000);
  digitalWrite(led1, LOW);
  digitalWrite(led2, HIGH);
  delay(1000);
}
```

#### 사용된 함수
 - pinMode(): led1과 led2 핀을 출력 모드로 설정
 - digitalWrite(): led1 핀을 HIGH(켜짐)으로 설정하고 led2 핀을 LOW(꺼짐)으로 설정
 - delay(1000) : 1초 지연

## 저항 실험
-> 브레드보드 사용법
-> LED는 극성이 있음
-> 330옴 저항을 직렬로 연결
-> 저항을 직렬로 연결하는 이유는?
-> 120 옴을 연결하면 무엇이 달라지나?

## 정상 실행 결과


https://user-images.githubusercontent.com/93497158/227442631-962a3173-79f8-4be5-a45d-a4614e641ac3.mp4
