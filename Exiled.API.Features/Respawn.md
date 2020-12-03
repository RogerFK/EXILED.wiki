# Respawn

`Namespace: Exiled.API.Features`

A set of tools to handle team respawns more easily.

```csharp
public static class Respawn
```

## Static Properties

| Type | Name | Summary |
| --- | --- | --- |
| `Int32` | ChaosTickets | Gets the amount of spawn tickets belonging to the Chaos Insurgency. |
| `RespawnEffectsController` | Controller | Gets the actual `Respawning.RespawnEffectsController`. |
| `SpawnableTeamType` | NextKnownTeam | Gets the next known `Respawning.SpawnableTeamType` that will spawn. |
| `Int32` | NtfTickets | Gets the amount of spawn tickets belonging to the NTF. |

## Static Methods

| Type | Name | Summary |
| --- | --- | --- |
| `void` | ForceWave(`SpawnableTeamType` team, `Boolean` playEffects = False) | Forces a spawn of the given `Respawning.SpawnableTeamType`. |
| `Boolean` | GrantTickets(`SpawnableTeamType` team, `Int32` amount, `Boolean` overrideLocks = False) | Grants tickets to a `Respawning.SpawnableTeamType`. |
| `void` | PlayEffect(`Byte` effect) | Play an effect when a certain class spawns. |
| `void` | PlayEffect(`RespawnEffectType` effect) | Play an effect when a certain class spawns. |
| `void` | PlayEffects(`Byte[]` effects) | Play effects when a certain class spawns. |
| `void` | PlayEffects(`RespawnEffectType[]` effects) | Play effects when a certain class spawns. |
| `void` | SummonChaosInsurgencyVan(`Boolean` playMusic = True) | Summons the `RoleType.ChaosInsurgency` van. |
| `void` | SummonNtfChopper() | Summons the NTF chopper. |

---

[`< Back`](../wiki)
