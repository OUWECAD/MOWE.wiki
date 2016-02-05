##Table of Contents
**[Project Description](#project-description)**  
**[Results](#results)**   
**[How to run?](#how-to-run)**  

***

## Project Description
The 37-module flat hexagonal array shown below was constructed as an example of arrays with large spatial coverage. Its combined FoV cross-section area is 299.8 cm^2 at the convergence distance (dR=8.66mm from the array surface.) Maximum measured scan rate reached 794 Hz when reporting back 74 bytes per scan. Further tuning as well as increasing the serial ports baudrate can push the scan rate well above 1 KHz. Each module takes a 12-bit ADC sample and reports it back in a 16-bit value, which renders the four most significant bits (MSB) redundant (They can be used for signaling or data integrity.) The array measures 21 cm from corner to corner, weighs about 75 grams, and costs less than $200to build.

![37_flat1](https://github.com/OUWECAD/MOWE/blob/master/Projects/37-Flat-Detector-Array/Pictures/1.jpg)
![37_flat2](https://github.com/OUWECAD/MOWE/blob/master/Projects/37-Flat-Detector-Array/Pictures/2.jpg)
![37_flat3](https://github.com/OUWECAD/MOWE/blob/master/Projects/37-Flat-Detector-Array/Pictures/3.jpg)
![37_flat4](https://github.com/OUWECAD/MOWE/blob/master/Projects/37-Flat-Detector-Array/Pictures/4.jpg)
![37_flat5](https://github.com/OUWECAD/MOWE/blob/master/Projects/37-Flat-Detector-Array/Pictures/5.jpg)

The array _electrical backbone_ (built out of DMA streams) is shown in below. 

![37_flat_DMA](https://github.com/OUWECAD/MOWE/blob/master/Projects/37-Flat-Detector-Array/Pictures/routes_37_flat.PNG)

## Results
   