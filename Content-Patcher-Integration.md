[Content Patcher](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide.md#what-is-content-patcher) is a powerful tool which allows you to edit game / custom assets based on [various conditions](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-tokens-guide.md#conditions).

Custom Companions integrates with Content Patcher by creating [dynamic tokens](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/extensibility.md#add-a-token) via Content Patcher's API. Through these tokens, you can modify a Custom Companion's properties and the changes will be applied while the game is running (according the content pack's [Update field](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide.md#common-fields). This allows you to do things such as changing the companion's idle animation based on the current time or change its color based on the weather. All the [companion's properties](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties) are changeable via Content Patcher, except for the `Name` value.

**Note:** Using Content Patcher along with Custom Companions requires a fair bit of understanding of both mods and this part of the Wiki assumes you are familiar with them. If you are not, please read over the [Creating a Basic Content Pack](https://github.com/Floogen/CustomCompanions/wiki/Creating-a-Basic-Content-Pack) and Content Patcher's [Author Guide](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide.md) before proceeding.

## Using Content Patcher
To utilize Content Patcher, you'll need to first make a content pack for Content Patcher with a required dependency on Custom Companions.

An example `manifest.json` for a Content Patcher content pack:
```jsonc
{
  "Name": "Example Content Patcher Test For Custom Companions",
  "Author": "ExampleAuthor",
  "Version": "1.0.0",
  "Description": "Tests for using Content Patcher to modify Custom Companion packs.",
  "UniqueID": "ExampleAuthor.ContentPatcherForCustomCompanions",
  "UpdateKeys": [ "Nexus:???" ],
  "ContentPackFor": {
    "UniqueID": "Pathoschild.ContentPatcher"
  },
  "Dependencies": [
     {
        "UniqueID": "PeacefulEnd.CustomCompanions",
        "IsRequired": true,
     }
  ]
}
```

### Making Property Changes
To start making changes to the companion's properties, you'll need to create a `content.json` file. This file is utilized by Content Patcher to detect which changes the content pack wants to make.

Example of a `content.json` with various conditions:
```jsonc
{
  "Format": "1.22.0",
  "Changes": [
    {
      "Action": "EditData",
      "Target": "{{PeacefulEnd.CustomCompanions/Companions:ExampleAuthor.ExamplePack.ExampleAlternativeWanderWalkingCow}}",
      "Entries": {
        "Companion": {
          "InspectionDialogue": "{{Time}}",
          "Colors": [
            [
              255,
              255,
              255,
              255
            ],
            [
              255,
              198,
              0,
              255
            ],
            [
              "{{Random:100, 200 |key={{Time}} }}",
              198,
              225,
              130
            ]
          ],
          "Light": {
            "Color": [
              255,
              255,
              255,
              255
            ],
            "Radius": 2.5,
            "OffsetX": 8,
            "OffsetY": 16,
            "PulseSpeed": "{{Random:1000, 5000 |key={{Time}} }}",
            "PulseMinRadius": 1
          },
          "IdleBehavior": "{{Random:Nothing, Wander |key={{Time}} }}",
          "DownAnimation": {
            "StartingFrame": 0,
            "NumberOfFrames": 4,
            "Duration": 100,
            "IdleAnimation": {
              "StartingFrame": "{{Random:0, 12 |key={{Time}} }}",
              "NumberOfFrames": 1,
              "Duration": 500
            }
          },
          "TileSheetPath": "{{Random:Animals\\White Cow, Animals\\Brown Cow |key={{Time}} }}",
          "Sounds": [
            {
              "SoundName": "cow",
              "WhenToPlay": "Idle",
              "Pitch": 1200,
              "MinPitchRandomness": -200,
              "MaxPitchRandomness": 201,
              "TimeBetweenSound": 5000,
              "ChanceOfPlaying": "{{Random:0, 1 |key={{Time}} }}"
            }
          ],
          "EnableFarmerCollision": "{{Random:false, true |key={{Time}} }}",
          "EnableShadow": "{{Random:false, true |key={{Time}} }}",
          "TravelSpeed": "{{Random:1, 3 |key={{Time}} }}"
        }
      },
      "Update": "OnLocationChange, OnTimeChange"
    }
  ]
}
```

### The Custom Companions token
Notice the `"Target"` property is set to: `{{PeacefulEnd.CustomCompanions/Companions:ExampleAuthor.ExamplePack.ExampleAlternativeWanderWalkingCow}}`

This is the dynamic token created by the framework to enable Content Patcher to target a companion's property. In this particular example, the Custom Companion token is targeting the `ExampleAuthor.ExamplePack.ExampleAlternativeWanderWalkingCow` companion (from the [example pack](https://github.com/Floogen/CustomCompanions/blob/0808a6cce2b20d9d05d5470d7ddd345054835589/CustomCompanions/Examples/%5BCC%5D%20Example%20Pack/Companions/ExampleAlternativeWanderWalkingCow/companion.json#L2)).

The token's structure is as follows:
`{{PeacefulEnd.CustomCompanions/Companions:CUSTOM_COMPANION_MANIFEST_UNIQUE_ID.COMPANION_NAME}}`

**Note:** The input value `CUSTOM_COMPANION_MANIFEST_UNIQUE_ID.COMPANION_NAME` should be the manifest unique ID of the Custom Companion content pack, _not_ the Content Patcher manifest.

## Caveats
When using Content Patcher to make changes to a companion's properties, there are a few things to keep in mind.

#### Update rates
The framework will sync changes immediately with Content Patcher when using `OnDayStart` or `OnLocationChange` for the `Update` field. However, if the Content Patcher content pack is utilizing `OnTimeChange`, there may be up to a 5 second delay before changes are detected. This is due to a lack of an asset invalidation event, which is needed to communicate when these changes occur. As such, these changes must be manually detected at a set period.

**Note:** If using an Update rate of `OnTimeChange` to patch a custom companion, you'll need to have the companion property `EnablePeriodicPatchCheck` set to `true`.

#### Shared properties
When modifying a companion's properties, it is important to remember that changes are shared across all instances of that particular companion. This means if you do a change to a companion's color based on the player's location, you'll modify all instances of that companion across all locations to match the player's location.

For example:
* You patch `ExampleAlternativeWanderWalkingCow` to be green at the farm and red at the desert.
* You walk to the farm. The cow at the farm will be green, however the cow at the desert will also be green.
* If you walk to the desert, the colors of both cows will be red.

To work around this, it is recommended you create a Custom Companion for each location you wish to do conditional changes to.