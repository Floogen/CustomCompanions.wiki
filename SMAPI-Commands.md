## Spawning
The framework supports spawning map-based companions via the following debug command: `cc_spawn`

This command takes the following arguments: [Quantity, UNIQUE_ID.COMPANION_NAME]

**NOTE:** The `UNIQUE_ID.COMPANION_NAME` can do a fuzzy search based on COMPANION_NAME, but will only work if the COMPANION_NAME is not shared in any other content pack.

Examples:
* `cc_spawn 1 ExampleAuthor.ExamplePack.ExampleCompanionName`
* `cc_spawn ExampleCompanionName`
* `cc_spawn 3 ExampleAuthor.ExamplePack.ExampleCompanionName`

## Reloading
Using the `cc_reload` command will reload the associated Custom Companions content packs and apply the changes to the existing map-based and follower-based spawns. This is useful to apply changes to a content pack and see how they reflect in-game, without having to reload the game itself.

**Note:** This command will remove all spawned companions in the area, but it will respawn those with an associated map-tile or equipped ring.

## Clearing
Using the `cc_clear` command will remove all companions (map-based and follower-based) from the current location.