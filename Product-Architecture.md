## weightage  for the stated objectives

|Objectives|Weightage|
|----------|---------|
|Sound proof Casing |7|
|Ease of use|9|
|Portability|8|
|Use of standard|5|
|Cost|8|
## PUGH Chart
|Objectives|Weightage|Design Idea I|Design Idea III|Design Idea II|Design Idea IV|
|----------|---------|-------------|--------------|---------------|--------------|
|Sound proof casing |7|++|+|Datum|--|
|Ease of use|9|+|--|Datum|-|
|Portability|8|-|-|Datum|-|
|Use of standard parts|5|-|-|Datum|-|
|Cost|8|++|-|Datum|--|
|+ score|39|7|0|0|
|- score|13|39|0|-52|
|Total|26|-32|0|-52|
## Justifications

|Design Idea no.|Objective|Score given|Justification|
|---------------|---------|-----------|-------------|
| |Sound proof Casing |7|Since we are placing servos inside the noise reducing box and using brush-less air blower |
| |Ease of Use|9|We are using android  app as user input interface|
|  1. |Portability|-8|Since the part used in this design are quite delicate and unstable|
| |Use of standard parts|-5|sine the air blown to the node has to be multi directional |
| |Cost|16|NO use of expensive tools or materials|
| | | | |
| |Sound proof Casing |7|We are using lever system in this noise produce is very less  |
| |Ease of Use|-18|Its quite difficult to operate, as when we want to change the music we need to change the Drum.|
|  2. |Portability|-8|It's even not that portable as the system is quite large . |
| |Use of standard parts|-5|| 
| |Cost|-8|Cost would be even high since we are using lever system|
|||||
| |Sound proof Casing|0| ---------|
| |Ease of Use|0|----------|
|  3. |Portability|0|--------|
| |Use of standard parts|0|---------| 
| |Cost|0|---------|
|||||
| |Sound proof Casing |-14| Noisy because of the the air Valve and pistons used to control the nodes.|
| |Ease of Use|-9|We every time have to refill the Compressed Air tans.|
|  4. |Portability|-8|As there is Huge compressed air tank it would be difficult to handle it.|
| |Use of standard parts|-5|| 
| |Cost|-16|Will be very expensive as we are using 6 air valves and air piston.|




## Component Hierarchy 

## Identified  list of subsystems
|SL. NO|Sub system name|
|-----|---------------|
|1.| user interface|
|2.| Node control|
|3.| Air blowing unit|
|4.| Air direction|
## Interaction details between sub systems

|           |        | Node control|Air blowing unit| Air direction|
|-----------|--------|------------|-----------|-----------|
|User interface|Material|    no        |      no     |   no        |
|           |Energy|      yes        | yes          |     yes      |
|           |Data|      yes          |  yes         |      yes     |
|           |Spatial|             |           |           |

* As the user gives the input about the music to be played it sends data to the and energy to the actuators how to work at the movement.

|           |        | User interface|Air blowing unit|Air direction|
|-----------|--------|------------|-----------|-----------|
|Node control|Material|      No      |      No     |     No      |
|           |Energy|     no         |     No      |       no    |
|           |Data|          NO      |         NO  |    No       |
|           |Spatial|             |           |           |

* The Node controller is totally sequestered from all other 3 subsystems thereby there's no transfer of Data, materiaal or energy

|           |        | User interface|Node control|Air direction|
|-----------|--------|------------|-----------|-----------|
|Air blowing unit|Material|   NO         |     NO      |     NO      |
|           |Energy|     NO         |     NO      |     NO      |
|           |Data|       NO         |     NO      |    NO       |
|           |Spatial|             |           |           |
*Even this part of the machine is secluded from the other sub-systems therefore no transfer of Data,material or Energy

|           |        | User interface|Air blowing unit|Air blowing unit|
|-----------|--------|------------|-----------|-----------|
|Air direction|Material|      NO      |    NO       |   NO        |
|           |Energy|    NO          |   NO        |      NO     |
|           |Data|     NO           |    NO       |        NO   |
|           |Spatial|             |           |           |

*Even this part is totally isolated from the rest Sub-systems.
 
 
 