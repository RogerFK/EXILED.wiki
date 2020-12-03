# Round

`Namespace: Exiled.API.Features`

A set of tools to handle the round more easily.

```csharp
public static class Round
```

## Static Properties

| Type | Name | Summary |
| --- | --- | --- |
| `TimeSpan` | ElapsedTime | Gets the time elapsed from the start of the round. |
| `Boolean` | IsLobbyLocked | Gets or sets a value indicating whether the lobby is locked or not. |
| `Boolean` | IsLocked | Gets or sets a value indicating whether the round is locked or not. |
| `Boolean` | IsStarted | Gets a value indicating whether the round is started or not. |
| `DateTime` | StartedTime | Gets the start time of the round. |

## Static Methods

| Type | Name | Summary |
| --- | --- | --- |
| `Boolean` | ForceEnd() | Forces the round to end, regardless of which factions are alive. |
| `void` | Restart() | Restarts the round. |
| `void` | Start() | Start the round. |

---

[`< Back`](../wiki)
