This page explains in full detail blah blah blah located in `game.state`.

# discs

The `discs` property is an array that contains varied information about every player currently alive.

Each item contains these properties:

| Name      | Description |
| ----------- | ----------- |
| x             | X position in meters.       |
| y             | Y position in meters.       |
| xv            |  X velocity in meters divided by 1 / 30 (bonk's time scale).       |
| yv            | Y velocity in meters divided by 1 / 30 (bonk's time scale).       |
| a             | Angle in degrees.      |
| av            | Angular velocity in degrees divided by 1 / 30 (bonk's time scale).       |
| a1a           | Special ability cooldown (Heavy on Classic, shooting arrows on Arrows, grappling on Grapple) in physics steps (30fps)|
| team          | Special ability cooldown (Heavy on Classic, shooting arrows on Arrows, grappling on Grapple) in physics steps (30fps)|
| a1a           | Special ability cooldown (Heavy on Classic, shooting arrows on Arrows, grappling on Grapple) in physics steps (30fps)|


