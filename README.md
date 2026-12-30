# LiDAR Mobile Robot and 6-DOF Robotic Arm

The mobile base builds 2D maps of indoor spaces as an operator drives it from a laptop. A Raspberry Pi 5 processes scans from an LD06 LiDAR. An STM32F411 controls the drive motors and reads the wheel encoders.

The project also includes a six-axis robotic arm. The goal is to drive the base to a selected location and use the arm to pick up and place objects.

## Physical Prototypes and Gazebo Simulations

The mobile base and arm each have a physical prototype and a Gazebo model. The two systems are being developed separately before integration.

### Mobile Robot

| Physical Prototype | Gazebo Simulation |
| :---: | :---: |
| <img src="images/prototype.jpeg" alt="LiDAR mobile robot prototype" width="400"> | <img src="images/simulation.png" alt="Mobile robot in Gazebo" width="400"> |

### 6-DOF Robotic Arm

| Physical Prototype | Gazebo Simulation |
| :---: | :---: |
| <img src="images/arm-prototype.jpg" alt="Physical robotic arm and gripper" width="400"> | <img src="images/arm-simulation.png" alt="Robotic arm in Gazebo" width="400"> |

## Mapping and Navigation

| SLAM Mapping | Nav2 Navigation in RViz2 |
| :---: | :---: |
| <img src="images/slam-map.webp" alt="Occupancy grid of the test environment" width="400"> | <img src="images/nav2-rviz.webp" alt="Nav2 costmap and localization particles in RViz2" width="400"> |

The map shows the walls and two obstacles detected during mapping. In RViz2, the green arrows show possible robot positions and headings. The colored bands around walls and obstacles mark areas where Nav2 assigns a higher cost to travel.

## Current Development Status

| Platform | Results |
| --- | --- |
| Physical Robot | Tested keyboard control, wheel-speed control and encoder feedback. Generated 2D maps with SLAM Toolbox and viewed them in RViz2. Live map updates during teleoperation are still being tested. |
| Gazebo Prototype | Modeled the two-level chassis, wheels and LiDAR in URDF/Xacro. Mapped the simulated environment using the prototype model. |
| Separate Gazebo Test Robot | Demonstrated autonomous navigation with Nav2 on a generic differential-drive model. |
| 6-DOF Robotic Arm | Built a physical prototype and modeled the arm in Gazebo. Integration with the mobile base is planned. |

## System Architecture

```mermaid
flowchart TD
    K["Laptop Keyboard"] -->|/cmd_vel| P["Raspberry Pi 5"]
    P -->|USB Serial Commands| M["STM32F411"]
    M -->|PWM and Direction| D["TB6612FNG Motor Driver"]
    D --> W["Left and Right Motors"]
    W -->|Encoder Pulses| M
    M -->|Wheel Feedback| P
    P -->|Encoder Counts| O["Wheel Odometry"]
    L["LD06 LiDAR"] -->|UART| R["LiDAR Driver on Raspberry Pi"]
    R -->|/scan| S["SLAM Toolbox"]
    O -->|/tf| S
    S -->|/map| V["RViz2 on Laptop"]
```

## Working Principle

### 1. Motion Control

The robot moves straight when both wheels turn at the same speed in the same direction. It turns by changing the speed of one wheel relative to the other.

The STM32 microcontroller uses encoder feedback to adjust the PWM signal for each motor and maintain the required wheel speed.

### 2. LiDAR-Based Mapping

Wheel odometry estimates how far the robot has moved and turned. The robot publishes this estimate on `/odom` and broadcasts the corresponding transform on `/tf`.

SLAM Toolbox uses that estimate to align successive laser scans and generate a 2D occupancy grid map.

When the robot revisits a familiar area, matching the scans can correct accumulated position errors.

### 3. Autonomous Navigation

Nav2 is used for robot localization, path planning and obstacle avoidance within a previously generated map.

Autonomous navigation has been demonstrated using a separate simulated robot model. Further development focuses on implementing and validating navigation on the physical prototype.

### 4. Robotic Arm Integration

The 6-DOF robotic arm is designed to perform object manipulation tasks.

The robotic arm has been developed as a physical prototype and modeled in Gazebo. Future integration with the mobile base will enable coordinated navigation and object manipulation.

## Hardware Specifications

| Component | Details |
| --- | --- |
| Onboard Computer | Raspberry Pi 5 |
| Microcontroller | STM32F411CEU6 |
| Motor Driver | TB6612FNG |
| Drive System | Differential Drive |
| Motors | Two DC Gear Motors with Encoders |
| Wheel Diameter | 40 mm |
| Wheel Separation | 220 mm |
| Range Sensor | LD06 360° 2D LiDAR |
| LiDAR Height | 140 mm in the simulation model |
| Robotic Arm | 6 Degrees of Freedom |

## Software and Development Tools

| Technology | Purpose |
| --- | --- |
| Ubuntu 24.04 | Operating System |
| ROS 2 Jazzy | Robot Communication and Integration |
| Gazebo Harmonic | Robot Simulation |
| RViz2 | Sensor and Map Visualization |
| SLAM Toolbox | Simultaneous Localization and Mapping |
| Nav2 | Autonomous Navigation |
| URDF / Xacro | Robot Modeling |
| STM32CubeIDE | Embedded Firmware Development |
| Python | ROS 2 Nodes and Serial Communication |
| Embedded C | Microcontroller Programming |
| SolidWorks | Mechanical Design |

## Experimental Results

### Motor Speed Control Test

A closed-loop motor speed control test was conducted with a target speed of 70 RPM.

| Motor | Target Speed | Measured Speed |
| --- | --- | --- |
| Left Motor | 70 RPM | 69.03 RPM |
| Right Motor | 70 RPM | 68.81 RPM |

Both motors achieved speeds close to the desired setpoint during bench testing.

## Project Progress

- [x] Mechanical design and prototype development
- [x] Raspberry Pi and ROS 2 configuration
- [x] STM32 motor control implementation
- [x] Encoder feedback integration
- [x] USB serial communication
- [x] Remote keyboard teleoperation
- [x] LiDAR integration
- [x] Wheel odometry implementation
- [x] Gazebo mobile robot simulation
- [x] SLAM-based 2D mapping
- [x] Nav2 demonstration using a generic simulation model
- [x] Robotic arm mechanical design
- [x] Robotic arm physical prototype
- [x] Robotic arm Gazebo simulation
- [ ] Consistent real-time mapping during physical movement
- [ ] Autonomous navigation on the physical robot
- [ ] Robotic arm integration with the mobile base
- [ ] Autonomous pick-and-place operations

## Future Developments

- Improve localization and mapping accuracy.
- Implement autonomous obstacle avoidance on the physical robot.
- Optimize motion control and path planning.
- Integrate the 6-DOF robotic arm with the mobile platform.
- Develop coordinated mobile manipulation capabilities.
- Implement vision-based object detection and identification.

## Project Status

🚧 **Under Development**

The project is currently progressing towards autonomous navigation on the physical robot and robotic arm integration.
