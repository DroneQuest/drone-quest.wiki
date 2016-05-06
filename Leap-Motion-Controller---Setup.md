# Leap Motion Documentation

### LEAP Motion Controller
A Leap Motion Controller is a mouse that senses your hands, fingers, and gestures in 3D space and allows a user to feel a sense of virtual and augmented reality. This can be bought [here](http://store-us.leapmotion.com/).

### Virtual Environment
You will first need to set up a virtual environment to install the dependencies that this project requires.  

### Repository
The public DroneQuest github organization is located [here](https://github.com/DroneQuest). First begin by clone the repo. You can then run ```pip install -r requirements.txt```. This will automatically install all the python dependencies.

### Launch Server
Once you have connected your drone to the wifi, you can start the server that connect to the drone by running the following commands. 
```
../drone-quest$ pip install .
../drone-quest$ droneserve
```

Expected Result:
```
Bottle v0.12.9 server starting up (using WSGIRefServer())...
Listening on http://127.0.0.1:3000/
Hit Ctrl-C to quit.
```

### Connect the Drone to the Controller
Now connect the Leap Controller to the server that we have just started. Start by first opening a separate terminal and going back to the same directory as the cloned repo. 
- Initialize Leap Motion
```
$ startleap
```
This will start the connection between the Leap controller to the Drone.

### How to use controller?

##### TAKEOFF
 - Make a fist and move upward away from the Leap controller. The drone will not take off if your hand is not in a fist. It’s important that you pull up at a rate greater than ```1000 mm/sec.``` 

##### LAND
 - Make a fist and move down towards the Leap controller. It’s important that you push down at a rate greater than ```1000 mm/sec.```

##### Hover
 - To hover, simply hold your hand (5 fingers extended) over the middle of the Leap controller. It’s important to know that the drone will hover if you move your hand away.

##### FORWARD
 - Move your hand (5 fingers extended) to the front from the hover position of the Leap controller. (The drone moves at a constant speed, there is no correlation between how far forward your hand is and the speed of the drone)

##### BACKWARD
 - Move your hand (5 fingers extended) back from the hover position of the Leap controller. (The drone moves at a constant speed, there is no correlation between how far forward your hand is and the speed of the drone)

##### TURN LEFT
 - Move your hand (5 fingers extended) left from the hover position of the Leap controller. (The drone moves at a constant speed, there is no correlation between how far forward your hand is and the speed of the drone)

##### TURN RIGHT
 - Move your hand (5 fingers extended) right from the hover position of the Leap controller. (The drone moves at a constant speed, there is no correlation between how far forward your hand is and the speed of the drone)

##### ROTATE LEFT
 - While in the hover position simply clench your thumb in . Only your index, middle, ring, and pinky finger should be extended when rotating left.

##### ROTATE RIGHT
 - While in the hover position simply clench your pinky and ring finger down. Only your thumb, index and middle finger should be extended when rotating right.

##### Coming soon:
 - UP and DOWN
 - Functionality to give the drone two commands at once. (i.e. FORWARD and TURN LEFT)

###### Tips:
 - If you move your hand away from the controller, the drone will simply hover.
 - It helps to move left/right and forward/backward if you image the leap is divided into 3x3 grid. 
