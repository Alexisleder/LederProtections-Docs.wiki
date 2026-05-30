# Commands

This page lists the available LederProtections commands.

---

## Main Aliases

LederProtections can be accessed using:

```text
/lep
/protecciones
/protections
/p
```

The main short command for players is:

```text
/p
```

The main admin command is:

```text
/lep
```

---

## Player Commands

| Command | Description |
|---|---|
| `/p` | Open the main protection menu |
| `/p shop` | Open the protection shop |
| `/p border` | Show the border of the current protection |
| `/protections` | Open the main protection menu |
| `/protecciones` | Open the main protection menu |

---

## Protection Menu

```text
/p
```

Opens the main protection menu.

From this menu, players can access their protections, teleport options and management features.

---

## Protection Shop

```text
/p shop
```

Opens the protection shop.

Players can buy protection stones if the shop is enabled and the economy requirements are met.

---

## Protection Border

```text
/p border
```

Shows the border of the protection where the player is currently standing.

The border is shown only to the player who executed the command.

---

## Admin Commands

| Command | Description |
|---|---|
| `/lep admin` | Open the admin protection browser |
| `/lep protections` | Alias for the admin protection browser |
| `/lep info` | Show runtime information, platform, dependencies and plugin status |
| `/lep status` | Alias of `/lep info` |
| `/lep version` | Alias of `/lep info` |
| `/lep give <player> <radius> <amount>` | Give protection stones to a player |
| `/lep check` | Run protection diagnostics |
| `/lep hooks` | Check optional hook status |
| `/lep shop` | Open the protection shop |
| `/lep transfer <protection> <player>` | Transfer a protection to another player |

---
## Admin Protection Browser

```text
/lep admin
/lep protections
```
Opens the admin protection browser.

This GUI allows staff to view all protections on the server with useful information such as:

Protection name
Protection ID
Owner
Type
World
Stone location
Protection size
Co-owner count
Member count
Blocked player count

Left click teleports to the protection.

## Diagnostics

Basic runtime info:

```text
/lep info
/lep status
/lep version
```

Deep protection diagnostics:

```text
/lep check
```

`/lep info` shows:

- Plugin version
- Server platform
- Minecraft version
- Java version
- Dependency status
- Loaded protections
- Loaded protection stones
- Runtime hooks
- Compatibility information

`/lep check` checks for issues such as:

- Missing WorldGuard regions
- Orphan WorldGuard regions
- Missing physical stones
- Desynchronized data

---

## Give Protection Stone

```text
/lep give <player> <radius> <amount>
```

Example:

```text
/lep give Steve 8 1
```

Gives one radius-8 protection stone to Steve.

The radius must exist in `stones.yml`.

---

## Transfer Protection

```text
/lep transfer <protection> <player>
```

Transfers a protection to another player.

This should only be used by trusted administrators.

---

## Permissions

| Permission | Description |
|---|---|
| `lederprotections.use` | Allows basic player usage |
| `lederprotections.shop` | Allows use of the protection shop |
| `lederprotections.border` | Allows use of protection borders |
| `lederprotections.info` | Allows access to `/lep info`, `/lep status` and `/lep version` |
| `lederprotections.admin` | Allows administrative commands |
| `lederprotections.bypass` | Allows bypassing protection restrictions if configured |
| `lederprotections.admin.protections` | Allows opening the admin protection browser with `/lep admin` |

---

## Notes

- Some commands may require additional permissions depending on server configuration.
- Economy features require Vault and an economy plugin.
- Protection shop behavior depends on `stones.yml` and `config.yml`.
- Use `/lep info` when reporting issues.