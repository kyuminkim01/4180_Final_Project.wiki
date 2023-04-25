### Remotely Controlled Robot with Alarm

Team Members: Kyumin Kim and Yifan Wang

Georgia Institute of Technology

Watch our demo video:

Demonstration : https://youtu.be/-xvhX-ossBY



***

### Table of Contents  
1. [Project Overview](https://github.com/kyuminkim01/4180_Final_Project/wiki#project-overview)  
2. [Parts List](https://github.com/kyuminkim01/4180_Final_Project/wiki#parts-list)
3. [Schematic and Circuitry](https://github.com/kyuminkim01/4180_Final_Project/wiki#schematic-and-circuitry)
4. [Source Code](https://github.com/kyuminkim01/4180_Final_Project/wiki#source-code)
5. [Future Direction](https://github.com/kyuminkim01/4180_Final_Project/wiki#future-direction)




***

### Project Overview

<img width="777" alt="image" src="https://user-images.githubusercontent.com/122822330/234151412-47ec72e2-5fe6-406b-885e-9d3181978a53.png">

Th user will use the control pad on the "BluefruitConnect" mobile app to control the speed and directions of the robot movement. Button 1-4 set the speed level to 0.0 , 0.3 , 0.6 , 0.9 m/s respectively. "Forward arrow" will set the movement to forward direction and "reverse arrow" will set the movement to reverse direction. "Left arrow" will set the robot to turn left and "Right arrow" will set the robot to turn right.

This is a picture of our robot.
![Robot](https://user-images.githubusercontent.com/113227334/234109507-9f8b1897-de77-4165-ad78-6fca4d7d8666.jpg)

This is the robot block diagram.
![block diagram](https://user-images.githubusercontent.com/122822330/234113114-e671c4bf-98e9-4767-a168-f0c624a5a74d.png)


***

### Parts List

* mbed LPC1768, https://www.sparkfun.com/products/9564
* Distance Sensor - HC-SR04, https://www.sparkfun.com/products/15569
* Serial Miniature LCD Module, https://www.sparkfun.com/products/11377
* Audio Amp - TPA2005D1, https://www.sparkfun.com/products/11044
* Speaker - PCB Mount, https://www.sparkfun.com/products/11089
* LED - RGB, https://www.sparkfun.com/products/105
* Bluetooth Low Energy, https://www.adafruit.com/product/2479#description
* Hobby Gearmotor, https://www.sparkfun.com/products/13302
* Motor Driver - Dual TB6612FNG, https://www.sparkfun.com/products/14450
* Shadow Chassis, https://www.sparkfun.com/products/13301

***


### Schematic and Circuitry

This is a schematic of our project
![unnamed](https://user-images.githubusercontent.com/113227334/234116802-96ebb0b3-f97a-4aeb-9828-0cb5992712ca.png)


&nbsp;
&nbsp;



| Battery 2     |     Battery 1 | Mbed          |     Bluetooth |    HBridge    |    Motor1     |   Motor2      | Class D Amp       |  Speaker      | 
| ------------- | ------------- | ------------- | ------------- | ------------- |-------------  |-------------  |-------------      |-------------  |
|               | +             | VIN           |VIN (3.3-16V)  |               |               |               |       Power+      |               |
|               |               | VOUT          |               |     VCC,STBY  |               |               |                   |               |
| GND           | GND           |     GND       |     GND       |       GND     |               |               | In -, Power-      |               |
|               |               |     p28       |     RXI       |               |               |               |                   |               |
|               |               |     p27       |     TXO       |               |               |               |                   |               |
|               |               |     GND       |     CTO       |               |               |               |                   |               |
|     +         |               |               |               |       VMOT    |               |               |                   |               |
|               |               |      p23      |               |        PWMA   |               |               |                   |               |
|               |               |      p6       |               |        AIN1   |               |               |                   |               |
|               |               |      p5       |               |        AIN2   |               |               |                   |               |
|               |               |      p22      |               |        PWMB   |               |               |                   |               |
|               |               |      p12      |               |        BIN1   |               |               |                   |               |
|               |               |      p11      |               |        BIN2   |               |               |                   |               |
|               |               |               |               |       AOUT1   |       +       |               |                   |               |
|               |               |               |               |       AOUT2   |        -      |               |                   |               |
|               |               |               |               |       BOUT1   |               |      +        |                   |               |
|               |               |               |               |       BOUT2   |               |       -       |                   |               |
|               |               |        p24    |               |               |               |               | In +              |               |
|               |               |               |               |               |               |               |   OUT+            | speaker +     |
|               |               |               |               |               |               |               |   OUT-            | speaker -     |

Table 1. Circuitry for the connection of Mbed, bluetooth, hbridge, motors, class D amp and speaker

&nbsp;
&nbsp;




|     Battery 1 | Mbed          |  Sonar Sensor |    RGB Led    |    uLCD       |   
| ------------- | ------------- | ------------- | ------------- |-------------  |
| +             | VIN           |      VCC      |               |      +5V      | 
|  GND          |   GND         |      GND      |      GND      |      GND      |  
|               |     p30       |    Ecco       |               |               | 
|               |      p29      |   Trig        |               |               |
|               |      p26      |               |     Red       |               |   
|               |      p25      |               |     Green     |               |  
|               |      p21      |               |     Blue      |               |   
|               |      p9       |               |               |     Tx        |   
|               |      p10      |               |               |     Rx        |   
|               |      p8       |               |               |     Res       | 
 
Table 2. Circuitry for the connection of Mbed, sonar sensor, RGB Led, and uLCD

(Note: Use of external 5v power is REQUIRED, because we need enough current to drive servos and the LED array. Connect everything to a common ground.)



***

### Source Code

All source code is included in this repository. Run it by importing the repository into the MBed Cloud Compiler. Make sure to included all the libraries.



***

### Future Direction

* Robot response can be slow occasionally. We will improve the wireless connection and optimize responding time.
* Distance sensor might give wrong reading if the speed changes rapidly. We will modify the mbed codes, so the speed changing process is smoother. 
* The robot is not moving in a straight line when in reverse movement. We will do more mechanical examination and testing to fix the issue.




