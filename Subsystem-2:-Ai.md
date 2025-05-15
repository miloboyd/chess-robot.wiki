# AI Subsystem - Stockfish Integration

## Overview
**The** Ai subsystem interprets the current chessboard state using FEN strings and returns an optimal move using the Stockfish chess library. It serves as the core decision making unit of the robotic chess system.

This subsystem integrates with:
* **Vision system** - for receiving real time board state (FEN)
* **Robot arm control** - for executing the chosen move
* **GUI** - for adjusting the AI difficulty

## Inputs & Outputs

| Type  | Source | Description |
| ------------- | ------------- |  ------------- |
| Input  | Vision Subsystem  | FEN string representing current boards   |
| Process  | Stockfish  | Evaluate best move from input  |
| Output  | Robot Arm  | Move in algebraic notation (eg e2e4)  |

## Dependencies

### Hardware
* No hardware specifically related to AI subsystem, however it interacts with:
* * UR3e + RG2 Gripper
* * RGBD Camera
* * Custom chessboard

### Software

| Name  | Version |
| ------------- | ------------- |
| Python  | 3.13+  |
| ROS2  | Humble  |
| Stockfish Python  | pypi.org/project/stockfish  |

## Installation
To install the requirements for the AI subsystem please copy the following commands


### Install Stockfish

'''
sudo apt install stockfish
pip install stockfish
'''

## Configurable Parameters



