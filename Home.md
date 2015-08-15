# Welcome to the MOWE wiki!

This wiki is intended to gather all MOWE documentation, technical details, projects, algorithms, etc. If you find something missing, unclear, or spot any mistakes please let us know. We also welcome your suggestions and contributions for improving this project.

## Setup and Connection
The array is built by soldering multiple modules adjacent to each other as shown below. Only these red-marked solder joints are required on both sides. The bigger ones for power connection and the smaller ones for signaling. Any one of the free serial ports can be used to stream in/out the array to pc or other devices. Note that modules are running in parallel and thus multiple simultaneous connections to the outside world are possible.

![connection](https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/conn1.png)

The CLP and thus all array commands/parameters can be accessed via any module serial ports using any serial terminal software. RealTerm is a free and powerful terminal software, which can be downloaded [here](http://realterm.sourceforge.net/). Use any USB-UART adapter board or cable to connect the array to your pc. [This](http://www.digikey.com/product-search/en?KeyWords=C232HD-DDHSP-0&WT.z_header=search_go) cable from FTDI provides USB-UART functionality at +3.3V UART voltage level as well as +3.3V output voltage that can be used to power the array directly. The cable has easy to use separate single-socket female connectors. A regular USB port with 500mA can power up to 25-30 modules. Please make sure you are using the correct cable to power the module as some of these cables have +5V output voltage and can burn the modules.

We recommend soldering 2-pin, 2.54mm male header [connectors](http://www.digikey.com/product-detail/en/61302021121/732-5301-ND/4846862) to your module power and serial ports to access them easily as shown in the following picture. 

![connection](https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/conn2.png)

Right-angle, 2.54mm male [connectors](http://www.digikey.com/product-detail/en/961102-5604-AR/3M9467-ND/2071508) can be used as well to access the smd pads inside the module (R, B, C and D). Some ribbon jumper wires might become very handy when prototyping with the modules. You can get some [here](http://www.digikey.com/product-detail/en/MIKROE-511/1471-1230-ND/4495594), [here](http://www.digikey.com/product-detail/en/MIKROE-513/1471-1232-ND/4495596) and [here](http://www.digikey.com/product-detail/en/MIKROE-512/1471-1231-ND/4495595).

Choose the appropriate virtual com port and baudrate in RealTerm. We recommend using the settings shown in the picture below.Default MOWE baudrates are:

- **115200** for CLP communication.

- **921600** for DMA streams generated using `stream `command.

- **57600** for firmware update using ST bootloader.

![connection](https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/conn3.png)

## [MOWE Hardware](https://github.com/OUWECAD/MOWE/wiki/MOWE-Hardware)

## [MOWE Firmware](https://github.com/OUWECAD/MOWE/wiki/MOWE-Firmware)

## MOWE Development Tools
- **[MOWE-Tandy Simulator](https://github.com/OUWECAD/MOWE/wiki/MOWE-Tandy-Simulator)**
- **[MOWE Automatic Topology Generator](https://github.com/OUWECAD/MOWE/wiki/MOWE-Automatic-Topology-Generator) (ATG)**

## Projects
- Spherical omnidirectional receiver terminal (hexagons only)