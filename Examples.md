This pages has several examples of different companions I've put together to show off some of the framework's capabilities.

### Flying Bat [Using Game Assets | Flying]

<details>
  <summary>companion.json</summary>

```jsonc
{
  "Name": "ExampleFlyingBat",
  "Type": "Flying",
  "TravelSpeed": 6, 
  "SpawnOffsetX": -20,
  "SpawnOffsetY": 0,
  "MaxIdleDistance": 512,
  "MaxDistanceBeforeTeleport": -1,
  "IdleBehavior": "Wander", 
  "IdleArguments": [ 5, 5000 ]

  "Sounds": [
    {
      "SoundName": "batFlap",
      "WhenToPlay": "Always",
      "TimeBetweenSound": 100,
      "ChanceOfPlaying": 0.7
    },
    {
      "SoundName": "batScreech",
      "WhenToPlay": "Moving",
      "TimeBetweenSound": 5000,
      "ChanceOfPlaying": 0.1
    }
  ],

  "FrameSizeWidth": 16,
  "FrameSizeHeight": 32,
  "TileSheetPath": "Characters\\Monsters\\Bat",

  "UniformAnimation": {
    "StartingFrame": 0,
    "NumberOfFrames": 4,
    "Duration": 50,

    // This is the animation that plays when the companion is not moving
    "IdleAnimation": {
      "StartingFrame": 0,
      "NumberOfFrames": 4,
      "Duration": 100
    }
  }
}
```
</details>

### Wandering Cow [Using Game Assets | Walking | Silent | Farmer Collision]

<details>
  <summary>companion.json</summary>

```jsonc
{
  "Name": "ExampleWanderWalkingCow",
  "Type": "Walking", // Can either be Walking, Jumping or Flying | Walking and Jumping has collision with objects, Flying has no collision
  "EnableFarmerCollision": true, // Optional parameter, determines if the companion will collide with the farmer | NOTE: Only usable with map-based spawns, does nothing for follower-based spawns (e.g. with rings)
  "TravelSpeed": 1, // Speed at which the companion follows the player
  "SpawnDirection": 1, // Optional parameter, determines which direction the companion will face when spawned (0 for up, 1 for right, 2 for down, 3 for right) | Default 2
  "SpawnOffsetX": 0, // X offset (from player) of where to spawn | Note: Negative values will spawn to left of player, positive will spawn to right of player
  "SpawnOffsetY": 0, // Y offset (from player) of where to spawn | Note: Negative values will spawn above player head, positive will spawn below player head
  "MaxIdleDistance": -1, // Optional parameter, determines how far away a companion can be from a player / spawn point before idle behavior stops | NOTE: -1 will make it always idle if player isn't moving
  "MaxDistanceBeforeTeleport": -1, // Optional parameter, determines how far away a companion can be from a player / spawn point before teleporting back | NOTE: -1 will make it never teleport if it gets too far
  "InspectionDialogue": "A cow.", // Optional parameter, determines what dialogue appears when interacting with the companion | NOTE: Only applicable for map-based spawns
  "IdleBehavior": "Wander", // Optional parameter, determines how the companion acts while idle | Options: [Nothing, Hover, Wander, Jumper]

  "FrameSizeWidth": 32, // Width of each frame / tile in pixels
  "FrameSizeHeight": 32, // Height of each frame / tile in pixels
  "TileSheetPath": "Animals\\White Cow", // Optional parameter, but needed if creating a companion with an existing in-game sprite (e.g. Animals\\Rabbit)

  // This plays when the companion travels upwards
  "UpAnimation": {
    "StartingFrame": 8,
    "NumberOfFrames": 4,
    "Duration": 100,

    "IdleAnimation": {
      "StartingFrame": 8,
      "NumberOfFrames": 1,
      "Duration": 500
    }
  },

  // This plays when the companion travels downwards
  "DownAnimation": {
    "StartingFrame": 0,
    "NumberOfFrames": 4,
    "Duration": 100,

    "IdleAnimation": {
      "StartingFrame": 0,
      "NumberOfFrames": 1,
      "Duration": 500
    }
  },

  // This plays when the companion travels left
  "LeftAnimation": {
    "ManualFrames": [
      {
        "Frame": 7,
        "Duration": 100,
        "Flip": true
      },
      {
        "Frame": 6,
        "Duration": 100,
        "Flip": true
      },
      {
        "Frame": 5,
        "Duration": 100,
        "Flip": true
      },
      {
        "Frame": 4,
        "Duration": 100,
        "Flip": true
      }
    ],

    "IdleAnimation": {
      "ManualFrames": [
        {
          "Frame": 4,
          "Duration": 100,
          "Flip": true
        }
      ]
    }
  },

  // This plays when the companion travels right
  "RightAnimation": {
    "StartingFrame": 4,
    "NumberOfFrames": 4,
    "Duration": 100,

    "IdleAnimation": {
      "StartingFrame": 4,
      "NumberOfFrames": 1,
      "Duration": 500
    }
  }
}
```
</details>

### Jumper SPenny [Using Game Assets | Silent | Jumping]

<details>
  <summary>companion.json</summary>

```jsonc
{
  "Name": "ExampleJumperSPenny",
  "Type": "Jumping", // Can either be Walking, Jumping or Flying | Walking and Jumping has collision with objects, Flying has no collision
  "TravelSpeed": 4, // Speed at which the companion follows the player
  "SpawnOffsetX": 0, // X offset (from player) of where to spawn | Note: Negative values will spawn to left of player, positive will spawn to right of player
  "SpawnOffsetY": 0, // Y offset (from player) of where to spawn | Note: Negative values will spawn above player head, positive will spawn below player head
  "IdleBehavior": "Jumper", // Optional parameter, determines how the companion acts while idle | Options: [Nothing, Hover, Wander, Jumper]

  "FrameSizeWidth": 16, // Width of each frame / tile in pixels | Default is 16
  "FrameSizeHeight": 32, // Height of each frame / tile in pixels | Default is 16
  "TileSheetPath": "Characters\\Penny", // Optional parameter, but needed if creating a companion with an existing in-game sprite (e.g. Animals\\Rabbit)

  // This plays when the companion travels upwards
  "UniformAnimation": {
    "StartingFrame": 4,
    "NumberOfFrames": 4,
    "Duration": 100,
    "ManualFrames": [
      {
        "Frame": 0,
        "Duration": 100
      },
      {
        "Frame": 4,
        "Duration": 100
      },
      {
        "Frame": 8,
        "Duration": 100
      },
      {
        "Frame": 12,
        "Duration": 100
      }
    ]
  }
}
```
</details>

### Abigail Follower [Using Game Assets | Colors & Prismatic | Walking]

<details>
  <summary>companion.json</summary>

```jsonc
{
  "Name": "ExampleWalkingGameCharacter",
  "Type": "Walking",
  "TravelSpeed": 4,
  "SpawnOffsetX": 0,
  "SpawnOffsetY": 0,
  "IdleBehavior": "Nothing",

  "Colors": [
    [ 255, 255, 255, 255 ],
    [ 255, 198, 0, 255 ],
    [ 129, 198, 225, 130 ]
  ],
  "IsPrismatic": true, // Causes the companion's colors to change like a Prismatic Slime | NOTE: If Colors contains any values, then the companion will randomly be pick a color or prismatic

  "FrameSizeWidth": 16,
  "FrameSizeHeight": 32,
  "TileSheetPath": "Characters\\Abigail", // Optional parameter, but needed if creating a companion with an existing in-game sprite (e.g. Animals\\Rabbit)

  // This plays when the companion travels upwards
  "UpAnimation": {
    "StartingFrame": 8,
    "NumberOfFrames": 4,
    "Duration": 100,

    "IdleAnimation": {
      "StartingFrame": 8,
      "NumberOfFrames": 1,
      "Duration": 500
    }
  },

  // This plays when the companion travels downwards
  "DownAnimation": {
    "StartingFrame": 0,
    "NumberOfFrames": 4,
    "Duration": 100,

    "IdleAnimation": {
      "StartingFrame": 24,
      "NumberOfFrames": 4,
      "Duration": 500
    }
  },

  // This plays when the companion travels left
  "LeftAnimation": {
    "StartingFrame": 12,
    "NumberOfFrames": 4,
    "Duration": 100,

    "IdleAnimation": {
      "StartingFrame": 12,
      "NumberOfFrames": 1,
      "Duration": 500
    }
  },

  // This plays when the companion travels right
  "RightAnimation": {
    "StartingFrame": 4,
    "NumberOfFrames": 4,
    "Duration": 100,

    "IdleAnimation": {
      "StartingFrame": 4,
      "NumberOfFrames": 1,
      "Duration": 500
    }
  }
}
```
</details>

### Wandering Chicken [Using Game Assets | Walking | Silent | Farmer Collision]

<details>
  <summary>companion.json</summary>

```jsonc
{
  "Name": "ExampleWanderWalkingChicken",
  "Type": "Walking", // Can either be Walking or Flying | Walking has collision with objects, flying has no collision
  "EnableFarmerCollision": true, // Optional parameter, determines if the companion will collide with the farmer | NOTE: Only usable with map-based spawns, does nothing for follower-based spawns (e.g. with rings)
  "EnableShadow": true, // Optional parameter, default false
  "Shadow": {
    "OffsetX": 0,
    "OffsetY": -16,
    "Scale": 1,
    "Alpha": 255
  },
  "TravelSpeed": 1, // Speed at which the companion follows the player
  "SpawnDirection": 1, // Optional parameter, determines which direction the companion will face when spawned (0 for up, 1 for right, 2 for down, 3 for right) | Default 2
  "SpawnOffsetX": 0, // X offset (from player) of where to spawn | Note: Negative values will spawn to left of player, positive will spawn to right of player
  "SpawnOffsetY": 0, // Y offset (from player) of where to spawn | Note: Negative values will spawn above player head, positive will spawn below player head
  "MaxIdleDistance": -1, // Optional parameter, determines how far away a companion can be from a player / spawn point before idle behavior stops | NOTE: -1 will make it always idle if player isn't moving
  "MaxDistanceBeforeTeleport": -1, // Optional parameter, determines how far away a companion can be from a player / spawn point before teleporting back | NOTE: -1 will make it never teleport if it gets too far
  "InspectionDialogue": "A chicken.", // Optional parameter, determines what dialogue appears when interacting with the companion | NOTE: Only applicable for map-based spawns
  "IdleBehavior": "Wander", // Optional parameter, determines how the companion acts while idle | Options: [Nothing, Hover, Wander, Jumper]

  "FrameSizeWidth": 16, // Width of each frame / tile in pixels
  "FrameSizeHeight": 16, // Height of each frame / tile in pixels
  "TileSheetPath": "Animals\\Brown Chicken", // Optional parameter, but needed if creating a companion with an existing in-game sprite (e.g. Animals\\Rabbit)

  // This plays when the companion travels upwards
  "UpAnimation": {
    "StartingFrame": 8,
    "NumberOfFrames": 4,
    "Duration": 100,

    "IdleAnimation": {
      "StartingFrame": 8,
      "NumberOfFrames": 1,
      "Duration": 500
    }
  },

  // This plays when the companion travels downwards
  "DownAnimation": {
    "StartingFrame": 0,
    "NumberOfFrames": 4,
    "Duration": 100,

    "IdleAnimation": {
      "StartingFrame": 0,
      "NumberOfFrames": 1,
      "Duration": 500
    }
  },

  // This plays when the companion travels left
  "LeftAnimation": {
    "ManualFrames": [
      {
        "Frame": 7,
        "Duration": 100,
        "Flip": true
      },
      {
        "Frame": 6,
        "Duration": 100,
        "Flip": true
      },
      {
        "Frame": 5,
        "Duration": 100,
        "Flip": true
      },
      {
        "Frame": 4,
        "Duration": 100,
        "Flip": true
      }
    ],

    "IdleAnimation": {
      "ManualFrames": [
        {
          "Frame": 4,
          "Duration": 100,
          "Flip": true
        }
      ]
    }
  },

  // This plays when the companion travels right
  "RightAnimation": {
    "StartingFrame": 4,
    "NumberOfFrames": 4,
    "Duration": 100,

    "IdleAnimation": {
      "StartingFrame": 4,
      "NumberOfFrames": 1,
      "Duration": 500
    }
  }
}
```
</details>