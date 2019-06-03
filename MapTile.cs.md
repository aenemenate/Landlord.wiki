# Map Tile

### Data and it Purpose

A map tile is a 100x100 "chunk" of the world map. It stores some basic properties, such as whether it is owned by the player, what its cost is, how much buildable space it contains, and whether or not it has a dungeon and where that potential dungeon's entrance is.

To store the block and floor tile properties, there are two maps: `Block[] map` && `Tile[] floor`. These two maps are one dimensional, and are accessed via the expression (`x*width + y`). There is also a `Block[] memoryMap` for the player.

There are many ways to access this data. You can call `WorldMap[wx, wy][x, y]` for block data in MapTile (wx, wy) at (x, y). You can call `WorldMap[wx, wy].Blocks[x*width+y]` or `WorldMap[wx, wy].Floor[x*width+y]`. Calling this for a block will return an abstract Block object which you can cast into something else if necessary.

To store the creatures, we have a `List<Creature> creatures`. This list is iterated upon by the scheduler IF this map is the current world tile AND the player is not in a dungeon.

There is a DijkstraMap object that the AI uses for navigation. This can be safely ignored unless you want to use it for another function.

There is an `int currentFloor` which denotes what the current floor is. A value -1 == the overworld level, 0 == floor 1 of the dungeon, etc. This is necessary because the worldMap will return overworld data only if loading and inDungeon are set to false. If true, then instead of returning the creatures, blocks, or tiles on the overworld, the overworld will return dungeon data for the correct floor instead. If you wish to call for the overworld data while in the dungeon then set indungeon or loading to false.

***

### Functionality

There are a few important functions to note upon and many various checks which are used during worldgen and gameplay.

The MapTile calls `DetermineCost()` when it is first created. This function sets its cost to the proper value. This value should be set along with other FINANCIAL VALUES once every FINANCIAL PERIOD. (not implemented)

`DrawCell(int x, int y)` draws the cell at (x, y). This is a complicated function not worth delving into. Remember that to draw what is at that position, we must first figure out where on the screen that position should be displayed.

The rest of the functions are checks and gets which make it easier to work with the map's data. 