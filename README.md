# amr_teleop

![ROS 2 Humble](https://img.shields.io/badge/ROS_2-Humble-22314E?style=flat-square&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-Ignition_Fortress-F58220?style=flat-square&logo=gazebo&logoColor=white)
![ros2_control](https://img.shields.io/badge/Control-ros2__control-0F766E?style=flat-square)
![URDF/Xacro](https://img.shields.io/badge/Model-URDF_%2F_Xacro-374151?style=flat-square)

Simulation bringup, robot description, `ros2_control` interface, and teleoperation package for a differential-drive warehouse Autonomous Mobile Robot (AMR) in **Gazebo Ignition (Fortress)** and **ROS 2 Humble**.

This package serves as the hardware simulation and sensor bridge foundation for the companion autonomy stack: [`amr_navigation_sim`](https://github.com/dhushyanth01/amr_navigation_sim).

---

## Architecture & Components

| Component | Description |
| :--- | :--- |
| **Robot Description (URDF/Xacro)** | Modular Xacro files defining chassis geometry, differential-drive kinematics, sensor frames, and dynamic TF toggling. |
| **Simulation Bringup & Bridge** | Launch pipeline managing `robot_state_publisher`, Gazebo Ignition world spawning, and `ros_gz_bridge` topic translation. |
| **Control Interface (`ros2_control`)** | Configured `ros2_control` hardware interface and differential-drive controller for velocity command execution (`cmd_vel`). |
| **Integrated Sensor Suite** | Simulated **2D LiDAR** (`/scan`), **IMU** (`/imu`), and **Wheel Odometry** (`/odom`) bridged directly into ROS 2 topics. |
| **Teleoperation** | Real-time manual control interface for driving the AMR in simulation and validating odometry/TF trees. |

---

## Prerequisites

- **OS:** Ubuntu 22.04 LTS
- **ROS 2:** Humble Hawksbill
- **Simulator:** Gazebo Ignition (Fortress)

Install the required ROS 2 packages:
```bash
sudo apt update && sudo apt install -y \
  ros-humble-ros-gz \
  ros-humble-ros2-control \
  ros-humble-ros2-controllers \
  ros-humble-xacro \
  ros-humble-teleop-twist-keyboard
