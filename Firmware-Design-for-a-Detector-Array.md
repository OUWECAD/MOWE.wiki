The following guide highlights required steps to develop firmware for a detector array of a particular shape based on one of the available detector array projects. Available projects include:

* 37-module flat hexagonal array ([here](https://github.com/OUWECAD/MOWE/wiki/Project:-37-module-Flat-Hexagonal-Detector-Array)).
* 20-module spherical hexagonal array (truncated icosahedron) ([here](https://github.com/OUWECAD/MOWE/wiki/Project:-20-module-Spherical-Detector-Array)).

These are the recommended steps to create a new detector array design easily:

1. Design the array electrical backbone as shown in the example designs. The max array depth should be kept as low as possible by devising more parallel routes. Also, care should be taken in order to balance the delay of different routes as much as possible and to arrange the modules so that no unuseful bytes are transferred.

2. Copy existing firmware to a new folder and rename the project name and other related files in the MDK-ARM folder.

3. Design a topology file.

4. Modify the following streaming definitions in `aos.h`:
  - Array size.
  - Module inport: The port receiving synchronization codes in the upload process.

5. Modify the data array `dataBuffer` in `main.c` (variables section).

6. Modify master upload (sync) section in `main.c`:`FrontEndTask` function.

7. Adjust synchronization delays for master (`main.c`:`FrontEndTask`) and slaves (`main.c`:`SampleAndForward`).

8. Modify Uplink DMAs (slaves) and port status (master and slaves) in for  in `main.c`:`StreamSetup`.

9. Modify data transmit commands in `main.c`:`SampleAndForward`:
  - Data location (data array index)
  - Number of bytes to transmit.
  - Estimated delay (transmission time + guard time).
Also estimate master's transmission delay in `main.c`:`FrontEndTask`.

10. 