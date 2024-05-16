Custom Companions has support for spawning companions through [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915) created rings.

**NOTE:** This page only covers utilizing Content Patcher to add rings that will spawn companions. If you haven't read the [Creating a Basic Content Pack](https://github.com/Floogen/CustomCompanions/wiki/Creating-a-Basic-Content-Pack/) yet, please do so before continuing to this document.

# Creating Rings
It is recommended to read over [Content Patcher's documentation](https://github.com/Pathoschild/StardewMods/blob/stable/ContentPatcher/docs/author-guide.md#readme) for creating an object. This section will contain a brief overview on how to add a ring (object).

Within the `content.json` file that looks like this:
```jsonc
{
  "Format": "2.0.0",
  "Changes": [
    // Content Patcher ring creation
    {
      "Action": "Load",
      "Target": "CustomCompanions/Rings/PeacefulEnd.ContentPatcherForCustomCompanions/ExampleRing",
      "FromFile": "Assets/example_ring.png"
    },
    {
      "Action": "EditData",
      "Target": "Data/Objects",
      "Entries": {
        "PeacefulEnd.ContentPatcherForCustomCompanions_ExampleContentPatcherRing": {
          "Name": "PeacefulEnd.ContentPatcherForCustomCompanions_ExampleContentPatcherRing",
          "DisplayName": "Example Custom Companion Ring",
          "Description": "An example ring for Custom Companions.",
          "Type": "Ring",
          "Category": 0,
          "Price": 0,
          "Texture": "CustomCompanions/Rings/PeacefulEnd.ContentPatcherForCustomCompanions/ExampleRing",
          "SpriteIndex": 0,
          "Buffs": null,
          "ExcludeFromFishingCollection": true,
          "ExcludeFromShippingCollection": true,
          "ExcludeFromRandomSale": true,
          "CustomFields": {
            "PeacefulEnd.CustomCompanions/Companions/Variety": 2,

            "PeacefulEnd.CustomCompanions/Companions/0/Id": "ExampleAuthor.ExamplePack.ExampleFlyingCompanion",
            "PeacefulEnd.CustomCompanions/Companions/0/NumberToSummon": 1,

            "PeacefulEnd.CustomCompanions/Companions/1/Id": "ExampleAuthor.ExamplePack.ExampleFirefly",
            "PeacefulEnd.CustomCompanions/Companions/1/NumberToSummon": 3
          }
        }
      }
    }

```

The following `CustomFields` properties are required for each ring you add via Content Patcher.

Property | Description
------------ | -------------
`PeacefulEnd.CustomCompanions/Companions/Variety` | This should contain the amount of possible companions that can spawn with this ring.
`PeacefulEnd.CustomCompanions/Companions/ZERO_INDEXED_NUMBER_HERE/Id` | This should be the value of your companion.json's `Name` property.
`PeacefulEnd.CustomCompanions/Companions/ZERO_INDEXED_NUMBER_HERE/NumberToSummon` | This should be the number of companions to summon for this type.