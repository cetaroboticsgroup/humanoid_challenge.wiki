# How to connect to Raspberry pi and control using Real VNC
 _Author: [Mohammad Manzur Murshid](https://github.com/shazib2t), University of Hartford, 2017-2018._

# **1.** **Real VNC**

[VNC](https://www.realvnc.com/en/) Connect is screen sharing software that enables you to solve problems, help people and work remotely. Benefits.Control remote computers as though sitting in front of them, at any time, from any device. Features.

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/VNC/12.png)

## **1.1** **Real VNC Installation**

Go the [link](https://www.realvnc.com/en/connect/download/vnc/) mentioned website and download according to your Operating system. We are using the Linux Ubuntu 16.04 debian version x64

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/VNC/1.png)


### 1.1.1 **Installing VNC**
The click on the downloaded file and then click on the install button on the applicatin window. After installation we are done for now in the linux machine.

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/VNC/2.png)


***

## **2.** **Raspberry Pi configuration and Installation**

### **2.1** **Configure and Installation**

Open up a terminal window
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/VNC/3.png)

Then we have to type in `sudo apt-get update`
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/VNC/4.png)

Then we have to install using the following command `sudo apt-get install vino dconf-editor`

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/VNC/5.png)

Then we will open the dconfig and shown in the image below 
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/VNC/6.png)

We will go the window as in the image and check or un-check just as showed in the image below for default operation
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/VNC/7.png)

We will then search for the autostart folder, if its not there then we have to create a new auto start folder as mentioned below: `mkdir /home/pi/.config/autostart/`

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/VNC/8.png)

Then we will going to edit that desktop file for auto starting of the configuration everytime we open the raspberry pi: `nano /home/pi/.config/autostart/vino.desktop`

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/VNC/9.png)

We have to enter this lines in order for the VNC to start after booting up the Raspberry Pi.

`[Desktop Entry]`

`Encoding=UTF-8`

`Type=Application`

`Name=Vino`

`Comment=`

`Exec=/usr/lib/vino/vino-server`

`StartupNotify=false`

`Terminal=false`

`Hidden=false`


![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/VNC/10.png)

After completing this and saving the file we have to restart the Raspberry pi.


## **3.** **Running the VNC in linux machine**

### **3.1** **VNC in Ground Machine**

After the restart of Pi we can now start the VNC from the linux machine and enter the IP and mentioned below image. Then we just have to connect. 


![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/VNC/Remote_desktop_opening.png)

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/VNC/11.png)

Thats it, we are done. Now we can use the Raspberry Pi from the ground PC 
