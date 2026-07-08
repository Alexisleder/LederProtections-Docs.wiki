# Compatibility

This page explains compatibility information for **LederProtections**.

---

## Supported Minecraft Versions

LederProtections v1.0.0 is designed for:

```text
Minecraft 1.21.x
```

Older Minecraft versions before 1.21 are not officially supported.

---

## Supported Server Software

LederProtections has been tested on:

| Server software | Version | Status |
|---|---|---|
| Spigot | 1.21.x | Supported |
| Paper | 1.21.x | Supported and recommended |
| Purpur | 1.21.x | Supported |
| Pufferfish | 1.21.x | Supported |

Paper is recommended for production servers.

---

## Java Requirement

LederProtections requires:

```text
Java 21
```

If your server is not running Java 21, the plugin may fail to load.

Check your Java version with:

```bash
java -version
```

---

## Required Dependencies

LederProtections requires:

| Dependency | Required | Purpose |
|---|---:|---|
| WorldEdit | Yes | Required by WorldGuard and region handling. |
| WorldGuard | Yes | Region backend for protections. |

Both must be installed and working.

---

## Optional Dependencies

| Dependency | Required | Purpose |
|---|---:|---|
| Vault | No | Enables economy features. |
| PlaceholderAPI | No | Enables placeholders. |

Vault is only needed for shop purchases, upgrade costs or teleport costs.

PlaceholderAPI is only needed for using LederProtections placeholders in other plugins.

---

## Spigot Compatibility

LederProtections supports Spigot 1.21.x.

The plugin includes compatibility work for Spigot behavior, including GUI interaction safety and inventory synchronization.

Recommended checks on Spigot:

| Test | Expected result |
|---|---|
| Start server | Plugin loads without errors. |
| Open `/p` | GUI opens correctly. |
| Use GUI clicks | Items cannot be extracted. |
| Place protection stone | Protection is created. |
| Run `/lep check` | No problems detected. |

---

## Paper Compatibility

Paper is recommended for production servers.

Paper usually provides:

- better performance;
- better diagnostics;
- better plugin behavior;
- improved server features.

Recommended checks on Paper:

| Test | Expected result |
|---|---|
| Start server | Plugin loads without errors. |
| WorldGuard connects | Connected successfully. |
| PlaceholderAPI registers | Expansion registers if installed. |
| Update checker runs | Console shows update status. |
| Protection rules work | Protected actions are blocked correctly. |

---

## Purpur Compatibility

Purpur 1.21.x has been tested.

Since Purpur is based on Paper, LederProtections should work similarly to Paper in most cases.

Recommended checks:

- place protection stones;
- open GUIs;
- test rule protections;
- test `/lep admin`;
- test `/lep check`;
- test economy features if Vault is used.

---

## Pufferfish Compatibility

Pufferfish 1.21.x has been tested.

Since Pufferfish is based on Paper, LederProtections should work similarly to Paper in most cases.

Recommended checks:

- start server;
- create protection;
- test `/p`;
- test `/lep admin`;
- test anti-exploit checks;
- test PlaceholderAPI if installed.

---

## WorldGuard Compatibility

LederProtections uses WorldGuard as the region backend.

WorldGuard must load correctly before LederProtections can manage protections.

If WorldGuard fails, LederProtections may not be able to create or manage protection regions.

---

## WorldEdit Compatibility

WorldGuard requires WorldEdit.

If WorldEdit is missing or incompatible, WorldGuard may fail to load, and LederProtections may not work correctly.

---

## Vault Compatibility

Vault is optional.

Use Vault if you want:

- protection shop;
- paid protection upgrades;
- teleport costs.

Vault requires a compatible economy plugin.

Vault alone does not provide money.

---

## PlaceholderAPI Compatibility

PlaceholderAPI is optional.

When installed, LederProtections registers an internal expansion.

Example placeholder:

```text
%lederprotections_version%
```

If PlaceholderAPI is not installed, LederProtections can still run normally.

---

## Geyser and Bedrock Players

LederProtections may run on servers that also use Geyser/Floodgate, but Bedrock-specific behavior should be tested by the server owner.

Recommended tests:

| Test | Expected result |
|---|---|
| Bedrock player opens `/p` | GUI works correctly. |
| Bedrock player places stone | Protection is created. |
| Bedrock player uses members GUI | GUI behaves correctly. |
| Bedrock player uses `/p border` | Border behavior is acceptable. |

Bedrock support may depend on server setup and other plugins.

---

## Other Plugins

LederProtections should work alongside many common plugins, but interactions can vary.

Plugins that may affect behavior:

- other protection plugins;
- region plugins;
- combat plugins;
- economy plugins;
- inventory/menu plugins;
- fake-player plugins;
- redstone/mechanics plugins.

If a conflict appears, test with only:

```text
WorldEdit
WorldGuard
LederProtections
```

Then add other plugins back one by one.

---

## Recommended Production Setup

Recommended setup:

```text
Paper 1.21.x
Java 21
WorldEdit
WorldGuard
LederProtections
Vault optional
PlaceholderAPI optional
```

---

## Update Compatibility

When updating LederProtections:

1. Stop the server.
2. Back up the server.
3. Replace the old LederProtections jar.
4. Start the server.
5. Run `/lep version`.
6. Run `/lep check`.
7. Test `/p`.
8. Test placing and removing a protection stone.

---

## Troubleshooting

### Plugin does not load

Check that:

- Java 21 is installed;
- the server is running Minecraft 1.21.x;
- WorldEdit is installed;
- WorldGuard is installed;
- the jar is in the `plugins` folder;
- there are no duplicate LederProtections jars.

---

### GUI issues on Spigot

Check that:

- you are using the latest LederProtections version;
- no menu plugin is interfering;
- inventory interactions are not modified by another plugin;
- you tested with only required dependencies.

---

### Economy issues

Check that:

- Vault is installed;
- an economy plugin is installed;
- the economy plugin works with Vault;
- economy features are enabled;
- there are no economy plugin errors.

---

### Placeholder issues

Check that:

- PlaceholderAPI is installed;
- the server was restarted;
- LederProtections loaded correctly;
- the placeholder is typed correctly.

---

## Recommended Next Pages

- [[Installation]]
- [[Dependencies]]
- [[Configuration]]
- [[Diagnostics]]
- [[FAQ]]
