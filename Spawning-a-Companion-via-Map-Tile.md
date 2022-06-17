The framework can spawn any added custom companions through the **back** map tile property.

To do so, you need to add the custom property **CustomCompanions** to a **back** tile and set the value:

`SPAWN QUANTITY_TO_SPAWN MANIFEST_UNIQUE_ID.COMPANION_NAME`

Here's an example: `Spawn 1 ExampleAuthor.ExamplePack.ExampleAlternativeWalkingCompanion`

### Farmhouse Exception
The Farmhouse map is the exception to the rule, in that you must set the **front** tile property instead of the **back** tile property. This exception is only applicable to the Farmhouse and is required due to how the game loads in the farmhouse.

## Using Tiled
The back tile's custom property can be set via [Tiled](https://www.mapeditor.org/), like so:
![](https://github.com/Floogen/CustomCompanions/blob/3676401620b9d3f232a1e7c09757c55a1e988b0c/CustomCompanions/docs/images/tiled_example.PNG)


## Using Content Patcher
You can also use [Content Patcher](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide.md#tiles-and-tile-properties) to set the back tile's custom property, like so:
```json
{
   "Format": "1.22.0",
   "Changes": [
      {
         "Action": "EditMap",
         "Target": "Maps/Farm",
         "MapTiles": [
            {
               "Position": { "X": 72, "Y": 15 },
               "Layer": "Back",
               "SetProperties": {
                  "CustomCompanions": "Spawn 1 ExampleAuthor.ExamplePack.ExampleAlternativeWalkingCompanion"
               }
            }
         ]
      },
   ]
}
```

### Despawning Map-based Companions
When using Content Patcher, you can also clear the tile's property by setting it to `null`, which will despawn the associated companions the next time you re-enter the area. Additionally, if you change the companion's associated to the tile, it will despawn the old companion and respawn the new one on the next area reload.

Example for clearing a tile of the **CustomCompanions** property (and despawning the associated companion):
```json
{
   "Format": "1.22.0",
   "Changes": [
      {
         "Action": "EditMap",
         "Target": "Maps/Farm",
         "MapTiles": [
            {
               "Position": { "X": 72, "Y": 15 },
               "Layer": "Back",
               "SetProperties": {
                  "CustomCompanions": null
               }
            }
         ]
      },
   ]
}
```