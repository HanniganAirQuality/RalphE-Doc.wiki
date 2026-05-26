# Motors
The 6 brushless DC motors are controlled by Moteus C1 electronic speed controllers (ESCs). The ESCs get a desired speed from the Jetson and measure the current position/speed with a hall effect sensor integrated into the motor.

## Communication
The ESCs are connected via a CAN bus routed to a USB-to-CAN FD translator that interfaces with the Jetson Orin Nano.  
Each ESC is assigned a unique address from 0-5 so that you can control each one individually.  

**Moteus control is currently being updated and this section will be updated when complete**