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

### Topics and Services

* E-Stop - `ur3/estop`
* Dead Man's Switch - `ur3/dms`
* Turn Indicator - `ur3/turn`
* Difficulty Slider - `ur3/diff`
* Start Service - `ur3/start_signal`

<br/>

## 🚀 Dependencies 🚀 

### Hardware
* Computer running on Linux
* UR3e + RG2 Gripper

### Software

| Name  | Version |
| ------------- | ------------- |
| Python  | 3.13+  |
| ROS2  | Humble  |

### C++ Libraries
Name:
* rclcpp 
* std_msgs
* std_srvs
* Qt5 


## 📋 GUI Layout and Button Guide 📋 
![image](https://github.com/user-attachments/assets/9bc030d5-8210-4c61-9795-6746c24e7dbd)

* **Dead Man's Switch** - Operated using the 'Spacebar' key on the keyboard. During the Robot's turn, this must be constantly held down to enable movement. If it is released, the robot will pause its movement until the DMS is held down once more.
* **E-Stop** - Operated by clicking the GUI 'Emergency Stop' button. If this is pressed, the robot will immediately halt current and planned movement. The system will need to be reset in order to continue operation. As the name and effect suggest, this is an emergency-use only button.
* **Turn** - Operated by clicking the GUI 'Turn' button. While this button is green and displays 'Human Turn', the robot is prevented from moving. The player concludes their turn by pressing this button, and gives robot permission to move and execute its turn. The robot will automatically switch the turn back to the player's once it has concluded its turn.
* **Difficulty** - Operated by clicking and dragging the slider on the GUI. This slider is set to the desired difficulty level before the game is started. 
* **Start** - Operated by pressing the GUI 'Start' Button. This publishes a start service call that enables the operations of the other subsystems


<br/>

