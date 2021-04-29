A basic content pack for Custom Companions has support for spawning companions through [Json Asset](https://github.com/spacechase0/JsonAssets) created rings.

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