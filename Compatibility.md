# Compatibility

This page explains the compatibility targets for LederProtections.

---

## Current Version

```text
LederProtections v1.0.0-beta.3
```

---

## Minecraft Compatibility

Official compatibility:

```text
Minecraft 1.21.x
```

Tested server software:

```text
Spigot 1.21.x
Paper 1.21.x
Purpur 1.21.x
Pufferfish 1.21.x
```

Recommended server software:

```text
Paper
```

Older Minecraft versions before 1.21 are not officially supported.

---

## Server Software

LederProtections supports:

| Server Software | Status |
|---|---|
| Spigot 1.21.x | Supported |
| Paper 1.21.x | Supported and recommended |
| Purpur 1.21.x | Supported |
| Pufferfish 1.21.x | Supported |
| Folia | Not supported yet |
| CraftBukkit | Not officially supported |
| Fabric | Not supported |
| Forge | Not supported |
| NeoForge | Not supported |
| Sponge | Not supported |
| Mohist / Magma / Arclight | Not officially supported |
| Velocity / BungeeCord / Waterfall | Not applicable |

---

## Recommended Platform

Paper is recommended for production servers because it generally provides better performance, stability and server-side improvements compared to plain Spigot.

Recommended setup:

```text
Paper 1.21.x
Java 21
WorldEdit
WorldGuard
Vault
Economy plugin
PlaceholderAPI
LederProtections
```

---

## Spigot Support

LederProtections supports Spigot 1.21.x.

The plugin uses a Bukkit/Spigot-compatible base for:

- Messages
- GUIs
- Items
- Inventory titles
- Lore
- Runtime diagnostics

This means LederProtections does not require Paper-only Adventure APIs to start.

---

## Paper Support

LederProtections supports Paper 1.21.x.

Paper is recommended for production servers.

---

## Purpur Support

LederProtections supports Purpur 1.21.x.

Purpur is based on Paper and is compatible with the plugin in the tested 1.21.x environment.

---

## Pufferfish Support

LederProtections supports Pufferfish 1.21.x.

Pufferfish is based on Paper and is compatible with the plugin in the tested 1.21.x environment.

---

## Folia Support

Folia is not supported yet.

Folia uses regionized multithreading and requires additional validation for scheduler usage, region safety and plugin behavior.

Do not mark LederProtections as Folia-compatible yet.

---

## Java Compatibility

Required:

```text
Java 21
```

Minecraft 1.21.x servers require Java 21.

---

## Required Plugins

LederProtections requires:

- WorldEdit
- WorldGuard

---

## Optional Plugins

LederProtections optionally supports:

- Vault
- PlaceholderAPI

Vault is required for economy features.

PlaceholderAPI is required only if you want to use LederProtections placeholders.

---

## Recommended Compatibility Statement

```text
Official target: Minecraft 1.21.x
Tested on: Spigot, Paper, Purpur and Pufferfish 1.21.x
Recommended: Paper
Folia: Not supported yet
Java: 21
```