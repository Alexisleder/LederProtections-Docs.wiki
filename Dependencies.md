# Dependencies

This page explains the required and optional dependencies for **LederProtections**.

---

## Required Dependencies

LederProtections requires the following plugins:

| Plugin | Required | Purpose |
|---|---:|---|
| WorldEdit | Yes | Required by WorldGuard |
| WorldGuard | Yes | Region backend |
| Paper | Yes | Server platform |

---

## Java Requirement

LederProtections requires:

```text
Java 21
```

This is required because modern Paper 1.21.x servers run on Java 21.

---

## Paper Requirement

Recommended server software:

```text
Paper 1.21.x
```

Tested directly on:

```text
Paper 1.21.8
```

Older Minecraft versions before 1.21 are not officially supported in this beta.

---

## WorldGuard

LederProtections uses **WorldGuard** as the region backend.

WorldGuard is used to:

- Create protection regions
- Store region bounds
- Assign region owners
- Assign region members
- Synchronize protection data with region data

However, LederProtections does not rely only on WorldGuard flags for gameplay protection.  
It includes its own rule engine for more precise control.

---

## WorldEdit

WorldEdit is required because WorldGuard depends on it.

Install WorldEdit before installing WorldGuard and LederProtections.

---

## Optional Dependencies

The following plugins are optional:

| Plugin | Required | Purpose |
|---|---:|---|
| Vault | No | Economy integration |
| PlaceholderAPI | No | Placeholders |
| LuckPerms | No | Permission management |
| CoreProtect | No | Future logging compatibility |
| Dynmap | No | Future map integration |
| BlueMap | No | Future map integration |
| ItemsAdder | No | Future custom GUI/items support |
| Oraxen | No | Future custom GUI/items support |
| MythicMobs | No | Future RPG/server compatibility |
| Citizens | No | Future NPC compatibility |

---

## Vault

Vault is used for economy features.

With Vault enabled, LederProtections can:

- Charge players for protection stones
- Charge players for upgrades
- Charge teleport fees if configured
- Format money values
- Validate balances safely
- Refund players if a critical operation fails

If Vault is not installed, economy features that require money will be unavailable.

---

## PlaceholderAPI

PlaceholderAPI allows other plugins to use LederProtections placeholders.

Examples:

```text
%lederprotections_version%
%lederprotections_player_protections_total%
%lederprotections_current_id%
%lederprotections_current_owner%
%lederprotections_current_role%
```

PlaceholderAPI is optional.  
If it is not installed, LederProtections will still work normally.

---

## LuckPerms

LuckPerms is not required, but it is strongly recommended for managing permissions.

Example permissions:

```text
lederprotections.use
lederprotections.shop
lederprotections.border
lederprotections.upgrade
lederprotections.admin
lederprotections.stone.4
lederprotections.stone.8
lederprotections.stone.16
lederprotections.stone.32
lederprotections.stone.64
```

---

## Optional Hook Detection

LederProtections can detect optional plugins using:

```text
/lep hooks
```

This command shows which optional hooks are available.

---

## Example Recommended Setup

For a survival server, a recommended setup is:

```text
Paper 1.21.8
WorldEdit
WorldGuard
Vault
Economy plugin
PlaceholderAPI
LuckPerms
LederProtections
```