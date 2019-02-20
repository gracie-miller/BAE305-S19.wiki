# Lab 4 - Lab 4 Op Amps

## By: Gracie Miller, Katelyn Rice, and Rachel Rohrer
# Summary
The goal of this lab was to examine the limitations of an Op Amp given three different gains. To achieve the varied gains, three different circuits were built. For each circuit, eight input voltages were recorded, the resulting output voltages were recorded, and the expected output voltage was calculated. After collecting all the readings, it was clear that the Op Amp reaches a voltage at which it can not amplify the input signal more and the output voltage plateaus.

# Materials
* Resistors
   * 10 kΩ
   * (2) 68 kΩ
   * 150 kΩ
   * 8.2 kΩ
   * 330 kΩ
   * (2) 1 kΩ
   * 270 kΩ
   * 1.5 MΩ
* 8 pin DIP Op Amp
* JAMECO Breadboard JE27

# Assembly Procedures
1. Using the Op Amp, a 10 kΩ resistor, and two 68 kΩ resistors, build a circuit as shown
![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%204%20circ%201.JPG)
2. Using the Op Amp, one 10 kΩ, one 150 kΩ, one 8.2 kΩ and one 330 kΩ resistor, build a circuit as shown
![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%204%20circ%202.JPG)
3. Using the Op Amp, one 270 kΩ, two 1kΩ, and one 1.5MΩ, build a circuit as shown
![](https://github.com/gracie-miller/BAE305-S19/blob/master/Lab%204%20circ%203.JPG)

# Test Equipment
* Fluke 87 True RMS Multimeter
* MY 69 Multimeter
* Global  Specialties 1301A Power Supply
* Global Specialties 200kHz Function Generator 2001A
* Tektronix TDS 2012 TWo Channel Digital Storage Oscilloscope
* Precision 815

# Test Procedures
### Resistor Values:
For each resistor, we first read its advertised resistance using its color code. A table in Excel was used to calculate the maximum and minimum values of the resistor based on its tolerance. The DMMs were set to Ohms and their probes were placed directly (one DMM at a time) on the resistors’ wires to measure their actual resistance.

### Capacitor Values:
The above method was repeated to measure the capacitance. However, the instruments used were the Fluke DMM and the Precision 815. The FLuke DMM was set to measure capacitance (Farads) not resistances (Ohms).

### Voltage Values:
After turning the DC Power Supply on, it was set on V1 and the voltage was to set to +1.5V. The probes of the Fluke DMM were placed in corresponding V1 outlets and the voltage was measured. This was repeated on V1 for +7.0V and +12.5V. The power supply was then switched to V2 and values of +1.5V, +7.0V, and +12.5V were again measured. The process was repeated once more on V1 and V2 for the DC Power Supply on the 5V setting. 

### Amplitude and Frequency Values:

**“Counting Squares”:** The number of boxes from the midpoint to the peak of the sin wave on the oscilloscope were counted. This number was then multiplied by the voltage being supplied, in this case being 200mV. This was the amplitude of the wave. To determine the frequency, the number of boxes from peak to peak was counted and this number was multiplied by the period of the wave, in this case being 100s. The inverse of that value was the frequency as frequency is the inverse of period.

**Cursors:** The cursor function of the oscilloscope was selected, and the oscilloscope was set to the voltage reading setting. The cursors were then moved so that one was placed at the midpoint of the wave and the other was placed at the peak of the wave. The ΔV was then recorded as the amplitude of the wave. To determine the frequency, the oscilloscope was set to the period or frequency setting. The cursors were then moved so that they were placed in a peak-to-peak position, and the frequency was recorded. 

**Oscilloscope Features:** The oscilloscope was set to read values received from channel 1. The oscilloscope displayed peak-to-trough values of amplitude, so the displayed ΔV was divided by 2 to determine from the midpoint to peak amplitude value. The frequency of the wave was directly displayed as a feature on the oscilloscope, and this value was recorded. 

**Generic/Fluke:** The DMM probes were set to V and placed in the corresponding outlets on the proto board. In order to determine the midpoint-to-peak value of amplitude, the displayed value on the DMM was multiplied by the square root of two in order to convert from RMS. The DMMs were then set to the frequency setting and the values were recorded. 

# Test Results
**Resistor Values:**
![](https://github.com/gracie-miller/BAE305-S19-Lab1/blob/master/Lab1%20Resistors.png)

**Capacitor Values:**
![](https://github.com/gracie-miller/BAE305-S19-Lab1/blob/master/Lab1%20Capacitors.png)

**Voltage Values:**
![](https://github.com/gracie-miller/BAE305-S19-Lab1/blob/master/Lab1%20voltages.png)

**Amplitude and Frequency Values:**
![](https://github.com/gracie-miller/BAE305-S19-Lab1/blob/master/Lab1%20amp.png)

# Discussion
On initial testing of the capacitors, we made an error by using the generic multimeter rather than the Precision 815. The values we found were far smaller than the values found through other means. Fortunately, we corrected our mistake at the end of the lab time and found values with the correct instrument. These values were consistent with what we had found previously.
All of our measured resistance values were within the expected ranges as were the measured capacitance values. The readings from the DMMs were very near what the power source was set at. However, the DMM readings of the amplitude from the function generator did not as closely agree with the other methods of measurement. The DMMs were consistent with the other measurements when measuring the frequency.

