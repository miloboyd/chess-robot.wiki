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

Header 1  Header 2  Header 3
--------  --------  --------
Data 1    Data 2    Data 3
Data 4    Data 5    Data 6
Data 7    Data 8    Data 9

## Installation
### Install Stockfish
## Configurable Parameters



