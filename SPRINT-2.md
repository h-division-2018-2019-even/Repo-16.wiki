## SPRINT 2

# OBSTACLE DETECTION

FABRICATION PLAN

* Connecting wires
* Ultrasonic sensor

INTERACTION ASPECT DETAILS
ENERGY INTERACTION
* Power bank to Arduino mega 2560
* 12V battery to DC motors

DATA INTERACTION
* Program from arduino IDE to arduino 2560
* MIT app to bluetooth
* Bluetooth to Arduino mega 2560

PROGRAM
digitalWrite(trigPin,LOW);
delay(1);
digitalWrite(trigPin,HIGH);
delay(5);
digitalWrite(trigPin,LOW);
duration=pulseIn(echoPin,HIGH);
distance=(duration/2)/29.1;
Serial.print(distance);
Serial.println("CM");


## BUILT SUB SYSTEM PHOTO
