# Dependencies

This page explains the dependencies used by LederProtections.

---

## Required Dependencies

| Plugin / Software | Required | Purpose |
|---|---:|---|
| Java 21 | Yes | Required by Minecraft 1.21.x |
| Spigot/Paper/Purpur/Pufferfish 1.21.x | Yes | Supported server platform |
| WorldEdit | Yes | Required by WorldGuard |
| WorldGuard | Yes | Region backend |

---

## Optional Dependencies

| Plugin | Required | Purpose |
|---|---:|---|
| Vault | No | Economy support |
| Economy plugin | No | Required only if using Vault economy features |
| PlaceholderAPI | No | Placeholder support |

---

## Server Software Requirement

Supported server software:

```text
Spigot 1.21.x
Paper 1.21.x
Purpur 1.21.x
Pufferfish 1.21.x
```

Recommended:

```text
Paper
```

Not supported yet:

```text
Folia
```

Not supported:

```text
Fabric
Forge
NeoForge
Sponge
```

Not officially supported:

```text
Mohist
Magma
Arclight
CraftBukkit
```

Not applicable:

```text
Velocity
BungeeCord
Waterfall
```

---

## WorldEdit

WorldEdit is required because WorldGuard depends on it.

Install WorldEdit before installing WorldGuard and LederProtections.

---

## WorldGuard

WorldGuard is required.

LederProtections uses WorldGuard as the region backend for protection areas.

WorldGuard is used to create and manage the protected region boundaries.

---

## Vault

Vault is optional.

Vault is required only if you want to use economy features such as:

- Protection shop prices
- Protection upgrades
- Teleport costs

If Vault is not installed, economy-related features may be disabled depending on the configuration.

---

## Economy Plugin

Vault requires an economy plugin to actually provide money balances.

Examples of economy plugins include:

- EssentialsX Economy
- CMI Economy
- Other Vault-compatible economy plugins

Vault alone is not an economy plugin. It is an API bridge.

---

## PlaceholderAPI

PlaceholderAPI is optional.

If PlaceholderAPI is installed, LederProtections registers its internal expansion.

This allows other plugins to use LederProtections placeholders.

---

## Recommended Plugin Loadout

Recommended setup:

```text
Paper 1.21.x
WorldEdit
WorldGuard
Vault
Economy plugin
PlaceholderAPI
LuckPerms
LederProtections
```

Minimum setup:

```text
Spigot/Paper/Purpur/Pufferfish 1.21.x
WorldEdit
WorldGuard
LederProtections
```

---

## Dependency Status

You can check dependency status with:

```text
/lep info
```

This command shows:

- Server platform
- Minecraft version
- Plugin version
- WorldGuard status
- WorldEdit status
- Vault status
- PlaceholderAPI status
- Economy status
- Loaded protections
- Compatibility information