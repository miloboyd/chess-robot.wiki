# ♟️ Robotic Chess System – Shallow Orange

Welcome to the technical documentation for **Shallow Orange**, our autonomous chess-playing robotic system developed for **Robotics Studio 2** at UTS.

This Wiki serves as a complete guide for setup, usage, and debugging of the project. It includes hardware installation, software configuration, subsystem documentation, and troubleshooting.

> 🔧 This project is a work-in-progress and part of an ongoing sprint-based development cycle. This documentation reflects the **Sprint 4: Internal Trial Run** milestone.

---

## 🚀 Project Overview

The goal of this project is to create a robotic system capable of playing chess against a human opponent. The system:
- Detects the board state using an RGB camera and computer vision
- Computes the best move using a chess AI (Stockfish)
- Physically moves chess pieces using a UR3e robot arm and gripper
- Operates safely in an interactive environment with real-time feedback

The system is designed to be modular, allowing each subsystem to operate independently, and then be integrated for full functionality.

---

## 🧩 Subsystem Breakdown

| Subsystem | Description | Lead(s) |
|-----------|-------------|---------|
| 🧠 [AI Integration](./AI-Subsystem) | Uses Stockfish to compute best chess moves based on current board state (FEN input). | Finn Witney |
| 👁️ Vision System | Detects chessboard layout and piece positions, outputs a FEN string. | Sean Ealey |
| 🤖 Robot Arm Manipulation | Uses UR3e and RG2 Gripper to pick and place pieces based on move commands. | Milo Boyd |
| 🛑 Safety System | Dead man switch, E-stop, and turn toggling to ensure safe and turn-based gameplay. | Liam Calder |

---

## 🛠️ System Features

- Autonomous chess move generation and execution  
- Real-time computer vision board tracking  
- Configurable AI difficulty via GUI  
- Custom 3D printed chessboard for improved alignment  
- ROS2-based communication and coordination  
- Manual override and emergency safety protocols  

---

## 📦 Getting Started

To install and run the system, follow these sections:

- 🖥️ [Installation Guide](./Installation)
- ▶️ [Running the System](./Running-the-System)
- 🧠 [AI Subsystem](./Subsystem-2:-Ai)
- 👁️ Vision Subsystem *(coming soon)*
- 🤖 Robot Arm Subsystem *(coming soon)*
- 🛑 Safety Subsystem *(coming soon)*

---

## 🔍 Purpose of this Wiki

This Wiki is intended for:
- **Clients** reviewing or testing the system  
- **Developers** continuing the project  
- **Tutors/Coaches** evaluating subsystem progress during internal trial and final handover  

It provides:
- Clear installation and launch instructions  
- Subsystem-specific configurations and test instructions  
- Screenshots, expected behaviour, and troubleshooting help  

---

## 📅 Development Milestone: Sprint 4

> The current version reflects the state of the system during the **Sprint 4: Internal Trial Run**. Full integration is in progress, with each subsystem being independently testable.
