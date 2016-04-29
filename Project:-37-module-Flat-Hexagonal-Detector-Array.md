##Table of Contents
**[Project Description](#project-description)**  
**[Results](#results)**   

***

## Project Description
The 37-module flat hexagonal array shown below was constructed as an example of arrays with large spatial coverage. Its combined FoV cross-section area is 299.8 cm^2 at the convergence distance (dR=8.66mm from the array surface.) Maximum measured scan rate reached 794 Hz when reporting back 74 bytes per scan. Further tuning as well as increasing the serial ports baudrate can push the scan rate well above 1 KHz. Each module takes a 12-bit ADC sample and reports it back in a 16-bit value, which renders the four most significant bits (MSB) redundant (They can be used for signaling or data integrity.) The array measures 21 cm from corner to corner, weighs about 75 grams, and costs less than $200 to build.

Serial port baudrate should be set to 3000000 and data is read from module 1. The array topology is available in the subfolder `/Firmware/Inc/37_flat_rx.h`.

![37_flat1](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/1.jpg)
![37_flat2](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/2.jpg)
![37_flat3](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/3.jpg)
![37_flat4](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/4.jpg)
![37_flat5](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/5.jpg)

The array _electrical backbone_ (built out of DMA streams) is shown in below. Module 1 is the master. 

![37_flat_DMA](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/routes_37_flat.PNG)

## Results
The Matlab file `37_flat.m` is used to read captured data offline and plot graphs and record videos. The intensity values can be equalized to compensate for sensitivity variations between modules or can be left as is. Also, if some modules have different load resistors, this can be corrected in the Matlab file as is the case with module 1. The following video recordings represent various experiments using the flat all-receiver array. Click on each picture to open the video in YouTube.

* [37_flat_pas_uneq](https://youtu.be/4k6IbVUMXlg): A passive object crossing the array (unequalized modules).

[![37_flat_pas_uneq](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/6.jpg)](https://youtu.be/4k6IbVUMXlg)

* [37_flat_pas_eq](https://youtu.be/JId6iqGDc4Q): A passive object crossing the array (equalized version).

[![37_flat_pas_eq](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/7.jpg)](https://youtu.be/JId6iqGDc4Q)

* [37_flat_act1_uneq](https://youtu.be/_y-Fb38Xlkw): A single active object (light beam) crossing the array.

[![37_flat_act1_uneq](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/8.jpg)](https://youtu.be/_y-Fb38Xlkw)

* [37_flat_track_uneq](https://youtu.be/n_CxQFL5BKI): Tracking a single active object (light beam) across the array.

[![37_flat_track_uneq](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/9.jpg)](https://youtu.be/n_CxQFL5BKI)

* [37_flat_act3_uneq](https://youtu.be/ra3ezBgL5Ac): Two active objects with different intensities moving across the array.

[![37_flat_act3_uneq](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/10.jpg)](https://youtu.be/ra3ezBgL5Ac)

* [37_flat_speed](https://youtu.be/uHcF_HLBd3M): Speed estimation of an active object (1.5m/sec).

[![37_flat_speed](https://github.com/OUWECAD/MOWE/blob/master/Projects/37%20Flat%20Detector%20Array/Pictures/11.jpg)](https://youtu.be/uHcF_HLBd3M)
