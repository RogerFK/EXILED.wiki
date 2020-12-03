# Log

`Namespace: Exiled.API.Features`

A set of tools to print messages on the server console.

```csharp
public static class Log
```

## Static Methods

| Type | Name | Summary |
| --- | --- | --- |
| `void` | Debug(`Object` message, `Boolean` canBeSent = True) | Sends a `Discord.LogLevel.Debug` level messages to the game console.  Server must have exiled_debug config enabled. |
| `void` | Error(`Object` message) | Sends a `Discord.LogLevel.Error` level messages to the game console.  This should be used to send errors only.  It's recommended to send any messages in the catch block of a try/catch as errors with the exception string. |
| `void` | Info(`Object` message) | Sends a `Discord.LogLevel.Info` level messages to the game console. |
| `void` | Send(`Object` message, `LogLevel` level, `ConsoleColor` color = Gray) | Sends a log message to the game console. |
| `void` | SendRaw(`Object` message, `ConsoleColor` color) | Sends a raw log message to the game console. |
| `void` | Warn(`Object` message) | Sends a `Discord.LogLevel.Warn` level messages to the game console. |

---

[`< Back`](../wiki)
