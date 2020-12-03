# Room

`Namespace: Exiled.API.Features`

The in-game room.

```csharp
public class Room
    : MonoBehaviour
```

## Properties

| Type | Name | Summary |
| --- | --- | --- |
| `IEnumerable<Door>` | Doors | Gets a `System.Collections.Generic.IEnumerable`1` of `Door` in the [Exiled.API.Features.Room](Exiled.API.Features#room). |
| `Boolean` | LightsOff | Gets a value indicating whether or not the lights in this room are currently flickered off. |
| `String` | Name | Gets the [Exiled.API.Features.Room](Exiled.API.Features#room) name. |
| `IEnumerable<Player>` | Players | Gets a `System.Collections.Generic.IEnumerable`1` of [Exiled.API.Features.Player](Exiled.API.Features#player) in the [Exiled.API.Features.Room](Exiled.API.Features#room). |
| `Vector3` | Position | Gets the [Exiled.API.Features.Room](Exiled.API.Features#room) position. |
| `Transform` | Transform | Gets the [Exiled.API.Features.Room](Exiled.API.Features#room)`UnityEngine.Transform`. |
| `RoomType` | Type | Gets the [Exiled.API.Enums.RoomType](Exiled.API.Enums#roomtype). |
| `ZoneType` | Zone | Gets the [Exiled.API.Enums.ZoneType](Exiled.API.Enums#zonetype) in which the room is located. |

## Methods

| Type | Name | Summary |
| --- | --- | --- |
| `void` | SetLightIntensity(`Single` intensity) | Sets the intensity of the lights in the room. |
| `void` | TurnOffLights(`Single` duration) | Flickers the room's lights off for a duration. |

## Static Methods

| Type | Name | Summary |
| --- | --- | --- |
| `Room` | CreateComponent(`GameObject` roomGameObject) | Factory method to create and add a [Exiled.API.Features.Room](Exiled.API.Features#room) component to a Transform.  We can add parameters to be set privately here. |

---

[`< Back`](../wiki)
