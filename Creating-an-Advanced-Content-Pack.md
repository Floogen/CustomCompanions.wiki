An advanced content pack for Custom Companions has support for spawning companions through [Json Asset](https://github.com/spacechase0/JsonAssets) created rings.

**NOTE:** This page only covers utilizing Json Assets to add rings that will spawn companions. If you haven't read the [Creating a Basic Content Pack](https://github.com/Floogen/CustomCompanions/wiki/Creating-a-Basic-Content-Pack/) yet, please do so before continuing to this document.

# Structure
An advanced Custom Companions content pack consists of the following structure:
```
[CC] Basic Template Pack
├── manifest.json
│
├── Companions
│   ├── ExampleCompanionUsingCustomAsset
│   │   ├── companion.json
│   │   └── companion.png
│   │
│   └── ExampleCompanionUsingGameAsset
│       └── companion.json
│
└── Objects
    └── ExampleRing
        ├── object.json
        └── object.png
```

You'll notice the only difference between the basic and advanced content pack is that the latter contains an Objects folder, which is required by Json Assets.

# Creating Rings
It is recommended to read over [Json Asset's documentation](https://github.com/spacechase0/JsonAssets#objects) for creating an object. This section will contain a brief overview on how to add a ring (object) to a Custom Companions content pack.

Under the content pack's main folder, besides the `Companion` folder, create an `Object` folder.
```
.
└── Companions
│
└── Objects
```