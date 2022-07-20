Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Name` | `true` | Name of the companion (Must not contain spaces) | `N/A`
`Type` | `true` | `"Walking"`, `"Jumping"` or `"Flying"`<br/>See [Companion Types](https://github.com/Floogen/CustomCompanions/wiki/Companion-Types) for more details. | `N/A`
`EnableSpawnAtDayStart` | `false` | Set `true` to force the companion to be spawned at the start of the day, rather than being spawned on warping to a new location. <sup>[4](#mapBasedOnly)</sup> | `false`
`EnablePeriodicPatchCheck` | `false` | [Obsolete with v2.3+]<br/>Set `true` to enable a periodic check for Content Patcher patches. <sup>[9](#contentPatcher)</sup><br/>Only required if doing patches with an Update rate of `OnTimeChange`. | `false`
`EnableFarmerCollision` | `false` | Set `true` to enable collision with players <sup>[4](#mapBasedOnly)</sup> | `false`
`EnableCharacterCollision` | `true` | Set `false` to disable collision with NPCs or other companions.<sup>[4](#mapBasedOnly)</sup> | `false`
`EnableShadow` | `false` | Set `true` to enable a shadow under the the companion. <br/>Base size is relative to half the width of the companion. | `false`
`Shadow` | `false` | See [Shadow](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#shadow-properties). | `false`
`EnableBreathing` | `false` | Set `true` to enable the breathing animation that villagers have.<br/> Note: Only applies while the companion is standing still. | `false`
`EnableEventAppearance` | `false` | Set `true` to enable the companion to appear during an event or festival <sup>[4](#mapBasedOnly)</sup> | `false`
`TravelSpeed` | `false` | Speed at which the companion travels | `6`
`SpawnDirection` | `false` | The direction the companion faces when first spawned (0 is up, 1 is right, etc.) <br/>Will randomly pick a direction if this field is not given. | `RANDOM`
`SpawnOffsetX` | `false` | X offset (from player) of where to spawn <sup>[5](#offsetX)</sup> | `0`
`SpawnOffsetY` | `false` | Y offset (from player) of where to spawn <sup>[6](#offsetY)</sup> | `0`
`MaxIdleDistance` | `false` | Determines how far away (in pixels)<sup>[3](#pixels)</sup> the companion can travel during idle behavior <sup>[7](#ignoreDistance)</sup> | `128`
`MaxDistanceBeforeTeleport` | `false` | Determines how far away (in pixels)<sup>[3](#pixels)</sup> the companion can be before teleporting to its anchor <sup>[7](#ignoreDistance)</sup> | `512`
`DirectionChangeChanceWhileMoving` | `false` | Determines the chance of randomly changing directions while moving.<sup>[4](#mapBasedOnly)</sup> <br/>This value is checked every game tick, so a low value is recommended. | `0.007`
`DirectionChangeChanceWhileIdle` | `false` | Determines the chance of randomly changing directions while idle.<sup>[4](#mapBasedOnly)</sup> <br/>This value is checked every game tick, so a low value is recommended. | `0.1`
`ChanceForHalting` | `false` | Determines the chance of halting / pausing movement while moving.<sup>[4](#mapBasedOnly)</sup> | `1.0`
`MinHaltTime` | `false` | Minimum amount of milliseconds to wait after halting.<sup>[4](#mapBasedOnly)</sup> | `2000`
`MaxHaltTime` | `false` | Maximum amount of milliseconds to wait after halting.<sup>[4](#mapBasedOnly)</sup> | `10000`
`InspectionDialogue` | `false` | Displays the given string when interacting with a map-based spawn. <sup>[4](#mapBasedOnly)</sup></br><br/>This property is ignored if `DialogueSequence` is given, unless the given sequence has no valid texts. | `""`
`DialogueSequence` | `false` | Displays a string from the given list (in sequential order) when interacting with a map-based spawn <sup>[4](#mapBasedOnly)</sup> | `""`
`Portrait` | `false` | Displays a portrait if `InspectionDialogue` or `DialogueSequence` is used.<sup>[4](#mapBasedOnly)</sup><br/>Requires a `portrait.png` file under the companion folder. <br/>See [Portrait](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#portrait-properties) for more details. | `"N/A`
`OverheadTextCheckInterval` | `false` | Amount of milliseconds before attempting to display overhead text <sup>[4](#mapBasedOnly)</sup><br/> | `5000`
`OverheadTextChance ` | `false` | Chance of text appearing overhead after reaching the `OverheadTextCheckInterval` <sup>[4](#mapBasedOnly)</sup><br/> | `0.5`
`OverheadTexts ` | `false` | List of overhead texts to display over the companion <sup>[4](#mapBasedOnly)</sup><br/> See [Overhead Texts](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#overhead-texts) | `N/A`
`IdleBehavior` | `false` | Determines how the companion acts while idle (See [Idle Behaviors](https://github.com/Floogen/CustomCompanions/wiki/Idle-Behaviors)) | `"Nothing"`
`IdleArguments` | `false` | Array of values used by IdleBehavior ([Idle Behaviors](https://github.com/Floogen/CustomCompanions/wiki/Idle-Behaviors#idle-arguments)) | `[]`
`TargetNpcName` | `false` | Forces `FOLLOW` type companions to follow a specific NPC, player or companion by that name.<sup>[4](#mapBasedOnly)</sup> | `N/A`
`DespawnOnTile ` | `false` | Despawns the companion once they reach the tile coordinates specified.<sup>[4](#mapBasedOnly)</sup> | `[]`
`DespawnOnTimer ` | `false` | Despawns the companion once they have existed for the specified amount of milliseconds.<sup>[4](#mapBasedOnly)</sup> | `-1`
`Respawn` | `false` | Determines if the companion will respawn upon a player re-entering the map.<sup>[4](#mapBasedOnly)</sup><br/>Only applies to companions that have been despawned. | `false`
`CollisionPositionX` | `false` | X-offset for collision box.<sup>[4](#mapBasedOnly)</sup> <sup>[10](#collision)</sup> | `0`
`CollisionPositionY` | `false` | Y-offset for collision box.<sup>[4](#mapBasedOnly)</sup> <sup>[10](#collision)</sup> | `0`
`CollisionPositionHeight` | `false` | Manual override of the collision box's height.<sup>[4](#mapBasedOnly)</sup> <sup>[10](#collision)</sup><br/>Omit this property to use the game's default collision box based on sprite size. | `0`
`CollisionPositionWidth` | `false` | Manual override of the collision box's width.<sup>[4](#mapBasedOnly)</sup> <sup>[10](#collision)</sup><br/>Omit this property to use the game's default collision box based on sprite size. | `0`
`Colors` | `false` | List of colors to overlay on the sprite. One is picked at random when spawned.<br>See [Colors](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#colors-properties) for more details. | `N/A`
`IsPrismatic` | `false` | Set `true` for the companion's colors to change like a Prismatic Slime.<br/>If Colors contains values, the companion will randomly be pick a color or prismatic. | `false`
`Light` | `false` | See [Light](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#light-properties). | `N/A`
`Sounds` | `false` | See [Sound](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#sounds-properties). | `N/A`
`AppearUnderwater ` | `false` | Causes the companion to appear under the water tile waving effect | `false`
`Scale` | `false` | Affects the scale of how the sprite will appear in-game | `1.0`
`FrameSizeWidth` | `true` | Width of each frame / tile in pixels | `N/A`
`FrameSizeHeight` | `true` | Height of each frame / tile in pixels | `N/A`
`TileSheetPath` | `false`<sup>[1](#tileSheetPath)</sup> | Required when using an existing game asset (e.g. Animals\\\Rabbit) | 
`UniformAnimation` | `true`<sup>[2](#uniformAnimation)</sup> | Animation that is played regardless of the moving direction.<br/> See [Animation](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#animation-properties) | `N/A`
`UpAnimation` | `true`<sup>[8](#directionalAnimation)</sup> | Animation played when moving upwards.<br/> See [Animation](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#animation-properties) | `N/A`
`DownAnimation` | `true`<sup>[8](#directionalAnimation)</sup> | Animation played when moving downwards.<br/> See [Animation](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#animation-properties) | `N/A`
`LeftAnimation` | `true`<sup>[8](#directionalAnimation)</sup> | Animation played when moving left.<br/> See [Animation](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#animation-properties) | `N/A`
`RightAnimation` | `true`<sup>[8](#directionalAnimation)</sup> | Animation played when moving right.<br/> See [Animation](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#animation-properties) | `N/A`
`MinTilesForNearby` | `false` | A radius of tiles that the player must be within before the companion uses the `UpdateWhenPlayerNearby` property.<sup>[4](#mapBasedOnly)</sup> | `1`
`UpdateWhenPlayerNearby` | `false` | Replaces the current model with a given model.<sup>[4](#mapBasedOnly)</sup><br/> See [Update Properties](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#update-properties) | `N/A`
`MinTilesForAway` | `false` | A radius of tiles that the player must be outside of before the companion uses the `ResetWhenPlayerAway` property.<sup>[4](#mapBasedOnly)</sup> | `1`
`ResetWhenPlayerAway` | `false` | Resets the model if it was replaced via `UpdateWhenPlayerNearby`.<sup>[4](#mapBasedOnly)</sup><br/> See [Update Properties](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#update-properties) | `N/A`

1. <a name="tileSheetPath">`TileSheetPath` is only required if you're using an existing game asset (such as `"Characters\\Monsters\\Bat"`).</a>
2. <a name="uniformAnimation">`UniformAnimation` is only required if you're **not planning to use the four directional animations**. See the [Animation](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#animation-properties) section for more details.</a>
3. <a name="pixels">To convert from in-game tiles to pixels, multiply the number of tiles by 64 (e.g. 4 tiles would be 256).</a>
4. <a name="mapBasedOnly">Only usable on map-based spawns. Companions that follow the player ignore this setting.</a>
5. <a name="offsetX">Negative values will spawn to left of player, positive will spawn to right of player.</a>
6. <a name="offsetY">Negative values will spawn above player head, positive will spawn below player head.</a>
7. <a name="ignoreDistance">If set to `-1`, it will be treated as no limit.</a>
8. <a name="directionalAnimation">Only required if **not** using `UniformAnimation`. Requires all four directional (UpAnimation, RightAnimation, etc.) when used.</a>
9. <a name="contentPatcher">The framework will always check for Content Patcher patches when changing locations. This field is only needed if you are doing a patch with an Update rate of `OnTimeChange` against a companion.</a>
10. <a name="collision">Sprites larger than 16x32 may require utilizing these properties, if the companion is required to path through tight corridors (such as doors).</a><br/>
    a. See [ExampleWalkerSimplePathTest](https://github.com/Floogen/CustomCompanions/blob/stable/CustomCompanions/Examples/%5BCC%5D%20Example%20Pack/Companions/ExampleWalkerSimplePathTest/companion.json#L19) (which uses a cow sprite) for reference in overriding collision properties.<br/>

# Animation Properties
The Animation properties consist of several different objects.

There are a few important things to note:
* `UniformAnimation` is not required if using the directional animations (`UpAnimation`, `LeftAnimation`, etc.)
* If using directional animations, **all four must be defined** (`UpAnimation`, `LeftAnimation`, etc.)
* If both `UniformAnimation` and the directional animations are given, the directional animations will be used

## UniformAnimation / UpAnimation / DownAnimation / LeftAnimation / RightAnimation
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`StartingFrame` | `true` <sup>[1](#frameValues)</sup> | Index of the first frame for this animation | `N/A`
`NumberOfFrames` | `true` <sup>[1](#frameValues)</sup> | Number of frames to play (including the `StartingFrame`) in sequential order | `N/A`
`Duration` | `true` <sup>[1](#frameValues)</sup> | Duration of each frame in milliseconds | `N/A`
`ManualFrames` | `false` | See [ManualFrames](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#manualframes) | `N/A`
`IdleAnimation` | `false` | Frames played when companion isn't moving. See [IdleAnimation](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#idleanimation) | `N/A`

1. <a name="frameValues">These properties are only required if you're **not using** `ManualFrames`. See the [ManualFrames](https://github.com/Floogen/CustomCompanions/wiki/Companion-Properties#manualframes) section for more details.</a>

`UniformAnimation` Example:
```jsonc
"UniformAnimation": {
    "StartingFrame": 8, // The index of the first frame for this animation (e.g. 0 is the up most left tile in companion.png)
    "NumberOfFrames": 4, // Number of frames to play (including the StartingFrame) in sequential order 
    "Duration": 50 // Duration of each frame in milliseconds
}
```

Directional Example:
```jsonc
// This plays when the companion travels upwards
"UpAnimation": {
  "StartingFrame": 8,
  "NumberOfFrames": 4,
  "Duration": 100
},

// This plays when the companion travels downwards
"DownAnimation": {
  "StartingFrame": 0,
  "NumberOfFrames": 4,
  "Duration": 100
},

// This plays when the companion travels left
"LeftAnimation": {
  "StartingFrame": 12,
  "NumberOfFrames": 4,
  "Duration": 100
},

// This plays when the companion travels right
"RightAnimation": {
  "StartingFrame": 4,
  "NumberOfFrames": 4,
  "Duration": 100
}
```

### ManualFrames
`ManualFrames` is an optional object that can be used in place of `StartingFrame`, `NumberOfFrames` and `Duration`. This is useful if the sprite sheet you're referencing doesn't have the animations in a sequential order.

Some things to note:
* If `StartingFrame` and `ManualFrames` are both given, `ManualFrames` will take priority
<br/>

Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Frame` | `true` <sup>[1](#frameValues)</sup> | Index of the frame | `N/A`
`Duration` | `true` <sup>[1](#frameValues)</sup> | Duration of the frame in milliseconds | `N/A`
`Flip` | `false` | Flips the sprite horizontally | `N/A`
`PlayOnlyOnce` | `false` | If true, this frame will only play once | `N/A`

<br/>

`UniformAnimation` (with `IdleAnimation` and `ManualFrames`) Example:
```jsonc
"UniformAnimation": {
  "ManualFrames": [
    {
      "Frame": 0,
      "Duration": 100
    },
    {
      "Frame": 1,
      "Duration": 100
    },
    {
      "Frame": 2,
      "Duration": 100
    },
    {
      "Frame": 3,
      "Duration": 100
    }
  ],

  // This is the animation that plays when the companion is not moving
  "IdleAnimation": {
    "ManualFrames": [
      {
        "Frame": 0,
        "Duration": 200
      },
      {
        "Frame": 1,
        "Duration": 200
      },
      {
        "Frame": 2,
        "Duration": 200
      }
    ]
  }
}
```

## IdleAnimation
`IdleAnimation` is an optional object that can be added under any Animation object (`UniformAnimation`, `UpAnimation`, etc.) to add animations that will play when the companion is not moving.

Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`StartingFrame` | `true` | Index of the first frame for this animation | `N/A`
`NumberOfFrames` | `true` | Number of frames to play (including the `StartingFrame`) in sequential order | `N/A`
`Duration` | `true` | Duration of each frame in milliseconds | `N/A`

<br/>

`UniformAnimation` (with `IdleAnimation`) Example:
```jsonc
"UniformAnimation": {
  "StartingFrame": 8, // The index of the first frame for this animation (e.g. 0 is the up most left tile in companion.png)
  "NumberOfFrames": 4, // Number of frames to play (including the StartingFrame) in sequential order 
  "Duration": 50, // Duration of each frame in milliseconds

  // This is the animation that plays when the companion is not moving
  "IdleAnimation": {
    "StartingFrame": 16,
    "NumberOfFrames": 2,
    "Duration": 500
  }
}
```

# Colors Properties
The Color property accepts a list of RGBA colors. One is picked at random during the spawning process of the companion.

Example:
```jsonc
"Colors": [
  [ 255, 255, 255, 255 ],
  [ 255, 198, 0, 255 ],
  [ 129, 198, 225, 130 ]
]
```

# Light Properties
The Light property contains several parameters, many of which are optional.

Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Color` | `true` | RGBA color of the light | `N/A`
`Radius` | `true` | Size of the light to give off in tiles. Accepts decimals | `N/A`
`OffsetX` | `false` | Offset from top left corner of companion | `0`
`OffsetY` | `false` | Offset from top left corner of companion | `0`
`PulseSpeed` | `false` | Amount of milliseconds to iterate between Radius to PulseMinRadius | `0`
`PulseMinRadius` | `false` | Minimum radius to shrink to during pulsing | `0`

Example:
```jsonc
"Light": {
  "Color": [ 255, 255, 255, 255 ],
  "Radius": 2.5,
  "OffsetX": 8,
  "OffsetY": 16,
  "PulseSpeed": 5000,
  "PulseMinRadius": 1
}
```

# Sounds Properties
The Sounds property accepts a list of Sound objects, which themselves contains several parameters.

Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`SoundName` | `true` | Name of in-game sound (see the [fan-maintained sound ID bank](https://docs.google.com/spreadsheets/d/1CpDrw23peQiq-C7F2FjYOMePaYe0Rc9BwQsj3h6sjyo/edit#gid=239695361))  | `N/A`
`WhenToPlay`<sup>[1](#whenToPlay)</sup> | `true` | [`Always`, `Idle`, `Moving`] Determines when to play the sound | `N/A`
`Pitch` | `false` | Amount of pitch to apply to a sound. A value of `-1` will have no pitch | `-1`
`MinPitchRandomness` | `false` | Minimum amount of randomness to add to the pitch | `0`
`MaxPitchRandomness` | `false` | Maximum amount of randomness to add to the pitch | `0`
`TimeBetweenSound` | `true` | Minimum amount of milliseconds to wait between playing the sound | `0`
`ChanceOfPlaying`<sup>[2](#chanceToPlay)</sup> | `false` | Gives the sound a random chance to play after `TimeBetweenSound`. Accepts decimals | `1`

1. <a name="whenToPlay">`Idle` will only play when the companion is standing still, `Moving` will play when moving and `Always` will always play.</a>
2. <a name="chanceToPlay">A value of 1 will always play after `TimeBetweenSound`. A value of 0.5 will play 50% of the time after `TimeBetweenSound`.</a>

Example:
```jsonc
"Sounds": [
  {
    "SoundName": "croak",
    "WhenToPlay": "Idle",
    "TimeBetweenSound": 1000,
    "ChanceOfPlaying": 0.3
  }
]
```

# Shadow Properties
The Shadow property contains several parameters, which modify the default shadow drawing.

Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`OffsetX` | `false` | Offsets shadow on X axis | `0`
`OffsetY` | `false` | Offsets shadow on Y axis | `0`
`Scale` | `false` | Scale of shadow.  | `0`
`Alpha` | `false` | The transparency of the shadow. 0 for transparent, 255 for fully opaque | `255`

Example:
```jsonc
"Shadow": {
  "OffsetX": 0,
  "OffsetY": -16,
  "Scale": 1,
  "Alpha": 255
}
```

Note: This example is moving the shadow up 16 pixels.

# Portrait Properties
The `Portrait` property contains several parameters, which modify the drawn portrait.

Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`FrameSizeWidth` | `true` | Width of each frame / tile in pixels. | `64`
`FrameSizeHeight` | `true` | Height of each frame / tile in pixels. | `64`
`FrameIndex` | `false` | Index of the selected portrait based on `FrameSizeWidth`x`FrameSizeHeight`. | `0`
`PortraitDisplayName ` | `false` | Overrides the companion's property name to display something different. | `COMPANION_NAME`

Example:
```jsonc
"InspectionDialogue": "Hello!",
"Portrait": {
  "PortraitDisplayName": "Murphy",
  "FrameSizeWidth": 64,
  "FrameSizeHeight": 64,
  "FrameIndex": 0
}
```

Additionally, the `Portrait` property requires a `portrait.png` file under the companion folder:
```
[CC] Basic Template Pack
├── manifest.json
│
└── Companions
    ├── ExampleCompanionUsingCustomAssetWithPortrait
    │   ├── companion.json
    │   ├── companion.png
    │   └── portrait.png
    │
    └── ExampleCompanionUsingGameAssetWithPortrait
        ├── companion.json
        └── portrait.png
```

Note: The `Portrait` property only works if `InspectionDialogue` or `DialogueSequence` is set on the companion.

# Dialogue Sequence
The `DialogueSequence` property accepts a list of DialogueSequence objects, which themselves contains several parameters.

Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Text` | `true` | Text to display. This property [supports translations](https://github.com/Floogen/CustomCompanions/wiki/Adding-Translations#using-i18n) | `""`
`DisplayOnce` | `false` | If `true`, then the `Text` will only be displayed once | `false`
`PortraitIndex` | `false` | If `Portrait` is defined and this property is given, the companion's `Portrait.FrameIndex` will be overriden. | `-1`

Example:
```jsonc
"DialogueSequence": [
  {
    "Text": "Hello there!"
  },
  {
    "Text": "You should only see this text once.",
    "DisplayOnce": true,
    "PortraitIndex": 3
  },
  {
    "Text": "Leaves from the vine, falling so slow...",
    "PortraitIndex": 2
  }
]
```

# Overhead Texts
The `OverheadTexts` property accepts a list of Overhead objects, which themselves contains several parameters.

Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Text` | `true` | Text to display overhead. This property [supports translations](https://github.com/Floogen/CustomCompanions/wiki/Adding-Translations#using-i18n) | `""`
`ChanceWeight` | `false` | Chance of being selected from `OverheadTexts` list | `1.0`
`TextLifetime` | `false` | The amount of milliseconds the text will appear overhead  | `3000`

Example:
```jsonc
"OverheadTexts": [
  {
    "Text": "Example Text Here!",
    "ChanceWeight": 0.5,
    "TextLifetime": 3000
  },
  {
    "Text": "01101001 00100000 01101000 01100001 01110110 01100101 00100000 01101110 01101111 00100000 01101101 01101111 01110101 01110100 01101000 00100000 01100001 01101110 01100100 00100000 01101001 00100000 01101101 01110101 01110011 01110100 00100000 01110011 01100011 01110010 01100101 01100001 01101101",
    "ChanceWeight": 0.1,
    "TextLifetime": 5000
  },
  {
    "Text": "example.translation.string", // Example of using a i18n key
    "ChanceWeight": 0.5,
    "TextLifetime": 3000
  }
]
```

# Update Properties
### UpdateWhenPlayerNearby
The `UpdateWhenPlayerNearby` property takes a companion model and replaces the current companion with it, once a player has reached within the radius specified in the `MinTilesForNearby` property.

**Note: The model replacing the old companion must have all the required companion properties (e.g. Name, Type, etc.).**

Example:
```jsonc
{
  "Name": "ExampleUpdateWhenPlayerNearbyCompanion",
  "Type": "Walking", // Can either be Walking or Flying | Walking has collision with objects, flying has no collision
  "TravelSpeed": 4, // Speed at which the companion follows the player
  "SpawnOffsetX": 0, // X offset (from player) of where to spawn | Note: Negative values will spawn to left of player, positive will spawn to right of player
  "SpawnOffsetY": 0, // Y offset (from player) of where to spawn | Note: Negative values will spawn above player head, positive will spawn below player head
  "IdleBehavior": "Nothing", // Optional parameter, determines how the companion acts while idle | Options: [Nothing, Hover, Wander]

  "FrameSizeWidth": 16, // Width of each frame / tile in pixels | Default is 16
  "FrameSizeHeight": 24, // Height of each frame / tile in pixels | Default is 16
  "TileSheetPath": "Characters\\Monsters\\Rock Crab",

  "UniformAnimation": {
    "StartingFrame": 0, // The index of the first frame for this animation (e.g. 0 is the up most left tile in companion.png)
    "NumberOfFrames": 1, // Number of frames to play (including the StartingFrame) in sequential order 
    "Duration": 50 // Duration of each frame in milliseconds
  },

  "MinTilesForNearby": 1,
  "UpdateWhenPlayerNearby": {
    "Name": "ExampleUpdateWhenPlayerNearbyCompanion",
    "Type": "Walking", // Can either be Walking or Flying | Walking has collision with objects, flying has no collision
    "TravelSpeed": 4, // Speed at which the companion follows the player
    "MaxHaltTime": 1000,
    "SpawnOffsetX": 0, // X offset (from player) of where to spawn | Note: Negative values will spawn to left of player, positive will spawn to right of player
    "SpawnOffsetY": 0, // Y offset (from player) of where to spawn | Note: Negative values will spawn above player head, positive will spawn below player head
    "MaxIdleDistance": -1,
    "MaxDistanceBeforeTeleport": -1,
    "DespawnOnTile": [ 7, 8, 0 ],
    "IdleBehavior": "Simple_Path",
    "IdleArguments": [ 7, 8, 0 ],

    "FrameSizeWidth": 16, // Width of each frame / tile in pixels | Default is 16
    "FrameSizeHeight": 24, // Height of each frame / tile in pixels | Default is 16
    "TileSheetPath": "Characters\\Monsters\\Rock Crab",

    "UniformAnimation": {
      "StartingFrame": 1, // The index of the first frame for this animation (e.g. 0 is the up most left tile in companion.png)
      "NumberOfFrames": 3, // Number of frames to play (including the StartingFrame) in sequential order 
      "Duration": 50 // Duration of each frame in milliseconds
    }
  }
}
```

### ResetWhenPlayerAway
The `ResetWhenPlayerAway` property resets the companion back to its previous model, once a player is outside the radius specified in the `MinTilesForAway` property.

**Note: This property only works if `UpdateWhenPlayerNearby` was previously used.**