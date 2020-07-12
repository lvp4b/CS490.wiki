**Description**: A basic IoT project that uses an Arduino to allow the user to push a button to alternate green LED light to two red blinking LEDS.

**Materials used**:
* Arduino Mega 2560
* 2x Red LEDs
* Green LED
* Some male-male DuPont cables
* 3x 220 ohm resistors
* 1x 10k ohm resistor
* Momentary push button
* Solderless breadboard

**Code Snippets** 

```
void setup() {
  pinMode(1, OUTPUT);
  pinMode(2, OUTPUT);
  pinMode(3, OUTPUT);
  pinMode(4, INPUT);
}

void loop() {
  int switchState = digitalRead(4);
  
  if(switchState == LOW) {
  // the button is not pressed

  digitalWrite(1, HIGH); // green LED
  digitalWrite(2, LOW); // red LED
  digitalWrite(3, LOW); // red LED
  }

  else {
  digitalWrite(1, LOW);
  digitalWrite(2, LOW);
  digitalWrite(3, HIGH);

  delay(100); // wait for a 100 seconds
  digitalWrite(2, HIGH);
  digitalWrite(3, LOW);
  delay(100);
  }
}
```

[Github repository](https://github.com/lvp4b/CS490/tree/master/ICP1/Arduino)

**Screenshot**
![](https://i.imgur.com/vPlyMWO.jpg)

**Video Link**: [ICP 1 Video](https://www.youtube.com/watch?v=5ZRqMla5GqE)

**Learnings from the Lesson**: This lesson is a good introduction to working with an Arduino, breadboard, LEDs, and other components. It is good practice for physical debugging and coding.

**Limitations**: This is a basic project that has no limitations.

**References**: Source code provided by lesson
