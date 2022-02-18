To manipulate an object (a player, an arrow, a platform, a shape) we first need to know how to refer to an object.

## Referring to players and platforms

Players and platforms have unique identifiers that can be used in blocks to modify them. These identifiers can range from 0 to Infinity. An identifier will always refer to the same player/platform.

If you give a block an identifier to a non existent object, it will output Infinity (only if the block is supposed to output something, otherwise it'll just do nothing).

## Referring to an arrow
To refer to an arrow, we need the identifier of the player that shot the arrow, and a number. That number indicates in which order that arrow was shot. Arrow number 1 is the first arrow shot, arrow number 2 is the second, and so on. 

Unlike identifiers, the number that refers to an arrow can change if one of the previous arrows gets deleted, because the order of the arrows will shift.

## Referring to a shape
To refer to an shape, we need the identifier of the platform that contains it, and a number that indicates where that shape is in view order. The number goes from 1 (being the farthest shape) to the total amount of shapes in the platform (being the nearest shape). 

Similar to arrows, if a shape gets deleted, the order of the shapes will shift, and so, the numbers that come after the deleted shape's number will refer to different shapes.