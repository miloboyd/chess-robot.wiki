🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥  
# ▶️ Running the System – Shallow Orange ♟️  
🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥  

<br/><br/>

## 💡 Overview 💡  

This guide walks you through how to **run the Shallow Orange robotic chess system** after setup.  
Each subsystem must be launched in order to enable full integration between **Vision**, **AI**, **Robot Arm**, and **Safety Control**.  

<br/>

## 🧠 Current Testing 🧠

How to run the GAME!!
<br/>
Firstly enter the below snippet into a terminal:
`ros2 run rs2 chess_core.py`

Then when needed this:
`ros2 topic pub --once /move_complete std_msgs/Bool '{data: true}'`
