Property |  | Description | Default
------------ | ------------- | ------------- | -------------
`Name` | **Required** | Name of the companion (Must not contain spaces) | `N/A`
`Type` | **Required** | `"Walking"` or `"Flying"` (Walking collides with objects) | `N/A`
`EnableFarmerCollision` | **Optional** | Set `true` to enable collision with players <sup>[4](#collision)</sup> | `false`
`TravelSpeed` | **Optional** | Speed at which the companion travels | `6`
`SpawnDirection` | **Optional** | The direction the companion faces when first spawned (0 is up, 1 is right, etc.) | `2`
`FrameSizeWidth` | **Required** | Width of each frame / tile in pixels | `N/A`
`FrameSizeHeight` | **Required** | Height of each frame / tile in pixels | `N/A`
`TileSheetPath` | **Optional**<sup>[1](#tileSheetPath)</sup> | Height of each frame / tile in pixels | 
`UniformAnimation` | **Required**<sup>[2](#uniformAnimation)</sup> | Animation that is always played, regardless of the moving direction | `N/A`
`StartingFrame` | **Required**<sup>[3](#frameValues)</sup> | Index of the first frame for this animation | `N/A`
`NumberOfFrames` | **Required**<sup>[3](#frameValues)</sup> | Number of frames to play (including the StartingFrame) in sequential order | `N/A`
`Duration` | **Required**<sup>[3](#frameValues)</sup> | Duration of each frame in milliseconds | `N/A`

1. <a name="tileSheetPath">`TileSheetPath` is only required if you're using an existing game asset (such as `"Characters\\Monsters\\Bat"`).</a>
2. <a name="uniformAnimation">`UniformAnimation` is only required if you're **not planning to use the four directional animations**. See the [Animating](https://github.com/Floogen/CustomCompanions/wiki/Animating) section for more details.</a>
3. <a name="frameValues">These properties are only required if you're **not using** `ManualFrames`. See the [Animating](https://github.com/Floogen/CustomCompanions/wiki/Animating) section for more details.</a>
4. <a name="collision">Only usable on map-based spawns. Companions that follow the player ignore this setting.</a>