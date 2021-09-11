A basic content pack for Custom Companions has support for spawning companions via map tile properties.

It is also the foundation for the [advanced content packs](https://github.com/Floogen/CustomCompanions/wiki/Creating-an-Advanced-Content-Pack), which support spawning companions through [Json Asset](https://github.com/spacechase0/JsonAssets) created rings.

### TL;DR Edition
1. Create a parent folder with the content pack's name.
2. Create and fill in `manifest.json` as a [content pack](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest).
3. Create a `Companions` folder, add it under the content pack's main folder.
4. Create a sub-folder under `Companions` with the name of the creature _with no spaces_.
5. Create a `companion.json` under the created sub-folder, using the required fields [found here](https://github.com/Floogen/CustomCompanions/wiki/Creating-a-Basic-Content-Pack#adding-companions).
6. Optionally create a `companion.png` under the same sub-folder, if you're not using an existing game asset.

# Structure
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

**Note:** You can see by the sub-folder names `ExampleCompanionUsingCustomAsset` and `ExampleCompanionUsingGameAsset` that the former uses a custom asset (via `companion.png`) and the latter uses existing game assets (specified in `companion.json`).

<br/><br/>
If this is your first time creating a content pack, it may be useful to read the [Stardew Valley Wiki for creating a content pack](https://stardewvalleywiki.com/Modding:Content_packs).

# First Steps
The first step to making your content pack is to create a top level folder with the name of your content pack. For example: `[CC] Example Pack`.

After that, you'll want to create the `manifest.json` file under that folder. Detailed instructions can be found on the [Stardew Valley Wiki](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest). Additionally, you can check out the [example manifest.json](https://github.com/Floogen/CustomCompanions/blob/development/CustomCompanions/Examples/%5BCC%5D%20Example%20Pack/manifest.json) as a reference.

For example:
```
[CC] Example Pack
└──  manifest.json
```
<br/><br/>
It is important to note that the `manifest.json` file must contain the following for it to be a content pack by Custom Companions:
```json
"ContentPackFor": {
    "UniqueID": "PeacefulEnd.CustomCompanions",
    "MinimumVersion": "USE.LATEST.VERSION"
}
```

**Note:** Replace `"MinimumVersion": "USE.LATEST.VERSION"` with the latest version number of Custom Companions [found here](https://github.com/Floogen/CustomCompanions/blob/136bd675fcacab23210ffa58064858c490d1e8b6/CustomCompanions/Properties/AssemblyInfo.cs#L35).

&nbsp;
# Creating Companions

### The folder structure
You will first need to create a `Companions` folder underneath your main content pack folder.

After creating the `Companions` folder you'll want to create a sub-folder **for each companion** you want to add, like so:
```
.
└── Companions
    ├── ExampleCompanionUsingCustomAsset
    │
    └── ExampleCompanionUsingGameAsset
```
&nbsp;
## Adding companions
To add a companion to your content pack, the framework requires a `companion.json` under each sub-folder of `Companions`.

For example: 
```
.
└── Companions
    ├── ExampleCompanionUsingCustomAsset
    │   ├── companion.json
    │   └── companion.png
    │
    └── ExampleCompanionUsingGameAsset
        └── companion.json
```

The file `companion.json` determines the name, type, animation and behavior of the companion. There are _a lot_ properties, but most of them are optional. A [full list of properties](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties) is available, with details on what each one property does. 

Here's a brief overview of the required properties for a bare minimum `companion.json`:

Property |  | Description | Default
------------ | ------------- | ------------- | -------------
`Name` | **Required** | Name of the companion (Must not contain spaces) | `N/A`
`Type` | **Required** | `"Walking"`, `"Jumping"` or `"Flying"`<br/>(`Walking` and `Jumping` collides with objects) | `N/A`
`FrameSizeWidth` | **Required** | Width of each frame / tile in pixels | `N/A`
`FrameSizeHeight` | **Required** | Height of each frame / tile in pixels | `N/A`
`TileSheetPath` | **Optional** <sup>[1](#tileSheetPath)</sup> | Required when using an existing game asset (e.g. Animals\\\Rabbit) | 
`UniformAnimation` | **Required** <sup>[2](#uniformAnimation)</sup> | Animation that is always played, regardless of the moving direction | `N/A`
`StartingFrame` | **Required** <sup>[3](#frameValues)</sup> | Index of the first frame for this animation | `N/A`
`NumberOfFrames` | **Required** <sup>[3](#frameValues)</sup> | Number of frames to play (including the StartingFrame) in sequential order | `N/A`
`Duration` | **Required** <sup>[3](#frameValues)</sup> | Duration of each frame in milliseconds | `N/A`

1. <a name="tileSheetPath">`TileSheetPath` is only required if you're using an existing game asset (such as `"Characters\\Monsters\\Bat"`).</a>
2. <a name="uniformAnimation">`UniformAnimation` is only required if you're **not planning to use the four directional animations**. See the [Animating](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#animation-properties) section for more details.</a>
3. <a name="frameValues">These properties are only required if you're **not using** `ManualFrames`. See the [Animating](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#animation-properties) section for more details.</a>

### Basic example
This is a simple `companion.json`, which adds a silent flying Bat (using existing game assets) as a **Flying** companion.

```jsonc
{
  "Name": "ExampleCompanionUsingGameAsset",
  "Type": "Flying",

  "FrameSizeWidth": 16,
  "FrameSizeHeight": 32,
  "TileSheetPath": "Characters\\Monsters\\Bat",

  "UniformAnimation": { 
    "StartingFrame": 0,
    "NumberOfFrames": 4,
    "Duration": 50
  }
}

```
### Using custom sprites
You'll notice the folder `ExampleCompanionUsingGameAsset` doesn't contain a `companion.png`. This is (as the name suggests) due to the `companion.json` utilizing the `TileSheetPath` property, which accesses existing game assets.

If you want to utilize your own sprite assets, you'll need to add a `companion.png` file, like so:
```
.
└── Companions
    └── ExampleCompanionUsingCustomAsset
        ├── companion.json
        └── companion.png
```

**Note:** Remove the `TileSheetPath` property if using a custom sprite.

## Animating, Idle Behaviors, Colors, Light and Sounds
Custom Companions has several advanced properties that can be used to modify the companion's appearance and idle behavior.

As such, these properties are broken down into their own sections:
* [Animating](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#animation-properties)
* [Idle Behaviors](https://github.com/Floogen/CustomCompanions/wiki/Idle-Behaviors)
* [Colors](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#colors-properties)
* [Light](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#light-properties)
* [Sounds](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#sounds-properties)

# Next Step
If you'd like your newly created companions to follow your player, you'll need to implement an [advanced content pack](https://github.com/Floogen/CustomCompanions/wiki/Creating-an-Advanced-Content-Pack).

If you're looking to spawn the companions through a map tile, then you'll want to [look here](https://github.com/Floogen/CustomCompanions/wiki/Spawning-a-Companion-via-Map-Tile).

If you're looking for examples, see the [examples page](https://github.com/Floogen/CustomCompanions/wiki/Examples).