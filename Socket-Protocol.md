# Agreed Protocols

- Drone Server will run on port 3000
- Instructions will be passed as bytestrings
- Instructions will specify `keydown` event as well as the command ID (not the key ID).
- Any `keyup` event will signal the drone to hover
- Drone Server will return `OK` or an error code depending on drone status.


#  Command IDs

- Take Off (01)
- Land (02)
- Hover (03)
- Move Left (04)
- Move Right (05)
- Move Up (06)
- Move Down (07)
- Move Forward (08)
- Move Backward (09)
- Turn Left (0A)
- Turn Right (0B)
- Reset (0C)
- Trim (Level) (0D)
- Increase Speed (0E)
- Decrease Speed (0F) (capped at 1.0)
- Halt (Terminate communication) (10)
- Ping (11)