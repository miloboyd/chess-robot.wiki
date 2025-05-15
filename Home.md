🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥
# ♟️ Robotic Chess System – Shallow Orange
🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥

<br/><br/>

## 🚀 Project Overview 🚀 
**Shallow Orange** is our autonomous chess-playing robotic system developed for **Robotics Studio 2** at UTS.  
The system:
* Detects the board state via an RGB camera with computer vision  
* Calculates the optimal move using a chess AI (Stockfish)  
* Physically moves chess pieces using a UR3e robot arm and RG2 gripper  
* Operates safely with integrated manual override and real-time feedback  

This modular system allows each subsystem to operate independently and later integrate to form a fully functional solution.

<br/>

## 🧩 Subsystem Breakdown 🧩 

| **Subsystem**  | **Description**  | **Lead(s)**  |
| -------------- | ---------------- | ------------ |
| 👁️ [Vision System](./Subsystem-1:-Vision) | Detects chessboard layout and pieces; outputs FEN string. | Sean Ealey |
| 🧠 [AI Integration](./Subsystem-2:-Ai) | Uses Stockfish to compute the optimal move from FEN input. | Finn Witney |
| 🛑 [Safety System](./Subsystem-3:-Safety) | Implements dead man switch, E-stop, and turn-based toggling. | Liam Calder |
| 🤖 [Robot Arm Manipulation](./Subsystem-4:-Robot-Arm-Control) | Controls the UR3e and RG2 gripper to execute moves. | Milo Boyd |

<br/>

## 🛠️ System Features 🛠️ 
- Autonomous move generation and execution  
- Real-time vision tracking of the board  
- Adjustable AI difficulty via GUI  
- Custom 3D printed chessboard for precise alignment  
- ROS2-based communication and coordinated subsystem integration  
- Comprehensive safety and manual override protocols  

<br/>

## 📦 Getting Started 📦

To install, configure, and run the system, please refer to the following sections:

- 🖥️ [Installation Guide](./Installation)
- ▶️ [Running the System](./Running-the-System)
- 🏗️ [Physical Setup](./Physical-Setup)
- 👁️ [Vision Subsystem](./Subsystem-1:-Vision)
- 🧠 [AI Integration](./Subsystem-2:-Ai)
- 🛑 [Safety Subsystem](./Subsystem-3:-Safety)
- 🤖 [Robot Arm Manipulation](./Subsystem-4:-Robot-Arm-Control)

<br/>

🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥
