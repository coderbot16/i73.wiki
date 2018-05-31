# Tree Generation

Minecraft generates trees with a relatively simple algorithm. Trees of this style have existed since the Classic era of the game, the only extension being the addition of Birch trees. Vanilla uses 2 separate classes for generating oak and birch, but there are only 2 minor differences between them. This style of copy/pasting while only modifying small bits is consistent across the level generation code.

In the context of setting blocks, `log`/`leaves` refers to the respective type: Oak or Birch. In the context of getting blocks, `leaves`, `grass`, and `dirt` only compare the block IDs and ignore the meta value.

## Select height

The very first step is to use the random number generator to pick a height.

* Oak Trees: Use the distribution `Linear { min: 4, max: 6 }`, or `4 + Random.nextInt(3)`.
* Birch Trees: Use the distribution `Linear { min: 5, max: 7 }`, or `5 + Random.nextInt(3)`.

## Checking to see if there is space for a tree

Then, the generator checks if there is space for a tree to grow at the location.

1. Preflight coordinate checks.
	1. Return if the origin Y is 0. This is because there is a check for a soil block below the trunk later in the code. If y is 0, there cannot possibly be a soil block below.
	2. Return if `origin Y + height + 1` added together is greater than 127. This prevents attempts at placing trees over the build height.
	3. Return if the block at `(X, Y, Z)` is not leaves or air.

2. Check if there is space for the tree to grow according to the bounding boxes. For each Y offset in the range 1 (inclusive) to height + 1 (inclusive), create a cross section:
	1. If the y offset is greater than or equal to `height - 1`, set the bounding radius to 2. Else, set the bounding radius to 1.
	2. Notch checks the origin Y value here for some reason, but in this documentation I combined it with the check outside the loop.
	3. For each block in bounds of `(X-BoundingRadius,Y,Z-BoundingRadius)` (inclusive) to `(X+BoundingRadius,Y,Z+BoundingRadius)` (inclusive), check if the block is leaves or air. If not, then return.

3. Check for soil: Return if the block below is not grass or dirt.
4. Notch checks the origin Y value using another method as well, but as it turns out, his alternative method simplifies down to the combination of the 2 other checks.

## Growing the tree

1. Set the block at `(X, Y-1, Z)` to dirt so that grass doesn't have to decay.
2. Place the 4 levels of foliage, with each having a level that is between 0 (inclusive) and 3 (inclusive). The foliage starts at 3 blocks below the height, so set the foliage offset to `height-3`. For each foliage level:

	1. Set the y offset to the foliage offset added to the foliage level.
	2. If the foliage level is 0 or 1, set the radius to 2. Otherwise, set the radius to 1.
	3. For each block in bounds of `(X-Radius,Y,Z-Radius)` (inclusive) to `(X+Radius,Y,Z+Radius)` (inclusive):
		1. If the block is at the corner of the selection (X+/-Radius, Z+/-Radius), perform the following check before proceeding:
			1. Get a random integer that is either 0 or 1, using the call `Random.nextInt(2)`.
			2. If the random integer is 1 and the it is not the top foliage level (3), then the check passes.
		2. If this block is a corner block and the preceding check fails, then skip this block.
		3. If the block is an opaque cube, then skip this block.
		4. Set the block to leaves.

3. Place the trunk. For each Y value in the range `origin y` (inclusive) to `origin y + height` (exclusive), place a log block.

## Done!

Return true to indicate success.