##Table of Contents
**[Project Description](#project-description)**  
**[Results](#results)**   
**[3D Printing](#3d-printing)**   

***

## Project Description

The 37-module flat hexagonal all-receiver array introduced earlier is integrated here with a 2-axis gimbal and a gimbal controller in an all-RX communication terminal. The gimbal acts as an active steering device or a displacement/mechanical disturbance emulator. We designed and 3D-printed special fixtures to fix the array to the gimbal and anchor both of them on an optical table. The two angle-based servo motors are controlled by a separate MOWE module that receives its commands from the array master module. The array constantly scans the FoV and reports back to a PC where the data can be viewed using the Matlab script `TerminalRX.m`. Modules' indicator LEDs are lit when the measured intensity exceeds a certain threshold. Such a terminal is useful for beam detection, tracking and visualization.

The array firmware is hosted in the folder `Firmware_RX` and the gimbal controller firmware is hosted in the folder `Firmware_Gimbal`. Below are some pictures for the terminal setup.

![20_sph6](https://github.com/OUWECAD/MOWE/blob/master/Projects/All%20RX%20Terminal%2BGimbal/Pictures/1.jpg)
![20_sph7](https://github.com/OUWECAD/MOWE/blob/master/Projects/All%20RX%20Terminal%2BGimbal/Pictures/2.jpg)
![20_sph1](https://github.com/OUWECAD/MOWE/blob/master/Projects/All%20RX%20Terminal%2BGimbal/Pictures/3.jpg)

***

## Results
The following video recordings represent various simple experiments using the spherical array. Click on each picture to open the video in YouTube.

* [20 sphere act1](https://youtu.be/-eBcuHMXF0g): Active user (light beam) traveling across the spherical array.

[![20 sphere act1](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/8.jpg)](https://youtu.be/-eBcuHMXF0g)


## 3D Printing
The subfolder `Mechanical` contains Solidworks parts used in this project and other projects related to spherical terminals. Feel free to modify the designs or do your own! 

* `Sphere Frame.SLDASM`: A cage-style protection frame with a pentagon base and a hollowed screw attachment.
![mech1](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Mechanical/Sphere%20Frame.JPG)