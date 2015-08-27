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

The modules have their SWD pins available as SMD pads on the top surface for easy accessibility as shown below. Pins **D** (for SWD Data) and **C** (for SWD Clock) are used. The reset pin **R** is used in the process as well.

![SWD Pins](https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/firm_swd.png)

### ST Bootloader - Single Module
This method utilizes ST factory-installed bootloader and permits updating MCU firmware via serial UART ports. Debugging cannot be performed here. All you need is a serial terminal software (e.g., [RealTerm](http://realterm.sourceforge.net/)) and a connection to a specific module port.

**Note**: Only **USART1 ** and **USART2** can be used to update the firmware via ST factory-installed bootloader. The following table lists ports available for firmware bootloader-update in current modules

| Module | Firmware bootloader-update port | 
| ------ | ------ |
| **HO01R1** | P1 |
| **HO01R2** | P1, P5 |
| **HO02R0** | P1 |
| **HO02R1** | P1, P5 |
| **PO01R0** | P2 |
| **PO02R0** | P2 |

***
## Debugging Firmware with uVision