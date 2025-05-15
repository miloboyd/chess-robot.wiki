🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥
# 🧱 Physical Setup Guide – Hardware Positioning
🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥

<br/><br/>

## 📦 Included Components 📦

The following physical components are used to assemble the play area and enable consistent chesspiece detection and movement:

- 🟫 4x 3D printed **chessboard quadrants** (total area: 30 cm × 30 cm)  
- 🧱 1x **alignment board** (frame for quadrant placement)  
- ♟️ 16x **custom white chess pieces**  
- ♟️ 16x **custom black chess pieces**  
- 📷 1x **tripod-mounted RGBD camera** (Intel RealSense D435 or similar)  
- 🤖 1x **UR3e robot arm** with **RG2 gripper**

<br/>

## 🧭 Board Setup Instructions 🧭

Follow these steps to assemble the board in a consistent and accurate layout:

1. **Place the alignment board** on the UR3e bench surface.  
   ➤ Corners must align with the bench edges to maintain coordinate origin consistency.  
2. **Insert all 4 quadrants** into the alignment board.  
   ➤ Use the **markings on the back** to ensure correct quadrant order and orientation.  
3. **Place white pieces** on their starting squares.  
   ➤ ✅ Ensure the **white queen is placed on a white square**.  
4. **Place black pieces** on the opposing side.  
   ➤ ✅ Ensure the **black queen is placed on a black square**.  
5. Confirm that each piece sits **fully inside the printed indents**.  
   ➤ This ensures consistent vision detection and reliable gripping.

<br/>

## 📸 Camera Setup 📸

1. Mount the **RealSense D435 camera** on a tripod.  
2. Position the camera to face **from behind the white player’s side**, slightly off-centre to align with the lens placement.  
3. Ensure it is:
   - 🔁 **Centered over the full 30 cm × 30 cm chessboard**
   - 📏 At a height of **40–50 cm**
   - 📐 As perpendicular as possible for minimal distortion  

💡 *Tip: Use `realsense-viewer` to verify the camera frame and crop the view to the board area.*

<br/>

## 🤖 UR3e Robot Arm Setup 🤖

1. Mount and connect the **UR3e robot** and **RG2 gripper** to your host PC.
2. Home the robot and align the base coordinate frame with the chessboard origin (bottom-left corner of white side).
3. Confirm:
   - Arm reachability across all 64 squares  
   - Gripper clearance above camera and board  
   - Smooth pathing with no risk of camera collision  

> 📏 Use calibration scripts or manual jogging to verify key pickup and drop points.

<br/>

## ✅ Setup Checklist ✅

Use this list to verify correct setup before each run:

- [ ] 🟫 Alignment board placed and quadrants locked in correct order  
- [ ] ♟️ Chess pieces arranged correctly (queens on correct colour)  
- [ ] 📷 Camera mounted, centered, and level  
- [ ] 🗺️ Entire board visible in camera feed with minimal perspective distortion  
- [ ] 🤖 UR3e can reach all squares with clearance  

