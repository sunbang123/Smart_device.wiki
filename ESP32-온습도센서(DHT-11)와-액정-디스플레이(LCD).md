# 실습 보고서

## 실습 목차

1. 온습도를 Serial Monitor에 출력하기
2. LCD에 Hello world 출력하기
3. 온습도를 LCD에 출력하기

## 온습도 센서 DHT의 작동 원리

아두이노에서 사용되는 온습도센서는 디지털 혹은 아날로그 신호를 출력하는 DHT(Digital Humidity and Temperature) 센서입니다. 
온습도센서에서 아날로그 출력 신호는 습도와 온도 값으로 구성됩니다. 습도 값은 전기 저항을 이용하여 측정됩니다. 습도가 높을수록 전기 저항이 낮아지며, 습도가 낮을수록 전기 저항이 높아집니다. 따라서 습도 측정 센서에서는 전기 저항값에 비례하는 아날로그 출력 신호를 생성합니다.

<img src="https://user-images.githubusercontent.com/93497158/229986997-4bc5c58c-1aab-4a8d-a851-0d5b21f3ee6e.png" width="700"/>


온도 값은 일반적으로 온도 계수가 있는 NTC(음극온도계) 센서를 사용하여 측정됩니다. 센서는 반도체 재료로 만들어지며, 온도가 올라가면 전기 저항이 증가합니다. NTC 센서는 온도가 올라가면 전기 저항이 감소합니다. 이러한 방식으로 온도 측정 센서에서는 온도에 대한 아날로그 출력 신호를 생성합니다. 측정된 아날로그 신호는 디지털로 변환하여 아두이노 보드로 전달합니다. 이렇게 계산된 값은 사용자가 원하는 방식으로 표시하거나 다른 장치와 통신하는 데 사용될 수 있습니다.

#### DHT 11 핀구조

<img src="https://user-images.githubusercontent.com/93497158/230022230-e7ba7b1c-48aa-4450-882e-befbdf785a80.jpg" width="700"/>

- GND 핀: GND 핀은 전기 신호의 0V 기준점으로 사용되는 접지 핀이다. 전기 회로를 구성할 때는 GND 핀을 먼저 연결하고, 나머지 전기적 요소들도 GND 핀과 연결한다.
- DATA 핀: 온습도 센서의 DATA 핀은 디지털 데이터 핀으로, 센서에서 측정된 온습도 값을 디지털 신호로 출력한다.
- VCC 핀: 온습도 센서의 VCC 핀은 센서가 동작하는 데 필요한 전원 공급 핀이다. 3.3V 또는 5V의 전압을 필요로 한다.

## 온습도 Serial Monitor 출력하기

- 준비물 : 온습도 센서, ESP32, 브래드보드, 점퍼케이블 3개

#### 회로도

<img src="https://user-images.githubusercontent.com/93497158/230024103-4de23e81-5554-45dd-b7ba-bfc06dd2cdb8.jpg" width="700"/>

#### 순서

1. DHT 11 온습도 센서를 양극+에 연결한다.
2. 점퍼케이블을 GND핀 - GND, DATA핀 - PIN 13, VCC핀 - 3.3V에 연결한다.
3. 코드를 컴파일하고 아두이노 보드에 업로드하여 실행한 후, 아두이노에서 시리얼 모니터 창을 확인한다. 출력: Temp: xx.x, xx.x *C

#### 컴파일링 및 실행

```
#include <DHT.h>

#define DHTPIN 13     // DHT11 센서 핀 번호
#define DHTTYPE DHT11 // DHT11 센서 타입설정
DHT dht(DHTPIN, DHT11);

void setup() {
  Serial.begin(115200);   // 시리얼 통신 시작
  dht.begin();          // DHT11 센서 초기화
}

void loop() {
  Serial.print(F("Hum: "));
  Serial.print(dht.readHumidity());
  Serial.print(F(" % "));
  Serial.print(F("Temp: "));
  Serial.print(dht.readTemperature());
  Serial.println(F(" *C"));
  delay(2000);
}
```

#### 사용된 함수

- Serial.begin(115200): 시리얼 통신을 시작합니다. 인수 115200은 시리얼 통신 속도를 나타냅니다.
- dht.begin(): DHT11 온습도 센서를 초기화합니다.
- Serial.print(): 시리얼 모니터에 값을 출력합니다.
- dht.readHumidity(): DHT11 센서에서 현재 습도 값을 읽어옵니다.
- dht.readTemperature(): DHT11 센서에서 현재 온도 값을 읽어옵니다.
- delay(2000): 2초 동안 코드 실행을 지연시킵니다.

#### 실행 결과

<img src="https://user-images.githubusercontent.com/93497158/229989598-5aac4a94-0340-4c4f-8b80-6ee658da7c55.png" width="700"/>

## LCD로 Hello world 출력하기

- 준비물 : LCD, ESP32, 브래드보드, 점퍼케이블 4개

#### 회로도

<img src="https://user-images.githubusercontent.com/93497158/230025163-2f661a0a-ed6e-41dd-8bb9-45080fb836b0.jpg" width="700"/>

#### 순서

1. 아두이노 라이브러리에서 LiquidCrystal by Arduino,Adafruit를 설치한다.
2. LCD에 연결한 점퍼케이블(암-수)을 GND핀 - GND, VCC핀 - 5V, SDA핀 - PIN 21, SCL핀 - PIN 22에 연결한다.
3. 코드를 컴파일하고 아두이노 보드에 업로드하여 실행한 후, LCD 패널에 "Hello world"가 출력되는지 확인한다.

#### 컴파일링 및 실행

#### 코드
```
#include <LiquidCrystal_I2C.h>

int lcdColumns = 16;
int lcdRows = 2;

LiquidCrystal_I2C lcd (0x27, lcdColumns, lcdRows); //0x27 or 0x3F

void setup(){
  lcd.init();
  lcd.backlight();
}

void loop(){
  lcd.setCursor(0,0);
  lcd.print("Hello, World!");
  delay(1000);
  lcd.clear();
  lcd.setCursor(0,1);
  lcd.print("Hello, World!");
  delay(1000);
  lcd.clear();
}
```


## 실행 결과

https://user-images.githubusercontent.com/93497158/230020383-d981d863-6402-4e36-87b2-ff677f147482.mp4

## 온습도 LCD로 출력하기

- 준비물 : LCD, 온습도센서, ESP32, 브래드보드, 점퍼케이블 7개

#### 회로도

<img src="https://user-images.githubusercontent.com/93497158/230029597-7c7f08bf-92fd-42fb-b3b4-571079e64188.jpg" width="700"/>

#### 순서

1. DHT 11 온습도 센서를 빨간색 줄(접지)에 연결한다.
- 브래드보드의 파란색과 빨간색 줄: 전원 공급과 접지(Ground)를 위한 연결선
- 파란색 줄: 파란색 줄은 일반적으로 전원(+)을 나타냄. 브래드보드의 파란색 줄은 수직레일에 연결되어 전원 공급을 할 수 있음. 보통 회로에서 양의 전원(+)이 필요한 부분에 파란색 줄을 연결하여 전원을 공급함.
- 빨간색 줄: 빨간색 줄은 일반적으로 접지(Ground, GND)를 나타냄. 브래드보드의 빨간색 줄은 수직레일에 연결되어 접지를 할 수 있음. 보통 회로에서 접지(GND)가 필요한 부분에 빨간색 줄을 연결하여 접지를 구성함.
- 파란색과 빨간색 줄은 회로에서 전원 공급과 접지를 연결하는데 사용되며, 이를 통해 회로를 구성하고 동작시킬 수 있음.


2. 점퍼케이블을 GND핀 - GND, DATA핀 - PIN 13, VCC핀 - 3.3V에 연결한다.
3. 아두이노 라이브러리에서 LiquidCrystal by Arduino,Adafruit를 설치한다.
4. LCD에 연결한 점퍼케이블(암-수)을 GND핀 - GND, VCC핀 - 5V, SDA핀 - PIN 21, SCL핀 - PIN 22에 연결한다.
5. 코드를 컴파일하고 아두이노 보드에 업로드하여 실행한 후, LCD 패널에 온습도가 출력되는지 확인한다. 출력: Temp: xx.x, xx.x *C

#### 컴파일링 및 실행

#### 코드

```
#include "DHT.h"
#define DHTPIN 13
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

#include <LiquidCrystal_I2C.h>
#include <Wire.h>
unsigned long delayTime;

int lcdColumns = 16;
int lcdRows = 2;
LiquidCrystal_I2C lcd(0x27, lcdColumns, lcdRows);

void setup(){
  Serial.begin(115200);
  lcd.init();
  lcd.backlight();
  dht.begin();
}

void loop(){
  delay(1000);
  printValues();
}

void printValues(){
  lcd.setCursor(0,0);
  lcd.print(F("Hum: "));
  lcd.print(dht.readHumidity());
  lcd.print(F(" %"));
  lcd.setCursor(0,1);
  lcd.print(F("Temp: "));
  lcd.print(dht.readTemperature());
  lcd.print(F(" *C "));
  delay(2000);
  lcd.clear();
}
```

## 실행 결과

https://user-images.githubusercontent.com/93497158/230020344-477e6322-8bed-4932-9455-aa75b8bc56a1.mp4

## 실습 과정에서의 문제 해결

#### 누전 발생

연결할 핀이 늘어날수록 점퍼케이블을 브래드보드에 잘못 연결시키는 경우가 발생했다.
- 첫번째로 핀번호를 잘못 연결했을때 아두이노 output에서 error가 발생하고, 두번째로 브래드보드 습도센서에서 누전됬을때 나는 탄 냄새가 났다.
- 이때 재빨리 USB를 뽑고 누전되서 상승한 센서의 온도를 식힌다.
- 미리 그려놓은 회로도를 보면서 다시한번 올바르게 점퍼 케이블을 연결했나 점검한 뒤 컴파일 해준다.
- 이렇게 하면 실습시 발생하는 실수를 줄일 수 있고 누전되는 결과를 막을 수 있다.