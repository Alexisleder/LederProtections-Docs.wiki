# Permissions

This page lists the main permissions used by **LederProtections**.

Permissions can be managed with any compatible permissions plugin, such as LuckPerms.

---

## Permission Overview

| Permission | Default | Description |
|---|---|---|
| `lederprotections.use` | `true` | Allows access to basic LederProtections features. |
| `lederprotections.shop` | `true` | Allows opening and using the protection shop. |
| `lederprotections.border` | `true` | Allows showing visual protection borders. |
| `lederprotections.sethome` | `true` | Allows setting protection teleport points when allowed. |
| `lederprotections.upgrade` | `true` | Allows upgrading owned protections. |
| `lederprotections.info` | `op` | Allows viewing runtime information. |
| `lederprotections.update` | `op` | Allows receiving update notifications. |
| `lederprotections.admin` | `op` | Grants administrative LederProtections access. |
| `lederprotections.admin.protections` | `op` | Allows opening the admin protection browser. |
| `lederprotections.admin.migrate` | `op` | Allows using migration tools, including ProtectionStones migration. |
| `lederprotections.admin.export` | `op` | Allows exporting LederProtections protection data. |
| `lederprotections.admin.import` | `op` | Allows importing LederProtections protection data. |
| `lederprotections.bypass.rules` | `op` | Allows bypassing the internal protection rule engine. |

---

## Player Permissions

These permissions are commonly given to normal players.

| Permission | Description |
|---|---|
| `lederprotections.use` | Allows players to use basic protection features. |
| `lederprotections.shop` | Allows players to use the protection shop. |
| `lederprotections.border` | Allows players to show protection borders. |
| `lederprotections.sethome` | Allows players to set teleport points when enabled. |
| `lederprotections.upgrade` | Allows players to upgrade their protections. |

---

## Stone Permissions

Stone permissions can be used to control which protection sizes each rank can use.

| Permission | Description |
|---|---|
| `lederprotections.stone.4` | Allows using the x4 protection stone. |
| `lederprotections.stone.8` | Allows using the x8 protection stone. |
| `lederprotections.stone.16` | Allows using the x16 protection stone. |
| `lederprotections.stone.32` | Allows using the x32 protection stone. |
| `lederprotections.stone.64` | Allows using the x64 protection stone. |

These are useful if you want different ranks to access different protection sizes.

Example use case:

```text
Default players:
- can use small and medium protections
- can own several small protections
- cannot use the largest protection stones

VIP players:
- can use larger protection stones
- can own more protections
```

---

## Protection Limit Permissions

Limit permissions can be used to control how many protections a player can own.

Example permissions:

| Permission | Description |
|---|---|
| `lederprotections.limit.1` | Allows owning up to 1 protection. |
| `lederprotections.limit.3` | Allows owning up to 3 protections. |
| `lederprotections.limit.5` | Allows owning up to 5 protections. |
| `lederprotections.limit.10` | Allows owning up to 10 protections. |
| `lederprotections.limit.unlimited` | Allows unlimited protections, if supported. |

Example:

```text
Default players:
- lederprotections.limit.3

VIP players:
- lederprotections.limit.10

Owners:
- lederprotections.limit.unlimited
```

---

## Admin Permissions

Admin permissions should only be given to trusted staff.

| Permission | Description |
|---|---|
| `lederprotections.admin` | Main administrative permission. |
| `lederprotections.admin.protections` | Allows opening the admin protection browser. |
| `lederprotections.admin.migrate` | Allows using migration commands. |
| `lederprotections.admin.export` | Allows exporting protection data. |
| `lederprotections.admin.import` | Allows importing protection data. |
| `lederprotections.info` | Allows viewing runtime information. |
| `lederprotections.update` | Allows receiving update notifications. |
| `lederprotections.bypass.rules` | Allows bypassing the protection rule engine. |

---

## Migration Permissions

Migration permissions were added for the migration and export/import tools.

| Permission | Default | Description |
|---|---|---|
| `lederprotections.admin.migrate` | `op` | Allows using `/lep migrate protectionstones` commands. |
| `lederprotections.admin.export` | `op` | Allows using `/lep export protections`. |
| `lederprotections.admin.import` | `op` | Allows using `/lep import protections <file>`. |

These permissions are powerful and should not be given to normal players.

Migration tools can:

- scan WorldGuard regions;
- generate migration reports;
- import compatible ProtectionStones regions;
- convert source protection blocks;
- generate suggested `stones.yml` tiers;
- export LederProtections protection data;
- import LederProtections protection data.

---

## Migration Command Permissions

| Command | Required permission |
|---|---|
| `/lep migrate protectionstones scan` | `lederprotections.admin.migrate` |
| `/lep migrate protectionstones import --dry-run` | `lederprotections.admin.migrate` |
| `/lep migrate protectionstones import` | `lederprotections.admin.migrate` |
| `/lep migrate protectionstones suggest-stones` | `lederprotections.admin.migrate` |
| `/lep export protections` | `lederprotections.admin.export` |
| `/lep import protections <file> --dry-run` | `lederprotections.admin.import` |
| `/lep import protections <file>` | `lederprotections.admin.import` |

---

## Example LuckPerms Setup

### Basic player group

```text
lp group default permission set lederprotections.use true
lp group default permission set lederprotections.shop true
lp group default permission set lederprotections.border true
lp group default permission set lederprotections.sethome true
lp group default permission set lederprotections.upgrade true
lp group default permission set lederprotections.stone.4 true
lp group default permission set lederprotections.stone.8 true
lp group default permission set lederprotections.stone.16 true
lp group default permission set lederprotections.limit.3 true
```

---

### VIP group

```text
lp group vip permission set lederprotections.stone.32 true
lp group vip permission set lederprotections.stone.64 true
lp group vip permission set lederprotections.limit.10 true
```

---

### Moderator group

```text
lp group moderator permission set lederprotections.info true
lp group moderator permission set lederprotections.update true
```

---

### Admin group

```text
lp group admin permission set lederprotections.admin true
lp group admin permission set lederprotections.admin.protections true
lp group admin permission set lederprotections.admin.migrate true
lp group admin permission set lederprotections.admin.export true
lp group admin permission set lederprotections.admin.import true
lp group admin permission set lederprotections.info true
lp group admin permission set lederprotections.update true
```

---

### Owner group

```text
lp group owner permission set lederprotections.admin true
lp group owner permission set lederprotections.bypass.rules true
lp group owner permission set lederprotections.limit.unlimited true
```

---

## Recommended Permission Groups

### Default Players

```text
lederprotections.use
lederprotections.shop
lederprotections.border
lederprotections.sethome
lederprotections.upgrade
lederprotections.stone.4
lederprotections.stone.8
lederprotections.stone.16
lederprotections.limit.3
```

---

### Trusted Players or VIP Ranks

```text
lederprotections.stone.32
lederprotections.stone.64
lederprotections.limit.10
```

---

### Moderators

```text
lederprotections.info
lederprotections.update
```

---

### Administrators

```text
lederprotections.admin
lederprotections.admin.protections
lederprotections.admin.migrate
lederprotections.admin.export
lederprotections.admin.import
lederprotections.info
lederprotections.update
```

---

### Owners

```text
lederprotections.admin
lederprotections.bypass.rules
lederprotections.limit.unlimited
```

---

## Security Recommendations

Do not give these permissions to normal players:

```text
lederprotections.admin
lederprotections.admin.protections
lederprotections.admin.migrate
lederprotections.admin.export
lederprotections.admin.import
lederprotections.bypass.rules
lederprotections.limit.unlimited
```

Be especially careful with:

```text
lederprotections.bypass.rules
```

This permission bypasses the protection rule engine and should only be used by trusted staff.

Also be careful with:

```text
lederprotections.admin.migrate
lederprotections.admin.export
lederprotections.admin.import
```

These permissions can access migration tools, export protection data and import protection data.

---

## Recommended Next Pages

- [[Commands]]
- [[Configuration]]
- [[Protection Stones]]
- [[Roles and Members]]
- [[Migration Tools]]
- [[Update Checker]]
- [[Anti-Exploit Protection]]