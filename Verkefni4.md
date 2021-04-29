## # Verkefni 4 - Svarblað

Smelltu á Raw hér fyrir ofan og afritaðu svo textann í wiki síðuna þína fyrir verkefni 4.

## 4.1 Rafþéttar og tranistorar (1%)

1. Hver er munurinn á rafhlöðu og rafþétti?
    - Svar: Rafþéttir hleður í sig auka rafmagni frá rafhlöðunni og sendir það frá sér þegar raflaðan gefur ekki eins mikin rafmagn frá sér svo straumurinn er alltaf jafnur
1. Hvað gerir transistor?
   - Svar: Hægt er að nota Transistor til að stjórna flæði rafstraums þar sem lítið magn af straumi í Base, stýrir stærri straumi milli Collector og Emitter. Þeir geta verið notaðir til að magna upp veikt merki, sem sveiflujöfnun eða sem rofa.
2. Hvað heita lappirnar á transistor?
   - Svar: emitter (e), base(b) og collector(c)

---

## 4.2 Servo Motors (2%)

```c
#include <Servo.h>

int servoPin = 9;
Servo servo;
int angle = 0;  // servo position in degrees

void setup() {
    servo.attach(servoPin);
}

void loop() {

    // scan from 0 to 180 degrees
    for(angle = 0; angle < 180; angle++) {
        servo.write(angle);
        delay(15);
    }
    
    // now scan back from 180 to 0 degrees
    for(angle = 180; angle > 0; angle--) {
        servo.write(angle);
        delay(15);
    }
}
```

```c
#include <Servo.h>

int potPin = 0;
int servoPin = 9;
Servo servo;

void setup() {
    servo.attach(servoPin);
}

void loop() {
    int reading = analogRead(potPin);
    int angle = map(reading, 0, 1023, 0, 180);
    servo.write(angle);
}
```

1. Afhverju er heppilegt að nota rafþéttir með servo motor?
    - Svar: Því mótorinn tekur inn skilaboð um snúnig með rafmagni og ef það fer að hökta þá fær hann röng skilaboð
2. Hvað snýst servo motor margar gráður þegar hár púls (e. pulse) varir í 1.5 millisekúndur?
    - Svar: Hann sníst 90 gráður
---

## 4.3. DC Motors (1%)

- [Hlekkur á myndband](https://scontent.xx.fbcdn.net/v/t1.15752-9/173550707_1418718821804573_3550298960471066799_n.jpg?_nc_cat=103&ccb=1-3&_nc_sid=58c789&_nc_ohc=Bc1NM7CcSgkAX9gG8db&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=505b4a218f9952e5e1412674bd48d7d3&oe=609E49F5)
```c

int motorPin = 5;
 
void setup() 
{ 
  pinMode(motorPin, OUTPUT);
  Serial.begin(9600);
  while (! Serial);
  Serial.println("Speed 0 to 255");
} 
 
 
void loop() 
{ 
  if (Serial.available())
  {
    int speed = Serial.parseInt();
    if (speed >= 0 && speed <= 255)
    {
      analogWrite(motorPin, speed);
    }
  }
}
```

1. Afhverju þurfum við að nota PWM pinna til að stýra DC mótor?
   - Svar: PWM pinnin getur sent út mismunandi upplýsingar í gegnum þessa þinna og þá getur maður stjórnað því hvaða afli mótorinn er á
2. Afhverju þurfum við að nota viðnám, transistor og diode með DC mótor í _Lesson 13. DC Motors_?
   - Svar: Dc Mótorinn þarf meira afl en Arduino ræður við að framleiða og getur það eiðilagt hann. Þetta er gert til að magna upp strauminn en á sama tíma að eiðileggja Arduino ekki
3. Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor?
   - Svar: stýrimótor er nákvæmari en DC en ræður ekki við neina þyngd sem DC mótorin getur.

---

## 4.4. H-Bridge (1%)

1. Hvað er hægt að gera með L293D?
   - Svar: L293D er 16 pinna "Motor Driver IC" sem getur stjórnað setti af tveimur DC mótorum samtímis í hvaða átt sem er. L293D er hannaður til að veita tvíátta drifstrauma allt að 600 mA (á rás) við spennu frá 4,5 V til 36 V (á pinna 8). Þú getur notað það til að stjórna litlum rafmótorum (leikmótorum)
2. Hver er munurinn á L293 or L293D?
   - Svar: L293 er hönnuð til að gefa tvíátta drifstrauma með styrk allt að 1 A á voltstraum frá 4,5 Volt til 36 Volt. L293S er hannað til að veita tvíátta drifstraum upp að 600-mA á voltastyrknum frá 4,5 Volt til 36 Volt
---

## 4.5. DC motor reversing (2%)


```c
int enablePin = 11;
int in1Pin = 10;
int in2Pin = 9;
int switchPin = 7;
int potPin = 0;

void setup()
{
  pinMode(in1Pin, OUTPUT);
  pinMode(in2Pin, OUTPUT);
  pinMode(enablePin, OUTPUT);
  pinMode(switchPin, INPUT_PULLUP);
}

void loop()
{
  int speed = analogRead(potPin) / 4;
  boolean reverse = digitalRead(switchPin);
  setMotor(speed, reverse);
}

void setMotor(int speed, boolean reverse)
{
  analogWrite(enablePin, speed);
  digitalWrite(in1Pin, ! reverse);
  digitalWrite(in2Pin, reverse);
}
```

1. Hvað gerir kóðinn?
    - Svar: Þetta er kóðin til að stjórna stefnu sem mótorin fer
1. L293D er með tvo +V pinna (8 and 16), útskýrðu þá.
    - Svar: pinni 4, 5, 13 og 14 eru GND. pinnar 8 og 16  eru fyrir 5 volt. pinnar 3, 6, 14 og 11 eru fyrir Output en pinnar 2, 7, 15 og 10 eru fyrir innput og pinni 1 og 9 er On  Off

https://github.com/BerglindNina/Vor2021
Þetta er slóðin að myndonum því ég var í smá tæknilegum erfileikum með að birta þær