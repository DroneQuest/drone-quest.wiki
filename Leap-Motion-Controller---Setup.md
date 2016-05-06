# Leap Motion Documentation

### LEAP Motion Controller
A Leap Motion Controller is a mouse that senses your hands, fingers, and gestures in 3D space and allows a user to feel a sense of virtual and augmented reality. This can be bought [here](http://store-us.leapmotion.com/).

### Virtual Environment
You will first need to set up a virtual environment to install the dependencies that this project requires.  

### Repository
The public DroneQuest github organization is located [here](https://github.com/DroneQuest). First begin by clone the repo. You can then run ```pip install -r requirements.txt```. This will automatically install all the python dependencies.

### Launch Server
Once you have connected your drone to the wifi, you can start the server that connect to the drone by running the following commands. 

- Mac OSX:
```
$ pip install .
$ droneserve
```

- Windows Systems:
```
$ droneserve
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