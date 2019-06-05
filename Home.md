Welcome to the Landlord-Master wiki! Currently we're rather sparse, but it's being updated every day!

Landlord is essentially a simulation running on a space consistent of 5x5 [MapTiles](https://github.com/aenemenate/Landlord-Master/wiki/MapTile.cs), each of which contains a space 100mx100m. That space is modelled as an array of blocks 1mx1m. Some of the world tiles will have dungeons, which contain monsters and items, and go down to a certain depth. The dungeons get progressively more challenging as your level increases. The mountains and lakes of the overworld are modelled via simplex noise. Forest growth is modelled naturally and rivers are run via an a* using height as a cost.

Additionally, besides combat, your character can purchase land, build buildings, craft objects, and interact with a meager selection of special blocks. 

## Upcoming Content
Next (first) stable release: 0.1-1

'/' - in progress | '|' - finished | '-' - not started

Will Include: 
* Ranged combat (includes throwing)          -
* Overworld creatures                        /
* Overworld plants                           -
* Improved monster ai                        -
* Water physics                              -
* True swimming                              -
* Travelling merchants                       -
* A calendar                                 -
* An improved day/night cycle.               -
* Farming, cooking, and alchemy              -
* Improved crafting options                  -
* Improved building options                  -
* General balancing of skills and attributes -
* Slightly improved interface                /