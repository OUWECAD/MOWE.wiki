# Welcome to the MOWE wiki!

### This wiki is intended to gather all MOWE documentation, technical details, projects, algorithms, etc. If you find something missing, unclear, or spot any mistakes please let us know. We also welcome your suggestions and contributions for improving this project.

##Table of Contents
**[Setup and Connection](#setup-and-connection)**  
**[MOWE Hardware](#mowe-hardware)**   
**[MOWE Firmware](#mowe-firmware)**  
**[MOWE Development Tools](#mowe-development-tools)**  
**[MOWE Projects](#mowe-projects)**  

***

## Setup and Connection
The array is built by soldering multiple modules adjacent to each other as shown below. Only these red-marked solder joints are required on both sides. The bigger ones for power connection and the smaller ones for signaling. You can solder the other joints as well to gain stronger physical connection. Any one of the free serial ports can be used to stream in/out the array to pc or other devices. Note that all modules are running in parallel and thus multiple simultaneous connections to the outside world are possible. _Please read an important note about which ports can be used for firmware update [here](https://github.com/OUWECAD/MOWE/wiki/Updating-and-Debugging-Firmware)_.

![connection](https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/conn1.png)

The CLP and thus all array commands/parameters can be accessed via any module serial port using any serial terminal software. RealTerm is a free and powerful terminal software, which can be downloaded [here](http://realterm.sourceforge.net/). Use any USB-UART adapter board or cable to connect the array to your pc. [This](http://www.digikey.com/product-search/en?KeyWords=C232HD-DDHSP-0&WT.z_header=search_go) cable from FTDI provides USB-UART functionality at +3.3V UART voltage level as well as +3.3V output voltage that can be used to power the array directly. The cable has easy to use separate single-socket female connectors. A regular USB port with 500mA can power up to 25-30 modules. Please make sure you are using the correct cable to power your array as some of these cables have +5V output voltage and can burn the modules. In general, you need only two pins from the USB-UART cable; the cable RXD (colored **yellow**) that goes to module TXD pads on **top** surface; and the cable TXD (colored **orange**) that goes to module RXD pads on **bottom** surface. If you are using a separate power supply to power the array, then you need the ground pin as well from the USB-UART cable to make sure your array and pc share the same ground.

**PC RXD (Yellow) >> Module TXD (Top)**

**PC TXD (Orange) >> Module RXD (Bottom)**

**PC GND (Black) >> Module GND (Bottom)**

You might wonder how the modules will talk to each other since all TXDs are on top and all RXDs are on bottom?! This design is necessary to make the module fully _modular_ and _symmetrical_. The AOS flips one of the two connected serial ports internally making use of the nice UART pin swap feature provided by ST. The topology header file contains information that tell the AOS which ports to flip and which to leave normal. MOWE ATG utility takes care of figuring out these optimal configurations automatically based on the topology you designed. That is why we recommend using it especially for large arrays.

We recommend soldering 2-pin, 2.54mm male header [connectors](http://www.digikey.com/product-detail/en/61302021121/732-5301-ND/4846862) to your module power and serial ports to access them easily as shown in the following picture. 

![connection](https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/conn2.png)

Right-angle, 2.54mm male [connectors](http://www.digikey.com/product-detail/en/961102-5604-AR/3M9467-ND/2071508) can be used as well to access the smd pads inside the module (R, B, C and D). Some ribbon jumper wires might become very handy when prototyping with MOWE modules. You can get some [here](http://www.digikey.com/product-detail/en/MIKROE-511/1471-1230-ND/4495594), [here](http://www.digikey.com/product-detail/en/MIKROE-513/1471-1232-ND/4495596) and [here](http://www.digikey.com/product-detail/en/MIKROE-512/1471-1231-ND/4495595).

Choose the appropriate virtual com port and baudrate in RealTerm. We recommend using the settings shown in the picture below. Default MOWE baudrates are:

- **115200** for CLP communication.

- **921600** for DMA streams generated using `stream ` command.

- **57600** for firmware update using ST bootloader.

![connection](https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/conn3.png)

You can use any port and any module. Just open the port on your serial terminal software and hit **Enter**. Read more about [CLP](https://github.com/OUWECAD/MOWE/wiki/MOWE-Firmware#command-line-parser) and its [commands](https://github.com/OUWECAD/MOWE/wiki/CLP-Commands). RealTerm, similar to most terminal software, can log incoming data to text or binary files and read from files and transmit at various rates (maximum transmit speed is in the range of kbps).

![connection](https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/conn4.png)


## MOWE Hardware
MOWE Hardware wiki can be found [here](https://github.com/OUWECAD/MOWE/wiki/MOWE-Hardware).

## MOWE Firmware
MOWE Firmware wiki can be found [here](https://github.com/OUWECAD/MOWE/wiki/MOWE-Firmware).

## MOWE Development Tools
- **[MOWE-Tandy Simulator](https://github.com/OUWECAD/MOWE/wiki/MOWE-Tandy-Simulator)**
- **[MOWE Automatic Topology Generator](https://github.com/OUWECAD/MOWE/wiki/MOWE-Automatic-Topology-Generator) (ATG)**

## MOWE Projects
- TR hexagonal flat terminal with gimbal control and IMU feedback. ([here](https://github.com/OUWECAD/MOWE/wiki/Project:-TR-hexagonal-flat-terminal-with-gimbal-control-and-IMU-feedback))
- All-RX hexagonal flat terminal with gimbal control. ([here](https://github.com/OUWECAD/MOWE/wiki/Project:-All-RX-hexagonal-flat-terminal-with-gimbal-control))
- Servo motor controller. ([here](https://github.com/OUWECAD/MOWE/wiki/Project:-Servo-Motor-Controller))
- MOWE optical relay, University of Tulsa, senior design project Spring 2016. ([here](https://github.com/OUWECAD/MOWE/wiki/Project:-MOWE-Optical-Relay))
- Tube detector array-3 rings. ([here](https://github.com/OUWECAD/MOWE/wiki/Project:-Tube-Detector-Array-3-rings))
- 12-module optically inhomogeneous detector array. ([here](https://github.com/OUWECAD/MOWE/wiki/Project:-12-module-Optically-inhomogeneous-Detector-Array))
- 37-module hexagonal flat detector array. ([here](https://github.com/OUWECAD/MOWE/wiki/Project:-37-module-Flat-Hexagonal-Detector-Array))
- Omnidirectional optical probe (20-module spherical detector array). ([here](https://github.com/OUWECAD/MOWE/wiki/Project:-20-module-Spherical-Detector-Array))
- Testing maximum inter-array speed using DMA streams ([here](https://github.com/OUWECAD/MOWE/wiki/Project:-Testing-Inter-Array-Streaming-Speed))


For a step-by-step guide about creating a new detector array deign, check this [page](https://github.com/OUWECAD/MOWE/wiki/Firmware-Design-for-a-Detector-Array).