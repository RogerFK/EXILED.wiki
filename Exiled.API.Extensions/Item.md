# Item

`Namespace: Exiled.API.Extensions`

A set of extensions for `ItemType`.

```csharp
public static class Item
```

## Static Methods

| Type | Name | Summary |
| --- | --- | --- |
| `BarrelType` | GetBarrel(this `Player` player, `SyncItemInfo` weapon) | Gets barrel modification of the weapon. |
| `OtherType` | GetOther(this `Player` player, `SyncItemInfo` weapon) | Gets other modification of the weapon. |
| `SightType` | GetSight(this `Player` player, `SyncItemInfo` weapon) | Gets sight modification of the weapon. |
| `Single` | GetWeaponAmmo(this `SyncItemInfo` weapon) | Get the ammo of an `Inventory.SyncItemInfo`. |
| `Boolean` | IsAmmo(this `ItemType` item) | Check if an <see cref="T:ItemType">item</see> is an ammo. |
| `Boolean` | IsKeycard(this `ItemType` type) | Check if an <see cref="T:ItemType">item</see> is a keycard. |
| `Boolean` | IsMedical(this `ItemType` type) | Check if an <see cref="T:ItemType">item</see> is a medical item. |
| `Boolean` | IsScp(this `ItemType` type) | Check if an <see cref="T:ItemType">item</see> is an SCP. |
| `Boolean` | IsThrowable(this `ItemType` type) | Check if an <see cref="T:ItemType">item</see> is a throwable item. |
| `Boolean` | IsUtility(this `ItemType` type) | Check if an <see cref="T:ItemType">item</see> is a utility item. |
| `Boolean` | IsWeapon(this `ItemType` type, `Boolean` checkMicro = True) | Check if an <see cref="T:ItemType">item</see> is a weapon. |
| `void` | SetBarrel(this `Player` player, `SyncItemInfo` weapon, `BarrelType` type) | Sets barrel modification of the weapon. |
| `void` | SetOther(this `Player` player, `SyncItemInfo` weapon, `OtherType` type) | Sets other modification of the weapon. |
| `void` | SetSight(this `Player` player, `SyncItemInfo` weapon, `SightType` type) | Sets sight modification of the weapon. |
| `void` | SetWeaponAmmo(this `SyncListItemInfo` list, `SyncItemInfo` weapon, `Int32` amount) | Set the ammo of an <see cref="T:Inventory.SyncItemInfo">item</see>. |
| `void` | SetWeaponAmmo(this `Player` player, `SyncItemInfo` weapon, `Int32` amount) | Set the ammo of an <see cref="T:Inventory.SyncItemInfo">item</see>. |
| `Pickup` | Spawn(this `ItemType` itemType, `Single` durability, `Vector3` position, `Quaternion` rotation = null, `Int32` sight = 0, `Int32` barrel = 0, `Int32` other = 0) | Spawns a `Pickup` in a desired `UnityEngine.Vector3` position. |
| `Pickup` | Spawn(this `SyncItemInfo` item, `Vector3` position, `Quaternion` rotation = null) | Spawns a `Pickup` in a desired `UnityEngine.Vector3` position. |

---

[`< Back`](../wiki)
