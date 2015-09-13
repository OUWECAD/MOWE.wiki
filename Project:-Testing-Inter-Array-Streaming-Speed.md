##Table of Contents
**[Project Description](#project-description)**  
**[Results](#results)**   
**[How to run?](#how-to-run?)**  

***

## Project Description
This project creates a simple benchmark to test the maximum speed of inter-array DMA streams. The following configuration is used: 5 x HO02R0 modules connected to each other in a ring shape. The pentagon module is not used in the experiment.
![connection](https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/proj_speed_test_1.png)

The module connected to PC is `#001` and the rest are numbered counter-clockwise. Module `#001` conducts three successive speed tests. 10, 100, and 1000 random bytes are generated in the tests respectively and sent out to the next module. Each module received the data and streams it out directly o the next one until the data arrives back at module `#001`. Received data is then compared with the transmitted one and bit error rate (BER) and datarate are calculated.

## Results


## How to run?