Welcome to the ESP32-Real-Time-Motion-Capture-Object-Animation-for-Blender wiki! 

ESP32 Real-Time Motion Capture & Object Animation
base version 
Overview
This project enables real-time motion capture of bones and objects using an ESP32 and transmits the data via UDP to Blender. The captured motion data can be mapped to an armature's bones or objects in Blender, allowing for real-time animation.

Features
✅ Real-time bone & object motion streaming
✅ UDP communication between ESP32 & Blender
✅ Custom bone & object mapping for flexible animations
✅ Manual assignment of bones and objects within Blender
✅ Support for dynamic object movements

Getting Started
1. Hardware Requirements
ESP32 Development Board
WiFi-enabled PC (Running Blender)
Power Supply for ESP32
2. Software Requirements
Arduino IDE (ESP32 Support Installed)
Blender (3.0+ Recommended)
Python 3.x (For Blender Addon)
Required Arduino Libraries:
WiFi.h
WiFiUdp.h
Arduino_JSON.h
Setup Guide
1. ESP32 Setup
Install Arduino IDE and add ESP32 board support.
Install the required libraries (WiFi, WiFiUDP, Arduino_JSON).
Modify the ssid and password in ESP32_MotionCapture.ino to match your network.
Set blenderIP to the IP address of the PC running Blender.
Upload the code to the ESP32.
2. Blender Setup
Open Blender and go to Edit > Preferences > Add-ons.
Click Install and select the ESP32_MotionCapture.py addon file.
Enable the addon from the N-Panel > ESP32 Motion tab.
Assign bones and objects to ESP32 motion data.
Click Start Capture to begin receiving motion data.
Usage
Bone Motion Streaming
The ESP32 sends random rotational data (Roll, Pitch, Yaw) for each bone.
Bones in Blender are mapped to the corresponding ESP32 bones.
The rotations are applied in real-time and keyframed automatically.
Object Motion Streaming
Objects can be moved using X, Y, Z positional data from the ESP32.
Object motion can simulate walking or other linear animations.
Assign objects in Blender using the ESP32 Motion Panel.
Troubleshooting
1. No Motion in Blender?
✔ Check if the ESP32 is connected to WiFi.
✔ Verify that Blender is listening on the correct UDP port.
✔ Ensure that bones/objects are assigned properly.

2. Objects Not Moving?
✔ Confirm that object motion data is enabled in the ESP32 script.
✔ Check if the keyframe insertion is working correctly in Blender.

3. Unable to Remove Assigned Bones/Objects?
✔ Make sure you are using the latest version of the Blender addon.
✔ Try restarting Blender and reloading the addon.

Contributing
Feel free to contribute by submitting issues, feature requests, or pull requests.
![v1](https://github.com/user-attachments/assets/4abedffc-ddd4-40bc-bdf8-f1be280185f7)
