# DroneQuest

### What is DroneQuest?
DroneQuest is a collaborative project between students of Codefellows JavaScript 401 and Python 401 classes. The python portion of this project allows users to connect any controller they want to an API endpoint and send commands to an [AR Parrot Drone](http://www.parrot.com/usa/products/ardrone-2/). 

### How do I use DroneQuest?
Unix Systems:
```
you@dronequest:~ $ git clone https://github.com/DroneQuest/drone-quest.git
you@dronequest:~ $ cd drone-quest
you@dronequest:~ $ pip install .
you@dronequest:~ $ ./runapp.sh
```

Windows Systems:
```
C:\Users\you> git clone https://github.com/DroneQuest/drone-quest.git
C:\Users\you> cd drone-quest
C:\Users\you> pip install .
C:\Users\you> runapp.bat
```

3. Point an http post request to [127.0.0.1:3000/do/<command>](http://127.0.0.1:3000/do/takeoff) to instruct the drone.

### Cool, what are your API endpoints?
Check out our [API Endpoints Wiki Page](https://github.com/DroneQuest/drone-quest/wiki/API-Endpoints)