Author:[Baogang Wu](https://github.com/Monsoon117), University of Hartford, 2017-2018.

---

Here we will show some of the examples to get you understand the interface and control structure of the OpenCM with (XL-320 ) Motor.For the beginning, we will show how to Program for one separate joint(Motor). 

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/structure.png)

We have two example in this tutorial. The first example (Example 1) use the official API DXL.setPostion. It can adjust the goal position and speed. The second one (Example 2) is created by Baogang Wu. We input time to control. 



***
# **Rotation Explanation**

As you can see the figure above 
Left_Hand_rule


![left_hand](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/Left-Hand-Rule.jpg)

You can see the rotation rule Left-hand rule
Three coordinate is shown indicating the figure with respective coordinates.

![left_hand rule](https://user-images.githubusercontent.com/29968306/29499296-0ea6945c-85dc-11e7-9a02-78f9934a68a5.png)


This figure has two different Direction of rotation in X,Y and Z different rotation.
Left side is positive Direction for the rotation while the right is negative. Following are some example to illustrate the working of this coordinates with the specified angles.  


***
# Example 1

This example shows how to set the position of a Dynamixel (XL-320) with ID 1. The position is set to 0 encoder ticks, sleeps for one second, then is set to 300 encoder ticks, then sleeps for one second, the repeats. 

[Example 1](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Dxl_Position_Speed/Dxl_Position_Speed.ino)
### here is a video of the joint 3 moving
[video](https://www.youtube.com/watch?v=3ElsiTr6UkI)


***

# Example 2

In the first example, we use delay(1000) to give motor enough time to run command and use number(0-1023) to control the motor angle.

Using number isn't intuitive. We need to calculate a delay time for every motion 
Therefore I create two function d(degree conversion) and SJC(Single-JointControl) to replace them.


[Example 2](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/singleJointControl/singleJointControl.ino)

[Video](https://www.youtube.com/edit?o=U&video_id=ObVyh-FxbZk)


## Degree conversion angle to number(0-1023)
![xl-320 motor ](http://support.robotis.com/en/images/product/actuator/dynamixel/dx_series/dx_series_goal.png)

We can see the motor move range is 0-300, the middle position is 150 degree. 
This isn't good for us to design the motion for the robot. Therefore, let's do some deformation.

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/engine-Postion.png)

Adjusting the middle to 0 degree. CCW is positive and CW is negative.So 150 degree is 1023,-150 is 0 and 0 degree is 512.
Using the number(0-1023) to control the motor isn't intuitive. For the convenience of design， we need an angle conversion.

```
//Angle conversion (degree to 0-1023)
int d (float input){
  int output;
  if (input < 0){
    output = (input+150)/300*1024;
  }
  else{
    output = input/300*1023+512;
  }
 return (output);
}
```

This function input is the degree, the output is the control number for the motor.

## Single Joint Control function
```
void SJC(int ID,int GP,int T)//ID num, Goal postion, Time(ms)
{
    int speed;
    int PP = Dxl.readWord(ID,37); // PP:Present Postion
    speed = ((GP-PP)*1000/T)/2.286; //unit is about 0.111rpm = 0.67deg/s=2.286 num 
      if(speed>1023){speed=1023;}
      if(speed<0){speed=-speed;}
    Dxl.writeWord(ID,32,speed) ; // wirte word to motor
    Dxl.writeWord(ID,30,GP) ;
    delay(1*T); 
```

This function is to control single motor. 
“setpostion” command, we can write speed and goal position to the motor.
This function can calculate the speed depend on the distance (goal position to present position) and the time to calculate a suitable speed. The function also can delay the suitable time, so we don't need to add a delay command after every motion.
After checking the manual, we can find every motor speed unit is about 0.111rpm = 0.67deg/s= 2.286 per second.
```
    SerialUSB.print("Present Speed");
    SerialUSB.println(speed);
    SerialUSB.println(PP);
}
```

"SerialUSB.print" is to monitor the function working state.

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/monitor.png)

we can use this button in the IDE Upper right corner to watch it.

***

#  Write_World 
Let’s us describe the **Dxl.writeWorld** function 

Format of Function

** DXl.write world**
**(ID_NUM, Register_Address, Required_value_to_added )**

**ID_NUM**  -  Number of The motor you want to have access 

**Register address** - This will be the address of the Reg where you want to feed the value. For the Different functions, specified registered is defined to have access to.

**Required Value to added** - This will be the Specified value according to the control table, which function is to performed. Predefined value is given to all registered to function accordingly.


Let me explained you with One Example

 Suppose we have to move motor’s Position to  180 degrees with speed 57RPM.

Moving Speed( Address 32(0x20) ) = 512(0x200)

Goal Position( Address 30(0x1E) ) = 512 (0x200).

 We will access data by units of words as shown below. 

Dxl.writeWord(1, 32, 512);  // Configure the speed as 57 RPM 

Dxl.writeWord(1, 30, 512);   // Move to location 180 degrees

Here 1 will be the ID_NUM of the Motor.
Second space we have 32 and 30. This both are the Registered address of **GOAL VELOCITY** and **GOAL POSITION** function respectively.You can the Registered address of Both the function from the control Table.


if( Dxl.getResult() == COMM_RXSUCCESS ){ // Check if the communication was successful..}

To move the Dynamixel to the desired location we need to input the desired location to the address that corresponds to the Goal Position. It is composed of 2 bytes (a low-order byte and a high-order byte) as shown below, and instead of accesses them individually we recommend recording 2 bytes (1 word) to the low-order byte 30(0x1E) using writeWord().

```
Dxl.writeWord(ID,30,GP) ;
```

![motor_2](https://user-images.githubusercontent.com/29968306/29498998-5b6a7828-85d5-11e7-9930-a17ec46c1e05.PNG)


 | Address | Size(byet) |       Name    |   Description   | Access | Inital Value | Min | Max |
 | ------- | ---------- | ------------- | --------------- | ------ | ------------ | --- | --- |
 | 30      | 2          | Goal Position | Goal Position   | RW     |   -          | 0   | 1023|



We can check this address in Tutorial 1(2.2.1 Motor).
The same as wirteword speed.

**Illustration 1** 

[Video of different speed](https://www.youtube.com/watch?v=vQpBvA7Atk8)

The video show -90 to 90 degree in two speed.

```
SJC(5,-90,500);
SJC(5,90,500);
SJC(5,-90,2000);
SJC(5,90,2000);
```

**Illustration 2**

This video shows the movements of the Robot arms with specific 30 degree. Using left-hand rule, Left arm motor will move in Negative 30 while for right arm it will be reverse

[Robotis-mini arm movement](https://www.youtube.com/watch?v=VitRGIagUf4&feature=youtu.be)


***
This 'Tutorials 2' s dealing with SJC (single joint control).SJC function can able to access the joint one at a time in that function for its speed and Goal position. In 'Tutorials 3' we will be using the MJC (Multi joints control), we will be able to access the multiple joints all at the same time. This will saves us lots of time and make it more user-friendly.


