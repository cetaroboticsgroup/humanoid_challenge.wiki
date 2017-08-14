# 1.The structure of Robotis
![](http://support.robotis.com/en/images/product/darwinmini/darwin_mini_8.jpg)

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






# 3.R+ Motion