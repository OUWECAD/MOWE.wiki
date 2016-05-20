##Table of Contents
**[Project Description](#project-description)**  
**[Connection](#connection)**  
**[Results](#results)**   
**[3D Printing](#3d-printing)**   

***

## Project Description

The 37-module flat hexagonal all-receiver array introduced [earlier](https://github.com/OUWECAD/MOWE/wiki/Project:-37-module-Flat-Hexagonal-Detector-Array) is integrated here with a 2-axis gimbal and a gimbal controller in an all-RX communication terminal. The gimbal acts as an active steering device or a displacement/mechanical disturbance emulator. We designed and 3D-printed special fixtures to fix the array to the gimbal and anchor both of them on an optical table. The two angle-based servo motors are controlled by a separate MOWE module that receives its commands from the array master module. The array constantly scans the FoV and reports back to a PC where the data can be viewed using the Matlab script `TerminalRX.m`. Modules' indicator LEDs are lit when the measured intensity exceeds a certain threshold. Such a terminal is useful for beam detection, tracking and visualization. Note that the Matlab script has about 1 sec delay in processing and visualizing data. The array itself, however, works real time with scan rates up to 800Hz or higher.

The array firmware is hosted in the folder `Firmware_RX` and the gimbal controller firmware is hosted in the folder `Firmware_Gimbal`. Below are some pictures for the terminal setup. The gimbal used in this project is available on [Amazon](http://www.amazon.com/Mallofusa-Mg995-Servos-Sensor-Arduino/dp/B00JXO9DBG?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o04_s00) for $23.99.

![20_sph6](https://github.com/OUWECAD/MOWE/blob/master/Projects/All%20RX%20Terminal%2BGimbal/Pictures/1.jpg)
![20_sph7](https://github.com/OUWECAD/MOWE/blob/master/Projects/All%20RX%20Terminal%2BGimbal/Pictures/2.jpg)
![20_sph1](https://github.com/OUWECAD/MOWE/blob/master/Projects/All%20RX%20Terminal%2BGimbal/Pictures/3.jpg)

***

## Connection

* Master module P1 >> PC (921600 baudrate)

* Master module P5 >> Servo controller module P1 (921600 baudrate)

* Servo controller module P3 TX >> Yaw servo motor (PWM)

* Servo controller module P4 >> Pitch servo motor (PWM)

***

## Results
The following video recordings represent various experiments using this terminal array. Click on each picture to open the video in YouTube.

* [Optical Beam Tracking](https://youtu.be/n7GeoK_Oi70): A feedback regulated system tries to center the beam on the array. The array detects a full or partial beam and calculates its center. Then, it orders the gimbal to move and match beam center with array center module.

[![beamtrack](https://github.com/OUWECAD/MOWE/blob/master/Projects/All%20RX%20Terminal%2BGimbal/Pictures/4.jpg)](https://youtu.be/n7GeoK_Oi70)

* [Beam Detection & Tracking - Small Footprint](https://youtu.be/eFXjBKkroPU): A test for an active beam where the footprint is small enough to cover only one module.

[![smallfootprint](https://github.com/OUWECAD/MOWE/blob/master/Projects/All%20RX%20Terminal%2BGimbal/Pictures/5.jpg)](https://youtu.be/eFXjBKkroPU)

* [Beam Detection & Tracking - Large Footprint](https://youtu.be/daF6FfTQ-pc): A test for an active beam where the footprint is large enough to cover multiple modules.

[![largefootprint](https://github.com/OUWECAD/MOWE/blob/master/Projects/All%20RX%20Terminal%2BGimbal/Pictures/6.jpg)](https://youtu.be/daF6FfTQ-pc)

***

## 3D Printing
The subfolder `Mechanical` contains Solidworks parts used in this project. Feel free to modify the designs or do your own! 

* `optical_table_holder_100m_quad.SLDPRT`: A four-legged (quad), 100-mm-height optical table holder. The holder is strengthened to bear the weight of the array and gimbal and the moments resulting from gimbal operation.

![mech1](https://github.com/OUWECAD/MOWE/blob/master/Projects/All%20RX%20Terminal%2BGimbal/Mechanical/optical_table_holder_100m_quad.JPG)

* `Support Frame 2.SLDPRT`: A frame-shaped fixture to connect the array to the gimbal.

![mech1](https://github.com/OUWECAD/MOWE/blob/master/Projects/All%20RX%20Terminal%2BGimbal/Mechanical/Support%20Frame%202.JPG)

* `Makerbolt_gimbal.SLDPRT`: A modified, hollowed Makerbolt screw part affixed to a special casing to hold one of the gimbal motors.

![mech1](https://github.com/OUWECAD/MOWE/blob/master/Projects/All%20RX%20Terminal%2BGimbal/Mechanical/Makerbolt_gimbal.JPG)
