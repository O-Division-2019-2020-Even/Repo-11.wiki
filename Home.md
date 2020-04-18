Automatic tape dispenser
By automating this process, automatic tape dispensers reduce material waste caused by human error. They also reduce the time needed to cut each piece of tape, therefore reducing labour costs and increasing productivity.dispenses small labels and die-cut parts made from paper, polyester, vinyl, acetate, foam, foil, and other materials, and is designed for small work areas



![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcRfne6iRD_sfMYB3RD1cCZxX9VeD5Hi45i4mLeM5H4lpHvC99P9)![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcQdkI0-mbQkTFl0xyCwOBdFcHFo8mYt5fqS-nxcJ5hKJ-z8kOvJ)

### Need statement
design a automatic tape dispenser which will be helpful in domestic use in home and also for gift wrapping in shops,in order to save the time owner wish to go for automatic tape dispenser. 

sl no|Questions         |Answer|Objective/function/constraints| 
-----|------------------|------|------------------------------|
1|should the machine be automatic or manual?|the machine should be semi automatic|objective|
2|machine should be portable or fixed?|the machine should be portable|objective|
3|how much time it must take to dispense one strip of tape|less than 5 seconds|objective|
4|what are the other features you want?|it must notify after the tape is completed|function|
5|what is the length of strip you want?|small(5cm),medium(8cm),large(12cm)|objective|
6|how many rolls and kinds of tape for one time?|one roll,one type of tape at a time|function| 
7|dimensions of dispenser?|portable,light weight(2.5kg),easy to cary and small|constraint|
8|what is the budget?|not more than 2500/-|constraint|
9|what must be the aesthetics of dispenser?|dark aesthetics|constraint|
10|any other thing you want to incorporate?|blade should be covered safely|objective|

### Basic survey and requirements
sl no|observation from survey|requirements|
-----|-----------------------|------------|
1|weight of machine|it should be easy to carry and portable|
2|time duration to dispense|less than 5 seconds|
3|cost|not more than 2500/-|
4|no of strips to be dispensed|one at a time|
5|materials to be used|materials used to build must be light in weight|


### Identifying client's objective



sl no|Objectives|
-----|----------| 
1|It should take less than 5 second to dispense|
2|It must able to dispense 3 types of tapes (small, medium, large)|
3|The small size tape must be up to 5 cm|
4|Blade should be covered safely|
### problem definition 1
design a semiautomatic tape dispenser which is able to dispense the strips of tape within the minimum time,and it should be user friendly 
### constraints

sl no| Constraints|
-----|------------|
1|Portable, light weight, easy to carry and it should be small so that it can fit in bag|
2|It must not exceed 2500 Rs|
3|It must have dark aesthetics|
### problem definition 2
design a semiautomatic tape dispenser which is able to dispense th strips of tape within the minimum time,and it should be user friendly.machine should not exceed the of 2.5 kg should be able to one strip at a time and should not exceed the budget of 3000/-Rs and it  should work efficiently.
### functions  
sl no|functions|
-----|---------|
1|The machine should be semiautomatic|
2|It must notify after the tape is completed|
3|One roll, one type of tape of tape at a time|
### problem definition 3
Design a semiautomatic tape dispensing machine which will dispense a desired length of tape in minimum time. It should be safe and user friendly. It must be portable, light weight, small and easy to carry. It should not be more than 2500 Rs and have a dark themed aesthetics. It must dispense one type at a time using one roll of tape. It must notify when the tape is completed


### Functions which need mechanism
*       Cutting of tape
*  	Sticking of tape
*  	Dispensing of tape


# 2. Conceptual Design and Product Architecture 

## 2.1 Establishing Functions
Table 6 : List of all identified functions

sl no. | Functions|
-------|----------|
1| Tape Holding |
2| Tape Cutting |
3| Tape Pulling |
4| Dispensing of the tape |
5| Notify when tape is over |
6| On-off mechanism |
7| Input method for length selection |


## Function tree

![function tree](https://github.com/O-Division-2019-2020-Even/Repo-11/blob/master/amm.PNG)


## 2.3.1 Sub System Identified

1. Storage
2. Cutting
3. Dispensing
4. Indication

2.4 Establishing Means-Morphological Chart

|Functions|Mean 1|Mean 2|Mean 3|Mean 4|
|---|---|---|---|---|
|Rotating|Automatic Arm|Stepper Motor|DC Motor|Servo Motor|
|Cutting|Blade|Scissors|Cutter| - |
|Tape Dispensing|Rotating Disc|Collection Box| - | - |
|Length Input|Buttons|Keyboard|Display| - |
|Tape Pulling|Automated Arm|Clamps|DC Motor|-|





2.5 Concept Generation

2.5.1

![abcd](https://github.com/O-Division-2019-2020-Even/Repo-11/blob/master/12345.PNG)
                    
                    Conceptual Design 1





                    


2.5.2

![abcdef](https://github.com/O-Division-2019-2020-Even/Repo-11/blob/master/3456.PNG)

                    Conceptual Design 2


2.5.3


![abcde](https://github.com/O-Division-2019-2020-Even/Repo-11/blob/master/abcde.PNG)

                    Conceptual Design 3




2.5.4

![abcdef](https://github.com/O-Division-2019-2020-Even/Repo-11/blob/master/789.PNG)

                    Conceptual Design 4




# 2.6 Concept selection

## 2.6.1 Weightage to objective

Table 7 : Assigned weights to objectives
		
|Sl no.|Objective|Weightages|
|--|--|--|
|01|Semi automatic|9|
|02|Safety|8|
|03|Portable|7|
|04|User Friendly|6|

2.6.2 Pugh Chart
 Table 8 : Pugh Chart

   |Objectives	       |   Concept 1          | Concept 2	| Concept 3	   | Concept 4     | 
|--|--|--|--|--|
 |Semi  Automatic	|-|		  Datum		|	++|		+|
|Safety			|-|		  Datum		|	++|		+|
|Portable	        |++|		  Datum		|	+|		+|
|User Friendly		|+|		  Datum		|	+|		+|
|+ Score 		|20|		    0		|	47|		30|
|- Score		|17|		    0		|	0|		0|
|Total			|3|		    0		|	47|		30|








2.6.3 Justification
 
|Concepts |   Objective|  Score Give| Justification|
|--|--|--|--|
|Concept 1|-|-|-|
|-|Semi Automatic|  - |No such automated components are used as compared to other solutions |							                                                                        
|-| Safety| - |  Exposure of sharp blade and edges to the hand of user|								                                                                         
|-| Portable| ++| It is easily portable as it is light-weighted and a good grip for carrying.|                                                                         
|-| User Friendly| +| It easy to use and carry. |
|Concept 3 |-|-|-|
|-|		  Semi Automatic| ++	|  It is automated sufficiently and minimum human power is required  |							  
|-|		  Safety|	  ++|	 It is very safe as all the parts and blades are covered and are not exposed	|							 
|-|		  Portable| + |		 It is easy to carry and place.|
|-|		  User Friendly |	 + | It has facilities to interact with user for selection of length of tape	|								 
|Concept 4|-|-|-| 
|-|		  Semi Automatic| 	 +|		 It is automated and requires less human effort|
|-|		  Safety |	 +	|	It is safe to use and casing covers all the rotating parts|							
|-|	      	   Portable|		 +|It is light weighted and can be transported 	easily.|							
|-|		   User friendly|		 +| 	 it is efficient and good.|


2.6.4 Selected Design

![abcde](https://github.com/O-Division-2019-2020-Even/Repo-11/blob/master/abcde.PNG)

                        Figure 8:Selected Design
                        
# Assembly parts

![blade](https://github.com/O-Division-2019-2020-Even/Repo-11/blob/master/Capture3.PNG) blade

![](https://github.com/O-Division-2019-2020-Even/Repo-11/blob/master/Capture4.PNG)

![](https://github.com/O-Division-2019-2020-Even/Repo-11/blob/master/Capture.PNG)

![](https://github.com/O-Division-2019-2020-Even/Repo-11/blob/master/capture%202.PNG)


## Circuit Diagram

![CIRCUIT ATD 4](https://user-images.githubusercontent.com/59883638/79596968-0fe67a00-80ff-11ea-9be5-8be86aacf301.PNG)


## Flow Chart

![](https://github.com/O-Division-2019-2020-Even/Repo-11/blob/master/flow.PNG)


## Bill Of Materials


|SL No.|	       Part Name|	        Material|       Specification|	  Qn|	     Fabrication|
|---|---|---|---|---|---|
|1|	           Curved Disk|	      Foam Sheet|      12 mm , 30cm*30cm|	   1|	  Champer, Filleting|
|2|	              DC Motor|	              NA|      12V , 100/120 RPM|	   1|	           NA|
|3|           Micro Controller|	   Arduino Mega |               AT2560  |       1   |       NA|
|4|                Relay|	  2 Channel Relay Module|	 12 V|	2|	NA|
|5| IR Sensor Module|	NA| NA|		3|	NA|
|6|	Holding of the tape/casing|	Acrylic sheet|	Tough, high tension|	4mm(thick)|	Cutting and bending|
|7|	Housing/storage|	Acrylic sheet/foam sheet|	_|	6mm(thick)|	cutting|
|8|	Base of arm|	Acrylic sheet|	Tough(20*1.2*4)|	1| |	
|9|	Circular wheel|	Acrylic sheet|	Tough(dia-9cm)|	1|	|
|10|	spring|	metal|	Medium hard|	2|	|
|11|	DC motor|		|60rpm|	2|	|
12|	Power adapter|	|	|	1|	|
13|	blade|	metal|	sharp|	1|	|
14|	Arm|	Acrylic sheet|	tough|	1|	|	
15|	Nylon stick|		|tough|	1 8mm| |	
					

## Motor Sizing

### Motor 1
 
Motor 1 is used for dispensing.

T = (mgD)/2

m=0.5 KG
g=9.8
D=8 cm

T = mD/2 (applicable in our case)
T = 2 kg-cm

Rated RPM at 12V is 60RPM.

Motor 1 is 60RPM

### Motor 2
 
Motor 2 is used for Arm Movement

m=0.5 KG
g=9.8
d=7cm

T = mD/2 (applicable in our case)
T = 1.75 kg-cm

Rated RPM at 12V is 60RPM.

Motor 2 is 60RPM.

### Motor 3

Motor 3 is used for Blade Movement.
 
m=100 grams
g=9.8
d=6cm

T = mD/2 (applicable in our case)
T = 0.3 kg-cm

Rated RPM at 12V is 300RPM.

Motor 3 is 300RPM





## Function Specifications 

1. Cutting of the tape.

Motor  60 RPM
Blade

2. Dispensing of the tape.

Disk
Motor 60 RPM

3. Movement of tape to dispensing tape.

RObotic Arm


# Integrated Code Program


void setup() {
  Serial.begin(9600);
  int i,j;
  
  for(i=1;i<7;i++)
  {
    pinMode(i,OUTPUT);
    }
/* 3 motors = 6 pins */

  for(j=7;j<10;j++)
  {
    pinMode(j,INPUT);
    }
/* 3 IR sensors = 3 Inputs */
}

void loop() {

  int IR_state1=digitalRead(7);
  int IR_state2=digitalRead(8);
  int IR_state3=digitalRead(9);

  if(IR_state1==1)
  {
  digitalWrite(1,HIGH);
  digitalWrite(2,LOW);
  delay(900);
  digitalWrite(1,LOW);
  digitalWrite(2,HIGH);
  delay(300);

/* Motor 1 is for Arm Movement */

  digitalWrite(3,HIGH);
  digitalWrite(4,LOW);
  delay(150);
  digitalWrite(3,HIGH);
  digitalWrite(4,LOW);
  delay(150);

/* Motor 2 is for Blade Movement */

  digitalWrite(5,HIGH);
  digitalWrite(6,LOW);
  delay(500);

/* Motor 3 is for Dispensing Unit */  
  }


  if(IR_state2==1)
  {
  digitalWrite(1,HIGH);
  digitalWrite(2,LOW);
  delay(900);
  digitalWrite(1,LOW);
  digitalWrite(2,HIGH);
  delay(450);


  digitalWrite(3,HIGH);
  digitalWrite(4,LOW);
  delay(150);
  digitalWrite(3,HIGH);
  digitalWrite(4,LOW);
  delay(150);

  digitalWrite(5,HIGH);
  digitalWrite(6,LOW);
  delay(500);
  }

  if(IR_state3==1)
  {
  digitalWrite(1,HIGH);
  digitalWrite(2,LOW);
  delay(900);
  digitalWrite(1,LOW);
  digitalWrite(2,HIGH);
  delay(600);


  digitalWrite(3,HIGH);
  digitalWrite(4,LOW);
  delay(150);
  digitalWrite(3,HIGH);
  digitalWrite(4,LOW);
  delay(150);

  digitalWrite(5,HIGH);
  digitalWrite(6,LOW);
  delay(500);
  }
}
