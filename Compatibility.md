# Compatibility

This page explains compatibility targets for LederProtections.

---

## Current Version

```text 
LederProtections v1.0.0-beta.2

---

## Minecraft Compatibility

Oficial compatibility:

```text
Minecraft 1.21.x```

Tested directly on:

```text
Spigot 1.21.x
Paper 1.21.x
Purpur 1.21.x
Pufferfish 1.21.x```

Older versions before 1.21 are not officially supported in this beta.

---

## Java Compatibility

Required:

```text
Java 21
```

---

## Required Plugins

| Plugin | Required |
|---|---:|
| WorldEdit | Yes |
| WorldGuard | Yes |

---

## Optional Plugins

| Plugin | Required | Status |
|---|---:|---|
| Vault | No | Supported |
| PlaceholderAPI | No | Supported |
| LuckPerms | No | Recommended |
| CoreProtect | No | Future compatibility |
| Dynmap | No | Future compatibility |
| BlueMap | No | Future compatibility |
| ItemsAdder | No | Future compatibility |
| Oraxen | No | Future compatibility |
| MythicMobs | No | Future compatibility |
| Citizens | No | Future compatibility |

---

## PlaceholderAPI

PlaceholderAPI is fully supported as an optional dependency.

The internal expansion is registered automatically when PlaceholderAPI is installed.

---

## Vault

Vault is supported for economy integration.

A compatible economy plugin is also required.

---

## LuckPerms

LuckPerms is recommended for managing permissions.

LederProtections does not require LuckPerms specifically.

---

## ItemsAdder and Oraxen

ItemsAdder and Oraxen are planned for future visual customization support.

Possible future features:

- custom GUI icons
- custom protection stone visuals
- resource-pack based GUI themes
- textured GUI buttons

---

## Dynmap and BlueMap

Future map integrations may allow protection visualization on web maps.

---

## CoreProtect

Future CoreProtect integration may improve rollback and investigation workflows.

---

## MythicMobs and Citizens

Future integrations may improve compatibility with RPG servers, mobs, NPCs, and quest systems.

---

## Checking Hooks

Use:

```text
/lep hooks
```

This shows detected optional plugins.

---

```markdown
## Recommended Compatibility Statement

```text
Official target: Minecraft 1.21.x
Tested on: Spigot, Paper, Purpur and Pufferfish 1.21.x
Recommended: Paper
Folia: Not supported yet
Java: 21