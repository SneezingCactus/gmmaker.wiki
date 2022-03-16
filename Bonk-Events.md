Events are blocks that can store code. This code is run each time a certain condition is met. All blocks must be inside these, or else the mode will not save, and no code will run. There can only be ONE instance of each event block. However, you can have multiple collision event instances of the same object type if these target different types of objects (for example, you can have a "when player collides with another player" and a "when player collides with an arrow", but not multiple "when player collides with an arrow").

Every time one of these events run their code, a player target is set. Blocks like "change player property" and "get player's colour" will target this player, unless specified otherwise (for example, when changing a property of a player with a certain id).

Some event blocks (on round start, on physics step, on render, on platform collides) happen once for each player that has been alive at least once in the round (which means people in Spectating and people that joined mid-game don't count), while others (on player die, when player collides, when arrow collides) happen only for the player/s that triggered that event (for example, a player that collided with another player will trigger the "when player collides" block for both that player and the player it collided with).


## on round start
Runs its code when a round starts (when players and platforms start moving).


<img src="https://cdn.discordapp.com/attachments/935382514720178276/935382630441033738/roundstart.png" height="80"/>

## on physics step
Runs its code 30 times a second. This rate is consistent between all players.


<img src="https://media.discordapp.net/attachments/935382514720178276/935542383532191794/physicsstep.png" height="80"/>

## on render
Runs its code each time a frame is drawn in the screen. This rate depends on the FPS of the player, therefore it's not consistent. Because of this, game-modifying blocks (such as set player property and create arrow) as well as camera movement is disabled in this event, to prevent desynchronization between players.


<img src="https://cdn.discordapp.com/attachments/935382514720178276/935545550365917244/onrender.png" height="80"/>

## on player die
Runs its code when a player dies. Changing the player's position will not prevent death.


<img src="https://cdn.discordapp.com/attachments/935382514720178276/935564663834435584/onplayerdie.png" height="80"/>

## when player collides
Runs its code when a player collides with a specified type of object (a player, an arrow or a platform). This player will be the target player. If you choose to store info on variables, it will store useful information on variables depending on the type of object:

Collision with another player:
* hit player id: The id of the player that got hit.

Collision with an arrow:
* hit player id: The id of the arrow's owner.
* hit arrow number: The number of the arrow that got hit.

Collision with a platform:
* hit platform id: The id of the platform that got hit.
* hit shape number: The number of the shape that got hit.
* hit normal x, hit normal y: Vector of magnitude 1 (distance from x:0 y:0 to this vector will always be 1) which corresponds to the direction of the face the player touched. Read more about normals [here](https://en.wikipedia.org/wiki/Normal_(geometry)).

These variables can be found on the Variables category.

<img src="https://cdn.discordapp.com/attachments/935382514720178276/935547517561630761/whenplayercollides.png" height="110"/>

## when player's arrow collides
Runs its code when an arrow collides with a specified type of object (a player, an arrow or a platform). The arrow's owner will be the target player. If you choose to store info on variables, it will store useful information on variables depending on the type of object:

Collision with any:
* own arrow number: The arrow number of the arrow owned by the target player.

Collision with a player:
* hit player id: The id of the player that got hit.

Collision with another arrow:
* hit player id: The id of the arrow's owner.
* hit arrow number: The number of the arrow that got hit.

Collision with a platform:
* hit platform id: The id of the platform that got hit.
* hit shape number: The number of the shape that got hit.
* hit normal x, hit normal y: Vector of magnitude 1 (distance from x:0 y:0 to this vector will always be 1) which corresponds to the direction of the face the arrow touched. Read more about normals [here](https://en.wikipedia.org/wiki/Normal_(geometry)).

These variables can be found on the Variables category.

<img src="https://media.discordapp.net/attachments/935382514720178276/935564316256632943/whenarrowcollides.png" height="110"/>

## when any platform collides
Runs its code when a platform collides with a specified type of object (a player, an arrow or a platform). This will execute for every alive player. If you choose to store info on variables, it will store useful information on variables depending on the type of object:

Platform-platform collision events will happen twice, but with swapped ids (platform id will be hit platform id, and viceversa).

Collision with any:
* own platform id: The platform id of one of the platforms that got hit.
* own shape number: The number of the shape of one of the platform that got hit.

Collision with another player:
* hit player id: The id of the player that got hit.

Collision with an arrow:
* hit player id: The id of the arrow's owner.
* hit arrow number: The number of the arrow that got hit.

Collision with a platform:
* hit platform id: The id of the other platform that got hit.
* hit shape number: The number of the shape of the other platform that got hit.
* hit normal x, hit normal y: Vector of magnitude 1 (distance from x:0 y:0 to this vector will always be 1) which corresponds to the direction of the face the platform touched. Read more about normals [here](https://en.wikipedia.org/wiki/Normal_(geometry)).

These variables can be found on the Variables category.

<img src="https://cdn.discordapp.com/attachments/935382514720178276/935564557622059069/whenplatformcollides.png" height="110"/>