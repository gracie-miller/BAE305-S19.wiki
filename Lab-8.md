# Lab 8 - Transistors and Transistor Switches

## By: Gracie Miller and Rachel Rohrer
# Summary
The purpose of this lab was to get familiar with using transistors and transistor switches in circuits. A series of different circuits were to help with this objective. In addition to this Arduino was incorporated into the lab at the end in which code was written so that a fan would turn on and then turn off?

# Materials
* JAMECO Breadboard JE27
* TIP 31C transistor
* 270 Ohm, 1K Ohm, and 2.2 Ohms resistors
* Fan
* LED
* Switch button
* 1K Ohm Potentiometer
* Arduino
* wires
* Global  Specialties 1301A Power Supply
# Assembly Procedures
Build Circuit 1 following the schematic below:

![](https://raw.githubusercontent.com/gracie-miller/BAE305-S19/master/Lab08%20Pictures/Lab08%20C1.png)

Build Circuit 2 following the schematic below:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab08%20Pictures/Lab08%20C2.png)

Build Circuit 3 following the schematic below:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab08%20Pictures/Lab08%20C3.png)

Build Circuit 4 following the schematic below:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab08%20Pictures/Lab08%20C4.png)

Build Circuit 5 following the schematic below:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab08%20Pictures/Lab08%20C5.png)

Circuit 6:
For Circuit 6, disconnect the potentiometer from Circuit 5. The potentiometer will be replaced by the Arduino with a PWM capable pin from the Arduino in Test position 6.

# Test Equipment
* Fluke 87 True RMS Multimeter
* MY 69 Multimeter
* Precision 815

# Test Procedures
Before building any circuits, measure the resistance of each resistor using the Fluke and record the values. 
After building Circuit 1, measure the voltage from each of the designated test points (indicated as T#) when the switch is on and when the switch is off. Then measure the voltage across the R1, the LED, and the switch. Using Ohm's law calculate the current through the LED.

After building Circuit 2, measure the voltage from each of the designated test points (indicated as T# in the above schematic) when the switch is on and when the switch is off. Then measure the voltage across the R1 and R2, the LED, and the switch. Using Ohm's law calculate the current through the LED and R2 for when the switch is on and when the switch is off.

After building Circuit 3, measure the voltage from each of the designated test points (indicated as T# in the above schematic) when the LED is just barely glowing. Then measure the voltage across the R1, R2, and the LED. Then repeat the process after increasing the brightness of the LED by adjusting the potentiometer slightly. Repeat this process again until 4 Midpoints as well as the voltage measurements for when the LED is at full brightness have been recorded. Using Ohm's law calculate the current through the LED, R2, and the Gain for when each the 6 measurement points. 

After building Circuit 4, measure the voltage from each of the designated test points (indicated as T# in the above schematic) when the switch is on and when the switch is off. Then measure the voltage across the R1 and R2, the motor, and the switch. Using Ohm's law calculate the current through the motor and R2 for when the switch is on and when the switch is off.

After building Circuit 5, measure the voltage from each of the designated test points (indicated as T# in the above schematic) when the fan is just barely turning. Then measure the voltage across the R1, R2, and the motor. Then repeat the process after increasing the fan speed by adjusting the potentiometer slightly. Repeat this process again until 4 Midpoints as well as the voltage measurements for when the fan is at full speed have been recorded. Using Ohm's law calculate the current through the motor, R2, and the Gain for when each the 6 measurement points.

# Test Results
Resistor Values:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab08%20Pictures/Lab08%20Rval.png)

Circuit 1:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab08%20Pictures/Lab%2008%20C1%20Results.png)

Circuit 2:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab08%20Pictures/Lab08%20C2%20Results.png)

Circuit 3:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab08%20Pictures/Lab08%20C3%20Results.png)
I think the graph should go here, and we could talk about the results more in the discussion?

Circuit 4:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab08%20Pictures/Lab08%20C4%20Results.png)

Circuit 5:

![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab08%20Pictures/Lab08%20C5%20Results.png)

# Discussion

Q1: How  does  the  current through the button compare between circuits 1 and 2?
       
 we didn't measure the current through the button in circuit 1 or circuit 2?????

Q2: What  is  the  voltage  drop (VCE) across the transistor (Q1) when the LED is on? In this state, the  transistor  should  be  operating  in  the  saturation  region.  The datasheet  mentions  a  maximum  voltage  drop  (VCE)  of  1.2V.  We would actually like a much smaller value, such as the fraction of a volt that you measure across the switch, S1, when it is pressed. How  does  your  measured  VCE    compare  to  the  ideal  or  the maximum listed in the datasheet?
     
 VCE = 0.016 when the switch is on. This is much lower than the maximum of 1.2V. The measured voltage across the transistor is 75 times smaller than the maximum voltage drop. When the switch is off, VCE= 3.54V. This is much larger than the 1.2V maximum. 

Q3?: In  your  lab  report,  create  a  table  and  a graph  showing  IB,  IC,  Gain,  and  VCE for  the  various  input voltages. We need this for both the LED and the motor.
     
 I dont know what the input voltages are, or am I dumb?

Q4: What  is  the  voltage  drop  (VCE) across the transistor (Q1) when the motor is on? How does this compare with the circuit that switched the LED?
     
When the motor is on, VCE= 0.07V. This is a little larger than the VCE for the circuit with the LED. This may be because the motor requires more voltage???

Q5:  How much current is going through the  motor?  How  does  this  compare  to  the  current  that  the  LED  circuit used?  If  the  switch  was  only  just  barely  able  to  meet  the  current requirements of the LED, could it support the motor directly or would the transistor switch be required?
     
 There is 4.77 amps going through the motor. There was only 2.04 Amps going through the LED. If the switch was only just able to barely meet the current requirements of the LED, it could not support the motor without the transistor because there was a lot more current going through the motor than the LED. 

Q6: How does the gain and saturation voltage vary between the circuit configurations?
