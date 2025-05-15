# AI Subsystem - Stockfish Integration

## Overview
The Ai subsystem interprets the current chessboard state using FEN strings and returns an optimal move using the Stockfish chess library. It serves as the core decision making unit of the robotic chess system.

This subsystem integrates with:
*** Vision system **- for receiving real time board state (FEN)
*** Robot arm control** - for executing the chosen move
*** GUI - for adjusting** the AI difficulty
## Inputs & Outputs

| Type  | Source | Description |
| ------------- | ------------- |
| Input  | Vision Subsystem  | FEN string representing current boards   |
| Process  | Stockfish  | Evaluate best move from input  |
| Output  | Robot Arm  | Move in algebraic notation (eg e2e4)  |
## Dependencies
### Hardware
### Software
## Installation
### Install Stockfish
## Configurable Parameters



| Left-aligned | Center-aligned | Right-aligned |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |


