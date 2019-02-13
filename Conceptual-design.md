#**#  Black box:**


![black box](https://user-images.githubusercontent.com/46992120/52619620-2c1dd400-2ec8-11e9-8eff-cdaef67d67bf.png)

 **List of main function**:

* Obstacle detection
* Movement tracked
* Dig/excavate
* Collect sample
* Store the sample


 **User Interaction-System Behaviour**

**User Interaction** | **System Behaviour**
-|-
1.Start the Bot | LED light indication in Bot
  -|  Indication in mobile
2.Command the bot to move | Bot moves
3.Controlling arms of Excavator | Arms move
 -|Digging
 -|Collects thee samples
4.Command the Bot to store collected samples | stores collected sample
5.Commond the Bot to return | Bot returns
              
 ****Functional Tree**** 

![screenshot 10](https://user-images.githubusercontent.com/46992120/52633245-c7737100-2ee9-11e9-96b0-56ff661ab062.png)

**Glass Box**                   
  ![screenshot 6](https://user-images.githubusercontent.com/46992120/52702874-19c49880-2fa3-11e9-8cf3-168a576db90c.png)
              
  
 **Morphological Chart**

 |Function|Mean1|Mean2|Mean3|Mean4|
 |:-------|:---------|:-------|:-------|:-------|
 |User controlled interface |LED |Beeper|Siren|Notification or connected mobile|
 |Motion of the Bot |Tracked wheeler|Tyres|Spider legged|Crawler|
 |Excavation tool|Power shovel|Back hoe|Suction|3-toothed claw|
 |Obstacle detection|IR sensor|Ultrasonic sensor|Magnetic sensor|Acustic sensor(mechanical waves)|
 |Arm movement|Jointed-arm/articulated|Scara|Cartesian|Spherical arm|


   **Conceptual models**


 Conceptual design 1:
 ![bot1](https://user-images.githubusercontent.com/46992120/52718751-29a3a300-2fca-11e9-8f1c-2e369dbf95a1.jpg)

 The movement of the bot is by Tracked wheels to pick the detected objects.3 toothed claw is been used.The obstacle detection is by IR sensor and the movement of the arm is through articulated. 

 Conceptual design 2:
 ![bot2](https://user-images.githubusercontent.com/46992120/52718942-9b7bec80-2fca-11e9-9962-c6dcab942857.jpg)

 The movement of the bot is through wheels. The sample is collected through back hoe and the obstacle is detected by ultrasonic sensor. The movement of arm is through Cartesian.
 
 Conceptual design 3:
  ![bot4](https://user-images.githubusercontent.com/46992120/52719017-c23a2300-2fca-11e9-9b93-212be5fd539f.jpg)

  The movement of the bot is through spider legs. The sample is collected through suction and obstacles are detected through magnetic sensor. The arm movement is through scara.

Conceptual design 4:
 ![bot5](https://user-images.githubusercontent.com/46992120/52719022-c6664080-2fca-11e9-95da-5aaa927f2f7f.jpg)


  The movement of the bot is through crawler.The sample is collected through power shovel and obstacles are detected through acustic sensor. The arm movement is through Cartesian or spherical arm.





 

