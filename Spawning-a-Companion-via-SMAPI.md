The framework supports spawning map-based companions via the following debug command: `cc_spawnCompanion`

This command takes the following arguments: [Quantity, UNIQUE_ID.COMPANION_NAME]

**NOTE:** The `UNIQUE_ID.COMPANION_NAME` can do a fuzzy search based on COMPANION_NAME, but will only work if the COMPANION_NAME is not shared in any other content pack.

Examples:
* `cc_spawnCompanion 1 ExampleAuthor.ExamplePack.ExampleCompanionName`
* `cc_spawnCompanion ExampleCompanionName`
* `cc_spawnCompanion 3 ExampleAuthor.ExamplePack.ExampleCompanionName`