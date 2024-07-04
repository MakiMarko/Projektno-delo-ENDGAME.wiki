## What the user wants to do 
As said before the user wants to minimize the risk of an accident and enhance road safety. That being said the feature that gives this project its significance is the side camera detection. It tells the driver in which zone in the side view the detected object is.

So one way the user can use this is when passing a cyclist, the system returns information that the cyclist has been passed successfully.

The second way of using the system is actually the reverse of the first one. For example, let's say that the driver has passed a group of cyclists, encountered road work, and is forced to stop, the cyclists catch up to him right at the time that he wants to continue his journey. The system tells him when all cyclists have passed him.

The third way of using the system is the detection of motorbike riders, because of their nature they tend to overtake, so when the system detects a motorbiker in the back camera it alerts the driver of his presence.

In the case of an accident cyclists and moto riders are in even greater danger than car drivers. The only protection they have is the gear they wear. The fourth way the system can be used is with the front camera, it gives the driver the information that the detected object is in the danger zone so he does not crash into it when accelerating (because the speed of a cyclist is hard to estimate from a driving car). 

The fifth way of usage is mostly for pro cyclists like Primož Roglič and Tadej Pogačar, when they train their team can successfully drive in front of them providing leeward from a safe distance, they can also measure other things with their devices(speed, heartbeat, etc.).  

## Steps of execution
For now, the system only works manually. The user simply runs the program in the IDE. The program greets us with the GUI allowing us to select 3 videos(one for each camera) on which the detection of cyclists and motor rides will be performed. The GUI also features a play/pause button, so once we select the videos we would like to play we simply press the play button, and the videos will be played synchronously. Object detection can easily be seen in the videos alongside the lines that make up the danger zones(make sure the sound is turned on so when the object reaches the danger zone you hear the sound effect signalizing danger). To stop the videos just simply press the play/pause button again.
