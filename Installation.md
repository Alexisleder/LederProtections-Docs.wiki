# Installation

This page explains how to install **LederProtections** on a Minecraft Paper server.

> Current version: **v1.0.0-beta.1**  
> Target compatibility: **Paper 1.21.x**  
> Tested on: **Paper 1.21.8**  
> Required Java version: **Java 21**

---

## Requirements

Before installing LederProtections, make sure your server has:

- Paper 1.21.x
- Java 21
- WorldEdit
- WorldGuard

Optional but recommended:

- Vault
- An economy plugin compatible with Vault
- PlaceholderAPI
- LuckPerms

---

## Step 1: Stop Your Server

Before installing the plugin, stop the server completely.

```text
/stop
```

Do not install or replace the plugin while the server is running.

---

## Step 2: Install Required Dependencies

Place these plugins inside your `plugins/` folder:

```text
WorldEdit.jar
WorldGuard.jar
```

If you want economy support, also install:

```text
Vault.jar
YourEconomyPlugin.jar
```

If you want placeholders, install:

```text
PlaceholderAPI.jar
```

---

## Step 3: Install LederProtections

Place the LederProtections jar inside your `plugins/` folder:

```text
plugins/LederProtections.jar
```

---

## Step 4: Start the Server

Start your server normally.

On first startup, LederProtections will generate:

```text
plugins/LederProtections/config.yml
plugins/LederProtections/stones.yml
plugins/LederProtections/protections.yml
plugins/LederProtections/lang/es.yml
plugins/LederProtections/lang/en.yml
plugins/LederProtections/logs/
plugins/LederProtections/backups/
```

---

## Step 5: Check Console

A successful startup should show messages similar to:

```text
[LederProtections] Idioma cargado: es
[LederProtections] Validación de configuración completada sin advertencias.
[LederProtections] Economía conectada usando Vault
[LederProtections] Conexión con WorldGuard y WorldEdit realizada correctamente.
[LederProtections] LederProtections activado correctamente.
```

If PlaceholderAPI is installed, you should also see:

```text
[PlaceholderAPI] Successfully registered internal expansion: lederprotections
[LederProtections] PlaceholderAPI conectado: expansión %lederprotections_*% registrada correctamente.
```

---

## Step 6: Test Basic Commands

As an administrator, run:

```text
/lep check
/lep hooks
/lep shop
/p
/p border
```

---

## Step 7: Give Yourself a Protection Stone

Use:

```text
/lep give <player> <type> <amount>
```

Example:

```text
/lep give Steve 4 1
```

Then place the stone to create your first protection.

---

## Step 8: Recommended First Test

After installing, test this flow:

1. Give yourself a protection stone.
2. Place it.
3. Open `/p`.
4. Teleport to the protection.
5. Show the border with `/p border`.
6. Add a member.
7. Add a co-owner.
8. Block a player.
9. Run `/lep check`.

If everything works, the plugin is ready for beta testing.

---

## Updating the Plugin

To update LederProtections:

1. Stop the server.
2. Backup `plugins/LederProtections/`.
3. Replace the jar file.
4. Start the server.
5. Check console for warnings.
6. Run:

```text
/lep check
```

---

## Important Notes

Do not manually edit `protections.yml` unless you know what you are doing.

If you edit `config.yml`, `stones.yml`, or language files, restart the server or run:

```text
/lep reload
```

Some changes, such as `plugin.yml` changes, require a full server restart.