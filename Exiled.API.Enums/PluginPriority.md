# PluginPriority

`Namespace: Exiled.API.Enums`

Provides simple and readable plugin priority values.

```csharp
public enum PluginPriority
    : Enum, IComparable, IFormattable, IConvertible
```

## Enum

| Value | Name | Summary |
| --- | --- | --- |
| `-2147483648` | Lowest |  |
| `-2147483648` | Last | Execute the plugin last, after other ones. |
| `-500` | Lower | Default plugin priority. |
| `-250` | Low | Low plugin priority. |
| `0` | Default |  |
| `0` | Medium | Medium plugin priority. |
| `250` | High | Higher plugin priority. |
| `500` | Higher | Higher plugin priority. |
| `2147483647` | First | Execute the plugin first, before other ones. |
| `2147483647` | Highest |  |

---

[`< Back`](../wiki)
