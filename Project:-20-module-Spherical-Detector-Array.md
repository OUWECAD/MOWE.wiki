##Table of Contents
**[Project Description](#project-description)**  
**[Results](#results)**   
**[3D Printing](#3d-printing)**   

***

## Project Description

A truncated icosahedron (e.g., soccer ball) is comprised of 20 hexagons and 12 pentagons. We use this shape to construct a spherical array using the hexagonal faces only, thus achieving low complexity, omnidirectional FoV, and contiguous array design. (See below.) The array electrical backbone was designed as five parallel routes with maximum array depth of 5 hops. Maximum measured scan rate reached 1581Hz when reporting a 16-bit per module.

Serial port baudrate should be set to 3000000 and data is read from module 1. The array topology is available in the subfolder `/Firmware/Inc/topology_sph_hexaRX.h`.

![20_sph6](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/6.jpg)
![20_sph7](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/7.jpg)
![20_sph1](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/1.jpg)
![20_sph2](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/2.jpg)
![20_sph3](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/3.jpg)
![20_sph4](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/4.jpg)
![20_sph5](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/5.jpg)

After data is read in Matlab, discrete measurement points are 3D-interpolated and then fitted to a spherical surface yielding a reconstruction of the field-of-view (FoV) right on the array surface. The Matlab file `DetArr_20_sphere.m` is used to read captured data offline and plot graphs and record videos.

## Results
The following video recordings represent various simple experiments using the spherical array. Click on each picture to open the video in YouTube.

* [20 sphere act1](https://youtu.be/-eBcuHMXF0g): Active user (light beam) traveling across the spherical array.

[![20 sphere act1](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/8.jpg)](https://youtu.be/-eBcuHMXF0g)

* [20 sphere act2](https://youtu.be/-6s6hUOqlC4): Active user (light beam) rotating around the spherical array.

[![20 sphere act2](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/9.jpg)](https://youtu.be/-6s6hUOqlC4)

* [20 sphere back1](https://youtu.be/WRYsNBLTzdA): Background light recording (from the desk).

[![20 sphere back1](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/10.jpg)](https://youtu.be/WRYsNBLTzdA)

* [20 sphere back2](https://youtu.be/252e2H5P5QA): Background light recording (from the ceiling).

[![20 sphere back2](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/11.jpg)](https://youtu.be/252e2H5P5QA)

* [20 sphere pas1](https://youtu.be/1tKFg8EU1PU): Passive object crossing a spherical array.

[![20 sphere pas1](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Pictures/12.jpg)](https://youtu.be/1tKFg8EU1PU)

## 3D Printing
The subfolder `Mechanical` contains Solidworks parts and assemblies used in this project and other projects related to spherical terminals. Feel free to modify the designs or do your own! 

* `Sphere Frame.SLDASM`: A cage-style protection frame with a pentagon base and a hollowed screw attachment.
![mech1](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Mechanical/Sphere%20Frame.JPG)

* `optical_table_holder_100m.SLDPRT`: Doubled-legged, 100-mm-height optical table holder. The holder accepts Makerbolt screw attachments and is made hollowed to allow wires to run inside from the terminal to the table.
![mech2](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Mechanical/optical_table_holder_100m.JPG)

* `optical_table_holder_150m_quad.SLDPRT`: Quad-legged, 150-mm-height optical table holder. Similar to the one above. 
![mech3](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Mechanical/optical_table_holder_150m_quad.JPG)

* `Truncated icosahedron shell.SLDPRT`: The cage-style shell frame without the base and screw attachment.
![mech4](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Mechanical/Truncated%20icosahedron%20shell.JPG)

* `sphere_30mm.SLDASM`: An inner support frame with screw holes. This frame can be used temporarily to fix modules on one half and solder them. Then join the two halfs together. It can also be used permanently in case bottom-face solderings are not required. Note that not all holes have the same diameter
![mech5](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Mechanical/sphere_30mm.JPG)

* `Truncated icosahedron.SLDPRT`: A solid truncated icosahedron model that can be used to create various shells and frames. 
![mech6](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Mechanical/Truncated%20icosahedron.JPG)

* `HO01R1.SLDPRT`: 1:1 model of a 30-mm hexagonal module (HO01R1).
![mech7](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Mechanical/HO01R1.JPG)

* `PO02R0.SLDPRT`: 1:1 model of a 30-mm-compatible pentagonal module (PO02R0).
![mech8](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Mechanical/PO02R0.JPG)

* `Makerbolt_mod.SLDPRT`: A modified, hollowed Makerbolt screw part.
![mech9](https://github.com/OUWECAD/MOWE/blob/master/Projects/20%20Spherical%20Detector%20Array/Mechanical/Makerbolt_mod.JPG)