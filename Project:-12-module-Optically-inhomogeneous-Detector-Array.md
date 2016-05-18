## Table of Contents
**[Project Description](#project-description)**  
**[Results](#results)**    
**[Decoding Overlapped Signals via Wavelength Diversity](#decoding-overlapped-signals-via-wavelength-diversity)**  
***

## Project Description

Detector arrays are not required to be optically homogeneous. One can mix detectors with different wavelength, sensitivity, and FoV to achieve desired optical characteristics. This project constructed a 12-module flat inhomogeneous array from six 850nm and six 940nm detectors. The 940nm detector is equipped with a daylight filter, which renders it sensitive mostly to infrared wavelengths, while the 850nm is able to detect both visible and infrared signals. Maximum scan rate for this array was near 2500Hz.

Serial port baudrate should be set to 3000000 and data is read from module 1. The array topology is available in the subfolder `/Firmware/Inc/12_inhomo_rx.h`.

![12_inhomo1](https://github.com/OUWECAD/MOWE/blob/master/Projects/12%20Inhomogeneous%20Array/Pictures/1.jpg)
![12_inhomo2](https://github.com/OUWECAD/MOWE/blob/master/Projects/12%20Inhomogeneous%20Array/Pictures/2.jpg)
![12_inhomo3](https://github.com/OUWECAD/MOWE/blob/master/Projects/12%20Inhomogeneous%20Array/Pictures/3.jpg)

## Results
The image below shows a snapshot of array measurements of the 850nm laser. As expected, only respective detectors at 850nm captured the laser. A 980nm laser was captured by both types of detectors but with different gains. The Matlab file `DetArr_12inhomo.m` is used to read captured data offline and plot graphs and record videos. 

![12_inhomo4](https://github.com/OUWECAD/MOWE/blob/master/Projects/12%20Inhomogeneous%20Array/Pictures/4.png)
850nm laser measurement

![12_inhomo4](https://github.com/OUWECAD/MOWE/blob/master/Projects/12%20Inhomogeneous%20Array/Pictures/5.png)
980nm laser measurement

## Decoding Overlapped Signals via Wavelength Diversity