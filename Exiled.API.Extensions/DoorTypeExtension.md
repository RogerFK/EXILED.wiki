# DoorTypeExtension

`Namespace: Exiled.API.Extensions`

Contains an extension method to get [Exiled.API.Enums.DoorType](Exiled.API.Enums#doortype) from `Door`.  Internal class [Exiled.API.Extensions.DoorTypeExtension.RegisterDoorTypesOnLevelLoad](Exiled.API.Extensions.DoorTypeExtension#registerdoortypesonlevelload) to cache the [Exiled.API.Enums.DoorType](Exiled.API.Enums#doortype) on level load.

```csharp
public static class DoorTypeExtension
```

## Static Methods

| Type | Name | Summary |
| --- | --- | --- |
| `void` | RegisterDoorTypesOnLevelLoad() | Gets all the [Exiled.API.Enums.DoorType](Exiled.API.Enums#doortype) values for for the `Door` instances using `Door.DoorName` and `UnityEngine.GameObject` name. |
| `DoorType` | Type(this `Door` door) | Gets the [Exiled.API.Enums.DoorType](Exiled.API.Enums#doortype). |

---

[`< Back`](../wiki)
