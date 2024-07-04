# Purpose
We have developed a system to detect motorists and cyclists on the road. Using video recordings, the system flags a cyclist or motorcyclist using the YOLO algorithm and alerts drivers to their presence. The system marks the detected objects, displays the overtaking status (side frame), and warns of danger if the object gets too close (front and rear frame).

The student project aimed to create an app that would make it significantly safer for users, particularly car drivers, to overtake cyclists and inform them about the presence of less visible road users, such as motorcyclists and cyclists. The project's objective was to address the common issues and dangers associated with overtaking maneuvers, especially when visibility might be compromised. 

By providing timely and accurate information about nearby road users, the app would enhance drivers' awareness, helping them make better-informed decisions. This increased awareness would reduce the risk of accidents and near-misses, thereby promoting a safer and more harmonious road-sharing environment. Additionally, the app aimed to integrate various detection technologies to ensure reliability and effectiveness in diverse driving conditions. Overall, the project sought to contribute to the broader goal of improving road safety for all users, particularly those who are more vulnerable due to their lower visibility.

# Application Description
The application processes video feeds to identify cyclists and motorcyclists. It leverages the YOLO (You Only Look Once) algorithm to detect and classify objects within the video frames. The detected objects are marked, and their positions are monitored to provide real-time alerts about potential dangers, such as overtaking status and proximity warnings.

# Functional Requirements
### 1. Detection and Classification
The system uses YOLO to detect cyclists and motorcyclists in the video frames.

![](https://github.com/MakiMarko/Projektno-delo-ENDGAME/blob/main/Wiki-images/Screenshot%202024-07-04%20202040.png)
![](https://github.com/MakiMarko/Projektno-delo-ENDGAME/blob/main/Wiki-images/Screenshot%202024-07-04%20200406.png)

### 2. Real-Time Alerts
Alerts drivers of the presence and proximity of detected objects through visual markers and sound effects.

### 3.Video Processing
Supports loading and processing multiple video files simultaneously.

![](https://github.com/MakiMarko/Projektno-delo-ENDGAME/blob/main/Wiki-images/Screenshot%202024-07-04%20211647.png)

### 4. Graphical User Interface (GUI)
Provides a user-friendly interface for loading videos and displaying detection results.

## System Requirements
Python 3.8 or newer.
Python environment with required libraries (Tkinter, cv2, PIL, ultralytics, pygame).
YOLO model file (yolov8n.pt). Sound effect files for alerts.

## Operation System
Windows 10 (64-bit) or newer, macOS 10.15 (Catalina) or newer, or a recent Linux distribution (e.g., Ubuntu 20.04 LTS).

## Hardware Requirements
### Processor (CPU)
MINIMUM: Quad-core processor with a clock speed of 2.5 GHz or higher (e.g., Intel Core i5 or AMD Ryzen 5).

RECOMMENDED: Octa-core processor with a clock speed of 3.0 GHz or higher (e.g., Intel Core i7 or AMD Ryzen 7).

### Memory (RAM)
MINIMUM: At least 8 GB of RAM.

RECOMMENDED: 16 GB of RAM or more to handle multiple video streams and intensive processing tasks.

### Graphics Card (GPU)
MINIMUM: Integrated GPU supporting OpenGL 3.3 or higher (e.g., Intel HD Graphics 620).

RECOMMENDED: Dedicated GPU with at least 4 GB of VRAM (e.g., NVIDIA GeForce GTX 1660 or AMD Radeon RX 580).