# ROBOTIS MINI
**ROBOTIS MINI** is a programmable humanoid robot. It can controlled using a mobile phone using R+ TASK and R+ MOTION software. the robot is integrated with an open-source embedded board (openCM9.04), which compliments development and research in humanoid platform. the openCM can be programmed using an open source software (ROBOTIS openCM software). the main focus of this page will be on initializing openCM and developing programs on openCM software.

# 1. Assembly the list of parts in the ROBOTIS MINI kit
![](http://support.robotis.com/en/images/product/darwinmini/darwin_mini_7.jpg) 

# 2. Downloading and Using openCM IDE software
## 2.1 Download the openCM
   [Download](http://support.robotis.com/en/software/robotis_opencm/robotis_opencm.htm)
* please click on the download button on this page linked above, it will redirect you to an other page which consists of different download links for different operating systems. download the file which runs in your operating system.

## 2.2 Using the OpenCM
* After installing, we get starting to learn how to use the OpenCM IDE

### 2.2.1.Getting started
[Run the Programe](http://support.robotis.com/en/software/robotis_opencm/getting_started/opencm_ide.htm.htm) 

 I recommend run the example to learn. But be careful **Change Motor ID Example**. You should run this example on one motor, otherwise it will change all your 16 motor in one ID. It will cost you 3 hours to fix it.
 
### 2.2.2 Trouble Shooting
If you get the message "Board is not responding" when trying to "download" do the following, you can try Recovery Mode.

[Recovery Mode](http://support.robotis.com/en/software/robotis_opencm/getting_started/recovery_mode.htm) 

### 2.2.3.API introduce.

[API Reference](http://support.robotis.com/en/software/dynamixel_sdk/api_reference.htm)


## 2.3 R+ Manager 2.0

R+ Manager can help your to know the motor's state and recovery the openCM board. This is a very good tools to hlep you learn and develop .

[Download](http://en.robotis.com/BlueAD/board.php?bbs_id=downloads&mode=view&bbs_no=1152549&page=1&key=&keyword=&sort=&scate=SOFTWARE)

After installing, connect the board and motor, then run the example"DXL-Tosser" in "06. Dynamixel" in openCM IDE. If you dont run this example, the software cant find the motor.
Then run the R+ Manager 2.0.
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/RM-1.png)
Click the Robotis Mini
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/RM-2.png)
Click the Update & Test. Then keep click the Next
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/RM-3.png)
Nice Software find the motor
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/RM-4.png)
Now we check all the states of motor, we also can adjust the value to control the motor.




