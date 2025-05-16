# 🤖 Robotic Chess System – Shallow Orange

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
    - [GZ ROS2 Control](https://github.com/ros-controls/gz_ros2_control/tree/humble) - humble branch
- [UR OnRobot ROS2 Driver](https://github.com/tonydle/UR_OnRobot_ROS2), which requires:
    - [OnRobot ROS2 Description](https://github.com/tonydle/OnRobot_ROS2_Description)
    - libnet1-dev (for Modbus TCP/Serial)
    - [Modbus](https://github.com/Mazurel/Modbus) C++ library (included as a submodule)
- [MoveIt Humble](https://moveit.picknik.ai/humble/doc/tutorials/getting_started/getting_started.html) 

<br/>

## 👾 Installation 👾 
To install the requirements for the AI subsystem please copy the following commands
### Install Stockfish

`sudo apt install stockfish`

`pip install stockfish`

<br/>

## 📋 Configurable Parameters 📋 
The Ai subsystem is making the **Skill Level** adjustable. The skill level can be adjusted via the GUI before the match begins and will impact the results calculated on a scale from 1-20 with the higher number relating to a more advanced move generated.

<br/>

## 💣 Troubleshooting 💣 
Below are some issues that could occur and their solutions.

| Problem  | Fix |
| ------------- | ------------- |
| Ai returns no move  | Check **FEN** string format  |
| Move returned is invalid  | Validate inputted FEN matches actual board  |
| No response from Ai  | Confirm Stockfish is installed  |
| Ai not receiving FEN  | Check vision system is sending it a valid FEN string  |


