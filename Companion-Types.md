The `Type` is a required property that defines how a companion behaves while moving (not idle).

**Note:** Idle is defined as when the companion is not moving towards a player or anchor point. The `MaxIdleDistance` property can be used to change the distance at which the idle behavior will start (from the player / anchor point).

**Additional Note:** Custom Companions that have collision are affected by the [NPCBarrier](https://stardewvalleywiki.com/Modding:Maps#Tile_properties_2) Back tile property.

These are the current supported `Types` values:

Property | Description
------------ | -------------
`Walking` | Has collision.
`Jumping` | Has collision and forces [Dust Sprite-like](https://stardewvalleywiki.com/Dust_Sprite) jumping movement.
`Flying` | No collision.