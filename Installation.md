# Installation

This page explains how to install LederProtections on a Minecraft 1.21.x server.

> Current version: v1.0.0-beta.2  
> Compatible with: Spigot, Paper, Purpur and Pufferfish 1.21.x  
> Recommended server software: Paper  
> Required Java version: Java 21  
> Folia support: Not supported yet

---

## Requirements

Required:

- Spigot, Paper, Purpur or Pufferfish 1.21.x
- Java 21
- WorldEdit
- WorldGuard

Optional:

- Vault
- Economy plugin
- PlaceholderAPI

---

## Recommended Setup

Recommended production setup:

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

Minimum supported setup:

```text
Spigot/Paper/Purpur/Pufferfish 1.21.x
Java 21
WorldEdit
WorldGuard
LederProtections
```

---

## Installation Steps

1. Stop your Minecraft server.

2. Install WorldEdit.

3. Install WorldGuard.

4. Optional: install Vault and an economy plugin if you want to use economy features.

5. Optional: install PlaceholderAPI if you want to use placeholders.

6. Place the LederProtections `.jar` file inside your server `plugins` folder.

7. Start the server.

8. Check the console for startup messages.

9. Use `/plugins` to verify that LederProtections loaded correctly.

10. Use `/lep info` to check runtime information.

---

## First Startup

On first startup, LederProtections will generate its configuration files.

Common generated files include:

```text
plugins/LederProtections/config.yml
plugins/LederProtections/stones.yml
plugins/LederProtections/lang/es.yml
plugins/LederProtections/lang/en.yml
```

Do not edit configuration files while the server is running unless you know what you are doing.

After editing configuration files, restart the server or use the plugin reload command if available.

---

## Basic Test

After installation, test these commands:

```text
/lep info
/lep status
/lep version
/p
/p shop
/p border
```

If you are an administrator, you can also test:

```text
/lep give <player> <radius> <amount>
/lep check
```

Example:

```text
/lep give Steve 8 1
```

---

## Testing Protection Stones

To test protection stones:

1. Give yourself a protection stone.
2. Place the protection stone in the world.
3. Confirm that the protection is created.
4. Use `/p` to open the protection menu.
5. Test the management GUI.
6. Test `/p border`.
7. Test member management.
8. Test protection rules.
9. Restart the server.
10. Confirm that the protection still exists after restart.

---

## Economy Setup

Vault is optional, but required for economy features.

If Vault and an economy plugin are installed, LederProtections can use economy for:

- Buying protection stones
- Protection upgrades
- Teleport costs

If Vault is not installed, economy features may be disabled depending on your configuration.

---

## PlaceholderAPI Setup

PlaceholderAPI is optional.

If PlaceholderAPI is installed, LederProtections will register its internal expansion.

Use:

```text
/papi parse me %lederprotections_total%
```

or another available LederProtections placeholder to test the integration.

---

## Troubleshooting

Use:

```text
/lep info
```

to check:

- Plugin version
- Server platform
- Minecraft version
- WorldGuard status
- WorldEdit status
- Vault status
- PlaceholderAPI status
- Loaded protections
- Loaded stones
- Compatibility information

Use:

```text
/lep check
```

to check protection data issues such as:

- Missing WorldGuard regions
- Orphan WorldGuard regions
- Missing physical stones
- Desynchronized data

---

## Important Notes

- Paper is recommended for production servers.
- Folia is not supported yet.
- Minecraft versions before 1.21 are not officially supported.
- Always test beta versions on a staging server before using them in production.