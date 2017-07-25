# Example 1
[Example 1](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Dxl_Position_Speed/Dxl_Position_Speed.ino)
### here is a video of the joint 3 moving
[video](https://www.youtube.com/watch?v=3ElsiTr6UkI)
This example shows how set the position of a Dynamixel (XL-320) with ID 1. The position is set to 0 encoder ticks, sleeps for one second, then is set to 300 encoder ticks, then sleeps for one second, the repeats. 

# Example 2
[Example 2](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/SINGLE_JOINT_MOVEMENT.ino )
In the first example, we use delay(1000) to give motor enough time to run command and use number(0-1023) to control the motor angel.
Using number isn't intuitive. We need calculate delay time for every motion 
Therefore I create two function d(degree conversion) and SJC(Single Joint Control) to replace them.
## Degree conversion angle to number(0-1023)
![](http://support.robotis.com/en/images/product/actuator/dynamixel/dx_series/dx_series_goal.png)
Above figure is xl-320 motor 

If a value is in the rage of 0~1023, it means that the motor rotates to the CCW direction.
If a value is in the rage of 1024~2047, it means that the motor rotates to the CW direction.

Joint Mode
The unit is about 0.111rpm.
For example, if it is set to 300, it means that the motor is moving to the CCW direction at a rate of about 33.3rpm.