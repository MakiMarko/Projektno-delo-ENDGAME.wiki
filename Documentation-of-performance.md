## Signals and pictures
The general purpose of this task was the implementation of photo augmentation with the use of python library albumetations. The program helped us get more data out of one photo by using different effects on the photo. Each member has prepared his version of augmentation with carefully selected values.    

## Data capture
We have decided to make an epic each time we went out, but the logic behind each epic of data capture is the same, so in this section is merged together as one. Each issue has been treated as a deadline for the ongoing data capture of the week, so each team member could select when they have finished that task. We were taking videos of cyclists and motorbike riders passing them. each team member was given a specific camera view(front, right side, back).

## Artificial intelligence 1 
This was the core of our project. We made a system for recognizing cyclists and motorbike riders using an existing model YOLO (we started on YOlo v5 but then switched to YOLO v8). The system allows the user to select 3 videos(as front, side, and back camera) and then play them all at the same time, so it shows how the driver is passing by a cyclist. Each camera angle features its danger zones represented by lines, so when a cyclist or a motorbiker crosses that line the program makes an ower lay of the danger zone.

## Artificial intelligence 2
This task was the upgrade from the previous version of object detection. The main purpose of this task was to get some sort of feedback from the system. we have decided to notify the user with audio signalization when the cyclist or motorbike rider is in the danger zone, furthermore, the status of the detected object(not detected, detected, in danger zone) can be visible under each video (camera angle).   

## System software


## Management of joint development