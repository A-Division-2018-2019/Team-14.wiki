**Input and Output**

|input|output|
|---|---|
|Electricity(Energy)|Mechanical Work|
|Command(data)|Motion of robot|
| (material)|Garbage collected(material)|

![](https://user-images.githubusercontent.com/42770966/45928631-40d2ed00-bf64-11e8-943e-1b5a122089ef.png)

![](https://user-images.githubusercontent.com/42770966/45929517-9e6d3680-bf70-11e8-8647-46f3366b7f6e.png)

**Problem Definition**
"Design a device for cleaning the garbage's from the lake,the device should be reliable, affordable and should not exceed 2 kg's, cost of the device should not exceed Rs.4000,size of the device should be 1 feet,the device should detect,collect,dump and clean the garbage from the lake."

**Use case**
>_chart_
 ![use case](https://user-images.githubusercontent.com/42810118/45914888-cffada80-be68-11e8-89c0-6b2972379629.PNG)

**Functional structure**

|use case|sub function|
|---|---|
|start|1.on|
||2.connecting devices|
|Movement of Robot|1.set the command|
||2. Implement the command|
||3.Moving in a right path|
|Detect the garbage|1.Emit the signal|
||2.Receive the signal|
||3.Display the signal|
|collect the garbage|1.Lifting the garbage|
||2.store the garbage|
|Dump the garbage|1.carrying the garbage|
||2.Throwing the garbage|

**Morphological chart**

|Function|mean 1|mean 2|mean 3|mean 4|
|---|---|---|---|---|
|control|Through Bluetooth|Through Wi-Fi |IR radiations|Radio waves|
|Movement|Motor|Steam engine|Electric motor| Fuel engine|
|Detect|Light sensor|Touch sensor|Camera|Manual|
|Collect|Shaft|Blades|Robotic arms|Net|
|Dump| Manual dumping| Hydraulic dumping|Conveyor belt| Hydraulic dumping|


**Concept 1**
* The device is controlled by Bluetooth controller.
* The device moves by the action of motor and uses net to collect the garbage.
* The device detects the garbage through light sensor, it collects everything that comes in front of it.
* The garbage stored in the device needs to be removed manually.




**concept 2**
* The device is controlled through WiFi controller.
* The devices moves through steam combustion engine.
* it uses touch sensor to detect the garbage.
* Garbage is dumped using hydraulic system.



**concept 3**
* The device is controlled radio waved remote controller
* The device uses motor for its movement.
* The device detects the garbage using touch sensor
* The device collects the garbage using closed shafts.
* The device dumps the garbage using hydraulic system 



**concept 4**
* The device is controlled with IR rays.
* The device moves with the help of an fuel engine.
* The device collects the garbage using a robotic hand.
* The device dumps the garbage using a conveyor belt.

**Conceptual design 1**:
![](https://user-images.githubusercontent.com/42770966/45929240-649a3100-bf6c-11e8-8841-e508f992a8bf.png)

**Conceptual design 2**:
![img-20180923-wa0006 1](https://user-images.githubusercontent.com/42770807/45928479-f6507100-bf61-11e8-96e2-829ee0fb07b1.jpg)

**Conceptual design 3**:
![](https://user-images.githubusercontent.com/42770966/45929345-f22a5080-bf6d-11e8-94b7-12f3d8692758.png)

**Conceptual design 4**:
![](https://user-images.githubusercontent.com/42770966/45929414-dd01f180-bf6e-11e8-947e-b0e449908d01.png)

