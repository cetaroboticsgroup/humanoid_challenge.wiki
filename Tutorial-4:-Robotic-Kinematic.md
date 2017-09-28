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
|1|0.6|90|1.8|theat7|
|2|4.6|0|0|theat9|
|3|4.25|0|0|theat11|
|4|0|-90|1.8|theat13|
|5|3|0|0|theat15|


## 2.3 Simulation and Demo



# 3. Robotis Mini Leg Inverse Kinematics