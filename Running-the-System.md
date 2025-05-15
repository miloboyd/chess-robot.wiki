🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥 
# ▶️ Running the System – Shallow Orange ♟️  
🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥 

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

<br/>

this will launch the game, initialise the board and start the game with the player being white.
it is currently configured in sim mode which doesn't use camera inputs for piece detection, insead the user
must manually enter the piece positions using a gui. click the squares to toggle between white, black and empty.

<br/>

If not using robot yet the code will wait for a response from the robot indicating that it has completed its move, if you don't have the robot
working then send this command to a terminal window and the code will progress.

`ros2 topic pub --once /move_complete std_msgs/Bool '{data: true}'`

<br/>

You will then need to manually enter the new piece position as entered by the ai in the CLI as camera is disabled.

The program will then loop until game finished.
