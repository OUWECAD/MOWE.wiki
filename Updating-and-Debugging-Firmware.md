## Table of Contents
### **Updating Firmware**  
**[SWD Interface](#swd-interface)**  
**[ST Bootloader - Single Module](#st-bootloader---single-module)**  
### **Debugging Firmware with uVision**  

***

## Updating Firmware
There multiple methods to access the module MCU for programming and debugging and each has its own pros and cons. We will go through all these methods in detail.
### SWD Interface
This method utilizes the Serial Wire Debug (SWD) interface on the ARM MCUs for updating and debugging firmware, one module at a time. It requires an external programmer/debugger device (e.g., ST LINK/V2 available as a [stand-alone](http://www.st.com/web/en/catalog/tools/PF251168) or on ST [Nucleo](http://www.st.com/web/catalog/tools/FM116/SC959/SS1532/LN1847/PF260944) boards, or KEIL [ULINK2](http://www.keil.com/ulink2/)/[ULINKpro](http://www.keil.com/ulinkpro/)) and any ARM development IDE.

The modules have their SWD pins available as SMD pads on the top surface for easy accessibility. Pins **D** (for SWD Data) and **C** (for SWD Clock) are used. The reset pin **R** is used in the process as well.

![SWD Pins](https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/firm_swd.png)

### ST Bootloader - Single Module


***
## Debugging Firmware with uVision