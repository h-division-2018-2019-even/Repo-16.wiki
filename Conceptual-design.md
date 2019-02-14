 **Black box:**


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
 |User controlled interface | ![download](https://user-images.githubusercontent.com/46990854/52767562-e5a7b100-3050-11e9-8c60-5dd878ba0de7.jpg) LED | ![d47c3c5e-1f00-46f2-954f-5083834b43aa](https://user-images.githubusercontent.com/46990854/52767659-2a334c80-3051-11e9-8fa1-8e7ef823a7ad.JPG) Beeper|![41imjgcgnrl _sy450_](https://user-images.githubusercontent.com/46990854/52767725-5ea70880-3051-11e9-9ef9-1df2b2d6b8ff.jpg) Siren|![bluetooth_hero_550x570](https://user-images.githubusercontent.com/46990854/52769100-4f29be80-3055-11e9-8849-8476eda0d3ae.jpg) Notification or connected mobile|
 |Motion of the Bot |![caterpillar_tracked_vehicles_chassis_motor_assembly](https://user-images.githubusercontent.com/46990854/52767834-a62d9480-3051-11e9-9cc0-226aee562aec.jpg) Tracked wheeler|![sv_0514_mcgomb_figure03](https://user-images.githubusercontent.com/46990854/52767943-f86eb580-3051-11e9-8cb4-09b95ba48d14.jpg) Tyres|![download 1](https://user-images.githubusercontent.com/46990854/52767992-1b996500-3052-11e9-9756-fca8930ca4b4.jpg) Spider legged|![ecx01003_b0](https://user-images.githubusercontent.com/46990854/52768508-b8a8cd80-3053-11e9-8d98-c8f01ebf70d6.jpg) Crawler|
 |Excavation tool|![freevector-power-shovel](https://user-images.githubusercontent.com/46990854/52768362-50f28280-3053-11e9-9290-c83011ffae37.jpg) Power shovel|![jcb-3cx-backhoe-rocks](https://user-images.githubusercontent.com/46990854/52768056-513e4e00-3052-11e9-956c-98ec0228a996.jpg) Back hoe| ![vaccum-excavation](https://user-images.githubusercontent.com/46990854/52772491-9bc5c780-305e-11e9-876a-14c9e3b04485.png) Suction|3-toothed claw|
 |Obstacle detection|IR sensor ![ir-sensor-module-for-arduino-2f-rasberry-pi-500x500](https://user-images.githubusercontent.com/46990854/52768158-a67a5f80-3052-11e9-9331-4ad228d53adf.jpg)|![how-ultrasonic-sensor-works](https://user-images.githubusercontent.com/46990854/52768103-7a5ede80-3052-11e9-8816-74a499b1e595.jpg) Ultrasonic sensor|![33350-img_3207](https://user-images.githubusercontent.com/46990854/52772710-36bea180-305f-11e9-92e1-255629d9ad4a.jpg) Magnetic sensor|Acustic sensor(mechanical waves)|
 |Arm movement|   Jointed-arm/articulated ![jointed arm expo](https://user-images.githubusercontent.com/46992233/52774616-9fa81880-3063-11e9-9f2a-d918b3b2623d.png) |![6](https://user-images.githubusercontent.com/46990854/52773019-01ff1a00-3060-11e9-8993-88e3513aa853.jpg) Scara|![6](https://user-images.githubusercontent.com/46990854/52773931-21974200-3062-11e9-9b4d-5aeef4ec920c.jpg) Cartesian| ![25](https://user-images.githubusercontent.com/46990854/52773314-a719f280-3060-11e9-95e0-21c132ecad52.jpg) Spherical arm 
|


   **Conceptual models**


 Conceptual design 1:
 ![bot1](https://user-images.githubusercontent.com/46992120/52718751-29a3a300-2fca-11e9-8f1c-2e369dbf95a1.jpg)

 1. The movement of the bot is through tracked wheels 
 2. To pick up the sample-3 Toothed claw 
 3. The obstacle detection-IR sensor 
 4. Movement of the bot arms-articulated. 

 Conceptual design 2:
 ![bot2](https://user-images.githubusercontent.com/46992120/52718942-9b7bec80-2fca-11e9-9962-c6dcab942857.jpg)

 1. The movement of the bot is through tyres
 2. The sample is collected through back hoe
 3. Obstacle detection-ultrasonic sensor
 4. Movement of bot arms-articulated
 
 Conceptual design 3:
  ![bot4](https://user-images.githubusercontent.com/46992120/52719017-c23a2300-2fca-11e9-9b93-212be5fd539f.jpg)

  1. The movement of the bot is through spider legged system
  2. The sample is collected through suction tube 
  3. Obstacles detection-magnetic sensor
  4. Movement of the bot arms-scara  

Conceptual design 4:
 ![bot5](https://user-images.githubusercontent.com/46992120/52719022-c6664080-2fca-11e9-95da-5aaa927f2f7f.jpg)


  1. The movement of the bot is through crawler system.
  2. The sample is collected with help of power shovel 
  3. Obstacles detection- acustic sensor. 
  4. Movement of the bot arms- articulated




 

