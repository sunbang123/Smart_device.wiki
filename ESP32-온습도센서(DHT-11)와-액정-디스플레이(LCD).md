# 실습 보고서

## 실습 목차

#### 온습도를 Serial Monitor에 출력하기
#### LCD에 Hello world 출력하기
#### 온습도를 LCD에 출력하기

- 준비물 : LCD, 온습도 센서

#### 온습도 센서 DHT

아두이노에서 사용되는 온습도센서는 디지털 혹은 아날로그 신호를 출력하는 DHT(Digital Humidity and Temperature) 센서입니다. 
온습도센서에서 아날로그 출력 신호는 습도와 온도 값으로 구성됩니다. 습도 값은 전기 저항을 이용하여 측정됩니다. 습도가 높을수록 전기 저항이 낮아지며, 습도가 낮을수록 전기 저항이 높아집니다. 따라서 습도 측정 센서에서는 전기 저항값에 비례하는 아날로그 출력 신호를 생성합니다.

<img src="https://user-images.githubusercontent.com/93497158/229986997-4bc5c58c-1aab-4a8d-a851-0d5b21f3ee6e.png" width="700"/>


온도 값은 일반적으로 온도 계수가 있는 NTC(음극온도계) 센서를 사용하여 측정됩니다. 센서는 반도체 재료로 만들어지며, 온도가 올라가면 전기 저항이 증가합니다. NTC 센서는 온도가 올라가면 전기 저항이 감소합니다. 이러한 방식으로 온도 측정 센서에서는 온도에 대한 아날로그 출력 신호를 생성합니다. 측정된 아날로그 신호는 디지털로 변환하여 아두이노 보드로 전달합니다. 이렇게 계산된 값은 사용자가 원하는 방식으로 표시하거나 다른 장치와 통신하는 데 사용될 수 있습니다.

#### 온습도 센서 DHT


## 온습도 Serial Monitor 출력하기

#### 컴파일링 및 실행

```
#include <DHT.h>

#define DHTPIN 13     // DHT11 센서 핀 번호
#define DHTTYPE DHT11 // DHT11 센서 초기화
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

#### 초기화를 안했을때 발생하는 에러

초기화 함수를 사용하지 않았을때 센서에 대한 설정을 수행할 수 없습니다.
이 초기화 함수는 센서의 모델 및 핀 번호를 설정하고, 필요한 내부 변수를 초기화합니다.
초기화함수 dht.begin()를 사용해서 센서에서 제대로 된 값을 읽어옵시다.

</br></br>
<img src="https://user-images.githubusercontent.com/93497158/229990099-abdbc49c-a200-42b7-a7a5-833cc3aae82f.png" width="700"/>

## 온습도 LCD로 출력하기

#### 컴파일링 및 실행


## 실행 결과


https://user-images.githubusercontent.com/93497158/227442631-962a3173-79f8-4be5-a45d-a4614e641ac3.mp4


