## Objectives:

* Should be to move on rough and uneven terrains
* Should have a safe storage compartment
* Should be portable
* Should be rugged in nature


## Objective weightage

Objectives | Weightage
-|-
Move on rough and uneven terrains | 8
Safe storage | 7
Portability | 6
Rugged | 5


### PUGH chart
Objectives | Weightage | Design idea 1 | Design idea 2 | Design idea 3 | Design idea 4
-|-|-|-|-|-
Move on rough and uneven terrains |8 |++ |0 |datum |0
Safe storage |7 | 0|++ |datum |0
Portability |6 |-|++ | datum|-
Rugged |5| 0|0| datum|-
+Score||16|26||0
-Score||6|0||-11
Total||10|26||-11


### The best concept selected is: Design 2

## Clustering of sub-functions and functions into sub system
  ![capture](https://user-images.githubusercontent.com/46992233/53162020-26736d00-35f1-11e9-95c0-0f945b22612a.PNG)


 ## Functional Tree

![screenshot 10](https://user-images.githubusercontent.com/46992120/52633245-c7737100-2ee9-11e9-96b0-56ff661ab062.png)


## Component hierarchy
![screenshot 3](https://user-images.githubusercontent.com/46992233/53148777-c6b99980-35d1-11e9-8a23-421699da0624.png)





## Justifications:

Design idea no| Objective | Score given |Justification
-|-|-|-
1| Move on rough and uneven terrains| 16| Crawler is good for rough & uneven terrains. 
-|Safe storage |0 | There is no proper safety for storage of samples. 
-|Portability  | -6| Heaviest among all.
-|Rugged  |0| Stability of the bot is same as the datum.



Design idea no| Objective | Score given |Justification
-|-|-|-
2| Move on rough and uneven terrains|0 | Wheels perform better.
-|Safe storage |14| There is lid provided for proper safety of samples.
-|Portability  |12| Does not include complicated mechanism.
-|Rugged  |0| Stability of the bot is as same as the datum.

## Design idea 3 is Datum

Design idea no| Objective | Score given |Justification
-|-|-|-
4| Move on rough and uneven terrains|0| Wheels perform better.
-|Safe storage |0 | Storage facility is same as that of the datum.
-|Portability  |-6 | Includes complicated mechanism. 
-|Rugged  |-5| Stability of the bot is less when compared to the datum.



## Identified subsystem list

Sl.no. | Sub system name
-|-
1| Commandment for locomotion
2| Obstacle Detection
3| Digging
4| Collection of sample and Storage




## Sub system 1:Commandment for locomotion

1|  Obstacle Detection |  Digging |  Collection of sample and Storage
-|-|-|-
Energy interaction | 1 | 1 | 1 | 
Data interaction | 1 | 0 | 1 |
Material interaction | 1 | 1 | 1 |
Spatial interaction | 0 | 1 | 1 |  

## Sub system 2:Obstacle detection

2|  Commandment for locomotion |  Digging |   Collection of sample and Storage
-|-|-|-
Energy interaction | 1 | 0 | 0 |
Data interaction | 1 | 1 | 1 |
Material interaction | 0 | 1 | 1 |
Spatial interaction | 0 | 1 | 1 |  

## Sub system 3:Digging

3|  Commandment for locomotion |  Obstacle |   Collection of sample and Storage
-|-|-|-
Energy interaction | 1 | 1 | 0 |
Data interaction | 1 | 1 | 1 |
Material interaction | 0 | 1 | 1 |
Spatial interaction | 0 | 1 | 1 |  

## Sub system 4: Collection of sample and Storage

4|  Commandment for locomotion |  Obstacle detection |  Digging
-|-|-|-
Energy interaction | 1 | 1 | 1 |
Data interaction | 1 | 1 | 1 |
Material interaction | 0 | 1 | 1 |
Spatial interaction | 0 | 1 | 1|  















 