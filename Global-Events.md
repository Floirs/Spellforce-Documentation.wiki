- [OnEvent](#onevent)
- [OnOneTimeEvent](#ononetimeevent)
- [OnToggleEvent](#ontoggleevent)
- [BeginScript](#beginscript)
- [KillScript](#killscript)

### OnEvent
```
OnEvent
{
    NotInDialog = FALSE,
    Conditions = { ... },
    Actions = { ... },
}
```
Checks at regular intervals whether the specified Conditions are true. If yes - or if no Conditions are specified - then the Actions are executed.
- **WARNING**: `OnEvent` is very powerful, but you also have to be careful here as this can be at the expense of performance. 
In addition, events that have no Conditions are problematic as this will prevent the NPC from being able to be controlled by the AI. 
That is, possibly the NPC will constantly run to its Goto Point, turn around one field later to attack the player, and after one field run back to the Goto Point etc. 
Conditions that are very complex to query are queried by default only every minute. 
This can be regulated with the `UpdateInterval` parameter of the Conditions.
- **IMPORTANT**: `OnEvent` triggers state changes in an NPC. If you use an `OnEvent` without Conditions, it will always be true and thus none of the other events standing under this event will ever be executed!!!
- **Disclaimer**: This event seems to exhibit an issue where, if the condition is met even once, it will continuously trigger the Actions without stopping. This could effectively block any Events listed after this one from being triggered. Further testing is required for a conclusive answer.

If you are having problems with `OnEvent` and need an event that can trigger several times it's recommended to use `OnToggleEvent` instead.

### OnOneTimeEvent
```
OnOneTimeEvent
{
    NotInDialog = FALSE, 
    UpdateInterval = 60,
    Conditions = { ... },
    Actions = { ... }
}
```
Similar to `OnEvent`, but it is executed globally only once. This represents an absolutely unique event in the game and for all players. 
This event should be used for everything that should be triggered only once, such as changing the value of a variable. 

### OnToggleEvent
```
OnToggleEvent
{
    NotInDialog = FALSE,
    ResetOnPlatformLoad = FALSE,
    ResetOnDeath = FALSE,
    UpdateInterval = 60,
    OnConditions = { ... },
    OnActions = { ... },
    OffConditions = { ... },
    OffActions = { ... },
}
```
`OnToggleEvent` functions as follows: Initially, the toggle is in the "Off" position. It switches to "On" upon meeting the `OnConditions`, triggering the `OnActions` to execute once. In the absence of specified `OffConditions`, it assesses whether all `OnConditions` are not met before executing the `OffActions` once. Conversely, if `OffConditions` are defined, they are evaluated directly to execute the `OffActions` once. The toggle can be switched between "On" and "Off" states indefinitely, with actions executed only once during each state transition.

**Note**: `OnToggleEvent` can be used in place of `OnEvent` for Events that are aimed to trigger several times. This is achieved by setting identical conditions/actions for both the off and on states.

### BeginScript
```
BeginScript
{
    Conditions = { ... },
    Actions = { ... },
}

```
Waits with the execution of the script until the Conditions have been met. If an NPC uses this, they should NEVER be able to die until then! Mainly intended for platform scripts.

### KillScript
```
KillScript
{
    Conditions = {},
    Actions = {},
}
```
Terminates the execution of a script. Should not be used for NPCs that can die! Mainly intended for platform scripts!