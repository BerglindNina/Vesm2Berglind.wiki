# Verkefni 4 - Svarblað

Smelltu á Raw hér fyrir ofan og afritaðu svo textann í wiki síðuna þína fyrir verkefni 4.

## 4.1 Rafþéttar og tranistorar (1%)

1. Hver er munurinn á rafhlöðu og rafþétti?
    - Svar: Rafþéttir hleður í sig auka rafmagni frá rafhlöðunni og sendir það frá sér þegar raflaðan gefur ekki eins mikin rafmagn frá sér svo straumurinn er alltaf jafnur
1. Hvað gerir transistor?
   - Svar:
2. Hvað heita lappirnar á transistor?
   - Svar:

---

## 4.2 Servo Motors (2%)

- [Hlekkur á myndband - Sweep]()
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

- [Hlekkur á myndband - Potentiometer]()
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
    - Svar:
2. Hvað snýst servo motor margar gráður þegar hár púls (e. pulse) varir í 1.5 millisekúndur?
    - Svar:

---

## 4.3. DC Motors (1%)

- [Hlekkur á myndband]()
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
   - Svar:
2. Afhverju þurfum við að nota viðnám, transistor og diode með DC mótor í _Lesson 13. DC Motors_?
   - Svar:
3. Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor?
   - Svar:

---

## 4.4. H-Bridge (1%)

1. Hvað er hægt að gera með L293D?
   - Svar:
2. Hver er munurinn á L293 or L293D?
   - Svar:

---

## 4.5. DC motor reversing (2%)

[Hlekkur á myndband]()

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
    - Svar:
1. L293D er með tvo +V pinna (8 and 16), útskýrðu þá.
    - Svar:

