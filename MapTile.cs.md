# Map Tile

A map tile is a 100x100 "chunk" of the world map. It stores some basic properties, such as whether it is owned by the player, what its cost is, how much buildable space it contains, and whether or not it has a dungeon and where that potential dungeon's entrance is.

To store the block and floor tile properties, there are two maps: `Block[] map` && `Tile[] floor`. These two maps are one dimensional, and are accessed via the expression (`x*width + y`). There is also a `Block[] memoryMap` for the player.

There are many ways to access this data. You can call `WorldMap[wx, wy][x, y]` for block data in MapTile (wx, wy) at (x, y). You can call `WorldMap[wx, wy].Blocks[x*width+y]` or `WorldMap[wx, wy].Floor[x*width+y]`. Calling this for a block will return an abstract Block object which you can cast into something else if necessary.

To store the creatures, we have a `List<Creature> creatures`. This list is iterated upon by the scheduler IF this map is the current world tile AND the player is not in a dungeon.

There is a DijkstraMap object that the AI uses for navigation. This can be safely ignored unless you want to use it for another function.

Lastly, there is an `int currentFloor` which denotes what the current floor is. A value -1 == the overworld level, 0 == floor 1 of the dungeon, etc.

There is lastly one value loading which is used to access the map info if the player is trying to save/load while in a dungeon. Because the map info is accessed differently depending on whether the player is in the dungeon or not, this value is set to true and checked upon data access to see which data the receiver wants. (`if (loading == true)`, will always return overworld data when MapTile is accessed via an index in any capacity.