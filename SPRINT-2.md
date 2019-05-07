## SPRINT-2
## User Interface
### Fabrication plan:
|**Sl.no**|**Materials used**|
|-----|--------------| 
|1.|10 mm foam sheet|
|2.| Nuts and Bolts|
|3.|Hindges|
|4.| saddle-clamp|
|5.| flute |
|6| 3-D printer blower|
|7|BOLTS and NUTS|
|8| PVC pipe|
|9|Bluetooth HC-05|
|10|PCB and Arduino Mega2560 | 

## Working and objectives of the subsystem.

* The Bluetooth module is connected via MIT application 
* User can choose among 3  songs and press the respective button to play
* The selected option data is sent to Arduino IDE software to play the respective song  
## INTERACTION ASPECTS AND DETAILS
### Data interaction
Music is played based on the input given by the user in the form of data so there is data interaction between the data flow subsystem and this subsystem.
## Program
// Include the Servo library 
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
   
   Serial.begin(9600);
  
    }
    //note_functions of A B G E F# E C G F D D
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
void E_dash_note() //E note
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
  void  C_dash_note() // C note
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
   void G_dash_note() //G note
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

   void  F_hash_dash_note() //F# note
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
 void D_dash_note() //D note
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



void loop() 

{
 
  
  char data;
  data=Serial.read();
  if(data=='1')
  
  
  // put your main code here, to run repeatedly:
  //SONG STARTS
  
  //GBBGGE
  //G
   {
    digitalWrite(24,HIGH);
        
    
    G_note();
  //B
   B_note();
  //Repaeated note
  ServoB.write(90);
  delay(100);
  //B
  B_note();
  //G
   G_note();
  //Repeated note
  ServoB.write(90);
  delay(100);
  //G
   G_note();
  //E
  E_note();
  
  //PAUSE
  ServoB.write(90);
  delay(500);

  //BABCBAGBBGGE
  //B
  B_note();
  //A
  A_note();
  //B
  B_note();
  //C
  C_dash_note();
  //B
  B_note();
  //A
  A_note();
  //G
   G_note();
  //B
  B_note();
  //Repeated note
  ServoB.write(90);
  delay(100);
  //B
  B_note();
  //G
   G_note();
  //Repeated note
  ServoB.write(90);
  delay(100);
  //G
   G_note();
  //E
  E_note();
  //PAUSE
   ServoB.write(90);
  delay(500);

   //BABCBAGBBGGE
  //B
  B_note();
  //A
  A_note();
  //B
  B_note();
  //C
  C_dash_note();
  //B
  B_note();
  //A
  A_note();
  //G
   G_note();
  //B
  B_note();
  //Repeated note
  ServoB.write(90);
  delay(100);
  //B
  B_note();
  //G
   G_note();
  //Repeated note
  ServoB.write(90);
  delay(100);
  //G
   G_note();
  //E
  E_note();
  
  //PAUSE
   ServoB.write(90);
  delay(500);

  //BABC BAGBG
  //B
  B_note();
  //A
  A_note();
  //B
  B_note();
  //C'
  C_dash_note();
  //B
  B_note();
  //A
  A_note();
  //G
   G_note();
  //B
  B_note();
  //G note
   G_note();

   //PAUSE
   ServoB.write(90);
   delay(500);

   //BABAGBF#
   //B
   B_note();
   //A
   A_note();
   //B
   B_note();
   //A
   A_note();
   //G
   G_note();
   //B
   B_note();
   //F#
   F_hash_note();

    //PAUSE
     ServoB.write(90);
   delay(500);

   //GF#GF#GE'E'E'BBBC'BAB
   //G
   G_note();
   //F#
   F_hash_note();
   //G
   G_note();
   //F#
  F_hash_note();
   //G
   G_note();
   //E'
    E_dash_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
   //B
   B_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //B
   B_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //B
   B_note();
   //C'
   C_dash_note();
   //B
   B_note();
   //A
    A_note();
   //B
   B_note();

    //PAUSE
     ServoB.write(90);
   delay(500);

//BABAGE'E'E'E'F#'G'F#'E'F#'
//B
B_note();
//A
A_note();
//B
B_note();
//A
A_note();
//G
  G_note();
//E'
    E_dash_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
//Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
//F#'
  F_hash_dash_note();
//G'
G_dash_note();
//F#'
  F_hash_dash_note();


  //PAUSE
     ServoB.write(90);
   delay(500);

 //BABAGEE'BBC'AB
   //B
B_note();
//A
A_note();
//B
B_note();
//A
A_note();
//G
  G_note();
//E
E_note();
//E'
    E_dash_note();
//B
 B_note();
 //Repeated note
   ServoB.write(90);
  delay(100);
 //B
   B_note();
//C'
 C_dash_note();
//A
A_note();
//B  
B_note();

//PAUSE
     ServoB.write(90);
   delay(500);

 //BABEEDEDEDAGAF#
//B
B_note();
//A
A_note();

//B
B_note();
 //E
 E_note();
 //Repeated note
 ServoB.write(90);
  delay(100);
 //E
 E_note();
 //D
  D_note();
 //E
 E_note();
 //D
  D_note();
 //E
 E_note();
 //D
  D_note();
 //A
 A_note();
 //G
  G_note();
 //A
 A_note();;
 //F#
F_hash_note();

//PAUSE
     ServoB.write(90);
   delay(500);

//D'D'D'DE'B
//D'
D_dash_note();
//Repeated note
 ServoB.write(90);
  delay(100);
//D'
D_dash_note();
//Repeated note
 ServoB.write(90);
  delay(100);
//D'
D_dash_note();
//Repeated note
 ServoB.write(90);
  delay(100);
//D
D_note();
//E'
E_dash_note();
//B  
B_note(); 

//PAUSE
     ServoB.write(90);
   delay(500);

//BABAGBF#
//B
   B_note();
   //A
   A_note();
   //B
   B_note();
   //A
   A_note();
   //G
   G_note();
   //B
   B_note();
   //F#
   F_hash_note();

    //PAUSE
     ServoB.write(90);
   delay(500);

 //EEEDEDEBAGAF#
 //E
 E_note();
 //Repeated note
 ServoB.write(90);
  delay(100);
 //E
 E_note();
 //Repeated note
 ServoB.write(90);
  delay(100);
 //E
 E_note();
 //D
 D_note();
 //E
  E_note();
 //D
 D_note();
 //E
  E_note();
 //B
 B_note();
 //A
 A_note();
 //G
 G_note();
 //A
 A_note();
 //F#
 F_hash_note();

    //PAUSE
     ServoB.write(90);
   delay(500);

 //D'D'D'D'D'E'B  
 //D'
D_dash_note();
//Repeated note
 ServoB.write(90);
  delay(100);
//D'
D_dash_note();
//Repeated note
 ServoB.write(90);
  delay(100);
//D'
D_dash_note();
//Repeated note
 ServoB.write(90);
  delay(100);
//D'
D_dash_note(); 
//Repeated note
 ServoB.write(90);
  delay(100);
//D'
D_dash_note(); 
//E'
    E_dash_note();
//B
 B_note();

 //PAUSE
     ServoB.write(90);
   delay(500);

 //BBBG'F#'
 //B
   B_note();
  //Repaeated note
  ServoB.write(90);
  delay(100);
  //B
  B_note();
    //Repaeated note
  ServoB.write(90);
  delay(100);
  //B
  B_note();
  //G'
G_dash_note();
//F#'
  F_hash_dash_note();


  //PAUSE
     ServoB.write(90);
   delay(500);

   
 //E'E'E'E'E'E'GBBGGE
 //E'
    E_dash_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
//Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
   //E'
    E_dash_note();
//Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
 //G
  G_note();
 //B
  B_note();
  //Repeated note
   ServoB.write(90);
  delay(100);
 //B
  B_note();    
 //E
  E_note();
  
  //PAUSE
     ServoB.write(90);
   delay(500);

//BABC'BAGBBGGE
 //B
   B_note();
   //A
   A_note();
   //B
   B_note();
   //C'
   C_dash_note();
   //B
    B_note();
   //A
   A_note();
   //G
   G_note();
   //B
   B_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
 //B
  B_note();
  //G
  G_note();
  //Repeated note
   ServoB.write(90);
  delay(100);
  //G
  G_note();
  //E
E_note();
 
  
  //PAUSE
     ServoB.write(90);
   delay(500);

 //BABC'BAGBBGGE
 //B
   B_note();
   //A
   A_note();
   //B
   B_note();
   //C'
   C_dash_note();
   //B
    B_note();
   //A
   A_note();
   //G
   G_note();
   //B
   B_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
 //B
  B_note();
  //G
  G_note();
  //Repeated note
   ServoB.write(90);
  delay(100);
  //G
  G_note();
  //E
E_note();
 
  
  //PAUSE
     ServoB.write(90);
   delay(500);

 //BABC'BAGBG
  //B
   B_note();
   //A
   A_note();
   //B
   B_note();
   //C'
   C_dash_note();
   //B
    B_note();
   //A
   A_note();
   //G
   G_note();
   //B
   B_note();
   //G
  G_note();


  //PAUSE
     ServoB.write(90);
   delay(500);
   }


   else if(data=='2')
  {
    //DDEDGF#
    //D
    digitalWrite(24,HIGH);
  
    D_note();
    //Repeated note
  ServoB.write(0);
  delay(100);
    //D
    D_note();
    //E
     E_note();
    //D
    D_note();
    //G
     G_note();
    //F#
    F_hash_dash_note();

    //PAUSE
  ServoB.write(0);
  delay(500);


    //DDEDAG
    //D
    D_note();
    
    //Repeated note
  ServoB.write(0);
  delay(100);
    //D
    D_note();
    //E
     E_note();
    //D
    D_note();
    //A 
     A_note();
    //G
     G_note();

    //PAUSE
  ServoB.write(0);
  delay(500);


    //DDD'BGF#E
    //D
    D_note();
    //Repeated note
  ServoB.write(0);
  delay(100);
    //D
    D_note();
    //D'
     C_dash_note();
    //B
    B_note();
    //G
     G_note();
    //F#
    F_hash_dash_note();
    //E
     E_note();
    //PAUSE
  ServoB.write(0);
  delay(500);

    //C'C'BGAG
    //C'
    C_dash_note();
    //Repeated note
  ServoB.write(0);
  delay(100);
    //C'
    C_dash_note();
    //B
    B_note();
    //G
     G_note();
    //A
     A_note();
    //G
     G_note();
    //PAUSE
  ServoB.write(0);
  delay(500);

    
  }

  else if(data=='3')
  {
  //SA RE GA MA
  //SA -C note
  digitalWrite(24,HIGH);
 
    C_dash_note();
    delay(500);

 //RE -D note
 D_note();
 delay(500);

 //GA -E note
 E_note();
  delay(500);

// MA --F note
 F_hash_note();
 delay(500);

//PA--G note
G_note();
delay(500);

//DA --A note
A_note();
delay(500);

//Ni ==B note
B_note();
delay(500);

  }
 
  else if(data=='4')         
         {
          digitalWrite(24,LOW);  
  
  }
}`// Include the Servo library 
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
   
   Serial.begin(9600);
  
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
  }void loop() 
{char data;
  data=Serial.read();
  if(data=='1')
  // put your main code here, to run repeatedly:
  //SONG STARTS//GBBGGE
  //G
{G_note();
  //B
   B_note();
  //Repaeated note
  ServoB.write(90);
  delay(100);
  //B
  B_note();
  //G
   G_note();
  //Repeated note
  ServoB.write(90);
  delay(100);
  //G
   G_note();
  //E
  E_note();
 //PAUSE
  ServoB.write(90);
  delay(500);//BABC'BAGBBGGE
  //B
  B_note();
  //A
  A_note();
  //B
  B_note();
  //C'
  C_dash_note();
  //B
  B_note();
  //A
  A_note();
  //G
   G_note();
  //B
  B_note();
  //Repeated note
  ServoB.write(90);
  delay(100);
  //B
  B_note();
  //G
   G_note();
  //Repeated note
  ServoB.write(90);
  delay(100);
  //G
   G_note();
  //E
  E_note();
  //PAUSE
   ServoB.write(90);
  delay(500);//BABC'BAGBBGGE
  //B
  B_note();
  //A
  A_note();
  //B
  B_note();
  //C'
  C_dash_note();
  //B
  B_note();
  //A
  A_note();
  //G
   G_note();
  //B
  B_note();
  //Repeated note
  ServoB.write(90);
  delay(100);
  //B
  B_note();
  //G
   G_note();
  //Repeated note
  ServoB.write(90);
  delay(100);
  //G
   G_note();
  //E
  E_note();
  //PAUSE
   ServoB.write(90);
  delay(500);//BABC'BAGBG
  //B
  B_note();
  //A
  A_note();
  //B
  B_note();
  //C'
  C_dash_note();
  //B
  B_note();
  //A
  A_note();
  //G
   G_note();
  //B
  B_note();
  //G note
   G_note();
//PAUSE
   ServoB.write(90);
   delay(500);
//BABAGBF#
   //B
   B_note();
   //A
   A_note();
   //B
   B_note();
   //A
   A_note();
   //G
   G_note();
   //B
   B_note();
   //F#
   F_hash_note();
 //PAUSE
 
    ServoB.write(90);
   delay(500);

   //GF#GF#GE'E'E'BBBC'BAB
   //G
   G_note();
   //F#
   F_hash_note();
   //G
   G_note();
   //F#
  F_hash_note();
   //G
   G_note();
   //E'
    E_dash_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
   //B
   B_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //B
   B_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //B
   B_note();
   //C'
   C_dash_note();
   //B
   B_note();
   //A
    A_note();
   //B
   B_note();//PAUSE
     ServoB.write(90);
   delay(500);//BABAGE'E'E'E'F#'G'F#'E'F#'
//B
B_note();
//A
A_note();
//B
B_note();
//A
A_note();
//G
  G_note();
//E'
 E_dash_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
//Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
//F#'
  F_hash_dash_note();
//G'
G_dash_note();
//F#'
  F_hash_dash_note();
 //PAUSE
     ServoB.write(90);
   delay(500);

 //BABAGEE'BBC'AB
   //B
B_note();
//A
A_note();
//B
B_note();
//A
A_note();
//G
  G_note();
//E
E_note();
//E'
    E_dash_note();
//B
 B_note();
 //Repeated note
   ServoB.write(90);
  delay(100);
 //B
   B_note();
//C'
 C_dash_note();
//A
A_note();
//B  
B_note();

//PAUSE
     ServoB.write(90);
   delay(500); //BABEEDEDEDAGAF#
//B
B_note();
//A
A_note();

//B
B_note();
 //E
 E_note();
 //Repeated note
 ServoB.write(90);
  delay(100);
 //E
 E_note();
 //D
  D_note();
 //E
 E_note();
 //D
  D_note();
 //E
 E_note();
 //D
  D_note();
 //A
 A_note();
 //G
  G_note();
 //A
 A_note();;
 //F#
F_hash_note();
//PAUSE
     ServoB.write(90);
   delay(500);
//D'D'D'DE'B
//D'
D_dash_note();
//Repeated note
 ServoB.write(90);
  delay(100);
//D'
D_dash_note();
//Repeated note
 ServoB.write(90);
  delay(100);
//D'
D_dash_note();
//Repeated note
 ServoB.write(90);
  delay(100);
//D
D_note();
//E'
E_dash_note();
//B  
B_note(); 

//PAUSE
     ServoB.write(90);
   delay(500);

//BABAGBF#
//B
   B_note();
   //A
   A_note();
   //B
   B_note();
   //A
   A_note();
   //G
   G_note();
   //B
   B_note();
   //F#
   F_hash_note();

    //PAUSE
     ServoB.write(90);
   delay(500);

 //EEEDEDEBAGAF#
 //E
 E_note();
 //Repeated note
 ServoB.write(90);
  delay(100);
 //E
 E_note();
 //Repeated note
 ServoB.write(90);
  delay(100);
 //E
 E_note();
 //D
 D_note();
 //E
  E_note();
 //D
 D_note();
 //E
  E_note();
 //B
 B_note();
 //A
 A_note();
 //G
 G_note();
 //A
 A_note();
 //F#
 F_hash_note();
//PAUSE
     ServoB.write(90);
   delay(500);
 //D'D'D'D'D'E'B  
 //D'
D_dash_note();
//Repeated note
 ServoB.write(90);
  delay(100);
//D'
D_dash_note();
//Repeated note
 ServoB.write(90);
  delay(100);
//D'
D_dash_note();
//Repeated note
 ServoB.write(90);
  delay(100);
//D'
D_dash_note(); 
//Repeated note
 ServoB.write(90);
  delay(100);
//D'
D_dash_note(); 
//E'
    E_dash_note();
//B
 B_note();
//PAUSE
     ServoB.write(90);
   delay(500);
//BBBG'F#'
 //B
   B_note();
  //Repaeated note
  ServoB.write(90);
  delay(100);
  //B
  B_note();
    //Repaeated note
  ServoB.write(90);
  delay(100);
  //B
  B_note();
  //G'
G_dash_note();
//F#'
  F_hash_dash_note();
  //PAUSE
     ServoB.write(90);
   delay(500);
 //E'E'E'E'E'E'GBBGGE
 //E'
    E_dash_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
//Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
   //E'
    E_dash_note();
//Repeated note
   ServoB.write(90);
  delay(100);
   //E'
    E_dash_note();
 //G
  G_note();
 //B
  B_note();
  //Repeated note
   ServoB.write(90);
  delay(100);
 //B
  B_note();    
 //E
  E_note();
    //PAUSE
     ServoB.write(90);
   delay(500);
//BABC'BAGBBGGE
 //B
   B_note();
   //A
   A_note();
   //B
   B_note();
   //C'
   C_dash_note();
   //B
    B_note();
   //A
   A_note();
   //G
   G_note();
   //B
   B_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
 //B
  B_note();
  //G
  G_note();
  //Repeated note
   ServoB.write(90);
  delay(100);
  //G
  G_note();
  //E
E_note();
//PAUSE
     ServoB.write(90);
   delay(500);
//BABC'BAGBBGGE
 //B
   B_note();
   //A
   A_note();
   //B
   B_note();
   //C'
   C_dash_note();
   //B
    B_note();
   //A
   A_note();
   //G
   G_note();
   //B
   B_note();
   //Repeated note
   ServoB.write(90);
  delay(100);
 //B
  B_note();
  //G
  G_note();
  //Repeated note
   ServoB.write(90);
  delay(100);
  //G
  G_note();
  //E
E_note();
  //PAUSE
     ServoB.write(90);
   delay(500); //BABC'BAGBG
  //B
   B_note();
   //A
   A_note();
   //B
   B_note();
   //C'
   C_dash_note();
   //B
    B_note();
   //A
   A_note();
   //G
   G_note();
   //B
   B_note();
   //G
  G_note();
  //PAUSE
     ServoB.write(90);
   delay(500);
   }
   else if(data=='2')
  {
    //DDEDGF#
    //D
    digitalWrite(24,HIGH);
 D_note();
    //Repeated note
  ServoB.write(0);
  delay(100);
    //D
    D_note();
    //E
     E_note();
    //D
    D_note();
    //G
     G_note();
    //F#
    F_hash_dash_note();
   //PAUSE
  ServoB.write(0);
  delay(500);
 //DDEDAG
    //D
    D_note();
    //Repeated note
  ServoB.write(0);
  delay(100);
    //D
    D_note();
    //E
     E_note();
    //D
    D_note();
    //A 
     A_note();
    //G
     G_note();
//PAUSE
  ServoB.write(0);
  delay(500);
 //DDD'BGF#E
    //D
    D_note();
    //Repeated note
  ServoB.write(0);
  delay(100);
    //D
    D_note();
    //D'
     C_dash_note();
    //B
    B_note();
    //G
     G_note();
    //F#
    F_hash_dash_note();
    //E
     E_note();
    //PAUSE
  ServoB.write(0);
  delay(500);
//C'C'BGAG
    //C'
    C_dash_note();
    //Repeated note
  ServoB.write(0);
  delay(100);
    //C'
    C_dash_note();
    //B
    B_note();
    //G
     G_note() //A A_note();
    //G G_note(); //PAUSE
  ServoB.write(0);
  delay(500);  }
  else if(data=='3')
  {//SA RE GA MA
  //SA -C note
  C_dash_note();
    delay(500);
//RE -D note
 D_note();
 delay(500);
 //GA -E note
 E_note();
  delay(500);
// MA --F note
 F_hash_note();
 delay(500);
//PA--G note
G_note();
delay(500);
//DA --A note
A_note();
delay(500);
//Ni ==B note
B_note();
delay(500);}
}

## Subsystem Model
![image](https://user-images.githubusercontent.com/47131206/57336437-7fa86280-7143-11e9-974c-d524c8c641e0.JPG)
