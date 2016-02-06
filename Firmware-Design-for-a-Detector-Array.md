The following guide highlights required steps to develop firmware for a detector array of a particular shape based on one of the available detector array projects. Available projects include:

* 37-module flat hexagonal array ([here](https://github.com/OUWECAD/MOWE/wiki/Project:-37-module-Flat-Hexagonal-Detector-Array)).
* 20-module spherical hexagonal array (truncated icosahedron) ([here](https://github.com/OUWECAD/MOWE/wiki/Project:-20-module-Spherical-Detector-Array)).

These are the recommended steps to create a new detector array design easily:

1. Design the array electrical backbone as shown in the example designs. The max array depth should be kept as low as possible by devising more parallel routes. Also, care should be taken in order to balance the delay of different routes as much as possible and to arrange the modules so that no unuseful bytes are transferred.