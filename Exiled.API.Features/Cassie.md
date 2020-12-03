# Cassie

`Namespace: Exiled.API.Features`

A set of tools to use in-game C.A.S.S.I.E more easily.

```csharp
public static class Cassie
```

## Static Properties

| Type | Name | Summary |
| --- | --- | --- |
| `Boolean` | IsSpeaking | Gets a value indicating whether or not a C.A.S.S.I.E announcement is currently playing. Does not include decontamination messages. |

## Static Methods

| Type | Name | Summary |
| --- | --- | --- |
| `Single` | CalculateDuration(`String` message, `Boolean` rawNumber = False) | Calculates duration of C.A.S.S.I.E message. |
| `void` | DelayedMessage(`String` message, `Single` delay, `Boolean` isHeld = False, `Boolean` isNoisy = True) | Reproduce a C.A.S.S.I.E message after a certain amount of seconds. |
| `void` | Message(`String` message, `Boolean` isHeld = False, `Boolean` isNoisy = True) | Reproduce a C.A.S.S.I.E message. |

---

[`< Back`](../wiki)
