# Brushless Motors
The 6 brushless DC motors are controlled by Moteus C1 electronic speed controllers (ESCs). The ESCs get a desired speed from the Jetson and measure the current position/speed with a hall effect sensor integrated into the motor.

## Communication
The ESCs are connected via a CAN bus routed to a USB-to-CAN FD translator that interfaces with the Jetson Orin Nano.  
Each ESC is assigned a unique address from 0-5 so that you can control each one individually.  

**Moteus control is currently being updated and this section will be updated when complete**

# Servos
The 4 servos allow for Ackerman steering by adjusting the angle of each to turn around an imaginary point. The Jetson sends a value to the Arduino ranging from -1 to 1 representing full right to full left turn, respectively. The value is sent via USB to the Arduino which then uses the Ackerman steering equations to get the required angle for each servo and then outputs the proper PWM signal.

The servo angles can drift from the actual wheel angles over time or if they encounter an obstacle. Currently, there are angle offsets incorporated into the arduino code to account for this. It is best to have the front wheels angled slightly inwards (~1-5 degrees) to mitigate any additional bowing in the suspension.

# Sensors
## GPS
The Rover has  GT-U7 gps module installed in the electronics box.It is connected to the Jetson Orin Nano using the UART1 pins on the 40pin header. These UART pins connect tothe /dev/ttyTHS0 serial port. The data is in NMEA format.  
The [nmea_navsat_driver](https://github.com/ros-drivers/nmea_navsat_driver/tree/ros2) is used to connect the GPS to the ros2 system.

## Depth Camera
The [Zed2i](https://www.stereolabs.com/store/products/zed-2i) camera from stereo labs is used to get depth information from in front of the rover. It outputs 3D environmental data which the navigation system uses it to detect obstacles and as an input to determine the best pathway through terrain. The camera also has the capability for Visual Intertial Odometry (VIO), to aid in localization.
Stereolabs provides an [SDK](https://www.stereolabs.com/docs/get-started-with-zed) for the zed2i which handles most of the interactions and complex algorithms with the camera like depth estimation and [VIO](https://team19-haql.github.io/haql-rover/hardware/depth_camera.html#vio)

# Jetson
The Jetson Orin Nano is the main controller. It orchestrates the functionailty of the rest of the electronics.
The main reason for choosing the [Jetson Orin Nano](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/nano-super-developer-kit/) was compatibility with with the Zed2i camera. The camera requires an Nvidia GPU with suitable processing power, which the original Jetson Nano could not provide.

To access the Jetson Orin Nano you can either connect the necessary peripherals (Monitor, Keyboard, Mouse), or you can SSH in using tailscale and connect the Jetson to the internet using the ethernet port.

## Usage
To Power on the Rover / Jetson you need to close the breaker on top of the Rover by pressing in the yellow lever and then press "ON" on the remote relay. You should hear a click.
If you are accessing the Jetson the password is ralphe25.

The Jetson has variable power draw configurations, and is set to 15W. This limit does not include additional power draw for the peripherals.

TODO: Describe connection

TODO: Describe Configuration

Ideally, interacting with the rover should be as simple of modifying a configuration file. Actual operation of the rover will just read the config and act appropriately.

TODO: Describe isaac sim details [link](https://team19-haql.github.io/haql-rover/software/ros.html)

## 40 Pin Header
The 40 Pin header on the Jetson Carrier Board is connected to the power distribution board and then split from there.  

| PIN # | PIN Name | Function |
|-----------|-----------|-----------|
| 3 | I2C1_SDA | I2C Bus Serial Data Line for Internal Temperature |
| 5 | I2C1_SCL | I2C Bus Serial Clock Line for Internal Temperature |
| 7 | GPIO09 | GPIO for Electronics Box Fans |
| 8 | UART1_TXD | UART Transmit Line to GPS Module |
| 10 | UART1_RXD | UART Receive Line from GPS Module |
| 11 | UART1_RTS | GPIO Output for System Status LED |
| 19 | SPI0_MOSI | SPI Master-Out Slave-In Data to IMU |
| 21 | SPI0_MISO | SPI Master-In Slave-Out Data from IMU |
| 23 | SPI0_SCK | SPI Serial Clock for IMU Communication |
| 24 | SPI0_CS0 | SPI Chip Select #0 Line for IMU |
| 32 | GPIO07 | GPIO for Board Current Sensor |
| 33 | GPIO13 | GPIO Input for System Shutdown Button |
| 36 | UART1_CTS | GPIO for Motor Current Sensor |

Full pinout:  
<img width="382" height="488.5" alt="image" src="https://github.com/user-attachments/assets/107b60b7-635c-4030-b25b-3c3acc10b755" />  
Link to the [Jetson carrier board data sheet](https://developer.download.nvidia.com/assets/embedded/secure/jetson/orin_nano/docs/Jetson-Orin-Nano-DevKit-Carrier-Board-Specification_SP-11324-001_v1.3.pdf?__token__=exp=1779905127~hmac=2eb04dad6f11e568b3a35c4612effa4656a772a1253466d0767f6b3e7994f03a)


