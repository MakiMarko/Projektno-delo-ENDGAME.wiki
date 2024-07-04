# User requests
As said before the user wants to minimize the risk of an accident and enhance road safety. That being said the feature that gives this project its significance is the side camera detection. It tells the driver in which zone in the side view the detected object is.

## Usage 1
So one way the user can use this is when passing a cyclist, the system returns information that the cyclist has been passed successfully.

## Usage 2
The second way of using the system is actually the reverse of the first one. For example, let's say that the driver has passed a group of cyclists, encountered road work, and is forced to stop, the cyclists catch up to him right at the time that he wants to continue his journey. The system tells him when all cyclists have passed him.

## Usage 3
The third way of using the system is the detection of motorbike riders, because of their nature they tend to overtake, so when the system detects a motorbiker in the back camera it alerts the driver of his presence.

## Usage 4
In the case of an accident cyclists and moto riders are in even greater danger than car drivers. The only protection they have is the gear they wear. The fourth way the system can be used is with the front camera, it gives the driver the information that the detected object is in the danger zone so he does not crash into it when accelerating (because the speed of a cyclist is hard to estimate from a driving car). 

## Usage 5
The fifth way of usage is mostly for pro cyclists like Primož Roglič and Tadej Pogačar, when they train their team can successfully drive in front of them providing leeward from a safe distance, they can also measure other things with their devices(speed, heartbeat, etc.).  

# Execution
Currently, the system operates in a manual mode. Users initiate the program through an Integrated Development Environment (IDE). Upon launch, a graphical user interface (GUI) welcomes users, offering options to select three specific video feeds—corresponding to the front, right, and rear-mounted cameras on the vehicle. These videos are crucial for the detection of cyclists and motor riders.

The GUI is equipped with a straightforward play/pause button. Users can choose the videos they wish to monitor and simply press 'play' to start the synchronized playback of the selected feeds. During playback, object detection is prominently displayed within the video frames, complete with lines demarcating the danger zones. It is essential to ensure that the sound is enabled, as this allows the audio alerts to signal when an object enters a danger zone, enhancing situational awareness and safety.

To halt the video playback, users need only press the play/pause button once more.

Looking ahead, the system is slated for significant updates that will transition its functionality from manual to automatic. Future iterations will enable real-time video streaming directly from the cameras mounted on the vehicle. This will allow for the immediate and on-the-spot detection of surrounding objects, providing real-time feedback to the driver. These enhancements will fully realize the benefits previously outlined in the upper section of this document, describing what the user aims to achieve with this technology. These updates are designed to leverage the full potential of real-time data processing, thus significantly boosting the utility and effectiveness of the system in promoting road safety.

# Result
Based on the current functionality and anticipated updates of the system, the results or benefits that users derive from this cyclist and motorbike detection system can be articulated as follows:

## Increased Safety
The primary benefit is the marked improvement in road safety. By using real-time video feeds from strategically placed cameras around the vehicle, the system can detect cyclists and motorbike riders in "danger zones". This is crucial in preventing potential crashes. 

## Enhanced Situational Awareness
The system enhances the driver's awareness of their immediate surroundings by visually and audibly alerting them to the presence of cyclists and motor riders. This is particularly useful in complex driving environments where the driver’s direct line of sight might not be as good as it should be. Or like in many cases the driver can be tired from a long ride and his judgment and attention are not sharp.   

## Improved User Interaction
The GUI provides a user-friendly interface, making it accessible for drivers to operate the system efficiently. This feature will be updated in the future with Real-Time Feedback and Proactive Responses. With the upcoming transition to automatic functionality and real-time video streaming, the system will offer immediate feedback on the detection of objects.
