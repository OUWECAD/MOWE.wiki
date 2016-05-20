##Table of Contents
**[Project Description](#project-description)**  
**[Results](#results)**    

***

## Project Description

The 37-module flat hexagonal all-receiver array introduced [earlier](https://github.com/OUWECAD/MOWE/wiki/Project:-37-module-Flat-Hexagonal-Detector-Array) is integrated here with a 2-axis gimbal and a gimbal controller in an all-RX communication terminal. The gimbal acts as an active steering device or a displacement/mechanical disturbance emulator. We designed and 3D-printed special fixtures to fix the array to the gimbal and anchor both of them on an optical table. The two angle-based servo motors are controlled by a separate MOWE module that receives its commands from the array master module. The array constantly scans the FoV and reports back to a PC where the data can be viewed using the Matlab script `TerminalRX.m`. Modules' indicator LEDs are lit when the measured intensity exceeds a certain threshold. Such a terminal is useful for beam detection, tracking and visualization. Note that the Matlab script has about 1 sec delay in processing and visualizing data. The array itself, however, works real time with scan rates up to 800Hz or higher.

The array firmware is hosted in the folder `Firmware_RX` and the gimbal controller firmware is hosted in the folder `Firmware_Gimbal`. Below are some pictures for the terminal setup. The gimbal used in this project is available on [Amazon](http://www.amazon.com/Mallofusa-Mg995-Servos-Sensor-Arduino/dp/B00JXO9DBG?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o04_s00) for $23.99.

![20_sph6](https://github.com/OUWECAD/MOWE/blob/master/Projects/TR%20Terminal%2BGimbal%2BIMU/Pictures/1.jpg)
![20_sph7](https://github.com/OUWECAD/MOWE/blob/master/Projects/TR%20Terminal%2BGimbal%2BIMU/Pictures/2.jpg)
![20_sph1](https://github.com/OUWECAD/MOWE/blob/master/Projects/TR%20Terminal%2BGimbal%2BIMU/Pictures/3.jpg)
![20_sph1](https://github.com/OUWECAD/MOWE/blob/master/Projects/TR%20Terminal%2BGimbal%2BIMU/Pictures/4.jpg)

***

## Results
The following video recordings represent various experiments using the TR terminal with the all-RX terminal shown [here](https://github.com/OUWECAD/MOWE/wiki/Project:-All-RX-hexagonal-flat-terminal-with-gimbal-control). Click on each picture to open the video in YouTube.

* [Passive Optical Beam Steering and Control](https://youtu.be/61eFGkupp9E): In this experiment the TR terminal steers it's beam by switching one or multiple of it's transmitter on and off and various patterns. The switching is all optical/electrical thus it's a passive switching and can be performed at very high rates. The beam can be monitored on the all-RX terminal and on the PC using the all-RX terminal Matlab script. When multiple transmitters are switched on at the same time the received power will go as expected. Both terminals here are hold in a fixed position.

[![beamtrack](https://github.com/OUWECAD/MOWE/blob/master/Projects/TR%20Terminal%2BGimbal%2BIMU/Pictures/5.jpg)](https://youtu.be/61eFGkupp9E)

* [Closed-loop Passive Optical Switching & Beam Steering](https://youtu.be/1ugaffMGHa0): Here, a simple closed loop system is implemented. The TR terminal is moved randomly to emulate random disturbance. IMU measurements of the TR terminal attitude are utilized to steer the optical beam toward the center of the all-RX array whenever possible.

[![smallfootprint](https://github.com/OUWECAD/MOWE/blob/master/Projects/TR%20Terminal%2BGimbal%2BIMU/Pictures/6.jpg)](https://youtu.be/1ugaffMGHa0)
