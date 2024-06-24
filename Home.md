# Project Summary

## Purpose
We have developed a system to detect motorists and cyclists on the road. Using video recordings, the system flags a cyclist or motorcyclist using the YOLO algorithm and alerts drivers to their presence. The system marks the detected objects, displays the overtaking status (side frame), and warns of danger if the object gets too close (front and rear frame). The users of this application will be car drivers.

## Application Description
The application processes video feeds to identify cyclists and motorcyclists. It leverages the YOLO (You Only Look Once) algorithm to detect and classify objects within the video frames. The detected objects are marked, and their positions are monitored to provide real-time alerts about potential dangers, such as overtaking status and proximity warnings.

## Functional Requirements
Detection and Classification: The system uses YOLO to detect cyclists and motorcyclists in the video frames.
Real-Time Alerts: Alerts drivers of the presence and proximity of detected objects through visual markers and sound effects.
Video Processing: Supports loading and processing multiple video files simultaneously.
Graphical User Interface (GUI): Provides a user-friendly interface for loading videos and displaying detection results.
System Requirements
Python environment with required libraries (Tkinter, cv2, PIL, ultralytics, pygame).
YOLO model file (yolov8n.pt).
Sound effect files for alerts.
