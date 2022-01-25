Events are blocks that can store code. This code is run each time a certain condition is met. All blocks must be inside these, or else the mode will not save, and no code will run.

Every time one of these events run their code, a player target is set. Blocks like "change player property" and "get player's colour" will target this player, unless specified otherwise (for example, when changing the property of a player with a certain id).

Some event blocks (on round start, on physics step, on render, on platform collides) happen once for each alive player, while others (on player die, when player collides, when arrow collides) happen only for the player/s that triggered that event (for example, a player that collided will other player will trigger the "when player collides" block for both that player and the player it collided with).


## on round start
Runs its code when a round starts (when players and platforms start moving).


<img src="https://cdn.discordapp.com/attachments/935382514720178276/935382630441033738/roundstart.png" height="80"/>

## on physics step
Runs its code 30 times a second. This rate is consistent between all players.


<img src="https://media.discordapp.net/attachments/935382514720178276/935542383532191794/physicsstep.png" height="80"/>

## on render
Runs its code each time a frame is drawn in the screen. This rate depends on the FPS of the player, therefore it's not consistent. Because of this, game-modifying blocks (such as set player property and create arrow) are disabled in this event, to prevent desynchronization between players.


<img src="https://cdn.discordapp.com/attachments/935382514720178276/935545550365917244/onrender.png" height="80"/>

## when player collides
Runs its code when a player collides with a specified type of object (a player, an arrow or a platform). If you choose to store info on variables, it will store useful information (such as the id of the player you hit)
<img src="https://cdn.discordapp.com/attachments/935382514720178276/935547517561630761/whenplayercollides.png" height="110"/>