## Table of Contents
**[Project Description](#project-description)**    

***

## Project Description

This project provides two-axis servo motor control for projects and experiments involving gimbals or individual motors. The provided firmware works with continuous rotation servos (0-360) and can be installed on any HO01R1 module to make it act as a servo controller. P3 TX (port 15 up) is the PWM output of first motor and P4 TX (port 15 up) is the PWM output of second motor. They can be controlled independently. A couple of CLI commands are provided to control the motors and setup the speed.

In continuous rotation servos, the pulse width controls motor speed. The firmware can be easily adjusted, however, to work with angle-based servos where pulse width controls motor angle.