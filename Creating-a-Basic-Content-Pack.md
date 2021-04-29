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

This basic content pack enables map-based creature spawning. You can see by the sub-folder names `ExampleCompanionUsingCustomAsset` and `ExampleCompanionUsingGameAsset` that the former uses a custom asset (via `companion.png`) and the latter uses existing game assets (specified in `companion.json`).


&nbsp;
# First Steps
The first step to making your content pack is to create a `manifest.json` file. Detailed instructions can be found on the [Stardew Valley Wiki](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest). Additionally, you can check out the [template manifest.json]() as a reference.


It is important to note that the file must contain the following for it to be a content pack by Custom Companions:
```json
"ContentPackFor": {
    "UniqueID": "PeacefulEnd.CustomCompanions",
    "MinimumVersion": "USE.LATEST.VERSION"
}
```

**Note:** For `"MinimumVersion": "USE.LATEST.VERSION"` replace it with the latest version number of Custom Companions [found here]().