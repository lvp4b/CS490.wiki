**Description**:
Uses an ultrasonic distance sensor to tell when an object is too close, and when it's too close, makes some noise and flashes some lights.

**Materials Used**:
* Arduino Mega 2560
* 1 x Red LED
* 4 x Dupont Wires (female to male)
* 3 x Dupont Wires (male to male)
* Buzzer
* Ultrasonic sensor
* 220 ohms resistor

**Code Snippets**

```
// Defines pins numbers
const int trigPin = 12;
const int echoPin = 11;
const int ledPin = 9;

void setup() {
  pinMode(trigPin, OUTPUT); // Sets the trigPin as an Output
  pinMode(echoPin, INPUT); // Sets the echoPin as an Input
  pinMode(ledPin, OUTPUT); // Sets the LED and buzzer on the same pin as an Output
  Serial.begin(115200); // Starts the serial communication
}

void loop() {
  // Clears the trigPin
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  // Sets the trigPin on HIGH state for 10 micro seconds
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  // Reads the echoPin, returns the sound wave travel time in microseconds, max 2 meters
  long duration = pulseIn(echoPin, HIGH, 11764);

  // Calculating the distance
  float distance= (duration*0.034)/2;  //Speed of sound in air  at  standard condition = 0.034cm/µs
  
  String message = "Distance ";

  if (distance == 0) {
    message += ">200cm";
    digitalWrite(ledPin, LOW);
  } else if (distance < 50) {
    message += distance;
    message += "cm (WARNING!!)";

    // flash LED and make noises
    digitalWrite(ledPin, !digitalRead(9));
  } else {
    message += distance;
    message += "cm";
    digitalWrite(ledPin, LOW);
  }
  
  // Prints the distance on the Serial Monitor
  Serial.println(message);
    
  delay(100);
}
```

External script to copy data to a log file:
```
(stty speed 115200 > /dev/null && cat) < /dev/cu.usbmodem14201 | tee serial.txt
```

**Video Link**: [ICP 5 Video](https://www.youtube.com/watch?v=BGNUTFZ7S04)

**Screenshot**
![](https://i.imgur.com/T6Sdboe.jpg?1)

**Learnings from the Lesson**: Learned how to do an external script using MacOS terminal.

**Limitations**: Must use 5V for sensor to work.

**References**: Basic code source provided by lesson