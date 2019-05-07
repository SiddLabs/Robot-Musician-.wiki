# Opening and closing of flute nodes using servos
# Fabrication
|sl.no|Materials used|
|-----|--------------| 
|1|foam sheet|
|2|pvc pipes for flaps|
|3|Strings to connect servos to flaps|
|4|Acrylic box for servos and arduino board|
|5|Acrylic paint |
|6|Ardiuno mega 2560|
|7|8 servos|
|8| PCB and jumper wires|
|9| External power supply from 5V adapter|
# Working and objectives of the subsystem.
* The flutes nodes are covered by flaps which are connected to the servos using strings.
* When the servos are in 90 degree position the flaps are closed and at 0 degree the flaps are open.Hence enabling the opening and closing of flute nodes.
* Opening and closing of flaps enables variations in sound from the flute nodes.
# Interaction aspect details
# Energy interaction
* 8 servos are connected to a PCB which is powered by a 5V adapter.
# Data interaction
* Specific sequencing of servo postions (0 and 90 degree) by arduino IDE sofware according to required music.
# Program
# Separate functions for all the 7 musical notes of the flute.
* // Include the Servo library 
#include <Servo.h> 
// Declare the Servo pin 
int servoPin1 = 3;
int servoPin2 = 4; 
int servoPin3 = 5;
int servoPin4 =6;
int servoPin5 =7;
int servoPin6 =8;
int servoPin7=9;
int servoPinD=10;
int servoPinB=11;
// Create a servo object 
Servo Servo1,Servo2,Servo3,Servo4,Servo5,Servo6,Servo7,ServoD,ServoB;
void setup() {
  // put your setup code here, to run once:

  ServoB.attach(11); //blow hole
  Servo1.attach(3); //1st hole
   Servo2.attach(4); // 2nd "
   Servo3.attach(5); //3rd "
   Servo4.attach(6); //4th "
   Servo5.attach(7); //5th "
   Servo6.attach(8); // 6th "
   Servo7.attach(9); //7th "
   ServoD.attach(10); //down hole
   pinMode(24,OUTPUT);
   pinMode(26,OUTPUT);
  
    }
    //note_functions of A B G E F# E' C' G' F#' D D'
void A_note()
{ 
  ServoB.write(0);
 Servo1.write(90);
   Servo2.write(90);
   Servo3.write(0);
   Servo4.write(0);
   Servo5.write(0);
   Servo6.write(0);
   Servo7.write(0);
   ServoD.write(90);
   delay(200);
  }

   
void B_note()
{  
  ServoB.write(0);
    Servo1.write(90);
   Servo2.write(0);
   Servo3.write(0);
   Servo4.write(0);
   Servo5.write(0);
   Servo6.write(0);
   Servo7.write(0);
   ServoD.write(90);
   delay(200);
  }  
 void G_note()
 {ServoB.write(0);
    Servo1.write(90);
   Servo2.write(90);
   Servo3.write(90);
   Servo4.write(0);
   Servo5.write(0);
   Servo6.write(0);
   Servo7.write(0);
   ServoD.write(90);
   delay(200);
  }

void E_note()
{ ServoB.write(0);
 Servo1.write(90);
   Servo2.write(90);
   Servo3.write(90);
   Servo4.write(90);
   Servo5.write(90);
   Servo6.write(0);
   Servo7.write(0);
   ServoD.write(90);
   delay(200);
}
void F_hash_note() //F# note
{
   ServoB.write(0);
   Servo1.write(90);
   Servo2.write(90);
   Servo3.write(90);
   Servo4.write(0);
   Servo5.write(90);
   Servo6.write(90);
   Servo7.write(90);
   ServoD.write(90);
   delay(200);
}
void E_dash_note() //E' note
  { ServoB.write(0);
    Servo1.write(90);
   Servo2.write(90);
   Servo3.write(90);
   Servo4.write(90);
   Servo5.write(90);
   Servo6.write(0);
   Servo7.write(0);
   ServoD.write(0);
   delay(200);
  }
  void  C_dash_note() // C' note
  { ServoB.write(0);
    Servo1.write(0);
   Servo2.write(90);
   Servo3.write(0);
   Servo4.write(0);
   Servo5.write(0);
   Servo6.write(0);
   Servo7.write(0);
   ServoD.write(90);
   delay(200);
  }
   void G_dash_note() //G' note
   {
    ServoB.write(0);
    Servo1.write(90);
   Servo2.write(90);
   Servo3.write(90);
   Servo4.write(90);
   Servo5.write(0);
   Servo6.write(0);
   Servo7.write(0);
   ServoD.write(0);
   delay(200);
   }

   void  F_hash_dash_note() //F#' note
   {
    ServoB.write(0);
    Servo1.write(90);
   Servo2.write(90);
   Servo3.write(90);
   Servo4.write(0);
   Servo5.write(90);
   Servo6.write(0);
   Servo7.write(90);
   ServoD.write(90);
   delay(200);
   }
   void D_note()
   {
    ServoB.write(0);
    Servo1.write(90);
   Servo2.write(90);
   Servo3.write(90);
   Servo4.write(90);
   Servo5.write(90);
   Servo6.write(90);
   Servo7.write(0);
   delay(200);
   }
 void D_dash_note() //D' note
 {
   ServoB.write(0);     
   Servo1.write(0);
   Servo2.write(90);
   Servo3.write(0);
   Servo4.write(0);
   Servo5.write(0);
   Servo6.write(0);
   Servo7.write(0);
   ServoD.write(90);
   delay(200);
  }
# Sub system model
![](https://github.com/SiddLabs/Robot-Musician-/blob/master/IMG_20190507_230909.jpg)
![](https://github.com/SiddLabs/Robot-Musician-/blob/master/IMG_20190507_234436.jpg)
