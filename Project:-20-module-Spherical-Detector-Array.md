##Table of Contents
**[Project Description](#project-description)**  
**[Results](#results)**   

***

## Project Description

A truncated icosahedron (e.g., soccer ball) is comprised of 20 hexagons and 12 pentagons. We use this shape to construct a spherical array using the hexagonal faces only, thus achieving low complexity, omnidirectional FoV, and contiguous array design. (See below.) The array electrical backbone was designed as five parallel routes with maximum array depth of 5 hops. Maximum measured scan rate reached 1581Hz when reporting a 16-bit per module.

Serial port baudrate should be set to 3000000 and data is read from module 1. The array topology is available in the subfolder `/Firmware/Inc/topology_sph_hexaRX.h`.

![37_flat1](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/1.jpg)
![37_flat2](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/2.jpg)
![37_flat3](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/3.jpg)
![37_flat4](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/4.jpg)
![37_flat5](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/5.jpg)

After data is read in Matlab, discrete measurement points are 3D-interpolated and then fitted to a spherical surface yielding a reconstruction of the field-of-view (FoV) right on the array surface. The Matlab file `DetArr_20_sphere.m` is used to read captured data offline and plot graphs and record videos.

## Results
The following video recordings represent various simple experiments using the spherical array.

* [20 sphere act1](https://youtu.be/-eBcuHMXF0g): Active user (light beam) traveling across the spherical array.

* [20 sphere act2](https://youtu.be/-6s6hUOqlC4): Active user (light beam) rotating around the spherical array.

* [20 sphere back1](https://youtu.be/WRYsNBLTzdA): Background light recording (from the desk).

* [20 sphere back2](https://youtu.be/252e2H5P5QA): Background light recording (from the ceiling).

* [20 sphere pas1](https://youtu.be/1tKFg8EU1PU): Passive object crossing a spherical array.