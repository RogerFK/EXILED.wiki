# Player

`Namespace: Exiled.API.Features`

Represents the in-game player, by encapsulating a [Exiled.API.Features.Player.ReferenceHub](Exiled.API.Features.Player#referencehub).

```csharp
public class Player
```

## Properties

| Type | Name | Summary |
| --- | --- | --- |
| `Ability079[]` | Abilities | Gets or sets the abilities of SCP-079. Can be null. |
| `Single` | AdrenalineHealth | Gets or sets the player's adrenaline health. |
| `AmmoBox` | Ammo | Gets the player's ammo. |
| `String` | AuthenticationToken | Gets the player's authentication token. |
| `AuthenticationType` | AuthenticationType |  |
| `Boolean` | BadgeHidden | Gets or sets a value indicating whether or not the player's badge is hidden. |
| `Camera079` | Camera | Gets or sets the camera of SCP-079. |
| `Transform` | CameraTransform | Gets the encapsulated [Exiled.API.Features.Player.ReferenceHub](Exiled.API.Features.Player#referencehub)'s PlayerCamera. |
| `NetworkConnection` | Connection | Gets player's `Mirror.NetworkConnection`. |
| `Int32` | CufferId | Gets or sets a value indicating the cuffer [Exiled.API.Features.Player](Exiled.API.Features#player) id. |
| `SyncItemInfo` | CurrentItem | Gets or sets the item in the player's hand, returns the default value if empty. |
| `Int32` | CurrentItemIndex | Gets the index of the current item in hand. |
| `Room` | CurrentRoom | Gets the current room the player is in. |
| `PlayableScp` | CurrentScp | Gets or sets the player's current SCP. |
| `String` | CustomPlayerInfo | Gets or sets the player's custom player info string. |
| `String` | CustomUserId | Gets or sets the player's custom user id. |
| `String` | DisplayNickname | Gets or sets the player's display nickname.  May be null. |
| `Boolean` | DoNotTrack | Gets a value indicating whether the players can be tracked or not. |
| `Single` | Energy | Gets or sets the energy of SCP-079. |
| `Single` | Experience | Gets or sets the experience of SCP-079. |
| `GameObject` | GameObject | Gets the encapsulated `UnityEngine.GameObject`. |
| `Nullable<Badge>` | GlobalBadge | Gets the global badge of the player, can be null if none. |
| `GrenadeManager` | GrenadeManager | Gets the player's grenade manager. |
| `UserGroup` | Group | Gets or sets the player's group. |
| `String` | GroupName | Gets or sets the player's group name. |
| `Single` | Health | Gets or sets the player's health. |
| `HintDisplay` | HintDisplay | Gets the HintDisplay of the player. |
| `Int32` | Id | Gets or sets the player's id. |
| `Inventory` | Inventory | Gets the player's inventory. |
| `String` | IPAddress | Gets or sets the player's IP address. |
| `Boolean` | IsAlive | Gets a value indicating whether the player is alive or not. |
| `Boolean` | IsBypassModeEnabled | Gets or sets a value indicating whether the player's bypass mode is enabled or not. |
| `Boolean` | IsCuffed | Gets a value indicating whether the player is cuffed or not. |
| `Boolean` | IsDead | Gets a value indicating whether the player is dead or not. |
| `Boolean` | IsFriendlyFireEnabled | Gets or sets a value indicating whether the player friendly fire is enabled or not.  This only isAllowed to deal friendly fire damage, not take friendly fire damage. |
| `Boolean` | IsGodModeEnabled | Gets or sets a value indicating whether the player's godmode is enabled or not. |
| `Boolean` | IsHost | Gets a value indicating whether the player is the host or not. |
| `Boolean` | IsIntercomMuted | Gets or sets a value indicating whether the player is intercom muted or not. |
| `Boolean` | IsInvisible | Gets or sets a value indicating whether the player is invisible or not. |
| `Boolean` | IsJumping | Gets a value indicating whether the player is jumping or not. |
| `Boolean` | IsMuted | Gets or sets a value indicating whether the player is muted or not. |
| `Boolean` | IsNTF | Gets a value indicating whether the player's role type is any NTF type [Exiled.API.Features.Player.ReferenceHub](Exiled.API.Features.Player#referencehub). |
| `Boolean` | IsOverwatchEnabled | Gets or sets a value indicating whether the player's overwatch is enabled or not. |
| `Boolean` | IsReloading | Gets a value indicating whether the player is reloading or not. |
| `Boolean` | IsStaffBypassEnabled | Gets a value indicating whether the staff bypass is enabled or not. |
| `Boolean` | IsUsingStamina | Gets or sets a value indicating whether player should use stamina system. |
| `Boolean` | IsZooming | Gets a value indicating whether the player is zooming or not. |
| `Byte` | Level | Gets or sets the level of SCP-079. |
| `Level079[]` | Levels | Gets or sets the levels of SCP-079. Can be null. |
| `SyncListString` | LockedDoors | Gets or sets the SCP-079 locked doors `Mirror.SyncListString`. Can be null. |
| `Int32` | MaxAdrenalineHealth | Gets or sets the player's maximum adrenaline health. |
| `Single` | MaxEnergy | Gets or sets the SCP-079 max energy. |
| `Int32` | MaxHealth | Gets or sets the player's maximum health. |
| `PlayerMovementState` | MoveState | Gets the player's current `PlayerMovementState`. |
| `String` | Nickname | Gets the player's nickname. |
| `Boolean` | NoClipEnabled | Gets or sets a value indicating whether or not the [Exiled.API.Features.Player](Exiled.API.Features#player) has No-clip enabled. |
| `PlayerInfoArea` | PlayerInfoArea | Gets or sets the player's player info area bitmask.  You can hide player info elements with this. |
| `Vector3` | Position | Gets or sets the player's position. |
| `String` | RankColor | Gets or sets the player's rank color. |
| `String` | RankName | Gets or sets the player's rank name. |
| `String` | RawUserId | Gets the player's user id without the authentication. |
| `ReferenceHub` | ReferenceHub | Gets the encapsulated [Exiled.API.Features.Player.ReferenceHub](Exiled.API.Features.Player#referencehub). |
| `Boolean` | RemoteAdminAccess | Gets a value indicating whether the player has Remote Admin access. |
| `RoleType` | Role | Gets or sets the player's `RoleType`. |
| `Color` | RoleColor | Gets the `UnityEngine.Color` of the player's <see cref="T:RoleType">role</see>. |
| `Vector3` | Rotation | Gets or sets the player's rotation. |
| `Vector2` | Rotations | Gets or sets the player's rotations. |
| `Vector3` | Scale | Gets or sets the player's scale. |
| `PlayerCommandSender` | Sender | Gets the player's command sender instance. |
| `Side` | Side | Gets the player's [Exiled.API.Enums.Side](Exiled.API.Enums#side) they're currently in. |
| `String` | Speaker | Gets or sets the speaker of SCP-079. Can be null. |
| `Stamina` | Stamina | Gets the [Exiled.API.Features.Player.Stamina](Exiled.API.Features.Player#stamina) class. |
| `HashSet<Int32>` | TargetGhostsHashSet | Gets a list of player ids who can't see the player. |
| `Team` | Team | Gets the player's [Exiled.API.Features.Player.Team](Exiled.API.Features.Player#team). |
| `String` | UserId | Gets the player's user id. |

## Methods

| Type | Name | Summary |
| --- | --- | --- |
| `void` | AddItem(`ItemType` itemType) | Add an item of the specified type with default durability(ammo/charge) and no mods to the player's inventory. |
| `void` | AddItem(`SyncItemInfo` item) | Add an item of the specified type with default durability(ammo/charge) and no mods to the player's inventory. |
| `void` | Ban(`Int32` duration, `String` reason, `String` issuer = Console) | Bans a the player. |
| `IEnumerator<Single>` | BlinkTag() | Blink the player's tag. |
| `void` | Broadcast(`UInt16` duration, `String` message, `BroadcastFlags` type = Normal) | A simple broadcast to a [Exiled.API.Features.Player.ReferenceHub](Exiled.API.Features.Player#referencehub). Doesn't get logged to the console and can be monospaced. |
| `void` | ClearBroadcasts() | Clears the player's brodcast. Doesn't get logged to the console. |
| `void` | ClearInventory() | Clears the player's inventory, including all ammo and items. |
| `void` | DisableAllEffects() | Disables all status affects on the player. |
| `void` | DisableEffect() | Disables a status effect on this player. |
| `void` | Disconnect(`String` reason = null) | Disconnects a <see cref="P:Exiled.API.Features.Player.ReferenceHub">player</see>. |
| `void` | DropItem(`SyncItemInfo` item) | Drops an item from the player's inventory. |
| `void` | DropItems() | Drops all items in the player's inventory, including all ammo and items. |
| `void` | EnableEffect(`Single` duration = 0, `Boolean` addDurationIfActive = False) | Enables a status effect on this player. |
| `Boolean` | EnableEffect(`String` effect, `Single` duration = 0, `Boolean` addDurationIfActive = False) | Enables a status effect on this player. |
| `void` | Finalize() | Finalizes an instance of the [Exiled.API.Features.Player](Exiled.API.Features#player) class. |
| `Camera079` | GetCameraById(`UInt16` cameraId) | Gets the camera with the given ID. |
| `void` | Handcuff(`Player` cuffer) | Handcuff the player. |
| `void` | Hurt(`Single` damage, `DamageType` damageType = null, `String` attackerName = WORLD, `Int32` attackerId = 0) | Hurts the player. |
| `void` | Hurt(`Single` damage, `Player` attacker, `DamageType` damageType = null) | Hurts the player. |
| `void` | Kick(`String` reason, `String` issuer = Console) | Kicks the player. |
| `void` | Kill(`DamageType` damageType = null) | Kills the player. |
| `void` | RemoteAdminMessage(`String` message, `Boolean` success = True, `String` pluginName = null) | Sends a message to the player's Remote Admin console. |
| `void` | RemoveItem(`SyncItemInfo` item) | Removes an item from the player's inventory. |
| `void` | RemoveItem() | Removes an item from the player's inventory. |
| `void` | ResetInventory(`List<ItemType>` newItems) | Resets the player's inventory to the provided list of items, clearing any items it already possess. |
| `void` | ResetInventory(`List<SyncItemInfo>` newItems) | Resets the player's inventory to the provided list of items, clearing any items it already possess. |
| `void` | SendConsoleMessage(`String` message, `String` color) | Sends a console message to the player's console. |
| `void` | SendConsoleMessage(`Player` target, `String` message, `String` color) | Sends a console message to the player's console. |
| `void` | SetCamera(`UInt16` cameraId) | Sets the SCP-079 camera, if the player is SCP-079. |
| `void` | SetRank(`String` name, `UserGroup` group) | Sets the player's rank. |
| `void` | SetRole(`RoleType` newRole, `Boolean` lite = False, `Boolean` isEscaped = False) | Sets the player's `RoleType`. |
| `void` | ShowHint(`String` message, `Single` duration = 3) | Simple way to show a hint to the player. |
| `String` | ToString() |  |

## Static Properties

| Type | Name | Summary |
| --- | --- | --- |
| `Dictionary<GameObject, Player>` | Dictionary | Gets a `System.Collections.Generic.Dictionary`2` containing all [Exiled.API.Features.Player](Exiled.API.Features#player) on the server. |
| `Dictionary<Int32, Player>` | IdsCache | Gets a `System.Collections.Generic.Dictionary`2` containing cached [Exiled.API.Features.Player](Exiled.API.Features#player) and their ids. |
| `IEnumerable<Player>` | List | Gets a list of all [Exiled.API.Features.Player](Exiled.API.Features#player)'s on the server. |
| `Dictionary<String, Player>` | UserIdsCache | Gets a `System.Collections.Generic.Dictionary`2` containing cached [Exiled.API.Features.Player](Exiled.API.Features#player) and their user ids. |

## Static Methods

| Type | Name | Summary |
| --- | --- | --- |
| `IEnumerable<Player>` | Get(`Team` team) | Gets a [Exiled.API.Features.Player](Exiled.API.Features#player)`System.Collections.Generic.IEnumerable`1` filtered by team. |
| `IEnumerable<Player>` | Get(`RoleType` role) | Gets a [Exiled.API.Features.Player](Exiled.API.Features#player)`System.Collections.Generic.IEnumerable`1` filtered by team. |
| `Player` | Get(`ReferenceHub` referenceHub) | Gets a [Exiled.API.Features.Player](Exiled.API.Features#player)`System.Collections.Generic.IEnumerable`1` filtered by team. |
| `Player` | Get(`GameObject` gameObject) | Gets a [Exiled.API.Features.Player](Exiled.API.Features#player)`System.Collections.Generic.IEnumerable`1` filtered by team. |
| `Player` | Get(`Int32` id) | Gets a [Exiled.API.Features.Player](Exiled.API.Features#player)`System.Collections.Generic.IEnumerable`1` filtered by team. |
| `Player` | Get(`String` args) | Gets a [Exiled.API.Features.Player](Exiled.API.Features#player)`System.Collections.Generic.IEnumerable`1` filtered by team. |

---

[`< Back`](../wiki)
