# Plugin&lt;TConfig&gt;

`Namespace: Exiled.API.Features`

Expose how a plugin has to be made.

```csharp
public abstract class Plugin<TConfig>
    : IPlugin<TConfig>, IComparable<IPlugin<IConfig>>
```

## Properties

| Type | Name | Summary |
| --- | --- | --- |
| `Assembly` | Assembly |  |
| `String` | Author |  |
| `Dictionary<Type, Dictionary<Type, ICommand>>` | Commands |  |
| `TConfig` | Config |  |
| `String` | Name |  |
| `String` | Prefix |  |
| `PluginPriority` | Priority |  |
| `Version` | RequiredExiledVersion |  |
| `Version` | Version |  |

## Methods

| Type | Name | Summary |
| --- | --- | --- |
| `Int32` | CompareTo(`IPlugin<IConfig>` other) |  |
| `void` | OnDisabled() |  |
| `void` | OnEnabled() |  |
| `void` | OnRegisteringCommands() |  |
| `void` | OnReloaded() |  |
| `void` | OnUnregisteringCommands() |  |

---

[`< Back`](../wiki)
