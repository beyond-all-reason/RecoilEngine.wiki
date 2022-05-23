
## Original Height Map

The original height map represents the correct levels that the map should have if the map has sustained no damage and used by the restore terrain command to determine what the correct level should be.

_Note that this does not affect the current height map. You will need to call LevelHeightMap to change the map's current terrain levels._

### Spring.LevelOriginalHeightMap( number x1, number z1 [, number x2, number z2 ], number height )

Change the map's original height map to a specific value in the specified area.

 