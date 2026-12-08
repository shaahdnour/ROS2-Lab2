# Lab 2 — Robotic Arm: URDF, Simulation and Hardware Control

## Team Members

| Name | ID |
|Shahd Ahmed Abdelmaguid |9369 |
|Logina Alaa Mohamed |9318 |
|Youssef Tharwat |9370 |

## Project Overview

This project implements a four-degree-of-freedom robotic arm using ROS 2 Jazzy. The arm is modeled using URDF/Xacro, simulated in Gazebo Harmonic, and visualized in RViz2.

A Python-based graphical user interface provides manual joint control through ROS 2 trajectory messages. The same trajectory commands are transmitted to an Arduino Nano through a serial communication node, allowing the first two joints to operate on the physical prototype simultaneously with the simulated arm.

## Robotic Arm Model

The robot consists of four revolute joints connecting the base, arm links and end effector. The model follows the dimensions specified in the assignment.

| Component | Dimension |
| Base height | 80 mm |
| L1 | 120 mm |
| L2 | 150 mm |
| L3 | 90 mm |
| End effector | 60 mm |

The robot description includes visual, collision and inertial properties. Joint trajectory control is implemented using ros2_control, while the joint states are used by robot_state_publisher to maintain the corresponding TF transformations in RViz2.

## Repository Structure

```text
.
├── README.md
├── src/
│   ├── arm_description/
│   ├── arm_simulation/
│   ├── arm_controller/
│   └── arm_hardware/
└── firmware/
    ├── arm_firmware/
```

## ROS 2 Packages

| Package | Description |
|---|---|
| arm_description | Robot description, URDF model and RViz configuration. |
| arm_simulation | Gazebo environment, simulation model, controller configuration and launch files. |
| arm_controller | Joint trajectory publisher and graphical user interface for manual control. |
| arm_hardware | Serial communication node and integrated hardware launch configuration. |

## System Architecture

```text
                  Manual Control GUI
                          |
                          v
        /arm_controller/joint_trajectory
                  /               \
                 v                 v
       Joint Trajectory       Serial Bridge
          Controller               |
                 |                 v
                 v            Arduino Nano
              Gazebo               |
                 |                 v
          /joint_states        SG90 Servos
                 |
                 v
       Robot State Publisher
                 |
                 v
               RViz2
```

## ROS 2 Interfaces

| Topic | Message Type |
|---|---|
| `/arm_controller/joint_trajectory` | `trajectory_msgs/msg/JointTrajectory` |
| `/joint_states` | `sensor_msgs/msg/JointState` |
| `/robot_description` | `std_msgs/msg/String` |
| `/tf` | `tf2_msgs/msg/TFMessage` |
| `/tf_static` | `tf2_msgs/msg/TFMessage` |

Joint commands are published in radians together with the desired movement duration. The simulation controller and hardware bridge subscribe to the same trajectory topic.

## Hardware Implementation

The physical prototype implements the first two joints of the simulated robotic arm using two SG90 servo motors controlled by an Arduino Nano.

### Hardware Components

- Arduino Nano
- Two SG90 servo motors
- External regulated 5 V power supply
- Breadboard and connecting wires
- USB serial connection

### Pin Configuration

| Connection | Function |
| Arduino D9 | Joint 1 servo signal |
| Arduino D10 | Joint 2 servo signal |
| Arduino GND | Common ground |
| External 5 V | Servo power supply |
| External GND | Servo ground |

The servos are powered externally, with a common ground between the power supply and Arduino.

### Serial Communication

Communication between ROS 2 and the Arduino is implemented using USB serial and the Python pyserial library.

| Parameter | Value |
|---|---|
| Baud rate | 115200 |
| Default serial port | `/dev/ttyUSB0` |
| Message format | ASCII, comma-separated |
| Servo command range | 0–180° |
| Home position | 90° |
| Movement duration | 500–10000 ms |

The transmitted message has the following format:

```text
servo1_angle,servo2_angle,duration_ms
```

Each message is terminated by a newline.

For example:

```text
120,60,500
```

The serial bridge converts ROS joint angles from radians to degrees, applies the configured direction and offset, and constrains the resulting servo commands to the permitted range.

The conversion is defined as:

```text
servo_angle = offset + direction × joint_angle_deg
```

The default offset is 90° for both servos.

The Arduino firmware parses the received commands and interpolates the servo positions over the specified movement duration. Serial acknowledgement and completion messages are returned to the ROS 2 node.

## Software Requirements

- Ubuntu 24.04
- ROS 2 Jazzy
- Gazebo Harmonic
- RViz2
- ros2_control and ros2_controllers
- gz_ros2_control
- ros_gz
- Xacro
- Python 3
- pyserial
- Tkinter
- Arduino IDE and Servo library

## Build

From the root of the cloned repository:

```bash
source /opt/ros/jazzy/setup.bash

sudo apt install python3-serial python3-tk

rosdep install --from-paths src --ignore-src -r -y

colcon build --symlink-install

source install/setup.bash
```

## Running the Project

### Simulation

```bash
source /opt/ros/jazzy/setup.bash
source install/setup.bash

ros2 launch arm_simulation full_system.launch.py
```

This launches Gazebo, RViz2, the required controllers and the manual control interface.

### Simulation and Hardware

Upload `firmware/arm_firmware/arm_firmware.ino` to the Arduino Nano and connect the board through USB.

```bash
source /opt/ros/jazzy/setup.bash
source install/setup.bash

ros2 launch arm_hardware hardware_system.launch.py \
    port:=/dev/ttyUSB0 dry_run:=false
```

The serial port can be changed according to the connected board.

The graphical interface provides individual joint angle adjustment, movement duration selection and a home position command.

## Results

The implemented system provides simultaneous control of the robotic arm in Gazebo, RViz2 and the two-servo physical prototype through a common ROS 2 trajectory interface.

The physical prototype reproduces the commanded motion of joints 1 and 2, while the remaining joints are represented in simulation. Physical servo control is open-loop, and the joint states displayed in RViz2 originate from the simulation.

## References

- ROS 2 Jazzy Documentation
- Gazebo Harmonic Documentation
- ROS 2 Control Documentation
- Arduino Servo Library
- Design of mechatronics system — Lab 2 Assignment
