### Remotely Controlled Robot with Alarm

Team Members: Kyumin Kim and Yifan Wang

Georgia Institute of Technology

Watch our video presentation and demo:

Demonstration (5min): (demo video link goes here!)



***

### Table of Contents  
1. [Project Overview](https://github.com/kyuminkim01/4180_Final_Project/wiki#project-overview)  
2. [Parts List](https://github.com/kyuminkim01/4180_Final_Project/wiki#parts-list)



***

### Project Overview

This is a picture of our robot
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


### Schematic and Circuitry

This is a schematic of our project
![unnamed](https://user-images.githubusercontent.com/113227334/234116802-96ebb0b3-f97a-4aeb-9828-0cb5992712ca.png)



This is a instruction table for connecting Mbed, Bluetooth, Hbridge, motors, class d amp and speaker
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

table 1. Circuitry for the connection of Mbed, bluetooth, hbridge, motors, class D amp and speaker



This is a table for the connection of mbed, sonar sensor, RGB led and uLCD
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
 
table 2. Circuitry for the connection of Mbed, sonar sensor, RGB Led, and uLCD






