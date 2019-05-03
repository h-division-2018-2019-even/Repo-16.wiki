   ## SPRINT 1

## LOCOMOTION  

 FABRICATION SYSTEM
* 4 Wheels
* 2 Relays
* 4 Motor Clamps
* 2 DC motors of 30rpm
* Nuts and Bolts
* Wires
* 2 dummy shaft

 INTERACTION ASPECT DETAILS

ENERGY INTERACTION

* Power bank to Arduino mega 2560
* 12V battery to DC motors

DATA INTERACTION
* Program from arduino IDE to arduino 2560
* MIT app to bluetooth
* Bluetooth to Arduino mega 2560

PROGRAM
if(data=='1')
 {
  digitalWrite(12,LOW);
  digitalWrite(11,HIGH);
  digitalWrite(10,LOW);
  digitalWrite(9,HIGH); 
 }

 else if(data=='2')
 {
  digitalWrite(12,HIGH);
  digitalWrite(11,LOW);
  digitalWrite(10,HIGH);
  digitalWrite(9,LOW);
 }

 else if(data=='3')
 {
  digitalWrite(12,HIGH);
  digitalWrite(11,HIGH);
  digitalWrite(10,LOW);
  digitalWrite(9,HIGH);
 }

  else if(data=='4')
 {
  digitalWrite(12,LOW);
  digitalWrite(11,HIGH);
  digitalWrite(10,HIGH);
  digitalWrite(9,HIGH);
 }


## BUILT SUB SYSTEM PHOTO
![wheels](https://user-images.githubusercontent.com/46992120/57155457-206fe880-6df9-11e9-8f04-6fe0fdc00486.jpg)

 


