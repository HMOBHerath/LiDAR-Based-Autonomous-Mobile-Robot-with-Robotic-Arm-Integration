# LiDAR-Based Autonomous Mobile Robot with Robotic Arm Integration

## Project Overview

This project focuses on developing a LiDAR-based autonomous mobile robot capable of indoor mapping, localization, navigation and object manipulation.

The system integrates a Raspberry Pi 5, STM32 microcontroller and LD06 LiDAR using ROS 2 Jazzy. A differential-drive mechanism provides robot mobility, while SLAM Toolbox enables 2D environmental mapping.

The long-term objective is to integrate a 6-DOF robotic arm with the mobile platform to perform autonomous pick-and-place operations.

## Physical Prototype and Simulation

| Physical Prototype | Gazebo Simulation |
|:---:|:---:|
| <img src="images/prototype.jpeg" width="400"> | <img src="images/simulation.png" width="400"> |

## Key Features

- Differential-drive mobile robot
- LiDAR-based 2D environmental mapping
- Simultaneous Localization and Mapping (SLAM)
- Real-time sensor visualization using RViz2
- Wireless keyboard teleoperation
- Closed-loop motor speed control
- Encoder-based wheel odometry
- USB serial communication between Raspberry Pi and STM32
- Gazebo simulation and URDF modeling
- Autonomous navigation using Nav2 in simulation

## System Architecture

```mermaid
flowchart TD
    A[Laptop] -->|ROS 2| B[Raspberry Pi 5]
    C[LD06 LiDAR] -->|UART| B
    B -->|USB Serial| D[STM32F411]
    D -->|PWM| E[TB6612FNG Motor Driver]
    E --> F[DC Motors]
    F --> G[Wheel Encoders]
    G -->|Feedback| D
    D -->|Encoder Data| B
    B --> H[SLAM Toolbox]
    H --> I[2D Occupancy Grid Map]
    I --> J[RViz2]
```

## Hardware Components

| Component | Description |
|---|---|
| Raspberry Pi 5 | High-level processing and ROS 2 communication |
| STM32F411CEU6 | Low-level motor control and encoder processing |
| LD06 LiDAR | 360° environmental scanning |
| TB6612FNG | Dual-channel DC motor driver |
| DC Gear Motors | Differential-drive locomotion |
| Wheel Encoders | Speed measurement and odometry |
| Acrylic Chassis | Two-layer mechanical structure |
| Buck Converter | Voltage regulation |

## Software and Development Tools

| Technology | Purpose |
|---|---|
| Ubuntu 24.04 | Operating system |
| ROS 2 Jazzy | Robot communication and integration |
| Gazebo Harmonic | Robot simulation |
| RViz2 | Sensor and map visualization |
| SLAM Toolbox | Simultaneous localization and mapping |
| Nav2 | Autonomous navigation |
| URDF / Xacro | Robot modeling |
| STM32CubeIDE | Embedded firmware development |
| Python | ROS 2 nodes and serial communication |
| Embedded C | Microcontroller programming |
| SolidWorks | Mechanical design |

## Mechanical Specifications

| Parameter | Value |
|---|---|
| Drive Configuration | Differential Drive |
| Wheel Diameter | 40 mm |
| Wheel Separation | 220 mm |
| LiDAR Height | 140 mm (simulation model) |
| Number of Driving Wheels | 2 |
| Chassis Structure | Two-layer design |

## Working Principle

### 1. Motor Control and Odometry

The STM32 microcontroller controls the DC motors using PWM signals through the TB6612FNG motor driver.

Wheel encoders provide feedback to maintain the required motor speed using closed-loop control. Encoder measurements are also used to estimate the robot's position and orientation through differential-drive odometry.

### 2. LiDAR-Based Mapping

The LD06 LiDAR continuously scans the surrounding environment and measures distances to nearby objects.

SLAM Toolbox combines LiDAR measurements with wheel odometry to estimate the robot's position while simultaneously generating a 2D occupancy grid map.

### 3. Simulation and Autonomous Navigation

The robot prototype is modeled using URDF and Xacro and simulated in Gazebo.

Autonomous navigation has been demonstrated using Nav2 with a separate simulated robot model. The next stage involves adapting and validating navigation on the physical prototype.

### 4. Robotic Arm Integration

A 6-DOF robotic arm is being developed to extend the capabilities of the mobile platform.

The planned integration will enable the robot to navigate to a target location and perform object manipulation tasks.

## Experimental Results

A closed-loop motor speed control test was conducted with a target speed of 70 RPM.

| Motor | Target Speed | Measured Speed |
|---|---|---|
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
- [x] Gazebo robot simulation
- [x] SLAM-based 2D mapping
- [x] Nav2 demonstration using a generic simulation model
- [ ] Consistent real-time mapping during physical movement
- [ ] Autonomous navigation on the physical robot
- [ ] Robotic arm integration
- [ ] Autonomous pick-and-place operations

## Future Developments

- Improve localization and mapping accuracy
- Implement autonomous obstacle avoidance on the physical robot
- Optimize motion control and path planning
- Integrate the 6-DOF robotic arm
- Develop coordinated mobile manipulation capabilities
- Implement vision-based object detection and identification

## Project Status

🚧 **Under Development**

This project is currently progressing towards autonomous navigation and robotic arm integration on the physical platform.
