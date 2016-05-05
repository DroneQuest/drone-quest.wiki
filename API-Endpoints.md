# API Endpoints
The API endpoints are served using [bottle.py](http://bottlepy.org). 

## Drone Commands
All instructions sent to the drone are done through http post requests to `http://127.0.0.1:3000/do/<command>`.

### /do/<command> Available Commands
- takeoff
- land
- hover
- move_left
- move_right
- move_down
- move_up
- move_forward
- move_backward
- turn_left
- turn_right

A call to any of these commands would look like: `curl POST http://127.0.0.1:3000/do/takeoff`
### /do/<command> API Endpoint Behavior
If a command is successful, the server will return a `200 OK` response with json containing all the related fields to the drone's current status.