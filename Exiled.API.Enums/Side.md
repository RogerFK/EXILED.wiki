# Side

`Namespace: Exiled.API.Enums`

In which side a certain `RoleType` belongs.

```csharp
public enum Side
    : Enum, IComparable, IFormattable, IConvertible
```

## Enum

| Value | Name | Summary |
| --- | --- | --- |
| `0` | Scp | The same as `Team.SCP`. |
| `1` | Mtf | Mobile Task Forces team.  Contains `RoleType.Scientist`, `RoleType.FacilityGuard`, `RoleType.NtfCadet`, `RoleType.NtfLieutenant`,  `RoleType.NtfCommander` and `RoleType.NtfScientist`. |
| `2` | ChaosInsurgency | Chaos Insurgency team.  Contains `RoleType.ClassD` and `RoleType.ChaosInsurgency`. |
| `3` | Tutorial | `Team.TUT`. |
| `4` | None | `Team.RIP`. |

---

[`< Back`](../wiki)
