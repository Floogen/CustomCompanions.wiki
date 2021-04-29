This pages has several examples of different companions I've put together to show off some of the framework's capabilities.

### Flying Bat (Uses existing game assets)
```jsonc
{
  "Name": "ExampleBat",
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