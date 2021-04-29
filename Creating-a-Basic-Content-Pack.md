# Overview
A basic Custom Companions content pack consists of the following structure:
```
[CC] Basic Template Pack
├── manifest.json
│
└── Companions
    ├── ExampleCompanionUsingCustomAsset
    │   ├── companion.json
    │   └── companion.png
    │
    └── ExampleCompanionUsingGameAsset
        └── companion.json
```

This basic content pack enables map-based creature spawning.

**Note:** You can see by the sub-folder names `ExampleCompanionUsingCustomAsset` and `ExampleCompanionUsingGameAsset` that the former uses a custom asset (via `companion.png`) and the latter uses existing game assets (specified in `companion.json`).


&nbsp;
# First Steps
The first step to making your content pack is to create a top level folder with the name of your content pack. For example: `[CC] Example Pack`.

After that, you'll want to create the `manifest.json` file under that folder. Detailed instructions can be found on the [Stardew Valley Wiki](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest). Additionally, you can check out the [template manifest.json]() as a reference.

It is important to note that the `manifest.json` file must contain the following for it to be a content pack by Custom Companions:
```json
"ContentPackFor": {
    "UniqueID": "PeacefulEnd.CustomCompanions",
    "MinimumVersion": "USE.LATEST.VERSION"
}
```

**Note:** Replace `"MinimumVersion": "USE.LATEST.VERSION"` with the latest version number of Custom Companions [found here]().

&nbsp;
# Creating a Companion
To add a companion to your content pack, you will first need to create a `Companions` sub-folder underneath your main content pack folder.

After creating the `Companions` folder you'll want to create a sub-folder **for each companion** you want to add, like so:
```
.
└── Companions
    ├── ExampleCompanionUsingCustomAsset
    │
    └── ExampleCompanionUsingGameAsset
```

&nbsp;
# TL;DR Edition
1. Create a parent folder with content pack's name.
2. Create and fill in `manifest.json` as a [content pack](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest).
3. Create a `Companions`, add it under the content pack's main folder.
4. Create a sub-folder under `Companions` with the name of the creature _with no spaces_.
5. Create a `companion.json` under the created sub-folder, using the required fields [found here]().
6. Optionally create a `companion.png` under the same sub-folder, if you're not using an existing game asset.