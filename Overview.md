**Work in Progress!** Updated 05/26/2026
# Overview
RALPH-E is a rover with an LPOD attached to perform spatially and temporally dense surface emissions monitoring. This wiki is based off of senior design team 19's [github.io](https://team19-haql.github.io/haql-rover/) page. This guide walks you through the hardware and software aspects of the rover.


**Hardware**  
This section has information on the hardware involved from a software perspective.

**Software**  
This section describes the software packages used for RALPH-E

**Navigation**  
This section describes the autonomous navigation system.

**Naming**  
The software uses the name bodenbot for many of the files, this was a placeholder name before the official name RALPH-E (RalphE in software) was decided upon.

# Hardware
## Motors
The 6 brushless DC motors are controlled by Moteus C1 electronic speed controllers (ESCs). The ESCs get a desired speed from the Jetson and measure the current position/speed with a hall effect sensor integrated into the motor.
### Communication
The ESCs are connected via a CAN bus routed to a USB-to-CAN FD translator that interfaces with the Jetson Orin Nano.  
Each ESC is assigned a unique address from 0-5 so that you can control each one individually.
**Moteus control is currently being updated and this section will be updated when complete**

