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

A call to any of these commands would look like: `curl -X POST http://127.0.0.1:3000/do/takeoff`

### /do/<command> API Endpoint Behavior
If a command is successful, the server will return a `200 OK` response with json containing all the related fields to the drone's current status. If a command isn't valid, the server will respond with a `404 NOT FOUND` with a body containing: `Bad Command: <command>`

### `200 OK` Response Json
200 OKs will respond with the following JSON template:

```
{
  "0": {
    "vy": Velocity along Y Axis, 
    ...
    "battery": Percentage of battery, 
    "altitude": Integer in mm, 
    "ctrl_state": One of the following integers,
    # 0: Unknown, 1: Inited, 2: Landed, 4: Hovering, 6: Taking Off, 8: Landing
    "vx": Velocity along X Axis, 
    "vz": Velocity along Z Axis, 
  } ...
}
```

There is more information that is sent back that can be found [here](http://web.mit.edu/tinali/www/ARDrone_Developer_Guide.pdf)

## Drone navdata

At any time, a user can hit [127.0.0.1:3000/navdata](http://127.0.0.1:3000/navdata) to see the `200 OK` JSON response from any of the valid /do/<command>s. The format is still the same.