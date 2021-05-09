[Content Patcher](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide.md#what-is-content-patcher) is a powerful tool which allows you to edit game / custom assets based on [various conditions](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-tokens-guide.md#conditions).

Custom Companions integrates with Content Patcher by creating [dynamic tokens](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/extensibility.md#add-a-token) via Content Patcher's API. Through these tokens, you can modify a Custom Companion's properties and the changes will be applied while the game is running (according the content pack's [Update field](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide.md#common-fields). This allows you to do things such as changing the companion's idle animation based on the current time or change its color based on the weather. All the [companion's properties](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties) are changeable via Content Patcher, except for the `Name` value.

**Note:** Using Content Patcher along with Custom Companions requires a fair bit of understanding of both mods. Please make sure to read over the [Creating a Basic Content Pack](https://github.com/Floogen/CustomCompanions/wiki/Creating-a-Basic-Content-Pack) and Content Patcher's [Author Guide](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide.md) before proceeding.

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