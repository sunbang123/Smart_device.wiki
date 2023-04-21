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

https://user-images.githubusercontent.com/93497158/233608659-2111243e-9491-4d69-a5c2-63b1c8f04059.mp4

