# Warhead

`Namespace: Exiled.API.Features`

A set of tools to easily work with the alpha warhead.

```csharp
public static class Warhead
```

## Static Properties

| Type | Name | Summary |
| --- | --- | --- |
| `Boolean` | CanBeStarted | Gets a value indicating whether the warhead can be started or not. |
| `AlphaWarheadController` | Controller | Gets the cached `AlphaWarheadController` component. |
| `Single` | DetonationTimer | Gets or sets the warhead detonation timer. |
| `Boolean` | IsDetonated | Gets a value indicating whether the warhead has already been detonated or not. |
| `Boolean` | IsInProgress | Gets a value indicating whether the warhead detonation is in progress or not. |
| `Boolean` | IsKeycardActivated | Gets or sets a value indicating whether the warhead has already been activated or not. |
| `Boolean` | IsLocked | Gets or sets a value indicating whether the warhead can be disabled or not. |
| `Boolean` | LeverStatus | Gets or sets a value indicating whether the warhead lever is enabled or not. |
| `AlphaWarheadOutsitePanel` | OutsitePanel | Gets the cached `AlphaWarheadOutsitePanel` component. |
| `Single` | RealDetonationTimer | Gets the warhead real detonation timer. |
| `AlphaWarheadNukesitePanel` | SitePanel | Gets the cached `AlphaWarheadNukesitePanel` component. |

## Static Methods

| Type | Name | Summary |
| --- | --- | --- |
| `void` | Detonate() | Detonates the warhead. |
| `void` | Shake() | Shake all players, like if the warhead has been detonated. |
| `void` | Start() | Starts the warhead countdown. |
| `void` | Stop() | Stops the warhead. |

---

[`< Back`](../wiki)
