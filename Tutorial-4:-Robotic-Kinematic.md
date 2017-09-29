# 1. Introduction of Kinematics
## 1.1 two kinematics topics
* **Forward Kinematics (angles to position)**

What you are given:  	The length of each link The angle of each joint
 
What you can find:  	The position of any point(i.e. it’s  (x, y, z) coordinates

* **Inverse Kinematics (position to angles)**

What you are given:	The length of each link.The position of some point on the robot

What you can find:	The angles of each joint needed to obtain that position

********

What we want is IK(Inverse kinematics).  To get Inverse Kinematics, we should do Forward Kinematics analysis first. In this tutorial we analysis robotis mini right leg as example. The motor7 waist is base, the foot is end-effector.

# 2. Robotis Mini Leg Forward Kinematics

## 2.1 Denavit-Hartenberg Representation
Simple way of forming Ai(qi): In DH convention, each homogenous transformation matrix Ai is represented as a product of Four basic transformation.


## 2.2 D-H Parament
* **Link length ai** is distance from the  intersection ofzi-1 and the xi axis to origin of frame i measured along xi.
* **Link twist αi** is angle between zi-1 and zi  measured in plane normal to xi (right-hand rule).
* **Link offset di** is distance from origin of frame i-1 to the intersection xi with zi-1, measured along zi-1.
* **Joint angle qi** is angle from xi-1 to xi measured in plane normal to zi-1 (right-hand rule) -> Joint Variable in Revolute Joint.

There is a very good video to help you understand D-H Parament
[Video](https://www.youtube.com/watch?v=rA9tm0gTln8&index=1&t=8s&list=PLaJ-f0U68DTU3nHxh7nufkNNrfL9JAjsu)

In DH convention, each homogenous transformation matrix Ai is represented as a product of Four basic transformation 

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/c871f4e80e3c6be1cebb018cfb71de2f12e9e340)


Robotis mini leg D-H Parament Table

|joint|a|Alpha|d|Theat|
|:--|:--|:--|:--|:--|
|1|0.6|90|1.8|t1|
|2|4.6|0|0|t2|
|3|4.25|0|0|t3|
|4|0|-90|1.8|theat13|
|5|3|0|0|theat15|

T1 =

[ cos(t1), 0,  sin(t1), 0.6*cos(t1)]
[ sin(t1), 0, -cos(t1), 0.6*sin(t1)]
[       0, 1,        0,         1.8]
[       0, 0,        0,           1]

 
 
T2 =
 
[ cos(t2), -sin(t2), 0, 4.6*cos(t2)]
[ sin(t2),  cos(t2), 0, 4.6*sin(t2)]
[       0,        0, 1,           0]
[       0,        0, 0,           1]
 
 
T3 =
 
[ cos(t3), -sin(t3), 0, 4.25*cos(t3)]
[ sin(t3),  cos(t3), 0, 4.25*sin(t3)]
[       0,        0, 1,            0]
[       0,        0, 0,            1]
 
 
T4 =
 
[ cos(t4),  0, -sin(t4),   0]
[ sin(t4),  0,  cos(t4),   0]
[       0, -1,        0, 1.8]
[       0,  0,        0,   1]
 
 
T5 =
 
[ cos(t5), -sin(t5), 0, 3*cos(t5)]
[ sin(t5),  cos(t5), 0, 3*sin(t5)]
[       0,        0, 1,         0]
[       0,        0, 0,         1]



## 2.3 Simulation and Demo



# 3. Robotis Mini Leg Inverse Kinematics