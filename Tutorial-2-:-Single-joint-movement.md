# example 1
[Example 1](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/SINGLE_JOINT_MOVEMENT.ino )
### here is a video of the joint 3 moving
[video](https://www.youtube.com/watch?v=3ElsiTr6UkI)
This example shows how set the position of a Dynamixel (XL-320) with ID 1. The position is set to 0 encoder ticks, sleeps for one second, then is set to 300 encoder ticks, then sleeps for one second, the repeats. 

# example 2
[Example 2](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/SINGLE_JOINT_MOVEMENT.ino )
In the first example, we use delay(1000) to give motor enough time to run command and use number(0-1023) to control the motor angel.
Using number isn't intuitive. Using delay time every 
Therefore I create two function d(degree conversion) and SJC(Single Joint Control) to replace them.
![](http://support.robotis.com/en/images/product/actuator/dynamixel/dx_series/dx_series_goal.png)
Above figure is xl-320 motor 