# 1.The structure of Robotis
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/structure.png)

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

WE use the array to input commands to motor. And every motion have the same running time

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

## 2.2 Angle Array
```
int GP[17];  //Goal Position Array
int T;      // Run Time
int ID;
GP[0]=0;
for (ID=1;ID<=16;ID++){
  GP[ID] = Dxl.readWord(ID,37);  //readcurrent postion to GP, Initialize GP
  }
  
//motion 2
  GP[1] = d(-60);
  GP[2] = d(-60);
  T = 1000;
  MJC(GP,T);

```





# 3.R+ Motion
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/R%2BMotion.png)

R+ Motion is a simulator of Robotis. It can help us to desgin motion.

[Download](http://en.robotis.com/BlueAD/board.php?bbs_id=downloads&mode=view&bbs_no=1152541&page=1&key=&keyword=&sort=&scate=SOFTWARE)


[Video Tutorial](https://www.youtube.com/watch?v=pwgN67ln464&list=PLEf1s0tzVSnQSIj5MP0Uuss86BdjnlGAY)
