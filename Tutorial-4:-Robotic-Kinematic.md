Author:[Baogang Wu](https://github.com/Monsoon117), University of Hartford, 2017-2018.

---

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

## 1.2 Joint limit Table

Before we do kinematics, we should know the limits of each joints.

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/Joint-limit-table.png)

Inverse means the joint move direction is inverse to coordinate rotate. We can add a if statement to fix it.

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

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/6963d0c47a3a894ff0719c8df348d188b996074e)

where R is the 3×3 submatrix describing rotation and T is the 3×1 submatrix describing translation.

----

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/Cartesian-frame-leg.png)

Robotis mini leg D-H Parament Table

|joint|a|Alpha|d|Theat|
|:--|:--|:--|:--|:--|
|1|6|90|18|t1|
|2|45|0|0|t2|
|3|42|0|0|t3|
|4|0|-90|0|t4|
|5|25|0|-18|t5|

In this tutorial,for easy caculate,we suppose leg is on the one line. So d = 0.
modified  D-H Parament Table

|joint|a|Alpha|d|Theat|
|:--|:--|:--|:--|:--|
|1|6|90|0|t1|
|2|45|0|0|t2|
|3|42|0|0|t3|
|4|0|-90|0|t4|
|5|25|0|0|t5|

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




### Solution
![](https://wikimedia.org/api/rest_v1/media/math/render/svg/d2b6bdf3074d61dcd61ae2d946bef0aaf151841a)

M = T1 * T2 * T3 * T4 * T5

Where the upper left 3 × 3 submatrix of  M represents the relative orientation of the two bodies, and the upper right 3 × 1 represents their relative position or more specifically the body position in frame n-1 represented with element of frame n.

-----

###Solution：

RXX = cos(t4) * (cos(t3)*(cos(t0)*cos(t2) - sin(t0)*sin(t1)*sin(t2)) - sin(t3)*(cos(t0)*sin(t2) + cos(t2)*sin(t0)*sin(t1))) - sin(t4)*(cos(t3)*(cos(t0)*sin(t2) + cos(t2)*sin(t0)*sin(t1)) + sin(t3)*(cos(t0)*cos(t2) - sin(t0)*sin(t1)*sin(t2)))

RYX = cos(t4) * (cos(t3)*(cos(t2)*sin(t0) + cos(t0)*sin(t1)*sin(t2)) - sin(t3)*(sin(t0)*sin(t2) - cos(t0)*cos(t2)*sin(t1))) - sin(t4)*(cos(t3)*(sin(t0)*sin(t2) - cos(t0)*cos(t2)*sin(t1)) + sin(t3)*(cos(t2)*sin(t0) + cos(t0)*sin(t1)*sin(t2))), 

RZX = sin(t4) * (cos(t1)*sin(t2)*sin(t3) - cos(t1)*cos(t2)*cos(t3)) - cos(t4)*(cos(t1)*cos(t2)*sin(t3) + cos(t1)*cos(t3)*sin(t2)),                                                                                                                         

RXY = sin(t5) * (cos(t4)*(cos(t3)*(cos(t0)*sin(t2) + cos(t2)*sin(t0)*sin(t1)) + sin(t3)*(cos(t0)*cos(t2) - sin(t0)*sin(t1)*sin(t2))) + sin(t4)*(cos(t3)*(cos(t0)*cos(t2) - sin(t0)*sin(t1)*sin(t2)) - sin(t3)*(cos(t0)*sin(t2) + cos(t2)*sin(t0)*sin(t1)))) - cos(t1)*cos(t5)*sin(t0)

RYY = sin(t5) * (cos(t4)*(cos(t3)*(sin(t0)*sin(t2) - cos(t0)*cos(t2)*sin(t1)) + sin(t3)*(cos(t2)*sin(t0) + cos(t0)*sin(t1)*sin(t2))) + sin(t4)*(cos(t3)*(cos(t2)*sin(t0) + cos(t0)*sin(t1)*sin(t2)) - sin(t3)*(sin(t0)*sin(t2) - cos(t0)*cos(t2)*sin(t1)))) + cos(t0)*cos(t1)*cos(t5)

RZY =  cos(t5) * sin(t1) - sin(t5)*(cos(t4)*(cos(t1)*sin(t2)*sin(t3) - cos(t1)*cos(t2)*cos(t3)) + sin(t4)*(cos(t1)*cos(t2)*sin(t3) + cos(t1)*cos(t3)*sin(t2)))

RXZ = cos(t5) * (cos(t4)*(cos(t3)*(cos(t0)*sin(t2) + cos(t2)*sin(t0)*sin(t1)) + sin(t3)*(cos(t0)*cos(t2) - sin(t0)*sin(t1)*sin(t2))) + sin(t4)*(cos(t3)*(cos(t0)*cos(t2) - sin(t0)*sin(t1)*sin(t2)) - sin(t3)*(cos(t0)*sin(t2) + cos(t2)*sin(t0)*sin(t1)))) + cos(t1)*sin(t0)*sin(t5)

RYZ = cos(t5) * (cos(t4)*(cos(t3)*(sin(t0)*sin(t2) - cos(t0)*cos(t2)*sin(t1)) + sin(t3)*(cos(t2)*sin(t0) + cos(t0)*sin(t1)*sin(t2))) + sin(t4)*(cos(t3)*(cos(t2)*sin(t0) + cos(t0)*sin(t1)*sin(t2)) - sin(t3)*(sin(t0)*sin(t2) - cos(t0)*cos(t2)*sin(t1)))) - cos(t0)*cos(t1)*sin(t5)

RZZ = - sin(t1) * sin(t5) - cos(t5)*(cos(t4)*(cos(t1)*sin(t2)*sin(t3) - cos(t1)*cos(t2)*cos(t3)) + sin(t4)*(cos(t1)*cos(t2)*sin(t3) + cos(t1)*cos(t3)*sin(t2))),                                                                                      

TX =    - 45 * cos(t0)*sin(t2) - 42*cos(t3)*(cos(t0)*sin(t2) + cos(t2)*sin(t0)*sin(t1)) - 42*sin(t3)*(cos(t0)*cos(t2) - sin(t0)*sin(t1)*sin(t2)) - 45*cos(t2)*sin(t0)*sin(t1)]

TY = 45 * cos(t0)*cos(t2)*sin(t1) - 42*cos(t3)*(sin(t0)*sin(t2) - cos(t0)*cos(t2)*sin(t1)) - 42*sin(t3)*(cos(t2)*sin(t0) + cos(t0)*sin(t1)*sin(t2)) - 45*sin(t0)*sin(t2) - 15

TZ = 42 * cos(t1)*sin(t2)*sin(t3) - 45*cos(t1)*cos(t2) - 42*cos(t1)*cos(t2)*cos(t3) - 90


## 2.3 Simulation and Demo

[Video FK Demo](https://www.youtube.com/watch?v=AZryBaJJi-k)

In this demo, I test the joint theart number[pi/3 pi/3 -pi/3 pi/4 pi/10]（60 60 -60 45 18).
We can find the actual results are the same as the calculated results. It works!

The simulation figure in Matlab is plotted from Robotic toolbox. This toolbox is very useful to do robotic research.


# 3. Robotis Mini Leg Inverse Kinematics

Inverse kinematics is used to obtain the values of varies joint angles with given orientation ( R ) and position ( p ) of the end effector with respect to world frame. For a 5 DOF leg structure Robotis Mini, theoretically there are at most 8 different ways to reach a certain goal.  I will use geometric struture for t3,t4,t5,and and numerical analysis on homogeneous transformation matrix for t1,t2.

This cacualation is based on a 6 DOF leg. So we have a assumed t0 (HiP yaw).We assume it as zero. It don't effect the final result.

Using leftleg as the example, with the given COM posture ( p0, R ) and ankle 0posture ( p6, R ), each angle of joint can be generated step by step. 

t1,t2,t3,t4,t5are the rotating angles of each joint. The value of A = 0 is the distance from COM to hip in X axis, B = -90 in Z axis, D = -15 in Y axis . L1=45 is length of thigh，L2=42 is length of calf. 

We setting p0 is to [0,0,0],R0 = [1 0 0;0 1 0;0 0 1]. 

### 1. Hip position p1 in world frame.

p1 =  p0 + R0*[A,D,B]';

### 2. Hip position r in ankle frame.

r = R6' * (p1-p6);
rx = r(1); ry=r(2);rz=r(3);

### 3. The distance C between ankle and hip can be generated with r 

C = rx^2+ry^2+rz^2;

### 4. Law of cosine can be applied to find out the angle of knee (t3)

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/IK-Ankle%26knee.png)

t3 = -acos((45^2+42^2-C)/(2*45 * 42))+pi;


### 5.Alpha is the angle between L2and r . Using law of sine, Alpha is easy to be find out.

alpha = asin((45 * sin(pi-t3))/sqrt(C));

### 6. The roll angle t5 and pitch angle t5 can be generated with vector r .

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/IK-Front%20view.png)

t5 = atan2(ry,rz);
t4 = -atan2(rx,sqrt(ry^2+rz^2))-alpha;

### 7. 2 angles in hip are left to be found. There is the relationship of orientation of each link 

RA = R0* R6*Rx5'*Ry34';

R11 = RA(1,1);R12 = RA(1,2);R13 = RA(1,3);

R21 = RA(2,1);R22 = RA(2,2);R23 = RA(2,3);

R31 = RA(3,1);R32 = RA(3,2);R33 = RA(3,3);

t1 = atan2(R32,-R12* sin(t0)+R22*cos(t0));

t0 =atan2(-R12,R22);
t2 = atan2(-R31,R33);

## 3.2 IK Demo

[OpenCM - IK Example](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Kinematics/FK/FK.ino)