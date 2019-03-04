## weightage  for the stated objectives

|Objectives|Weightage|
|----------|---------|
|Sound proof Casing |8|
|ease of use|7|
|Easy notes selection and visibility (example- presence of barrels )|6|
|greater Playback time|7|
|user friendly user interface|7|
|custom tunes availability|8|
|Portability(compact product)|6|
|Use of standard parts|6|
|Cost|8|
## PUGH Chart
|Objectives|Weightage|Design Idea I|Design Idea III|Design Idea II|Design Idea IV|
|----------|---------|-------------|--------------|---------------|--------------|
|Sound proof casing |9|++|+|Datum|--|
|Ease of use|8|+|--|Datum|-|
|Easy notes selection and visibility|6|+++|+|Datum|-|
|greater Playback time|7|+|0|Datum|-|
|user friendly user interface|7|++|++|Datum|+|
|custom tunes availability|8|+++|+|Datum|0|
|Portability|8|-|-|Datum|-|+|-|Datum|-|
|Use of standard parts|5|-|-|Datum|-|
|Cost|8|++|-|Datum|--|
|+ score| |39|7|0|0|
|- score| |13|39|0|-52|
|Total| |26|-32|0|-52|
## Justifications

|Design Idea no.|Objective|Score given|Justification|
|---------------|---------|------|-------------|
| |Sound proof Casing |9|The machine is all about producing crystal clear music tunes and our objective is to deliver it in the same manner , so to avoid any unnecessary machinery sound , its very crucial to make soundproof casing for machinery parts like servos, in design 1 executing this idea is very much possible.|
| |Ease of Use|8|As per the client needs Ease of use is one of the most important factor since in bottomline ease of use is the basic building block and purpose for any machine in general , also we aim to provide the client with remote control system so as to keep things easy and simple for design 1|
| |Easy notes selection and visibility|8| To prepare arrangement of custom tunes , one needs to clearly understand the arrangement of notes and the separation among distinct notes should be clearly visible, due to presence of barrels in design 1 the task can be easily fulfilled|
| |greater Playback time|7|Since the main parts are servos and blower , we can make an efficient machine and hence produce greater playback time due to less battery/power consumption as compared to other designs|
| |user friendly user interface|6|Developing a remote control system and using indicator for current status makes it have a great friendly user interface|
| |custom tunes availability|8|the note control system on the design 1 and addition of microphone for tune detection enables it to have a custom tune feature which might not be possible in other designs|
| |Portability|-8|Portability is given weightage equal to ease of use as it is equally important , our client might need to take the machine for performance on stage and since the whole project is for annual fest of KLE TECH , we have to ensure client the portablity and design 1 is quite portable due to simple parts , as compared to other designs|
| |Use of standard parts|5|Standard parts need to be used , in order to keep it cost effective as per client demand and also we want to avoid any massive parts that can add to machinery noise|
| |Cost|16|It all comes to cost in the end , and thus the use of expensive parts is avoided but quality is being sustained anyhow in low budget, no expensive part is being used.|
| |Sound proof Casing |7|All the servos (noise producing parts) need to be placed in soundproof casing in order to obtain pure crystal clear sound from flute.|
| |Ease of Use|-18|Its quite difficult to operate, as when we want to change the music we need to change the Drum.|
|  2. |Portability|-8|because of its much larger size , its very less portable and won't be efficient to carry around |
| |Use of standard parts|-5|The parts used are expensive and availability is also less , we won't get readymade parts so it will make machine making process more complex and ineffective| 
| |Easy notes selection and visibility| |Separation of notes is not very much visible|
| |greater Playback time|4| Since Power consumption is very high we will get less playback time and also we will not be able to play fast tunes| 
| |user friendly user interface|4| Its less user-friendly because of lack of interface and uses complex parts|
| |custom tunes availability|4|Very slim chances for enabling custom tunes due to difficult note control system|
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
| |Use of standard parts|-5|The parts used are expensive and availability is also less , we won't get readymade parts so it will make machine making process more complex and ineffective| 
| |Easy notes selection and visibility| |Separation of notes is not very much visible|
| |greater Playback time|4| Since Power consumption is very high we will get less playback time and also we will not be able to play fast tunes| 
| |user friendly user interface|4| Its less user-friendly because of lack of interface and uses complex parts|
| |custom tunes availability|4|Very slim chances for enabling custom tunes due to difficult note control system|
|  4. |Portability|-8|As there is Huge compressed air tank it would be difficult to handle it.|
| |Use of standard parts|-5|| 
| |Use of standard parts|-5|The parts used are expensive and availability is also less , we won't get readymade parts so it will make machine making process more complex and ineffective| 
| |Easy notes selection and visibility| |Separation of notes is not very much visible|
| |greater Playback time|4| Since Power consumption is very high we will get less playback time and also we will not be able to play fast tunes| 
| |user friendly user interface|4| Its less user-friendly because of lack of interface and uses complex parts|
| |custom tunes availability|4|Very slim chances for enabling custom tunes due to difficult note control system|
| |Cost|-16|Will be very expensive as we are using 6 air valves and air piston.|
##  Selection of design
Design-1
![thebest](https://github.com/SiddLabs/Robot-Musician-/blob/master/6.jpeg?raw=true)




## Component Hierarchy 
![](https://raw.githubusercontent.com/SiddLabs/Robot-Musician-/master/heirarchy%20(2).png)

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
|User interface|Material|    no        |      Yes     |  Yes    |
|           |Energy|      yes        | yes          |     yes      |
|           |Data|      yes          |  yes         |      yes     |
|           |Spatial|    NO         |      NO     |        NO   |

* As the input is given by the User about the music to be played the data(Code) is sent to the Arduino and then energy is transferred to the actuators .

|           |        | User interface|Air blowing unit|Air direction|
|-----------|--------|------------|-----------|-----------|
|Node control|Material|      No      |      No     |     No      |
|           |Energy|     no         |     No      |       no    |
|           |Data|          NO      |         NO  |    No       |
|           |Spatial|       NO      |    Yes       |     Yes      |

* The Node controller is totally sequestered from all other 3 subsystems thereby there's no transfer of Data, material or energy

|           |        | User interface|Node control|Air direction|
|-----------|--------|------------|-----------|-----------|
|Air blowing unit|Material|   NO         |     Yes      |     Yes      |
|           |Energy|     NO         |     NO      |     NO      |
|           |Data|       NO         |     NO      |    NO       |
|           |Spatial|      No   |        Yes   |       Yes   |

*There is transfer of material in form of Air from the Blowing unit to the node Controller and even to Air direction system

|           |        | User interface|node control|Air blowing unit|
|-----------|--------|------------|-----------|-----------|
|Air direction|Material|      NO      |    Yes      |   NO        |
|           |Energy|    NO          |   NO        |      NO     |
|           |Data|     NO           |    NO       |        NO   |
|           |Spatial|      No       |   Yes        |    Yes       |

*Only Node controller is getting material from Air direction controller.
 
 
 