# Map

`Namespace: Exiled.API.Features`

A set of tools to easily handle the in-game map.

```csharp
public static class Map
```

## Static Properties

| Type | Name | Summary |
| --- | --- | --- |
| `Int32` | ActivatedGenerators | Gets the number of activated generators. |
| `Camera079[]` | Cameras | Gets all SCP-079 cameras. |
| `ReadOnlyCollection<Door>` | Doors | Gets all `Door`. |
| `Boolean` | IsLCZDecontaminated | Gets a value indicating whether decontamination has begun in light containment. |
| `ReadOnlyCollection<Lift>` | Lifts | Gets all `Lift`. |
| `ReadOnlyCollection<Room>` | Rooms | Gets all [Exiled.API.Features.Room](Exiled.API.Features#room). |
| `ReadOnlyCollection<TeslaGate>` | TeslaGates | Gets all `TeslaGate`. |

## Static Methods

| Type | Name | Summary |
| --- | --- | --- |
| `void` | Broadcast(`UInt16` duration, `String` message, `BroadcastFlags` type = Normal) | Broadcasts a message to all players. |
| `void` | ClearBroadcasts() | Clears all players' broadcasts. |
| `void` | ClearCache() | Clears the lazy loading game object cache. |
| `Room` | FindParentRoom(`GameObject` objectInRoom) | Tries to find the room that a `UnityEngine.GameObject` is inside, first using the `UnityEngine.Transform`'s parents, then using a Raycast if no room was found. |
| `Vector3` | GetRandomSpawnPoint(this `RoleType` roleType) | Gets a random spawn point of a `RoleType`. |
| `void` | ShowHint(`String` message, `Single` duration) | Shows a Hint to all players. |
| `void` | StartDecontamination() | Starts the light containment decontamination process. |
| `void` | TurnOffAllLights(`Single` duration, `Boolean` isHeavyContainmentZoneOnly = False) | Turns off all lights of the facility (except for the entrance zone). |

---

[`< Back`](../wiki)
