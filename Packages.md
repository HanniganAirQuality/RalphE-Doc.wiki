This page describes some information about packages used for bodenbot.
These are the main repositories:
| Repository | Description |
|-----------|-----------|
| `haql-rover` | Autonomous Code |
| `haql-rover-src` | Included in haql-rover |
| `ServoArduinoCode` | Arduino firmware for servo control / Ackerman steering calculations |
| `RalpheeController` | Python-based controller software for manual rover operation and testing. |
| `isaac_ros-dev` | Development environment and integration workspace for NVIDIA Isaac ROS packages, acceleration tools, and Jetson-based robotics workflows. |

# Ros2
We use the humble release of ros2. While this was in development, the newest version of ros that could be run on the jetson was humble. To do this, we needed to run ros in the isaac ros environment.

# Bodenbot
[source](https://github.com/team19-haql/haql-rover/tree/main/bodenbot)

This is the main package for running the rover. It holds the configuration for the navigation system, launch scripts for starting all the systems, and the hardware interface for the motors.
[Ros2Control](https://team19-haql.github.io/haql-rover/software/bodenbot.html#ros2control)

To interface with the motors we the [ros2 control](https://control.ros.org/) framework. This communications with the motor controller with I2C as described in [motors](https://team19-haql.github.io/haql-rover/hardware/motors.html#drivers).
# Bodenbot Scripts
[source](https://github.com/team19-haql/haql-rover/tree/main/bodenbot_scripts)

The bodenbot script package is home to several scripts used in the operation of the rover. These should not be called directly, but are used by Bodenbot Bringup or for testing.

    loader - Honestly no idea what this does.
    mock_battery - A test script for battery functionality.
    motor_driver - A test script for motor interface
    docking_server - Script that is used to automate docking.
    calibrate_striaght - A calibration script for linear movement.
    calibrate_box - A calibration script for turning motor turning.
    gps_wpf - A test script for gps movement.
    waypoint_recorder - A utility script for recording waypoints in map space. Used for testing.
    demo_auto - A test script for automation that became the actual automation script.

# Bodenbot Interface

[source](https://github.com/team19-haql/haql-rover/tree/main/boden_interfaces)

This provides some of the interfaces used internally for communication between nodes specific to the Bodenbot system. Currently it only has an action used for docking.

# Traverse Layer
[source](https://github.com/team19-haql/haql-rover/tree/main/traverse_layer)

This package provides a system that reads pointcloud data and generates a navigation map.
[Pointcloud to gridmap](https://team19-haql.github.io/haql-rover/software/traverse_layer.html#pointcloud-to-gridmap)

The pointcloud to gridmap node does some basic processing to convert a 3d pointcloud into a 2d map. The internal representation of a map uses the [grid maps](https://github.com/ANYbotics/grid_map) package. This processing is in the pointcloud to gridmap component.
[Traverse Map](https://team19-haql.github.io/haql-rover/software/traverse_layer.html#traverse-map)

Traverse layer does the processing to calculate traversability. The algorithm uses a 15 stage filter described below. This logic is in the traverse layer component.

This component also handles map storage, instead of throwing away map data after we leave its range, we store it in a global map. We store a high resolution global map which currently doesn't do anything, and a low resolution global map which is used for long distance path planning.
[Filter](https://team19-haql.github.io/haql-rover/software/traverse_layer.html#filter)

    Buffer normalizer (fixes indexing)
    smoothed_elevation = box blur with radius of elevation
    calculate surface normals from smoothed elevation
    add color map to surface normals
    calculate slope using arccos of normal z component
    find minimum slope values within a given radius
    slope traversability = min_slope / critical angle
    find the lowest value within a given radius on the smoothed elevation layer
    calculate stepsize as the difference between the lowest value from 8 and the actual smoothed elevation value
    step traversability = step size / critical step size
    traversability = max(slope traversability, step traversability)
    set lower limit of traversability to 0
    set upper limit of traversablity to 1
    remove cells that don't have actual measurements
    set traversability to be the max traversability within a radius.

[Zigmaps](https://team19-haql.github.io/haql-rover/software/traverse_layer.html#zigmaps)

Due to the complexity of the filter, calculating the traversability purely in grid maps was causing performance issues. To combat this issue, I wrote the [zigmaps](https://github.com/deweykai/zigmaps) package. Inside the traverse layer component, we copy the data coming from the pointcloud to grid map component into a zigmaps layer. Zigmaps calculates the traversability. Finally, the the results are copied back into grid maps for further processing.

# Webots dev
[source](https://github.com/team19-haql/haql-rover/tree/main/webots_dev)

This is the package for the simulation resources. It contains models, textures, world data, and launch scripts to run the simulation.  

**Launch command**  
'ros2 launch webots_dev robot_launch.py'