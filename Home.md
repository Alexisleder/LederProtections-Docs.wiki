Outdated Wiki, 1.2.0

# LederProtections Wiki

Welcome to the **LederProtections** Wiki.

LederProtections is a modern protection-stone plugin for Minecraft servers. It uses WorldGuard and WorldEdit as the region backend, while adding its own protection logic, GUIs, roles, upgrades, economy support, migration tools and anti-exploit checks.

---

## Overview

LederProtections allows players to protect their bases by placing configurable protection stones.

Main features:

- protection stones with configurable sizes;
- WorldGuard-backed regions;
- internal protection rule engine;
- personal protection GUI with `/p`;
- dedicated admin GUI with `/lep admin`;
- members and co-owners;
- protection transfers;
- protection upgrades;
- optional shop and economy support;
- teleport support;
- visual borders;
- PlaceholderAPI support;
- update checker;
- diagnostics;
- migration tools;
- native export/import tools;
- anti-exploit protection.

---

## Current Version

| Version | Status |
|---|---|
| `v1.1.0` | Stable feature release |

LederProtections v1.1.0 adds **Migration Tools**, including ProtectionStones migration and LederProtections-native export/import.

---

## Compatibility

LederProtections is designed for Minecraft servers running Bukkit-compatible platforms.

| Platform | Status |
|---|---|
| Spigot 1.21.x | Supported |
| Paper 1.21.x | Supported and recommended |
| Purpur 1.21.x | Supported |
| Pufferfish 1.21.x | Supported |
| Paper 26.1.x | Tested |
| Spigot 26.2 | Tested |

Paper is recommended for production servers.

---

## Requirements

| Dependency | Required | Purpose |
|---|---:|---|
| Java 21+ | Yes | Required to run the plugin. |
| WorldEdit | Yes | Required by WorldGuard and region operations. |
| WorldGuard | Yes | Region backend for protections. |
| Vault | No | Required only for economy/shop/paid features. |
| PlaceholderAPI | No | Required only for placeholders. |

For Minecraft 26.x servers, use the Java version required by that server version and compatible WorldGuard/WorldEdit builds.

---

## Main Commands

| Command | Description |
|---|---|
| `/p` | Opens the personal protection GUI. |
| `/protections` | Alias for the protection GUI. |
| `/protecciones` | Spanish alias for the protection GUI. |
| `/p border` | Shows a visual border preview. |
| `/lep admin` | Opens the admin protection browser. |
| `/lep shop` | Opens the protection shop. |
| `/lep give <player> <radius> <amount>` | Gives protection stones. |
| `/lep check` | Runs protection diagnostics. |
| `/lep version` | Shows plugin version and update-checker status. |
| `/lep info` | Shows runtime/plugin information. |
| `/lep status` | Shows plugin/server status. |

---

## v1.1.0 Migration Commands

| Command | Description |
|---|---|
| `/lep migrate protectionstones scan` | Scans for ProtectionStones regions. |
| `/lep migrate protectionstones import --dry-run` | Shows what would be imported without changing anything. |
| `/lep migrate protectionstones import` | Imports compatible ProtectionStones regions. |
| `/lep migrate protectionstones suggest-stones` | Generates suggested `stones.yml` tiers for missing radii. |
| `/lep export protections` | Exports LederProtections protection data. |
| `/lep import protections <file> --dry-run` | Tests an import file without changing anything. |
| `/lep import protections <file>` | Imports LederProtections protection data. |

---

## ProtectionStones Migration

LederProtections v1.1.0 includes safe migration tools for moving from ProtectionStones to LederProtections.

Migration behavior:

| Case | Default behavior |
|---|---|
| Exact matching radius exists in `stones.yml` | Imported |
| Radius does not exist in `stones.yml` | Skipped with `MISSING_TIER` |
| Source block differs from LederProtections material | Converted safely |
| Source stone is missing | Skipped unless `--place-stones` is used |
| Old greeting/farewell flags exist | Cleaned by default |
| ProtectionStones custom name exists | Imported from `ps-name` when available |

Migration is strict by default. It does not silently resize protections.

Use `--mode nearest` only if you intentionally want approximate radius mapping.

---

## Recommended Migration Workflow

Before migrating from ProtectionStones:

1. Back up the server.
2. Remove or disable ProtectionStones.
3. Keep WorldGuard and WorldEdit installed.
4. Install LederProtections.
5. Run scan.
6. Run dry-run.
7. Review the generated report.
8. Import one region first.
9. Run `/lep check`.
10. Import the rest.

Recommended commands:

```text
/lep migrate protectionstones scan
/lep migrate protectionstones import --dry-run --verbose
/lep migrate protectionstones suggest-stones
/lep migrate protectionstones import --region <regionId>
/lep check
```

---

## Personal GUI

Players use:

```text
/p
```

The personal GUI shows only protections where the player has a normal role, such as owner, co-owner or member.

Administrators do not automatically see every server protection in `/p`.

For global admin browsing, use:

```text
/lep admin
```

---

## Roles

LederProtections uses role-based access.

| Role | Description |
|---|---|
| Owner | Main owner of the protection. |
| Co-owner | Trusted user with management access. |
| Member | Allowed user with normal access. |
| Visitor | Default role for outsiders. |
| Blocked | Restricted player, if supported by configuration. |

---

## Protection Stones

Protection stones are configured in:

```text
plugins/LederProtections/stones.yml
```

Common default sizes:

| Stone | Radius |
|---|---:|
| x4 | 4 |
| x8 | 8 |
| x16 | 16 |
| x32 | 32 |
| x64 | 64 |

Server owners can configure materials, prices, permissions and upgrade paths.

---

## Economy

Vault is optional.

Economy features require:

- Vault;
- a Vault-compatible economy plugin.

Economy can be used for:

- protection shop purchases;
- upgrade costs;
- teleport costs.

If Vault is missing, economy features are disabled.

---

## PlaceholderAPI

PlaceholderAPI is optional.

When PlaceholderAPI is installed, LederProtections registers its internal expansion.

Example placeholder:

```text
%lederprotections_version%
```

Use PlaceholderAPI for scoreboards, tab lists, menus, holograms and other compatible plugins.

---

## Diagnostics

Useful diagnostic commands:

| Command | Description |
|---|---|
| `/lep check` | Checks protection data consistency. |
| `/lep version` | Shows plugin version and update-checker status. |
| `/lep info` | Shows runtime information. |
| `/lep status` | Shows server/plugin status. |

Use `/lep check` after:

- installing the plugin;
- updating the plugin;
- migrating protections;
- changing `stones.yml`;
- changing protection data;
- restoring from backup.

---

## Anti-Exploit Protection

LederProtections includes checks for common protection bypasses.

Examples:

| Area | Protection |
|---|---|
| Pistons | Blocks cross-border movement. |
| Hoppers | Prevents unauthorized item extraction. |
| Dispensers | Blocks protected boundary abuse. |
| Dispenser arrows | Prevents projectile damage across protection borders. |
| TNT/explosions | Protects protected blocks. |
| Lava/water | Prevents unwanted boundary flow depending on rules. |
| PvP/knockback | Blocks denied combat interactions. |
| GUIs | Prevents item extraction tricks. |

---

## Wiki Pages

Recommended reading order:

| Page | Description |
|---|---|
| [[Installation]] | How to install LederProtections. |
| [[Dependencies]] | Required and optional dependencies. |
| [[Commands]] | Command reference. |
| [[Permissions]] | Permission reference. |
| [[Configuration]] | Main configuration guide. |
| [[Protection Stones]] | Stone setup and behavior. |
| [[Roles and Members]] | Owner, co-owner and member management. |
| [[Rules System]] | Internal rule engine. |
| [[Shop and Economy]] | Vault economy and shop features. |
| [[Upgrades]] | Protection upgrades. |
| [[Teleportation]] | Protection teleport system. |
| [[Borders]] | Visual border preview. |
| [[PlaceholderAPI]] | Placeholder support. |
| [[Migration Tools]] | ProtectionStones migration and export/import. |
| [[Update Checker]] | Modrinth update checker. |
| [[Diagnostics]] | Troubleshooting and checks. |
| [[Anti-Exploit Protection]] | Security and bypass prevention. |
| [[Compatibility]] | Server compatibility notes. |
| [[FAQ]] | Common questions. |
| [[Changelog]] | Version history. |

---

## Recommended First Setup

Basic setup:

1. Install WorldEdit.
2. Install WorldGuard.
3. Install LederProtections.
4. Start the server.
5. Check console startup messages.
6. Run `/lep version`.
7. Run `/lep check`.
8. Configure `stones.yml`.
9. Configure permissions.
10. Test placing a protection stone.

---

## Support Checklist

When reporting an issue, include:

| Information | Command or source |
|---|---|
| LederProtections version | `/lep version` |
| Runtime information | `/lep info` |
| Protection diagnostics | `/lep check` |
| Server software | `/version` |
| WorldGuard version | Plugin list or console |
| WorldEdit version | Plugin list or console |
| Vault version, if used | Plugin list or console |
| PlaceholderAPI version, if used | Plugin list or console |
| Console errors | Server logs |
| Migration report, if relevant | `plugins/LederProtections/migrations/` |

---

## Recommended Next Pages

- [[Installation]]
- [[Commands]]
- [[Permissions]]
- [[Migration Tools]]
- [[Protection Stones]]
- [[Diagnostics]]