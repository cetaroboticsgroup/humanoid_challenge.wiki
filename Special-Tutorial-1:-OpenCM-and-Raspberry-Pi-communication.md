# OpenCM and Raspberry Pi communication
  _Author: [Mohammad Manzur Murshid](https://github.com/shazib2t), University of Hartford, 2017-2018._
# **1.** **Raspberry Pi** 
The [Raspberry Pi]( https://en.wikipedia.org/wiki/Raspberry_Pi) is a small single-board computers developed in the United Kingdom by the [Raspberry Pi Foundation](https://www.raspberrypi.org/) to promote the teaching of basic computer science in schools and in developing countries. The original model became far more popular than anticipated, selling outside its target market for uses such as robotics. It does not include peripherals (such as keyboards, mice and cases). However, some accessories have been included in several official and unofficial bundles.
![Raspberry Pi](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/1_1_1_1_1.jpg)


## **1.1.** [*Raspbian OS**](https://en.wikipedia.org/wiki/Raspbian)
[Raspbian](https://www.raspberrypi.org/downloads/raspbian/) is a Debian-based computer operating system for Raspberry Pi. There are several versions of [Raspbian] including Raspbian Stretch and Raspbian Jessie. Since 2015 it has been officially provided by the Raspberry Pi Foundation as the primary operating system for the family of Raspberry Pi single-board computers. Raspbian was created by Mike Thompson and Peter Green as an independent project.The initial build was completed in June 2012. The operating system is still under active development. Raspbian is highly optimized for the Raspberry Pi line's low-performance ARM CPUs.
![Raspbian OS Environment](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/Raspberry-pi-3-raspbian-100656556-orig.png)

### **1.1.1** [Python coding environment](https://www.raspberrypi.org/documentation/usage/python/)

We are going to use python 2.7 environment or [python 2](https://www.python.org/download/releases/2.7.2/) for our first communication tutorial and for the rest of the control scheme to control the Robotis mini's higher level control.

Please refer to this link to learn for Python coding and techniques. [Python Doc](https://docs.python.org/2/tutorial/).

We can find the python in the Raspbian OS as below mentioned image, you have to select the python 2 version for our tutorial as we have used the python 2 version coding.

![Python environment](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/hello_world_terminal.jpg)
(https://www.raspberrypi.org/documentation/usage/python/)

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/app-menu-python3.png)

(https://www.raspberrypi.org/documentation/usage/python/more.md)


# **2.** Open CM 9.04

Please refer to our another page to learn about the Open CM 9.04 in [this page 2.1.2 section](https://github.com/cetaroboticsgroup/humanoid_challenge/wiki/Tutorial-1-:-introduction)

To get the more information [Click here](http://support.robotis.com/en/product/controller/opencm9.04.htm)

![](https://user-images.githubusercontent.com/29968306/28810426-b73bae66-7657-11e7-9cfb-4beb99d817e4.PNG)

To program and use manually there is a Platform which is based on [Arduino Uno](https://www.arduino.cc/) is called Open CM IDE. We will be using this IDE to upload our Robotis Mini Custom program and to control the Open CM 9.04c. 
## **2.1** **Open CM IDE**
The OpenCM IDE is a cross-platform, open-source IDE designed for programming the open-source embedded controller, the OpenCM9.04. 
To get the more information [Click here](http://www.robotis.us/opencmide/)
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/ide-1.jpg)
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/ide-2.jpg)

There is more description on this page for anyone to know more on [OpenCM IDE section 2.2](https://github.com/cetaroboticsgroup/humanoid_challenge/wiki/Tutorial-1-:-introduction)


# **3.** OpenCM 9.04c and Raspberry pi 

## **3.1** Connection

We will use Micro USB cable to connect to OpenCM 9.04c from Raspberry Pi for communication

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/RPI%20and%20OpenCM_connection.jpg)
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/RPI%20and%20OpenCM_connection2.jpg)


## **3.2** Checking Serial Permission on Raspberry Pi Linux Environment

We will check in the terminal window if the USB is permitted in the Linux environment or not. we will perform the following steps to give the permission to correct port.

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/Finding%20Serial%20port.png)

Then we will find the port and check the what is the permission level

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/Serial%20port%20list.png)

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/Checking%20serial%20permission.png)

Then will write the following in the terminal window for giving permission to users

### `sudo usermod -a -G dialout <username>`

where "username" is your linux user name. You will need to log out and log in again for this change to take effect.

## **3.3** OpemCM Code for serial communication

This below code will generate  one Character "a" in the serial monitor when the board will receive the command "1" from the serial communication


***
`void setup(){`

`SerialUSB.begin();`

`}`

`byte temp = 0;`  

`void loop(){`
  
`if ( SerialUSB.available() ){`

`temp = SerialUSB.read();`

`char a = (char)temp;`

`//int b = a+1;`

`if(a == '1'){`

`SerialUSB.print((char)a);}`

`else if((char)a == 'a'){`

`SerialUSB.print((char)a);}`

`}`

`}`

[Code Link](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/OpenCM%20Serial%20Comm/serial1.ino)

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/OpenCM%20Communication%20Code.png)
***

## **3.4** Python code for OpenCM serial communication

This below python code will generate "1" in the serial communication and let the OpenCM board to print the character "a".

`#! /usr/bin/env python`

`import serial`

`connected = True`

`ser = serial.Serial("/dev/ttyACM0", 9600)`

`while not connected:`
    `serin = ser.read()`
   ` connected = True`

`ser.write("1")`

`ser.read()`

`ser.close()`

[code link](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/RPI%20Serial%20Python/Robotis_test1.py)

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/Python%20OpenCM%20communication%20code.png)

After writing python code and running this python program we will see that in the OpenCM IDE serial monitor we are receiving Character "a". 


This way we can write another program to control more high level OpenCM control.


