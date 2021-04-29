This pages has several examples of different companions I've put together to show off some of the framework's capabilities.

### Flying Bat (Uses existing game assets)
```jsonc
{
  "Name": "FlyingCompanion",
  "Type": "Flying",

  "FrameSizeWidth": 16,
  "FrameSizeHeight": 32,
  "TileSheetPath": "Characters\\Monsters\\Bat",

  "Sounds": [
    {
      "SoundName": "batFlap",
      "WhenToPlay": "Always",
      "TimeBetweenSound": 1000,
      "ChanceOfPlaying": 0.8
    },
    {
      "SoundName": "batScreech",
      "WhenToPlay": "Moving",
      "TimeBetweenSound": 5000,
      "ChanceOfPlaying": 0.1
    }
  ],

  "UniformAnimation": {
    "StartingFrame": 0,
    "NumberOfFrames": 4,
    "Duration": 50
  }
}
```