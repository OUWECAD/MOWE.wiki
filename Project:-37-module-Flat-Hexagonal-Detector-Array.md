##Table of Contents
**[Project Description](#project-description)**  
**[Results](#results)**   
**[How to run?](#how-to-run)**  

***

## Project Description
The 37-module flat hexagonal array shown below was constructed as an example of arrays with large spatial coverage. Its combined FoV cross-section area is 299.8 cm^2 at the convergence distance (dR=8.66mm from the array surface.) Maximum measured scan rate reached 794 Hz when reporting back 74 bytes per scan. Further tuning as well as increasing the serial ports baudrate can push the scan rate well above 1 KHz. Each module takes a 12-bit ADC sample and reports it back in a 16-bit value, which renders the four most significant bits (MSB) redundant (They can be used for signaling or data integrity.) The array measures 21 cm from corner to corner, weighs about 75 grams, and costs less than $200to build.

Serial port baudrate should be set to 3000000.

![37_flat1](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/1.jpgg)
![37_flat2](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/2.jpg)
![37_flat3](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/3.jpg)
![37_flat4](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/4.jpg)
![37_flat5](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/5.jpg)

The array _electrical backbone_ (built out of DMA streams) is shown in below. Module 1 is the master. 

![37_flat_DMA](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/routes_37_flat.PNG)

## Results
The Matlab file `37_flat.m` is used to read captured data offline and plot graphs and record videos. The intensity values can be equalized to compensate for sensitivity variations between modules or can be left as is. Also, if some modules have different load resistors, this can be corrected in the Matlab file as is the case with module 1. Below are some video recordings of various demonstrations.

* A passive object crossing the array (unequalized modules)

* A passive object crossing the array (equalized version)

* Tracking a single active object (light beam) across the array

* Two active objects with different intensities moving across the array

* Speed estimation of an active object (1.5m/sec)
