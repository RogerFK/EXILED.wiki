# String

`Namespace: Exiled.API.Extensions`

A set of extensions for `System.String`.

```csharp
public static class String
```

## Static Methods

| Type | Name | Summary |
| --- | --- | --- |
| `ValueTuple<String, String[]>` | ExtractCommand(this `String` commandLine) | Extract command name and arguments from a `System.String`. |
| `Int32` | GetDistance(this `String` firstString, `String` secondString) | Compute the distance between two `System.String`. |
| `String` | RemoveBracketsOnEndOfName(this `String` name) | Removes the prefab-generated brackets (#) on `UnityEngine.GameObject` names. |
| `String` | RemoveSpaces(this `String` input) | Removes all space symbols from string. |
| `String` | SplitCamelCase(this `String` input) | Splits camel case string to space-separated words. Ex: SomeCamelCase -&gt; Some Camel Case. |
| `String` | ToSnakeCase(this `String` str, `Boolean` shouldReplaceSpecialChars = True) | Converts a `System.String` to snake_case convention. |
| `String` | ToString(this `IEnumerable<T>` enumerable, `Boolean` showIndex = True) | Converts an `System.Collections.Generic.IEnumerable`1` into a string. |

---

[`< Back`](../wiki)
