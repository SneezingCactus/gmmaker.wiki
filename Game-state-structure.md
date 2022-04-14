This page explains in full detail blah blah blah located in `game.state`.

# discs

The `discs` property is an array that contains varied information about every player currently alive.

Each item contains these properties:

| Name      | Description |
| ----------- | ----------- |
| x             | X position in meters.       |
| y             | Y position in meters.       |
| xv            | X velocity in meters divided by 1 / 30 (bonk's time scale).       |
| yv            | Y velocity in meters divided by 1 / 30 (bonk's time scale).       |
| a             | Angle in degrees.      |
| av            | Angular velocity in degrees divided by 1 / 30 (bonk's time scale).       |
| a1a           | Special ability cooldown (Heavy on Classic, shooting arrows on Arrows, grappling on Grapple) in physics steps (30fps)|
| team          | ass|
| a1            | ass|
| a2            | ass|
| ni            | Stands for "no interpolation". Setting this value to true will make the game not interpolate the player's movement until the next step. Useful for teleporting players without visible middle frames.|
| sx            | X spawn/respawn position in meters.|
| sy            | Y spawn/respawn position in meters.|
| sxv           | X spawn/respawn velocity in meters divided by 1 / 30 (bonk's time scale). |
| syv           | Y spawn/respawn velocity in meters divided by 1 / 30 (bonk's time scale). |
| ds            | Arrow aim force.|
| da            | Y spawn/respawn position in meters.|