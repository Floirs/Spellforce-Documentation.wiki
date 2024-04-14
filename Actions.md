### Spawn
```
Spawn
{
    X = ,
    Y = ,
    NpcId = 0,
    Target = 0, -- Does not seem to work.
    Range = 0,
    UnitId = ,
    Clan = 0,
    NotPersistant = FALSE,
    Effect = 0,
    Length = 0,
    XRand = 0,
    YRand = 0,
}
```
Spawns a figure with the specified NpcId (Attention: duplicate NpcIds will cause the game to crash) at coordinate `X`, `Y`.
- The `X` and `Y` fields defines the spawn coordinates.
- The `NpcId` field defines the `NpcId` of this unit. If you don't need to address this spawned unit with scripts later, keep the `NpcId` as 0 or leave out the field, as this allows the spawning of any number of NPCs with ID 0.
- The `Target` field defines the `NpcId` of the target to spawn around. It does not seem to work.
- The `Range` field defines the spawn radius around the `X`, `Y` coordinates (rectangular).
- The `UnitId` field defines the Id of the unit you want to spawn. `UnitId` can be used as a table {...} to randomly spawn one of the units specified in the table. However, the `NpcId` must then be 0.
- The `Clan` field defines the `Clan` the spawned unit will belong to. The unit will be subject to all `Clan` behaviors upon spawning such as scouting, attacking or going back to the `Clan` Homepoint.
- The `NotPersistant` field defines whether the figure remains after leaving the platform (FALSE, default) or is then deleted again (TRUE).
- The `Effect` field defines what effect to use when spawning a unit.
- The `Length` field defines the length at which the effect will last in milliseconds, where 2000 equals 2 seconds.
- The `XRand` and `YRand` fields defines the random radius by which the `X` and `Y`coordinate may change. If `XRand` has the value 20, for example, the `X`position is randomly changed by -10 to +9. The value of `X/YRand` must be positive and 2 or higher to take effect.