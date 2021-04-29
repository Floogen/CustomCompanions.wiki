Property |  | Description
------------ | ------------- | -------------
`Name` | **Required** | Mame of the companion (Must not contain spaces)
`Type` | **Required** | `"Walking"` or `"Flying"` (Walking has collision with objects, Flying has no collision)
`EnableFarmerCollision` | **Optional** | Set `true` to enable collision with the farmer (**Only works with map-based spawns**)
`FrameSizeWidth` | **Required** | Width of each frame / tile in pixels
`FrameSizeHeight` | **Required** | Height of each frame / tile in pixels
`TileSheetPath` | **Optional** <sup>[1](#tileSheetPath)</sup> | Height of each frame / tile in pixels
`UniformAnimation` | **Required** <sup>[2](#uniformAnimation)</sup> | Animation that is always played, regardless of the moving direction
`StartingFrame` | **Required** <sup>[3](#frameValues)</sup> | Index of the first frame for this animation
`NumberOfFrames` | **Required** <sup>[3](#frameValues)</sup> | Number of frames to play (including the StartingFrame) in sequential order
`Duration` | **Required** <sup>[3](#frameValues)</sup> | Duration of each frame in milliseconds

1. <a name="tileSheetPath">`TileSheetPath` is only required if you're using an existing game asset (such as `"Characters\\Monsters\\Bat"`).</a>
2. <a name="uniformAnimation">`UniformAnimation` is only required if you're **not planning to use the four directional animations**. See the [Animating](https://github.com/Floogen/CustomCompanions/wiki/Animating) section for more details.</a>
3. <a name="frameValues">These properties are only required if you're **not using** `ManualFrames`. See the [Animating](https://github.com/Floogen/CustomCompanions/wiki/Animating) section for more details.</a>