Landlord is essentially a simulation running on an 4x4 array filled with [MapTiles](https://github.com/aenemenate/Landlord-Master/wiki/MapTile.cs), each of which contains a space 100mx100m. That space is modelled as an array of blocks 1mx1m. 

The mountains and lakes of the overworld are generated with simplex noise. Forest growth is modelled naturally and rivers are run via an a* using height as a cost. Plants are placed randomly, then have a growth algorithm applied. Some like to grow in different areas, and grow over the course of your gameplay.

Some of the map tiles will have dungeons, which contain monsters and items, and go down to a certain depth. Planned to be included there are bosses and traps. As well, the dungeons will get progressively more challenging as your level increases.

In the future, I would like to include npcs, party combat, and town building elements. These are currently in the works to be implemented in a bare-bones form by version 0.10-1.

## Upcoming Content
Next (first) stable release: 0.06-1

'/' - in progress | '|' - finished | '-' - not started

Will Include: 
* Overworld creatures (prey only)            |
* Overworld plants                           |
* Nutrition mechanics                        |
* Improved interface                         |
* Improved dungeon item spawns               |
* Ranged Combat                              |
* Coal                                       |
* Improved progression                       |
* Blood Splatters                            |
* Sticks/Torches                             -
* Light mechanics                            -
* Day/Night                                  -
------
Planned 0.07-1
* Overworld creatures (predators)
* Swimming / Acrobatics
* Water mechanics
* Add metals to world
* Campfire/Furnace
* Basic NPCs (merchant with shop)
* Improved dungeons:
    - lockpicking (chests, doors)
    - more interactions with items and blocks
------
Planned 0.08-1
* Calendar
* New FOV algorithm
* Sync overworld
* True-ish NPCs
* Implement factions
------
Planned 0.09-1
* Player can form party
* Party commands
* Improve character sheet with npc interactions
* Sync NPC schedule to calendar
* Improved factions
------
Planned 0.1-1
* Add mayoral desk item
* Town building mechanics (to be disclosed)
------