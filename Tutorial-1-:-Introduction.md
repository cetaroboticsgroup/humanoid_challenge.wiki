# ROBOTIS MINI
**ROBOTIS MINI** is a programmable miniaturized humanoid robot featuring 16 XL-320 Dynamixels (16 DOF), the OpenCM9.04 C, an Arduino-like open-source embedded controller, featuring a 32-bit ARM Cortex-M3 processor, and connectivity via Bluetooth modules. It can be controlled using a mobile phone using R+ TASK and R+ MOTION software.The robot is integrated with an open-source embedded board (OpenCM9.04), which compliments development and research in the humanoid platform.The OpenCM can be programmed using an open source software (ROBOTIS OpenCM software). The main focus of this page will be on initializing OpenCM and developing programs on OpenCM software.
For further details, you can go to (http://www.robotis.us/robotis-mini-intl/)
* Please note that the ROBOTIS MINI kit includes a BT-210 Bluetooth module. This module is compatible with Android smart devices that support Bluetooth 2.1 or higher. In order to use the ROBOTIS MINI with iOS, you MUST purchase the BT-410 Bluetooth module and it is sold SEPARATELY.

# 1. Assembly the list of parts in the ROBOTIS MINI kit
![](http://support.robotis.com/en/images/product/darwinmini/darwin_mini_7.jpg) 

Its parts are 3D printable; you could 3D print different colored feet, hands, or legs with vibrant filament colors to personalize your bot. Darwin-Mini also has neat embedded LEDs to enhance its activities. The Quick Start manual, which gives the parts count and size specification in addition to other information, can be found in the "ROBOTIS Darwin-Mini Humanoid Robot" Box. 

![board](https://user-images.githubusercontent.com/29968306/29178986-2676e5e6-7dc1-11e7-81be-2878e66f86a4.PNG)

DARwIn-Mini comes with a rechargeable lithium-ion battery and is compatible with the BIOLOID STEM robotics system.

![robotis_1](https://user-images.githubusercontent.com/29968306/29179109-7b6681a6-7dc1-11e7-9220-11f045a61183.jpg)

Darwin-Mini comes with a rechargeable lithium-ion battery and is compatible with the BIOLOID STEM robotics system. 

Darwin-Mini utilizes the OpenCM9.04-C microcontroller, which runs on a 32bit ARM Cortex-M3, and is easily programmed over USB with Robotis’ OpenCM software.

# 2. Downloading and Using openCM IDE software
## 2.1 Download the openCM 
   [DOWNLOAD](http://support.robotis.com/en/software/robotis_opencm/robotis_opencm.htm)
* Please follow the link above. Clicking on the DOWNLOAD button will redirect you to another page, which contain download links for Windows, OS and Linux Operating system. Download the file which runs in your operating system.

![tools](https://user-images.githubusercontent.com/29968306/28810636-c5586e34-7658-11e7-9c24-5dc05b1126e1.PNG)

These are some Tools information, which you will be seeing in software Tool menu. 
## 2.1.1 Motor
![xl-320](https://user-images.githubusercontent.com/29968306/28810088-d37bec00-7655-11e7-9679-af941bb5cc6f.jpg)

* Shown above is a XL-320 servo motor used in tutorials. It has weights of 16.7, stall torque of 0.39N.m, and no loading speed: 114 rpm (at 7.4V, 0.18A)



**Control Table**


EEPROM and RAM Data in RAM area are reset to the initial value whenever the power is turned on. Data in EEPROM area is kept once the value is set even if the power is turned off.


Address - represents the location of data. To read from or write data according to the Control Table, the user should assign the correct address in the Instruction Packet.
To get the more information on the motor’s technical features like Baut rates, Delay time, Angle limits, Control mode, Status Led info, RAM and all the other specification, go to:http://support.robotis.com/en/product/actuator/dynamixel_x/xl_series/xl-320.htm



![motor_1](https://user-images.githubusercontent.com/29968306/28810356-5975c212-7657-11e7-94c3-5439fd935ba1.PNG)
![motor_2](https://user-images.githubusercontent.com/29968306/28810383-84c28b4e-7657-11e7-9822-781dc76b2e02.PNG)


We can attempt to adjust these value in R+ Manager, introduced in 2.3

## 2.1.2 Open CM 9.04
  *  Board 

![open_cm9 04 board](https://user-images.githubusercontent.com/29968306/28810426-b73bae66-7657-11e7-9cfb-4beb99d817e4.PNG)
 
OpenCM 9.04 is an Arduino type board which comes in three different types: A-type, B-type, and C-type. OpenCM 9.04’s block diagram is shown below. OpenCM 9.04’s schematic is based on a 32bit Cortex-M3 core STM32F103CB microcontroller.


![opencm9 04_22_block _diagram](https://user-images.githubusercontent.com/29968306/28810669-f76ab6fc-7658-11e7-83c0-29a8bd292a64.png)

The power schematic is designed to cascade through 5V and 3.3V regulators. 5V is supplied to TTL bus and 3.3V is supplied to the microcontroller’s 5-pin port and 4-pin communication port. OpenCM 9.04 supports USB 2.0 FS. Micro-B connector is used to download the program or perform data communication. Pin 11(TX1) & Pin 12(RX1) cannot be used simultaneously because USART Channel 1 is assigned to DYNAMIXEL TTL Bus.

**Pin description of Board**



![opencm9 04 main_components](https://user-images.githubusercontent.com/29968306/28810451-d6201b50-7657-11e7-81e0-81ae6d2e78d3.png)


1. Power Switch

2. Series Battery Socket

3. Dynamixel TTL 3 PIN 

4. Communication Port  

5. User Button  

6. Ext. ADC Ref Jumper 

7. Micro-B USB.

8. Status LED :

9. Reset Button

10. JTAG/SWD 4 PIN

11. 5 -pin Port

12. I/O Header 


The Control Table is a structure of data implemented in the controller. Users can read a value from a specific address to monitor the status of the controller or write a value to an address to control the controller as well as connect devices to the controller.
 
Area (EEPROM, RAM) - the Control Table is divided into 2 Areas. Data in the RAM Area is reset to initial values when the controller is turned on (Volatile). On the other hand, modified values in the EEPROM Area are kept even when the controller is turned off (Non-Volatile).
 
![board_control_table](https://user-images.githubusercontent.com/29968306/28810492-ffc67922-7657-11e7-9085-1bcad2092288.PNG)


To get the more information [Click here](http://support.robotis.com/en/product/controller/opencm9.04.htm)

## 2.2 Using the OpenCM
* After installing, let’s get started with some sample programs found in the library of the OpenCM IDE.

### 2.2.1.Getting started
Opening 'OpenCM IDE' - Go to the folder where you installed the software. Look for this icon ![icon](https://user-images.githubusercontent.com/29968306/28810697-1ef18b92-7659-11e7-8544-64a17d439c02.PNG)
and double click it 

You will then see this window: 


![opencm_ide_1](https://user-images.githubusercontent.com/29968306/28810729-3cb4fe52-7659-11e7-9e66-cbaedaa11d9f.png)


[Run the Programe](http://support.robotis.com/en/software/robotis_opencm/getting_started/opencm_ide.htm.htm) 

 _**Warning **_

>  I recommend running the example programs to learn but be careful of the Change Motor ID example program. This program can change the ID of the motor. The ID number is the reference we use to access the motor so changing it will create a huge mess.



![starting exmaples](https://user-images.githubusercontent.com/29968306/28810751-575b6f20-7659-11e7-8d4c-4fc18d226f5d.PNG)

You should run this example on one motor. Otherwise, it will change all 16 of your motors and will cost 3 hours to fix.
 
### 2.2.2 Trouble Shooting
If you get the message "Board is not responding" when trying to "download" try using Recovery mode

[Recovery Mode](http://support.robotis.com/en/software/robotis_opencm/getting_started/recovery_mode.htm) 

### 2.2.3.API introduce.

API (Application Programming Interface) mode is a frame-based method for sending and receiving data to and from a radio's serial UART. The API is an alternative to the default transparent mode. The API allows the programmer the ability to change parameters without entering command mode (XBee only).

For more information
[Click here](http://support.robotis.com/en/software/dynamixel_sdk/api_reference.htm)


## 2.3 R+ Manager 2.0

R+ Manager can help your to know the motor's state and recovery the openCM board. This is a very good tools to hlep you learn and develop.

[Download](http://en.robotis.com/BlueAD/board.php?bbs_id=downloads&mode=view&bbs_no=1152549&page=1&key=&keyword=&sort=&scate=SOFTWARE)

R+ Manager is a powerful tool that can help you learn about the state of your motors and recover the OpenCM board. 

Click the link below to download.
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/RM-1.png)

After installing, connect the board and motor. then, run the example"DXL-Tosser" in "06. Dynamixel" in the openCM IDE. If you don’t run this example, the software would not be able to find the motor After, run the R+ Manager 2.0.

Click the **Robotis Mini**

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/RM-2.png)

Click the **Update & Test**. Then keep click the **Next**

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/RM-3.png)

Nice Software find the motor

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/RM-4.png)

Now, we check the states of motors. We can also adjust the values to control the motor. The address value table is in 2.1.1.

