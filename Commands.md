# Commands

This page lists the main commands available in **LederProtections**.

Main aliases:

```text
/lep
/p
/protections
/protecciones
```

---

## Player Commands

| Command | Description |
|---|---|
| `/p` | Open the protection list GUI |
| `/p border` | Toggle the visual border of the current protection |
| `/lep shop` | Open the protection stone shop |
| `/lep tienda` | Open the protection stone shop |
| `/lep rename [id] <name>` | Rename a protection |
| `/lep transfer [id] <player>` | Transfer ownership of a protection |
| `/lep member add [id] <player>` | Add a member |
| `/lep member remove [id] <player>` | Remove a member |
| `/lep member list [id]` | List members |
| `/lep coowner add [id] <player>` | Add a co-owner |
| `/lep coowner remove [id] <player>` | Remove a co-owner |
| `/lep coowner list [id]` | List co-owners |
| `/lep coowner flags [id] <on/off>` | Allow or deny co-owners from editing flags |
| `/lep coowner members [id] <on/off>` | Allow or deny co-owners from managing members |
| `/lep block add [id] <player>` | Block a player from a protection |
| `/lep block remove [id] <player>` | Unblock a player |
| `/lep block list [id]` | List blocked players |

---

## Admin Commands

| Command | Description |
|---|---|
| `/lep give <player> <type> <amount>` | Give protection stones |
| `/lep check` | Run diagnostics |
| `/lep hooks` | Show optional plugin hooks |
| `/lep sync` | Reload protections from storage and rebuild index |
| `/lep repair index` | Rebuild the internal protection index |
| `/lep repair worldguard-members` | Sync WorldGuard owners and members |
| `/lep repair missing-region` | Recreate missing WorldGuard regions |
| `/lep repair orphan-regions check` | Check orphan WorldGuard regions |
| `/lep repair orphan-regions confirm` | Remove orphan WorldGuard regions |
| `/lep repair missing-stones check` | Check missing physical protection stones |
| `/lep repair missing-stones confirm` | Restore missing physical stones when safe |
| `/lep reload` | Reload configuration |
| `/lep debug fake <type> [id] <amount>` | Add fake test members/co-owners/blocked players |
| `/lep debug clear-fakes [id]` | Remove fake test players |

---

## Opening the Protection GUI

The simplest command is:

```text
/p
```

This opens the player's protection list.

From this menu, players can:

- View their protections
- Teleport to protections
- Manage protections
- Open the shop
- Access management menus

---

## Showing Borders

To show or hide the current protection border:

```text
/p border
```

The border is visible only to the player who executed the command.

---

## Giving Stones

Admins can give protection stones using:

```text
/lep give <player> <type> <amount>
```

Example:

```text
/lep give Steve 4 1
```

This gives Steve one x4 protection stone.

---

## Renaming a Protection

While standing inside a protection:

```text
/lep rename My Base
```

Or by ID:

```text
/lep rename lq_steve_x4_1 My Base
```

---

## Transferring a Protection

While standing inside a protection:

```text
/lep transfer Alex
```

Or by ID:

```text
/lep transfer lq_steve_x4_1 Alex
```

Only the owner or an admin can transfer a protection.

---

## Managing Members

Add a member:

```text
/lep member add Steve
```

Remove a member:

```text
/lep member remove Steve
```

List members:

```text
/lep member list
```

---

## Managing Co-Owners

Add a co-owner:

```text
/lep coowner add Steve
```

Remove a co-owner:

```text
/lep coowner remove Steve
```

List co-owners:

```text
/lep coowner list
```

Allow co-owners to edit rules:

```text
/lep coowner flags on
```

Allow co-owners to manage members:

```text
/lep coowner members on
```

---

## Blocking Players

Block a player:

```text
/lep block add Steve
```

Unblock a player:

```text
/lep block remove Steve
```

List blocked players:

```text
/lep block list
```

Blocked players have priority over members and co-owners for security.

---

## Diagnostics

Run:

```text
/lep check
```

This checks for issues such as:

- Missing WorldGuard regions
- Orphan WorldGuard regions
- Missing physical stones
- Desynchronized data

---

## Repair Commands

Repair commands are intentionally separated and controlled.

Example:

```text
/lep repair orphan-regions check
```

Then:

```text
/lep repair orphan-regions confirm
```

The plugin does not automatically delete orphan regions without confirmation.

---

## Tab Completion

LederProtections hides unauthorized tab completions when enabled in config.

Players without admin permission should not see admin-only commands such as:

```text
give
repair
sync
debug
reload
```