# OpenCV basic and Robotis Mini Implementation
   _Author: [Mohammad Manzur Murshid](https://github.com/shazib2t), University of Hartford, 2017-2018._

# **1.** **OpenCV**

[OpenCV](https://opencv.org/about.html) (Open Source Computer Vision Library) is an open source computer vision and machine learning software library. OpenCV was built to provide a common infrastructure for computer vision applications and to accelerate the use of machine perception in the commercial products. Being a BSD-licensed product, OpenCV makes it easy for businesses to utilize and modify the code.

The library has more than 2500 optimized algorithms, which includes a comprehensive set of both classic and state-of-the-art computer vision and machine learning algorithms. These algorithms can be used to detect and recognize faces, identify objects, classify human actions in videos, track camera movements, track moving objects, extract 3D models of objects, produce 3D point clouds from stereo cameras, stitch images together to produce a high resolution image of an entire scene, find similar images from an image database, remove red eyes from images taken using flash, follow eye movements, recognize scenery and establish markers to overlay it with augmented reality, etc. OpenCV has more than 47 thousand people of user community and estimated number of downloads exceeding 14 million. The library is used extensively in companies, research groups and by governmental bodies.

Along with well-established companies like Google, Yahoo, Microsoft, Intel, IBM, Sony, Honda, Toyota that employ the library, there are many startups such as Applied Minds, VideoSurf, and Zeitera, that make extensive use of OpenCV. OpenCV’s deployed uses span the range from stitching streetview images together, detecting intrusions in surveillance video in Israel, monitoring mine equipment in China, helping robots navigate and pick up objects at Willow Garage, detection of swimming pool drowning accidents in Europe, running interactive art in Spain and New York, checking runways for debris in Turkey, inspecting labels on products in factories around the world on to rapid face detection in Japan.

It has C++, Python, Java and MATLAB interfaces and supports Windows, Linux, Android and Mac OS. OpenCV leans mostly towards real-time vision applications and takes advantage of MMX and SSE instructions when available. A full-featured CUDA and OpenCL interfaces are being actively developed right now. There are over 500 algorithms and about 10 times as many functions that compose or support those algorithms. OpenCV is written natively in C++ and has a templated interface that works seamlessly with STL containers.
![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/1200px-OpenCV_Logo_with_text_svg_version.svg.png)

## **1.1** **How to install OpenCV 3 on Raspberry Pi Raspbian OS** 

Installing OpenCV library for python is little bit tricky than installing any other software. In order to get the full functionality and working OpenCV one must follow the steps for installation provided In this link below.
[How to install OpenCV 3 on Raspberry Pi Raspbian OS](https://www.pyimagesearch.com/2015/10/26/how-to-install-opencv-3-on-raspbian-jessie/)

** _Please note that you must install Python-2.7 environment in order to follow our tutorial, as we will be using python 2.7 version for our robot control._

## **1.2** **Configuaring OpenCV environment and working on OpenCV**

After installing the OpenCV we have to configure the environment to be able to program and use the functionality. To do this we will do this following steps:

1. We have to open terminal in linux OS, use Control+T command from keyboard for shortcut

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/terminal.png)

2. We have to type this following command 

`sudo gedit .bashrc`

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/terminal_bash.png)
 
After entering your logging password the bashrc file will open, where we have to insert this lines

3. In order to work in OpenCV we have to work in virtual environments. we have to show the path for this in the bash file, other wise we have to call the ~source everytime we want to use the OpenCV library and again type this command to activate the virtual environment.We have to add this lines in the bashrc file. 

`# virtualenv and virtualenvwrapper`

`export WORKON_HOME=/home/manzur/.virtualenvs`

`source /usr/local/bin/virtualenvwrapper.sh`

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/bashrc.png)

Then we can work on the virtual environment we setup earlier during the OpenCV Installation.

4. Now we have open the terminal again  and we will type the "workon cv" and press enter.Then we will see as per below picture that we are in the OpenCV environment.

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/OpenCV_environment.png) 



# **2.** **OpenCV Code for Ball detection**

We can use the below code for detecting a red color ball

You can click on the [**code**](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/ball_tracking/ball_tracking.py) link to go the code section directly

`while True:
	# grab the current frame
	(grabbed, frame) = camera.read()

	# resize the frame, blur it, and convert it to the HSV
	# color space
	frame = imutils.resize(frame, width=600)
	# blurred = cv2.GaussianBlur(frame, (11, 11), 0)
	hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)

	# construct a mask for the color "red", then perform
	# a series of dilations and erosions to remove any small
	# blobs left in the mask
	mask = cv2.inRange(hsv, greenLower, greenUpper)
	mask = cv2.erode(mask, None, iterations=2)
	mask = cv2.dilate(mask, None, iterations=2)

	# find contours in the mask and initialize the current
	# (x, y) center of the ball
	cnts = cv2.findContours(mask.copy(), cv2.RETR_EXTERNAL,
		cv2.CHAIN_APPROX_SIMPLE)[-2]
	center = None`


# **3.** **Ball detection and Robotis Movement**

## **3.1** **Ball detection code**

After writing the program in the python you have to write the program in the OpenCM for controlling the Robotis Mini. Below is the code we wrote for the Robotis mini which is able to move its hand when it sees the Red Ball.

Click on this link [**code**](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/ball_tracking/Ceta_bal_tracking.ino) to find the code for this file program

`/* Serial device defines for dxl bus */`
`#define DXL_BUS_SERIAL1 1  //Dynamixel on Serial1(USART1)  <-OpenCM9.04`
`#define DXL_BUS_SERIAL2 2  //Dynamixel on Serial2(USART2)  <-LN101,BT210`
`#define DXL_BUS_SERIAL3 3  //Dynamixel on Serial3(USART3)  <-OpenCM 485EXP`
`/* Dynamixel ID defines */`
`#define ID_NUM 1`
`/* Control table defines */`
`#define GOAL_POSITION 30`

`Dynamixel Dxl(DXL_BUS_SERIAL1);`

`void setup(){`
`SerialUSB.begin();`

 `// Dynamixel 2.0 Baudrate -> 0: 9600, 1: 57600, 2: 115200, 3: 1Mbps `
  `Dxl.begin(3);`
  `Dxl.jointMode(ID_NUM); //jointMode() is to use position mode`
`}`

`byte temp = 0;  `

`void loop(){`
  
`if ( SerialUSB.available() ){`
`temp = SerialUSB.read();`
`char a = (char)temp;`
`//int b = a+1;`
`if(a == '1'){`
 `Dxl.writeWord(ID_NUM, GOAL_POSITION, 512); `
`SerialUSB.print((char)a);}`
`else if((char)a == '0'){`
`SerialUSB.print((char)a);`
`Dxl.writeWord(ID_NUM, GOAL_POSITION, 300);`
`}`
`else{`
`Dxl.writeWord(ID_NUM, GOAL_POSITION, 0);`
`delay(1000);}`

`}`

`}`

## **3.2** **Ball detection sample image**

The below picture is showing the robot is able to detect the red ball and make some movements

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/ball_detect.png)

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/ball_detection_3.png)

![](https://github.com/cetaroboticsgroup/humanoid_challenge/blob/master/Picture/ball_detection_2.png)

This way we can write more advanced program and AI to control the Robotis mini and make it do the task we need.