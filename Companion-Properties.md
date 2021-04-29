Property |  | Description
------------ | ------------- | -------------
`Name` | **Required** | Mame of the companion (Must not contain spaces)
`Type` | **Required** | `"Walking"` or `"Flying"` (Walking has collision with objects, Flying has no collision)
`FrameSizeWidth` | **Required** | Width of each frame / tile in pixels
`FrameSizeHeight` | **Required** | Height of each frame / tile in pixels
`TileSheetPath` | **Optional** <sup>[1](#tileSheetPath)</sup> | Height of each frame / tile in pixels
`UniformAnimation` | **Required** <sup>[2](#uniformAnimation)</sup> | Animation that is always played, regardless of the moving direction
`StartingFrame` | **Required** <sup>[3](#frameValues)</sup> | Index of the first frame for this animation
`NumberOfFrames` | **Required** <sup>[3](#frameValues)</sup> | Number of frames to play (including the StartingFrame) in sequential order
`Duration` | **Required** <sup>[3](#frameValues)</sup> | Duration of each frame in milliseconds
