# Lab 5 - Microcontrollers
## By: Gracie Miller and Rachel Rohrer
# Summary
The goal of this lab was to become familiar with using Arduino and how the software controls hardware. Four built in example Arduino programs were used and modified: Blink, AnalogReadSerial, DigitalReadSerial, and AnalogInOutSerial.

# Materials
* Breadboard
* Wires
* LED
* 220 Ω Resistor
* 10 kΩ Resistor
* Button
* Potentiometer

# Assembly Procedures
There were five different circuits built for the four Arduino built in examples.
### Blink:
The Blink example circuit was built following this schematic:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20blink%20Schematic.png)

Blink. (2015, July 28). Retrieved from: https://www.arduino.cc/en/Tutorial/Blink

The circuit looked like this:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20blink.JPG)


After the circuit was built, it was connected to the laptop. The Blink built in example was opened and run. The Blink code did not require any alterations in order to perform correctly with the circuit that was built. The code is shown below:
```
/*
  Blink
  Turns on an LED on for one second, then off for one second, repeatedly.
  Most Arduinos have an on-board LED you can control. On the Uno and
  Leonardo, it is attached to digital pin 13. If you're unsure what
  pin the on-board LED is connected to on your Arduino model, check
  the documentation at http://www.arduino.cc
  This example code is in the public domain.
  modified 8 May 2014
  by Scott Fitzgerald
 */


// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin 13 as an output.
  pinMode(13, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);              // wait for a second
  digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);              // wait for a second
}
```
### AnalogReadSerial:
The AnalogReadSerial example circuit was built following this schematic:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20AnalogReadSerial%20Schematic.png)

Analog Read Serial. (2015, July 28). Retrieved from: 
         https://www.arduino.cc/en/Tutorial/AnalogReadSerial

A second potentiometer was added to the circuit instead of just one, as is in the schematic, and connected to a second analog pin. The circuit looked like this:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20AnalogReadSerial2.JPG)

After the AnalogReadSerial circuit was built, it was connected to the laptop. The AnalogReadSerial built in example was opened and run. The AnalogReadSerial code is shown below:
```
/*
  AnalogReadSerial
  Reads an analog input on pin 0, prints the result to the serial monitor.
  Graphical representation is available using serial plotter (Tools > Serial Plotter menu)
  Attach the center pin of a potentiometer to pin A0, and the outside pins to +5V and ground.
  This example code is in the public domain.
*/

// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  float sensorValue = analogRead(A0)* (5.0/1024.0);
  float sensorValue1 = analogRead(A1)* (5.0/1024.0);
  // print out the value you read:
  Serial.print(sensorValue);
  Serial.println(" V");
  Serial.print(sensorValue1);
    Serial.println(" V");
  delay(1000);        // delay in between reads for stability
}
```
### DigitalReadSerial:
The DigitalReadSerial example circuit was built following this schematic:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20DigitalReadSerial%20Schematic.png)

Digital Read Serial. (2015, July 28). Retrieved from: https://www.arduino.cc/en/Tutorial/DigitalReadSerial 

The circuit looked like this:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20BigitalReadSerial.JPG)

The code attached to this circuit goes as follows:
```
int pushButton = 2;

// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
  // make the pushbutton's pin an input:
  pinMode(pushButton, INPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input pin:
  int buttonState = digitalRead(pushButton);
  // print out the state of the button:
  Serial.println(buttonState);
  delay(1);        // delay in between reads for stability
}
```

**Modified:**

In the same circuit as above, the resistor was replaced with an LED
The circuit looked like this:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20DigitalReadSerial%20LED.JPG)

After the DigitalReadSerial circuit was built, it was connected to the laptop. First, the DigitalReadSerial built in example was opened and run while operating the switch. Later, when the LED was added, the code was altered such that when the switch was pushed down the LED turned on, and when the switch was not pushed down, the LED was off. The modified DigitalReadSerial code is shown below:
```
/*
  DigitalReadSerial
 Reads a digital input on pin 2, prints the result to the serial monitor
 This example code is in the public domain.
 */

// digital pin 2 has a pushbutton attached to it. Give it a name:
int pushButton = 2;
int LED = 9;
// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
  // make the pushbutton's pin an input:
  pinMode(pushButton, INPUT);
  pinMode(LED, OUTPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input pin:
  int buttonState = digitalRead(pushButton);
  // print out the state of the button:
  Serial.println(buttonState);
  if (buttonState == HIGH) {
    digitalWrite(LED, HIGH);
  }
  else {
    digitalWrite(LED, LOW);
  }
        // delay in between reads for stability
}
```
### AnalogInOutSerial:
The AnalogInOutSerial example circuit was built following this schematic:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20AnalogInOutSerial%20Schematic.png)

Analog In, Out Serial. (2015, July 28). Retrieved from: https://www.arduino.cc/en/Tutorial/AnalogInOutSerial

The circuit looked like this:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20AnalogInOutSerial.JPG)

After the AnalogInOutSerial circuit was built, it was connected to the laptop. The AnalogInOutSerial built in example was opened and run. The AnalogInOutSerial code is shown below:
```
/*
  Analog input, analog output, serial output
 Reads an analog input pin, maps the result to a range from 0 to 255
 and uses the result to set the pulsewidth modulation (PWM) of an output pin.
 Also prints the results to the serial monitor.
 The circuit:
 * potentiometer connected to analog pin 0.
   Center pin of the potentiometer goes to the analog pin.
   side pins of the potentiometer go to +5V and ground
 * LED connected from digital pin 9 to ground
 created 29 Dec. 2008
 modified 9 Apr 2012
 by Tom Igoe
 This example code is in the public domain.
 */

// These constants won't change.  They're used to give names
// to the pins used:
const int analogInPin = A0;  // Analog input pin that the potentiometer is attached to
const int analogOutPin = 9; // Analog output pin that the LED is attached to

int sensorValue = 0;        // value read from the pot
int outputValue = 0;        // value output to the PWM (analog out)

void setup() {
  // initialize serial communications at 9600 bps:
  Serial.begin(9600);
}

void loop() {
  // read the analog in value:
  sensorValue = analogRead(analogInPin);
  // map it to the range of the analog out:
  outputValue = map(sensorValue, 0, 1023, 0, 255);
  // change the analog out value:
  analogWrite(analogOutPin, outputValue);

  // print the results to the serial monitor:
  Serial.print("sensor = ");
  Serial.print(sensorValue);
  Serial.print("\t output = ");
  Serial.println(outputValue);

  // wait 2 milliseconds before the next loop
  // for the analog-to-digital converter to settle
  // after the last reading:

}
```

# Test Equipment
* Laptop Computer
* Arduino

# Test Procedures
Because this lab serviced as a way familiarize ourselves with using Arduino and its components, there were very few test procedures to be conducted. For each of the circuits built, the accompanying code was run in order to ensure that both the circuit was set up and that the code was written correctly. 


# Discussion
The code for each of circuits built was composed of declarations, setup, and the loop. The declarations initialize the input and output pins and gives names to specific pins. The setup section of the code initializes communication rates and can also named specific pins. The loop runs a continuous set of specified functions for forever. Each of these sections of code are modified to fit both a specific project and circuit.

The Blink program operated a simple circuit of just the LED and resistor in series. The circuit was connected to pin13 on the Arduino, so in the code, pin13 was set as the output. This was done in the `void setup` section so that it only had to be done once. In the `void loop` portion of the code,the `digitalWrite` commands alternated between passing high voltage (~5V) and low voltage (~0V) through the circuit, holding each setting for one second. The LED was on during periods of high voltage and off otherwise.

The AnalogReadSerial program was used to read the resistance of a potentiometer. The `float` commands converted the 0-1024 analog scale of the potentiometers to a voltage reading between 0 and 5V. It also established a variable to represent the two potentiometers and which of the two analog pins each was connected to. `Serial.print` would display the readings from the potentiometers onto a scrolling window.

The DigitalReadSerial program was used as it is in the example program list and also with a small modification.

One issue that we encountered during this lab was the organization of the circuit. We built all of the circuits without deconstructing any of the circuits, so we had multiple circuits running off the Arduino at the same time. This got to be a little confusing towards the end of the lab. If we were to repeat this lab, we would have built deconstructed each circuit before assembling the next one. 