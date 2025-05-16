# ♟️ Chess Vision and Control System - Functional Overview

---

## 📁 Modules Overview

- [[chess_core.py]]: ROS2 game controller node
- [[python_chess3.py]]: Chessboard analysis and logic backend
- [[square_processing.py]]: OpenCV utilities for edge and piece detection


---

## 🧩 Function Input/Output Summary

### 🔷 `chess_core.py`

| Function                          | Input                                                    | Output                                               |
|-----------------------------------|-----------------------------------------------------------|------------------------------------------------------|
| `check_move()`                    | Uses camera images                                        | SAN move (e.g., `'e4'`)                             |
| `check_move_sim()`               | Manual GUI-based board input                             | SAN move (e.g., `'e4'`)                             |
| `update_board(move)`             | Move in SAN (e.g., `'e4'`)                               | `True` if game is over                              |
| `get_ai_move()`                  | Internal board state (FEN)                               | Move string like `'e2e41'`                          |
| `send_move_to_robot(move_str)`   | ROS string message (e.g., `'e2e41'`)                     | Publishes to `/send_move` topic                     |
| `check_robot_completed()`        | None                                                     | Boolean flag                                        |
| `run_game()` / `run_game_simulated()` | None                                                 | `True` if game is over                              |
| `manually_select_chess_pieces()` | Optional 8×8 array                                       | Updated array with -1 = black, 0 = empty, 1 = white |

---

### 🔷 `python_chess3.py`

| Function                                | Input                                                       | Output                                                           |
|-----------------------------------------|--------------------------------------------------------------|------------------------------------------------------------------|
| `analyze_chessboard()`                  | Image path, calibration/corners flags                       | (8×8 board array, corners)                                      |
| `analyze_binary_board_state()`         | `game` object, 8×8 board array                              | Dict with move, FEN, PGN, visual ASCII board                    |
| `update_board()`                        | 8×8 array, optional forced turn                             | PGN move (e.g., `'1. e4'`)                                      |
| `detect_move()`                         | 8×8 board array                                              | Detected move object or `None`                                  |
| `process_move()`                        | New board array                                              | Detected move in PGN format                                     |
| `get_pgn()`                             | None                                                         | Full PGN string                                                 |

---

### 🔷 `square_processing.py`

| Function                   | Input                            | Output                                                                  |
|----------------------------|-----------------------------------|-------------------------------------------------------------------------|
| `process_image()`          | Image path (str)                  | Canny edge-detected image (OpenCV matrix)                              |
| `detect_contours()`       | Image path (str)                  | Displays contours; no return                                           |
| `detect_contours2()`      | Image path (str)                  | Draws/returns non-rectangular contours                                 |
| `find_center_of_mass()`   | OpenCV image (np.ndarray)         | Draws center dots on shapes                                            |
| `detect_chess_piece()`    | Image path (str)                  | `(bool, str, np.ndarray)` → (detected, color, annotated image)         |

---

## 🔁 System Flow Summary

1. **Image Input**: From ROS camera topic `/camera`
2. **Move Detection**: `check_move()` detects changes using vision
3. **AI Move**: `get_ai_move()` uses Stockfish to plan a move
4. **Send Move**: `send_move_to_robot()` publishes it via ROS
5. **Wait for Robot**: `/move_complete` message triggers next step
6. **Update Board**: Board state is re-evaluated and updated
7. **Repeat**: Alternating turns until game over

---

