# 🧱 Physical Setup Guide – Hardware Positioning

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

## UR3e Setup
1. Power on the UR3e at the power point and plug in the ethernet cable to the host computer.
https://www.messenger.com/messenger_media/?attachment_id=672476765602999&message_id=mid.%24cAABa9enN5ACdQ8shomXEoW1XxlRK&thread_id=100012236071936

2. Press the power button on the teach pendant and wait for the initialisation screen to appear (press the red button in the left corner if it doesn't). Then press the green 'ON' button.
https://www.messenger.com/messenger_media/?attachment_id=1231584141835930&message_id=mid.%24cAABa9enN5ACdQ8shomXEoW1XxlRK&thread_id=100012236071936

3. Wait for the 'Robot Active' step to become yellow. Then press the green 'START' button.
https://www.messenger.com/messenger_media/?attachment_id=1658815094861867&message_id=mid.%24cAABa9enN5ACdQ8shomXEoW1XxlRK&thread_id=100012236071936

4. Wait for the robot to start itself. Ensure that the 'Gripper' payload is selected. When all steps are green as in the image, press 'Exit' in the bottom left.
https://www.messenger.com/messenger_media/?attachment_id=1071207018247647&message_id=mid.%24cAABa9enN5ACdQ8shomXEoW1XxlRK&thread_id=100012236071936

5. Click 'Run' in the top left, then the blue 'Load Program' button.
https://www.messenger.com/messenger_media/?attachment_id=1615630935799541&message_id=mid.%24cAABa9enN5ACdQ8shomXEoW1XxlRK&thread_id=100012236071936

6. Click the 'ur_ros_driver.urp' file, and press 'Open' in the bottom right. Then press exit (if it doesn't automatically close).
https://www.messenger.com/messenger_media/?attachment_id=602420896192744&message_id=mid.%24cAABa9enN5ACdQ8shomXEoW1XxlRK&thread_id=100012236071936

7. Back on the home screen, press 'Local' in the top right, then from the drop-down list press 'Settings'.
https://www.messenger.com/messenger_media/?attachment_id=1818555399041179&message_id=mid.%24cAABa9enN5ACdQ8shomXEoW1XxlRK&thread_id=100012236071936

8. Record the IP address to use as the robot IP when connecting.
https://www.messenger.com/messenger_media/?attachment_id=1267319688284557&message_id=mid.%24cAABa9enN5ACdQ8shomXEoW1XxlRK&thread_id=100012236071936

9. Press 'Installation' in the top left. Press 'General', then press 'Tool I/O'. Match the settings to the screenshot:
https://www.messenger.com/messenger_media/?attachment_id=2380053182367289&message_id=mid.%24cAABa9enN5ACdQ8svHmXEoW1an_VO&thread_id=100012236071936

10. Press 'URCaps', then press 'OnRobot Setup'. Make sure 'No connection' is selected.
https://www.messenger.com/messenger_media/?attachment_id=1194372438674949&message_id=mid.%24cAABa9enN5ACdQ8shomXEoW1XxlRK&thread_id=100012236071936

11. If the robot is not homed, press 'Move' in the top left, then press 'Home' below the UR3e graphic. 
https://www.messenger.com/messenger_media/?attachment_id=1488570789177449&message_id=mid.%24cAABa9enN5ACdQ8shomXEoW1XxlRK&thread_id=100012236071936

12. Press and hold 'Move robot to: New position' until the robot has completed its movement. Then press 'Continue'.
https://www.messenger.com/messenger_media/?attachment_id=1047623823999520&message_id=mid.%24cAABa9enN5ACdQ8shomXEoW1XxlRK&thread_id=100012236071936
<br/>


## ✅ Setup Checklist ✅

Use this list to verify correct setup before each run:

- [ ] Alignment board placed and quadrants locked in correct order  
- [ ] Chess pieces arranged correctly (queens on correct colour)  
- [ ] Camera mounted, centered, and level  
- [ ] Entire board visible in camera feed with minimal perspective distortion  
- [ ] UR3e can reach all squares with clearance  

