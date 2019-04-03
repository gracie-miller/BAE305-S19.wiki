# Lab 7 - Line Follower

## By: Gracie Miller and Rachel Rohrer
# Summary
The goal of this lab was to apply the programming skills gained during [Lab 6](https://github.com/gracie-miller/BAE305-S19/wiki/Lab-6) and make the robot complete a course. The course was U shaped and marked by black tape on the ground. Each tip of the U shape had a horizontal line of tape. The robot was to turn around when it reached the horizontal lines, and its task was to follow along the tape twice both ways.

Challenges during this lab included finding the correct threshold to set the light sensors to, determining the most appropriate amount of time to set the wheels to turn so that they would not veer off course, and deciding how to write the code.

# Materials
* The robot
* Arduino Board

# Assembly Procedures
Assemble the car as specified in [Lab 02](https://github.com/jordelano/BAE-305-Labs/wiki/BAE-305-Spring-2019-Lab-2).
Next write the code needed for the car to follow the course. This can be seen below:

```
const int PMWA = 5;
const int AIN1 = 2;
const int AIN2 = 4;
const int STBY = 3;
const int PMWB = 6;
const int BIN2 = 8;
const int BIN1 = 7;

float threshold = 3.3;
void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
  float sensorValueP = analogRead(A5) * (5.0 / 1024.0);
  float sensorValueD = analogRead (A4) * (5.0 / 1024.0);
  Serial.print (sensorValueP);
  Serial.print ("V\t");
  Serial.print (sensorValueD);
  Serial.println ("V");

 if (sensorValueP < threshold && sensorValueD < threshold) {   
 digitalWrite (STBY, HIGH);
  digitalWrite (AIN1, LOW);
  digitalWrite (AIN2, HIGH);
  digitalWrite (BIN1, LOW);
  digitalWrite (BIN2, HIGH);
   
  analogWrite (PMWB , 154);
  analogWrite (PMWA, 150);

 } else if  (sensorValueP > threshold && sensorValueD < threshold) { 
 digitalWrite (STBY, HIGH);
  digitalWrite (AIN1, LOW);
  digitalWrite (AIN2, HIGH);
  digitalWrite (BIN1, LOW);
  digitalWrite (BIN2, HIGH);
  
  analogWrite (PMWA, 120);
  analogWrite (PMWB, 200);
 
 } else if  (sensorValueD > threshold && sensorValueP < threshold) { 
 digitalWrite (STBY, HIGH);
  digitalWrite (AIN1, LOW);
  digitalWrite (AIN2, HIGH);
  digitalWrite (BIN1, LOW);
  digitalWrite (BIN2, HIGH);
  
  analogWrite (PMWA, 200);
  analogWrite (PMWB, 120);
   
 } else{
 digitalWrite (STBY, HIGH);
  digitalWrite (AIN1, LOW);
  digitalWrite (AIN2, HIGH);
  digitalWrite (BIN1, HIGH);
  digitalWrite (BIN2, LOW);

    analogWrite (PMWB, 154);
    analogWrite (PMWA, 150);
}

}
```
** should the description of the code go here or in the discussion?**

# Test Equipment
 * Arduino IDE
 * USB cord

# Test Procedures
In order to ensure that the car followed the line, the car needed to be calibrated. This had to be done experimentally which included reading the different voltages produced by the light sensors when the car was over either the black tape or over the white tile. 

# Test Results
Unfortunately, the robot never did make the journey along the tape. The robot seemed to do fine along the straight aways, but would be unsuccessful in making the turn.

# Discussion
A large portion of the lab was spent writing the code. An ```if else``` loop was used. We alternated between having the ultimate else statement being both light sensors being over the tape and both light sensors being over the tile.

Ultimately the car was not able to correctly follow the course outlined in tape. However, we believe this was in part due to the front end of the front not being close enough to the ground among other things. Due to the time allotment of lab, we were not able to fully calibrate the car and fix all of the issues we encountered. In addition to this, towards the end of lab, the batteries to the car started to die, and this caused a slight difference in the voltage readings that were being received and overall affected our voltage threshold. 