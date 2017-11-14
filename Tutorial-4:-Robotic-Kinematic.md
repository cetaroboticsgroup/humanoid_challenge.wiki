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

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/6963d0c47a3a894ff0719c8df348d188b996074e)

where R is the 3×3 submatrix describing rotation and T is the 3×1 submatrix describing translation.

----

Robotis mini leg D-H Parament Table

|joint|a|Alpha|d|Theat|
|:--|:--|:--|:--|:--|
|1|6|90|18|t1|
|2|45|0|0|t2|
|3|42|0|0|t3|
|4|0|-90|0|t4|
|5|30|0|-18|t5|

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

---

We set the ID7 to the base. We need rotate leg Coordinate 90 degrees around the y axis.

Rotate Matrix:

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/a6821937d5031de282a190f75312353c970aa2df)

R_y(pi/2)  = 

[   0 0 -1;
    0 1 0;
    1 0 0]

### Rotation submatrix 

R =
 
[                                                    -cos(t5)*(cos(t4)*(cos(t2)*sin(t3) + cos(t3)*sin(t2)) + sin(t4)*(cos(t2)*cos(t3) - sin(t2)*sin(t3))),                                                   sin(t5)*(cos(t4)*(cos(t2)*sin(t3) + cos(t3)*sin(t2)) + sin(t4)*(cos(t2)*cos(t3) - sin(t2)*sin(t3))),                                 sin(t4)*(cos(t2)*sin(t3) + cos(t3)*sin(t2)) - cos(t4)*(cos(t2)*cos(t3) - sin(t2)*sin(t3))]
[   cos(t1)*sin(t5) - cos(t5)*(cos(t4)*(sin(t1)*sin(t2)*sin(t3) - cos(t2)*cos(t3)*sin(t1)) + sin(t4)*(cos(t2)*sin(t1)*sin(t3) + cos(t3)*sin(t1)*sin(t2))), cos(t1)*cos(t5) + sin(t5)*(cos(t4)*(sin(t1)*sin(t2)*sin(t3) - cos(t2)*cos(t3)*sin(t1)) + sin(t4)*(cos(t2)*sin(t1)*sin(t3) + cos(t3)*sin(t1)*sin(t2))), sin(t4)*(sin(t1)*sin(t2)*sin(t3) - cos(t2)*cos(t3)*sin(t1)) - cos(t4)*(cos(t2)*sin(t1)*sin(t3) + cos(t3)*sin(t1)*sin(t2))]
[ - sin(t1)*sin(t5) - cos(t5)*(cos(t4)*(cos(t1)*sin(t2)*sin(t3) - cos(t1)*cos(t2)*cos(t3)) + sin(t4)*(cos(t1)*cos(t2)*sin(t3) + cos(t1)*cos(t3)*sin(t2))), sin(t5)*(cos(t4)*(cos(t1)*sin(t2)*sin(t3) - cos(t1)*cos(t2)*cos(t3)) + sin(t4)*(cos(t1)*cos(t2)*sin(t3) + cos(t1)*cos(t3)*sin(t2))) - cos(t5)*sin(t1), sin(t4)*(cos(t1)*sin(t2)*sin(t3) - cos(t1)*cos(t2)*cos(t3)) - cos(t4)*(cos(t1)*cos(t2)*sin(t3) + cos(t1)*cos(t3)*sin(t2))]

### Translation submatrix 

T =
 
[- 4.6*sin(t2) - 4.25*cos(t2)*sin(t3) - 4.25*cos(t3)*sin(t2) - 3*cos(t5)*(cos(t4)*(cos(t2)*sin(t3) + cos(t3)*sin(t2)) + sin(t4)*(cos(t2)*cos(t3) - sin(t2)*sin(t3))) - 1.8
 0.6*sin(t1) - 1.8*cos(t1) + 4.6*cos(t2)*sin(t1) + 3*cos(t1)*sin(t5) - 3*cos(t5)*(cos(t4)*(sin(t1)*sin(t2)*sin(t3) - cos(t2)*cos(t3)*sin(t1)) + sin(t4)*(cos(t2)*sin(t1)*sin(t3) + cos(t3)*sin(t1)*sin(t2))) - 4.25*sin(t1)*sin(t2)*sin(t3) + 4.25*cos(t2)*cos(t3)*sin(t1)
 0.6*cos(t1) + 1.8*sin(t1) + 4.6*cos(t1)*cos(t2) - 3*sin(t1)*sin(t5) - 3*cos(t5)*(cos(t4)*(cos(t1)*sin(t2)*sin(t3) - cos(t1)*cos(t2)*cos(t3)) + sin(t4)*(cos(t1)*cos(t2)*sin(t3) + cos(t1)*cos(t3)*sin(t2))) - 4.25*cos(t1)*sin(t2)*sin(t3) + 4.25*cos(t1)*cos(t2)*cos(t3)]



## 2.3 Simulation and Demo

[Video FK Demo](https://www.youtube.com/watch?v=AZryBaJJi-k)

In this demo, I test the joint theart number[pi/3 pi/3 -pi/3 pi/4 pi/10](60 60 -60 45 18).
We can find the actual results are the same as the calculated results. It works!

The simulation figure in Matlab is plotted from Robotic toolbox. This toolbox is very useful to do robotic research.


# 3. Robotis Mini Leg Inverse Kinematics

Using right leg as the example: givenT , calculate t1,t2,t3,t4,t5
The chosen solution is partially geometric and partially algebraic. 

1) Writers give the following symbols represent T

T = [R11 R12 R13 Px;

     R21 R22 R23 Py;

     R31 R32 R33 Pz;

     0   0   0   1 ;]

2. cuculate the t3
 

