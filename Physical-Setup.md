# 🧱 Physical Setup Guide

This page outlines how to physically set up the chessboard, camera, and UR3e robot for the Shallow Orange robotic chess system. Precise setup is critical to ensure accurate vision detection and successful arm movement.

---

## 📦 Included Components

- 4x 3D printed **chessboard quadrants** (30 cm × 30 cm total)
- 1x **alignment board** (acts as a frame for the quadrants)
- 16x **custom black chess pieces**
- 16x **custom white chess pieces**
- 1x **tripod-mounted RGB camera** (Intel RealSense D435 or equivalent)
- 1x **UR3e robot arm** with **RG2 gripper**

---

## 🧭 Board Setup Instructions

1. **Place the alignment board** securely on the UR3e bench.
   - Ensure the corners are flush with bench edges for consistent coordinate mapping.
2. **Fit all 4 quadrants** into the alignment board in the correct orientation.
   - Use the printed alignment markings to ensure proper order and rotation.
3. **Place all white pieces** on the board.
   - Important: Ensure the **white queen is on the white square**.
4. **Place all black pieces** on the opposite side.
   - The **black queen should be on the black square**.
5. Double-check that each piece is seated fully inside its **3D printed indent** for consistent detection and gripping.

---

## 📸 Camera Setup

1. Mount the **RGB camera** (e.g. RealSense D435) securely on a tripod.
2. Position the camera **directly overhead**, centered over the 30 cm × 30 cm chessboard.
   - Recommended height: **40–50 cm** above the board
   - Use a level or laser to ensure minimal tilt
3. Adjust camera angle in software if needed (via `realsense-viewer`) to ensure:
   - Full board fits in frame
   - Minimal perspective distortion
   - Uniform lighting and minimal shadows

---

## 🤖 UR3e Robot Arm Setup

1. Power on and connect the **UR3e robot** and **RG2 gripper** to the host PC.
2. Launch URCap drivers or ROS2 bridge for robot control.
3. Home the robot and define a fixed origin point based on the board’s position.
4. Ensure:
   - The robot can **reach all playable squares**
   - There's **clearance** between the gripper and camera frame during movement
   - The gripper opens wide enough to grasp custom pieces without slipping

---

## 🧪 Setup Checklist

- [ ] Alignment board placed and quadrants in correct order  
- [ ] Chess pieces placed with queens on correct color  
- [ ] Camera mounted, overhead, and calibrated  
- [ ] Entire board visible with minimal distortion  
- [ ] UR3e positioned to reach full grid without collisions  

---

## 📸 Recommended View

> _(Optional: Insert image here of your physical setup from the top-down view, including labels for camera, board, robot, etc.)_

---

Let me know if you'd like a printable version of this page for lab setup, or if you want a companion calibration/test page for verifying detection and reachability.
