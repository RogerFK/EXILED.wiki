# IPlugin&lt;TConfig&gt;

`Namespace: Exiled.API.Interfaces`

Defines the contract for basic plugin features.

```csharp
public interface IPlugin<TConfig>
    : IComparable<IPlugin<IConfig>>
```

## Properties

| Type | Name | Summary |
| --- | --- | --- |
| `Assembly` | Assembly | Gets the plugin assembly. |
| `String` | Author | Gets the plugin author. |
| `Dictionary<Type, Dictionary<Type, ICommand>>` | Commands | Gets the plugin commands. |
| `TConfig` | Config | Gets the plugin config. |
| `String` | Name | Gets the plugin name. |
| `String` | Prefix | Gets the plugin prefix. |
| `PluginPriority` | Priority | Gets the plugin priority.  Higher values mean higher priority and vice versa. |
| `Version` | RequiredExiledVersion | Gets the required version of Exiled to run the plugin without bugs or incompatibilities. |
| `Version` | Version | Gets the plugin version. |

## Methods

| Type | Name | Summary |
| --- | --- | --- |
| `void` | OnDisabled() | Fired after disabling the plugin. |
| `void` | OnEnabled() | Fired after enabling the plugin. |
| `void` | OnRegisteringCommands() | Fired before registering commands. |
| `void` | OnReloaded() | Fired after reloading the plugin. |
| `void` | OnUnregisteringCommands() | Fired before unregistering configs. |

---

[`< Back`](../wiki)
