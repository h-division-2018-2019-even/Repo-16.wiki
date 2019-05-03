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

### PROGRAM
pinMode(trigPin,OUTPUT); 
pinMode(echoPin,INPUT);
digitalWrite(trigPin,LOW);
delay(1);
digitalWrite(trigPin,HIGH);
delay(5);
digitalWrite(trigPin,LOW);
duration=pulseIn(echoPin,HIGH);
distance=(duration/2)/29.1;
Serial.print(distance);
Serial.println("CM");
if(distance<=10)
{
  digitalWrite(12,HIGH);
  digitalWrite(11,HIGH);
  digitalWrite(10,HIGH);
  digitalWrite(9,HIGH);  
}

## BUILT SUB SYSTEM PHOTO
  ![obstacle detection](https://user-images.githubusercontent.com/46992120/57155471-249c0600-6df9-11e9-94dc-95c79cfe266e.jpg)
