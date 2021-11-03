The `IdleBehavior` is an optional property that can define how a companion acts when it is idle. 

**Note:** Idle is defined as when the companion is not moving towards a player or anchor point. The `MaxIdleDistance` property can be used to change the distance at which the idle behavior will start (from the player / anchor point).

These are the current supported `IdleBehavior` values:

Property | Description
------------ | -------------
`NOTHING` | Will stand still during idle (animations will still play)
`HOVER` | Will move up and down slightly on the Y axis
`WANDER` | Will dash around sporadically on the X and Y axis
`JUMPER` | Will randomly jump around
`PACING`<sup>[1](#mapBasedOnly)</sup> <sup>[2](#doorBehavior)</sup> | Will walk back and forth on X and / or Y axis for a certain amount of tiles or until collision
`WALK_SQUARE`<sup>[1](#mapBasedOnly)</sup> | Will walk in a square based on given width and height of tiles
`FOLLOW`<sup>[1](#mapBasedOnly)</sup> | Will follow a player, NPC or another companion for X amount of tiles from the companion's spawn point. Can use the `TargetNpcName` property to limit the companion to only follow an entity with the specified name.
`SIMPLE_PATH`<sup>[1](#mapBasedOnly)</sup> <sup>[2](#doorBehavior)</sup> | Will path towards a given X, Y tile coordinate.<br/>Once the destination is reached, the companion will path back to the starting point.

1. <a name="mapBasedOnly">Only usable on map-based spawns. Companions that follow the player ignore this setting.</a>
2. <a name="doorBehavior">This behavior handles opening doors once approached, assuming the companion can path through the door.</a>

<br/>

### Idle Arguments
These behaviors can optionally be tweaked using `IdleArguments`. The arguments each `IdleBehavior` takes is as follows:

Property | Argument Name | Argument Order | Default Values
------------ | ------------- | ------------- | -------------
`NOTHING` | `N/A` | `N/A` | `N/A`
`HOVER` | `Gravity`: Amount of gravity to apply.<br/>Requires negative value. | `[Gravity]` | `[-0.5]`
`WANDER`<sup>[1](#wander)</sup> | `DashMultiplier`: Decimal value that influences the speed of the random dashes<br/>`MinTimeBetweenDash`: Minimum amount of milliseconds before the next dash occurs | `[DashMultiplier, MinTimeBetweenDash]` | `[1.0, 5000]`
`JUMPER` | `Gravity`: Amount of gravity to apply.<br/>Requires negative value.<br/>`JumpScale`: Decimal value that determines the scale of the jump<br/>`RandomJumpBoostMultiplier`: Decimal value that determines the scale of the random boost jump  | `[Gravity, JumpScale, RandomJumpBoostMultiplier]` | `[-0.5, 10.0, 2.0]`
`PACING` | `X-Axis Tiles`: Amount of tiles on the X-Axis to move<br/>`Y-Axis Tiles`: Amount of tiles on the Y-Axis to move | `[X-Axis Tiles, Y-Axis Tiles]` | `[5, 0]`
`WALK_SQUARE` | `Square Width`: Amount of tiles on the X-Axis to move<br/>`Square Height`: Amount of tiles on the Y-Axis to move | `[Square Width, Square Height]` | `[2, 2]`
`FOLLOW` | `Detection Radius`: Amount of tiles from the companion before it detects another entity<br/>`Follow Radius`: Amount of tiles from spawn point to attempt to follow an entity. Use -1 for unlimited follow range.<br/>`Follow Any Character`: Determines within the companion will follow a player (0) or any character (1) | `[Detection Radius, Follow Radius, Follow Any Character]` | `[5, Tile Radius * 2, 0]`
`SIMPLE_PATH` | `X Tile Coordinate`: The coordinate of the destination tile on the X-Axis<br/>`Y Tile Coordinate`: The coordinate of the destination tile on the Y-Axis<br/>`Wait Time`: Time in milliseconds to wait before pathing back to the starting point<br/>`Stop At Destination`: Determines if the companion returns to their spawn point after reaching the destination coordinates.<br/>Use 1 for true and 0 for false. | `[X Tile Coordinate, Y Tile Coordinate, Wait Time, Stop At Destination]` | `[SPAWN_TILE.X, SPAWN_TILE.Y, 5000, 0]`

1. <a name="wander">`WANDER` arguments are only supported for **Flying** `Type` companions.</a>

# Examples
`WANDER` Example:
```jsonc
{
  "Name": "ExampleFlyingCompanion",
  "Type": "Flying", 
  "TravelSpeed": 6, 
  "SpawnOffsetX": -20, 
  "SpawnOffsetY": 0, 
  "MaxIdleDistance": 512,
  "MaxDistanceBeforeTeleport": -1,
  "IdleBehavior": "Wander", 
  "IdleArguments": [ 5, 5000 ],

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

`JUMPER` Example:
```jsonc
{
  "Name": "ExampleWalkingCustomCharacter",
  "Type": "Walking",
  "TravelSpeed": 4,
  "SpawnOffsetX": 0, 
  "SpawnOffsetY": 0,
  "IdleBehavior": "Jumper", 

  "FrameSizeWidth": 16,
  "FrameSizeHeight": 32,
  "TileSheetPath": "Characters\\Penny", 

  "UniformAnimation": {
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