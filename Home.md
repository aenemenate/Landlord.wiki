Landlord is essentially a simulation running on a space consistent of 5x5 [MapTiles](https://github.com/aenemenate/Landlord-Master/wiki/MapTile.cs), each of which contains a space 100mx100m. That space is modelled as an array of blocks 1mx1m. Some of the world tiles will have dungeons, which contain monsters and items, and go down to a certain depth. The dungeons get progressively more challenging as your level increases. The mountains and lakes of the overworld are modelled via simplex noise. Forest growth is modelled naturally and rivers are run via an a* using height as a cost. Plants now are placed randomly, then have a growth algorithm applied. Some like to grow in different areas, and grow over the course of your gameplay.

## Upcoming Content
Next (first) stable release: 0.06-1

'/' - in progress | '|' - finished | '-' - not started

Will Include: 
* Overworld creatures (prey only)            |
* Overworld plants                           |
* Nutrition mechanics                        |
* Slightly improved interface                /
* Improved dungeon item spawns               |
* Ranged Combat                              |
* Blood Splatters                            -
* Locked Doors                               -
------
Planned 0.07-1
* Overworld creatures (predators)
* Swimming / Acrobatics
* Add metals to world
* Campfire/Furnace
* Basic NPCs (merchant with shop)
* Improved dungeons
------
Planned 0.08-1
* Day/Night and calendar
* Light mechanics
* New FOV algorithm
* New monster(s)
* New dungeon(s)
------
Planned 0.09-1
* Sync NPC schedule to calendar
* Player can form party
* Party commands
* Sync overworld
* Improved factions
------
Planned 0.1-1
* Improve character sheet with npc interactions
* Add mayoral desk item
* NPCs incorporate into town population
* Content
------