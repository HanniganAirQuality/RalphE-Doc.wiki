# Brushless Motors
The 6 brushless DC motors are controlled by Moteus C1 electronic speed controllers (ESCs). The ESCs get a desired speed from the Jetson and measure the current position/speed with a hall effect sensor integrated into the motor.

## Communication
The ESCs are connected via a CAN bus routed to a USB-to-CAN FD translator that interfaces with the Jetson Orin Nano.  
Each ESC is assigned a unique address from 0-5 so that you can control each one individually.  

**Moteus control is currently being updated and this section will be updated when complete**

# Servos
The 4 servos allow for Ackerman steering by adjusting the angle of each to turn around an imaginary point. The Jetson sends a value to the Arduino ranging from -1 to 1 representing full right to full left turn, respectively. The value is sent via USB to the Arduino which then uses the Ackerman steering equations to get the required angle for each servo and then outputs the proper PWM signal.

The servo angles can drift from the actual wheel angles over time or if they encounter an obstacle. Currently, there are angle offsets incorporated into the arduino code to account for this. It is best to have the front wheels angled slightly inwards (~1-5 degrees) to mitigate any additional bowing in the suspension.