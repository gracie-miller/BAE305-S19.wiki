# Lab 5 - Microcontrollers
## By: Gracie Miller and Rachel Rohrer
# Summary
The goal of this lab was to become familiar with using Arduino and aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa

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

The circuit looked like this:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20blink.JPG)

### AnalogReadSerial:
The AnalogReadSerial example circuit was built following this schematic:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20AnalogReadSerial%20Schematic.png)

The circuit looked like this:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20AnalogReadSerial2.JPG)

### DigitalReadSerial:
The DigitalReadSerial example circuit was built following this schematic:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20DigitalReadSerial%20Schematic.png)

The circuit looked like this:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20BigitalReadSerial.JPG)

**Modified:**

In the same circuit as above, the resistor was replaced with an LED
The circuit looked like this:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20DigitalReadSerial%20LED.JPG)

### AnalogInOutSerial:
The Blink example circuit was built following this schematic:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20AnalogInOutSerial%20Schematic.png)

The circuit looked like this:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%2005%20AnalogInOutSerial.JPG)


# Test Equipment
* Laptop Computer
* Arduino

# Test Procedures
### Blink
The Blink circuit was built and connected to the laptop. The Blink built in example was opened and run. The Blink code is shown below:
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

### AnalogReadSerial
### DigitalReadSerial
### AnalogInOutSerial

# Discussion

*How does he want us to cite the schematics?*