Author:[Baogang Wu](https://github.com/Monsoon117), University of Hartford, 2017-2018.

---

# 1.The structure of Robotis
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/structure.png)

video about postive


The posture of above picture is when all motor position equals 0 degree(512). Let's run the following code. If the posture is different, your robot have assembly error( the motor angle is wrong). Please fix it first.

```
Dynamixel Dxl(1);

void setup() {
  Dxl.begin(3);
}

void loop() {
  int ID;
  for (ID=1;ID<=16;ID++){
    Dxl.writeWord(ID,30,512);
  }
}

```

# 2.Multiparty Joint Control
[Example](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/multiJointControl/multiJointControl.ino)

The example use the array to input commands to motor. And every motion have the same running time

## 2.1 MJC function


```
void MJC(int GP[17],int T){
  int CP[17];
  int ID;
  CP[0]=0;
  
  for ( ID=1; ID <= 16;ID ++){
    CP[ID] = Dxl.readWord(ID,37);   //readcurrent postion to CP
  }

  for (ID=1;ID<=16;ID++){
    int D;
    D = GP[ID] - CP[ID];
    if (abs(D)>10){
      SJC(ID,GP[ID],T);
      }
  }
  
  delay(1.1*T); 
}
```

CW/CCW Angle Limit

The angle limit allows the motion to be restrained.

The range and the unit of the value is the same as Goal Position(Address 30, 31).

    CW Angle Limit: the minimum value of Goal Position(Address 30, 31)
    CCW Angle Limit: the maximum value of Goal Position(Address 30, 31)

The following two modes can be set pursuant to the value of CW and CCW.

| Operation Type| CW / CCW|
| ------| ------ | 
| Wheel Mode | Wheel Mode both are 0|
| Joint Mode| neither at 0|

The wheel mode can be used to wheel-type operation robots since motors of the robots spin infinitely.

The joint mode can be used to multi-joints robot since the robots can be controlled with specific angles.


## 2.2 Angle Array
```
int GP[17];  //Goal Position Array
int T;      // Run Time
int ID;
GP[0]=0;
for (ID=1;ID<=16;ID++){
  GP[ID] = Dxl.readWord(ID,37);  //read current postion to GP, Initialize GP
  }
  
//motion 2
  GP[1] = d(-60);
  GP[2] = d(-60);
  T = 1000;
  MJC(GP,T);  // call MJC

```
In the example, it use changing individual element of array to control joint.
We also can built a new array to create a new frame.
Ex:
```
  float GP7[17] = {0,-14.65,-29.3,-73.24,73.24,0,0,0,0,-32.23,20.51,29.3,-29.3,10.25,-21.97,0,0};
  T = 140;
  MJC(GP7,T);
```

## 2.3 Sync Write

In the example, we use SJC to write data to each motor. There's a asynchronous write. That means there will be some delay to each motor. That's terrible. We can use syncWrite Function to fix it.

[Asynchronous Write Error Video](https://youtu.be/-Un-UIr5TAk)

There is the Example. Syncwrite function will be our main control method in the next tutorial.

[Sync Write Example](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/multiJointControl_syncWrite/multiJointControl_syncWrite.ino)



# 3.R+ Motion
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/R%2BMotion.png)

R+ Motion is a simulator of Robotis. It can help us to desgin motion.

[Download](http://en.robotis.com/BlueAD/board.php?bbs_id=downloads&mode=view&bbs_no=1152541&page=1&key=&keyword=&sort=&scate=SOFTWARE)


[Video Tutorial](https://www.youtube.com/watch?v=pwgN67ln464&list=PLEf1s0tzVSnQSIj5MP0Uuss86BdjnlGAY)
