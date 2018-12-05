# Sprint 1: movement mechanism

### a) Planning phase
Here we need to build a body which can float in the water and can be moved with android app

Tasks:

Major sub system is 
* propellers
* arduino  


Output:

motion of the body in following

right

left

front 

back

### b)Flow Chart
![image](https://user-images.githubusercontent.com/42405969/49448552-29836c00-f7ff-11e8-990f-ac7e562e0450.png)

### c)Circuit diagram
![circuit io](https://user-images.githubusercontent.com/42405969/49491492-6476b580-f87a-11e8-8bf9-d754b5dd4b44.PNG)


### d)3D model
![](https://user-images.githubusercontent.com/42770807/49450393-e5926600-f802-11e8-8266-b2f1d8f0b701.png)

 

 

## Sprint 1: Building Phase
Inputs:
Sub system:

motor with propellers
arduino uno
Battery


## Bill of materials

|     Sl. No.   |  Components or Parts|Quantity|
| --- | --- | --- |
|1|motor|2 |  
|2|jumper wires |30|
|3|3mm nut and bolts|20 |
|4|acrylic sheet|35*15 |
|5|acrylic sheet|25*15 |

### sprint model
![image](https://user-images.githubusercontent.com/42770807/49452432-35732c00-f807-11e8-8160-0b50647cb6d5.png)

Programming code:


#include <SoftwareSerial.h>

SoftwareSerial BT(0, 1); 
String readvoice;

void setup() {
 BT.begin(9600);
 Serial.begin(9600);
  pinMode(4, OUTPUT);
  pinMode(3, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
 

}
//-----------------------------------------------------------------------// 
void loop() {
  while (BT.available()){  
  delay(10); 
  char c = BT.read();
  readvoice += c; 
  } 
  if (readvoice.length() > 0) {
    Serial.println(readvoice);

  if(readvoice == "swiggy move backward" || readvoice == "back" || readvoice == "ziggy move backward" || readvoice == "wiki move backward")
  {
    Serial.println("MOVING");
    digitalWrite(3,HIGH);
    digitalWrite (4,HIGH);
    digitalWrite(5,LOW);
    digitalWrite(6,LOW);
    
    
    delay(10000);
     digitalWrite(3,LOW);
    digitalWrite (4,LOW);
    digitalWrite(5,LOW);
    digitalWrite(6,LOW);
   
    
    delay(100);
  }
  else if(readvoice == "hi" || readvoice == "hi" || readvoice == "namaste" || readvoice == "hello" || readvoice == "hey" )
  {
     Serial.println("i   am   swiggy  8.0,how   can   i   help   you");
  }
  else if(readvoice == "swiggy move forward" || readvoice == "forward" || readvoice == "ziggy move forward" ||readvoice == "wiki move forward" || readvoice == "florida")
  {
   
    digitalWrite(3, LOW);
    digitalWrite(4, LOW);
    digitalWrite(5, HIGH);
    digitalWrite(6,HIGH);
   
    delay(10000);
    digitalWrite(3, LOW);
    digitalWrite(4, LOW);
    digitalWrite(5, LOW);
    digitalWrite(6,LOW);
    
    delay(100);
  }

  else if (readvoice == "swiggy move left" || readvoice == "left" || readvoice == "ziggy move left" ||readvoice == "wiki move left" )
  {
    digitalWrite (3,LOW);
    digitalWrite (4,HIGH);
    digitalWrite (5,LOW);
    digitalWrite (6,HIGH);
  
   delay (800);
      digitalWrite(3, LOW);
    digitalWrite (4, LOW);
    digitalWrite(5,HIGH);
    digitalWrite(6,HIGH);
    
    delay(100);
  
  }

 else if (readvoice == "swiggy move right" ||  readvoice == "right" || readvoice == "ziggy move right" || readvoice == "wiki move right" ||  readvoice == "bright" ||  readvoice == "rate" ||  readvoice == "swiggy rate" )
 {
   digitalWrite (3,HIGH);
   digitalWrite (4, LOW);
   digitalWrite (5, HIGH );
   digitalWrite (6, LOW);
     
   delay (8000);
      digitalWrite(3, LOW);
    digitalWrite (4, LOW);
    digitalWrite(5,HIGH);
    digitalWrite(6,HIGH);
    
    delay(100);
 }

 else if (readvoice == "swiggy stop" || readvoice == "stop" || readvoice == "ziggy stop" ||readvoice == "wiki stop" ||readvoice == "shop"||readvoice == "stock")
 {
   digitalWrite (3, LOW);
   digitalWrite (4, LOW);
   digitalWrite (5, LOW);
   digitalWrite (6, LOW);
    
   delay (100);
 }
 else if (readvoice == "swiggy collect" || readvoice == "collect"|| readvoice == "select" || readvoice == "ziggy collect" || readvoice == "wiki collect" )
 {
   digitalWrite (3, LOW);
   digitalWrite (4, LOW);
   digitalWrite (5, LOW);
   digitalWrite (6, LOW);
  
   delay (100);
 }
 else if (readvoice == "keep watch in all directions" || readvoice == "look around" || readvoice == "swiggy look around" || readvoice == "ziggy look around" || readvoice == "wiki look around" )
 {
   digitalWrite (3, LOW);
   digitalWrite (4, HIGH);
   digitalWrite (5,LOW);
   digitalWrite (6, LOW);
    
   delay (100);
 }
 

 readvoice="";}} //Reset the variable



### sprint testing
test 1:
move front

test 2:
move back

test 3:
move left

test 4:
move right










