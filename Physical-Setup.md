🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥
# 🧱 Physical Setup Guide – Hardware Positioning
🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥🔥

<br/><br/>

## 📦 Included Components 📦

The following physical components are used to assemble the play area and enable consistent chesspiece detection and movement:

- 4x 3D printed **chessboard quadrants** (total area: 30 cm × 30 cm)  
- 1x **alignment board** (frame for quadrant placement)  
- 16x **custom white chess pieces**  
- 16x **custom black chess pieces**  
- 1x **tripod-mounted RGBD camera** (Intel RealSense)  
- 1x **UR3e robot arm** with **RG2 gripper**
- 1x **Linux Computer**

<br/>

## 🧭 Board Setup Instructions 🧭

Follow these steps to assemble the board in a consistent and accurate layout:

1. **Place the alignment board** on the UR3e bench surface.  
    Corners must align with the bench edges to maintain coordinate origin consistency.  
<img src="https://github.com/user-attachments/assets/e466f82f-9960-4c4a-9cb7-ef7e1ac70942" width="500" height="500">
<img src="https://github.com/user-attachments/assets/53e86532-78ce-461e-8424-c4b95b7c193a" width="500" height="500">


2. Ensure all quadrant locating holes are cleared of any objects.   
<img src="https://github.com/user-attachments/assets/094e3818-9360-4a38-b8c2-0fa4ee583d4a" width="500" height="500">

3. **Insert all 4 quadrants** into the alignment board.  
    Use the **markings on the back** to ensure correct quadrant order and orientation.  
<img src="https://github.com/user-attachments/assets/ac31a5c5-a192-4736-a5db-26ae87770689" width="500" height="500">

<img src="https://github.com/user-attachments/assets/86adbba4-a2e0-4bf0-8d6b-df4d7a5105c0" width="500" height="500">


4. **Place white pieces** on their starting squares.  
    Ensure the **white queen is placed on a white square**. 

 
5. **Place black pieces** on the opposing side.  
    Ensure the **black queen is placed on a black square**.  
<img src="https://github.com/user-attachments/assets/9129bb0d-11ff-43e8-9005-3e2431762cb7" width="500" height="500">


6. Confirm that each piece sits **fully inside the printed indents**.  
    This ensures consistent vision detection and reliable gripping.

<br/>

## 📸 Camera Setup 📸

1. Mount the **RealSense camera** on a tripod.  
2. Position the camera to face **from behind the white player’s side**, slightly off-centre to align with the lens placement.  
3. Ensure it is:
   - **Centered over the full 30 cm × 30 cm chessboard**
   - At a height of **40–50 cm**
   - As perpendicular as possible for minimal distortion  
![front_with_cam](https://github.com/user-attachments/assets/f89718ed-d4f6-4805-a6b3-a4a9baf4392a)
![top_with_cam](https://github.com/user-attachments/assets/187560c2-c844-4f13-8a27-a98db0cc7363)


<br/>


## ✅ Setup Checklist ✅

Use this list to verify correct setup before each run:

- [ ] Alignment board placed and quadrants locked in correct order  
- [ ] Chess pieces arranged correctly (queens on correct colour)  
- [ ] Camera mounted, centered, and level  
- [ ] Entire board visible in camera feed with minimal perspective distortion  
- [ ] UR3e can reach all squares with clearance  

