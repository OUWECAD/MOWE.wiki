## Definitions

- **Module**: A small PCB with a specific geometric shape (hexagon, pentagon, triangle, or rectangle). Each module is a single optical point.
- **Optical point**: An optical transmitter, receiver, or transceiver centered on the top surface of a single module. It might consist of multiple LEDs, VCSELs, or PDs but it will still be considered as a single optical point for optical aperture calculations.
- **Array**: Multiple modules soldered together form a single array. Arrays can be made flat, spherical or curved and they form continuous or discontinuous surfaces. A single array might even consist of separate "islands" connected together by wires short enough to facilitate error-free serial UART communications (< 1m).
- **Frame**: Some arrays might need structural support and protection. This is done via plastic frames or hollow structures usually made using 3D printing.
- **Terminal**: The array with its frame, attachments, cables and with/out a central controller constitute a complete optical communication terminal. 
- **Optical resolution**: The distance between two adjacent optical points (modules) center-to-center. Arrays usually have homogeneous optical resolution across all modules.
- **Edge pcb connectors**: Small areas of exposed copper positioned at module edges and sides for physically and electrically connecting adjacent modules. Larger edge connectors are used for power connection (Top: +3.3V, Bottom: GND), while smaller ones are used for signal connection and networking (Top: TXD, Bottom: RXD).
- **Array ports**: Called *serial ports* as well. These are the serial communication ports that connect each module to its neighbors. Named **P1** to **P6** in hexagons (numbered 13 to 18) and **P1** to **P5** in pentagons (numbered 11 to 15). The default configuration for these ports is to have **TXD** on the top side and **RXD** on the bottom side. In order to connect two adjacent modules, the TXD and RXD lines must be internally swapped in one of them. This can be done easily in ST MCUs by updating the UART swap bit.

## Available Modules
MOWE hardware consists currently of the following modules:
- [HO01R1](https://github.com/Asaadkaadan/MOWE/blob/master/Hardware/Modules/HO01R1.pdf): Hexagon receiver with VEMT3700 - 30mm optical resolution.
- [HO01R2](https://github.com/Asaadkaadan/MOWE/blob/master/Hardware/Modules/HO01R2.pdf): Hexagon receiver with VEMT3700 - 20mm optical resolution.
- [HO02R0](https://github.com/Asaadkaadan/MOWE/blob/master/Hardware/Modules/HO02R0.pdf): Hexagon transmitter with VSMY2850G - 30mm optical resolution.
- [HO02R1](https://github.com/Asaadkaadan/MOWE/blob/master/Hardware/Modules/HO02R1.pdf): Hexagon transmitter with VSMY2850G - 20mm optical resolution.
- [PO01R0](https://github.com/Asaadkaadan/MOWE/blob/master/Hardware/Modules/PO01R0.pdf): Pentagon receiver with VEMT3700 compatible with hexagons 30mm optical resolution.
- [PO02R0](https://github.com/Asaadkaadan/MOWE/blob/master/Hardware/Modules/PO02R0.pdf): Pentagon transmitter with VSMY2850G compatible with hexagons 30mm optical resolution.

## Optical Specifications

## Electrical Specifications

## Mechanical Specifications

## UART Connections

## Useful Datasheets