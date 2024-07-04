## Purpose
We have developed a system to detect motorists and cyclists on the road. Using video recordings, the system flags a cyclist or motorcyclist using the YOLO algorithm and alerts drivers to their presence. The system marks the detected objects, displays the overtaking status (side frame), and warns of danger if the object gets too close (front and rear frame).

The student project aimed to create an app that would make it significantly safer for users, particularly car drivers, to overtake cyclists and inform them about the presence of less visible road users, such as motorcyclists and cyclists. The project's objective was to address the common issues and dangers associated with overtaking maneuvers, especially when visibility might be compromised. By providing timely and accurate information about nearby road users, the app would enhance drivers' awareness, helping them make better-informed decisions. This increased awareness would reduce the risk of accidents and near-misses, thereby promoting a safer and more harmonious road-sharing environment. Additionally, the app aimed to integrate various detection technologies to ensure reliability and effectiveness in diverse driving conditions. Overall, the project sought to contribute to the broader goal of improving road safety for all users, particularly those who are more vulnerable due to their lower visibility.

## Application Description
The application processes video feeds to identify cyclists and motorcyclists. It leverages the YOLO (You Only Look Once) algorithm to detect and classify objects within the video frames. The detected objects are marked, and their positions are monitored to provide real-time alerts about potential dangers, such as overtaking status and proximity warnings.

## Functional Requirements
### Detection and Classification
The system uses YOLO to detect cyclists and motorcyclists in the video frames.

### Real-Time Alerts
Alerts drivers of the presence and proximity of detected objects through visual markers and sound effects.

### Video Processing
Supports loading and processing multiple video files simultaneously.

### Graphical User Interface (GUI)
Provides a user-friendly interface for loading videos and displaying detection results.

### System Requirements
Python environment with required libraries (Tkinter, cv2, PIL, ultralytics, pygame).
YOLO model file (yolov8n.pt). Sound effect files for alerts.

## Key use cases
### What the user wants to do 
As said before the user wants to minimize the risk of an accident and enhance road safety. That being said the feature that gives this project its significance is the side camera detection. It tells the driver in which zone in the side view the detected object is. So one way the user can use this is when passing a cyclist, the system returns information that the cyclist has been passed successfully. The second way of using the system is actually the reverse of the first one. For example, let's say that the driver has passed a group of cyclists, encountered road work, and is forced to stop, the cyclists catch up to him right at the time that he wants to continue his journey. The system tells him when all cyclists have passed him.          
