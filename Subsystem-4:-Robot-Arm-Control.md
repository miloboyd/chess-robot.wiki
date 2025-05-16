# 🤖 Robot Manipulation Subsystem – Robot Arm Control

<br/><br/>

## 💡 Overview 💡 
The Robot Manipulation subsystem interprets a string from the AI subsystem advising a chess move, executing the movement stages in order to pick and place the chess pieces through the use of a ur3e robot arm and onRobot Gripper.

This subsystem integrates with:
* **AI Subsystem** - receiving robot movement parameters.
* **GUI** - Extracting robot movement information to display through UI. 
* **Vision Subsystem** - Communicating to vision system when turn has ended. 

<br/>

## 🔩 Inputs & Outputs 🔩 

| Type  | Source | Description |
| ------------- | ------------- |  ------------- |
| Input  | AI subsystem  | string representing piece movement parameters |
| Process  | Robot Arm  | Perform pick and place operations on chess board |
| Output  | Vision subsystem  | Notify system of initiation of player turn |

<br/>

## 🚀 Dependencies 🚀 

### Hardware
* UR3e Robot Arm
* Onrobot RG2 Gripper
* Custom chessboard and chess pieces

### Software

| Name  | Version |
| ------------- | ------------- |
| Python  | 3.13+  |
| ROS2  | Humble  |

- [Universal Robot ROS2 Driver](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/tree/humble) - humble branch
    - [GZ ROS2 Control](https://github.com/ros-controls/gz_ros2_control/tree/humble) - humble branch (optional if complications arise through UR Driver
- [UR OnRobot ROS2 Driver](https://github.com/tonydle/UR_OnRobot_ROS2), which requires:
    - [OnRobot ROS2 Description](https://github.com/tonydle/OnRobot_ROS2_Description)
    - libnet1-dev (for Modbus TCP/Serial)
    - [Modbus](https://github.com/Mazurel/Modbus) C++ library (included as a submodule)
- [MoveIt Humble](https://moveit.picknik.ai/humble/doc/tutorials/getting_started/getting_started.html) 

<br/>

## 👾 Installation 👾 

```bash
# Create the workspace
mkdir -p ~/ur_ws/src

# Clone and install required packages
cd ~/ur_ws/src
git clone .... provided links above

# Build the workspace
cd ~/ur_ws
colcon build --symlink-install --packages-select rs2

# Source the workspace
source install/setup.bash
```

<br/>

## 💣 Troubleshooting 💣 
Below are some common issues that arise and their solutions.

**Robot Not Connecting**
- Verify the robot IP address
- Check if the robot is powered on and in Remote Control mode
- Ping the robot: `ping 192.168.0.250` (example IP address)

**Move Group Not Planning**
- Check if the robot is in an error state
- Verify joint states are being published: `ros2 topic echo /joint_states`
- Check for collisions in the planning scene

**MoveIt not working**
- Check that you have properly built the workspace and sourced after changes

```bash
colcon build --symlink-install --packages-select ~/path_to_workspace/..
source install/setup.bash
```


