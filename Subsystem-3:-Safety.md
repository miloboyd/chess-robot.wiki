# Safety Subsection - Maintaining control over the robot via GUI

<br/><br/>


## 💡 Overview 💡 
**The** Safety subsystem incorporates a GUI and ROS2 topics to ensure that the human operator maintains control over the movement of the robot at all times. 3 different safety systems operate at once within the GUI:
* A software E-Stop,
* A Keyboard operated Dead Man's Switch, and
* A human-robot turn switch.

This subsystem integrates with:
* **AI chessbot** - the GUI sends the operators chosen bot difficulty to the stockfish bot to initialise the game at the chosen difficulty.
* **Robot arm control** - Using ROS2 topics, the GUI can command the robot arm controller to pause or cancel movement at any moment during movement execution.

<br/>

## 🔩 Inputs & Outputs 🔩 

| Type  | Source | Description |
| ------------- | ------------- |  ------------- |
| Input  | Human Interaction | The human clicks buttons on the GUI |
| Process  | ROS2 Topic Publishers | certain topics are published to corresponding with the related button press |
| Output  | Robot Arm  | The arm pauses movement while DMS is released, terminates current and planned movement when E-Stop is pressed, and prevents movement of the robot arm while the turn is set to the Human's |

<br/>

## 🚀 Dependencies 🚀 

### Hardware
* Computer running on Linux
* * UR3e + RG2 Gripper

### Software

| Name  | Version |
| ------------- | ------------- |
| Python  | 3.13+  |
| ROS2  | Humble  |

### C++ Libraries
| Name |
| rclcpp |
| std_msgs |
| std_srvs |
| Qt5 |


## 📋 GUI Layout and Button Guide 📋 
![image](https://github.com/user-attachments/assets/9bc030d5-8210-4c61-9795-6746c24e7dbd)


<br/>

