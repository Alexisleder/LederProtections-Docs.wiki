# Configuration

This page explains the main configuration file:

```text
plugins/LederProtections/config.yml
```

---

## Language

```yaml
language: "es"
```

Available default languages:

```text
es
en
```

Language files are located in:

```text
plugins/LederProtections/lang/
```

---

## Debug

```yaml
debug: false
```

When enabled, debug messages may appear in console.

Use this only for testing.

---

## Protection Settings

```yaml
settings:
  protect-full-height: true
```

When enabled, protections cover the full world height.

This is recommended for most servers because it prevents vertical bypasses.

---

## Allowed Worlds

```yaml
worlds:
  allowed:
    - world
    - world_nether
    - world_the_end
```

Only worlds listed here can use protection stones.

---

## WorldGuard Settings

```yaml
worldguard:
  passthrough: false
  apply-default-flags: true
```

LederProtections uses WorldGuard as a region backend.

Default WorldGuard flags can be applied when creating regions, but the plugin also has its own custom rule engine.

---

## Teleport Settings

```yaml
teleport:
  enabled: true
  warmup-seconds: 3
  cancel-on-move: true
  cancel-on-damage: true
  price: 0.0
```

Teleporting can be accessed from the protection GUI.

If economy price is higher than 0, Vault is required.

---

## Rules Settings

```yaml
rules:
  enabled: true
```

The custom rule engine controls fine-grained permissions inside protections.

This includes actions like:

- block breaking
- block placing
- container access
- PvP
- entity interaction
- redstone interaction
- hopper interaction

---

## Shop Settings

```yaml
shop:
  enabled: true
  command-enabled: true
```

The shop allows players to buy protection stones using Vault economy.

Each stone can individually enable or disable shop access in `stones.yml`.

---

## Upgrade Settings

```yaml
upgrades:
  enabled: true
```

Protection upgrades allow players to expand their protections using configured upgrade paths.

Upgrade paths are configured in `stones.yml`.

---

## Border Settings

```yaml
border:
  enabled: true
  duration-seconds: 30
  cooldown-seconds: 5
```

Visual borders are shown using particles and only visible to the player who runs the command.

---

## Limits

```yaml
limits:
  enabled: true
  admin-bypass: true
```

Limits control how many protections a player can create.

There are two types:

- global limits
- per-type limits

---

## Storage

```yaml
storage:
  protections:
    safe-save: true
    backups-enabled: true
    max-backups: 10
    restore-latest-backup-on-load-failure: true
```

Safe saving protects `protections.yml` against corruption by using temporary files and backups.

---

## Audit

```yaml
audit:
  enabled: true
  console: false
  max-value-length: 160

  file:
    enabled: true
    new-file-each-start: true
    cleanup-old-files: true
    max-files: 30
    shutdown-flush-timeout-ms: 2000
    name: "audit.log"
```

Audit logs track important operations such as:

- protection creation
- protection deletion
- upgrades
- shop purchases
- admin commands
- member changes
- repair commands

---

## Compatibility

```yaml
compatibility:
  log-detected-hooks: false

  hooks:
    vault:
      enabled: true
    placeholderapi:
      enabled: true
      register-expansion: true
```

Optional hooks can be enabled or disabled here.

Use:

```text
/lep hooks
```

to view detected optional plugins.

---

## Commands

```yaml
commands:
  hide-unauthorized-tab-completions: true
```

When enabled, players only see commands they are allowed to use.

---

## Reloading Configuration

To reload most configuration files:

```text
/lep reload
```

Some changes require a full server restart, especially changes involving plugin metadata or dependencies.

---

## Important Note About Existing Files

LederProtections does not overwrite existing generated files automatically.

If you update language files or default configs in a new plugin version, you may need to:

- manually merge changes, or
- backup and delete old generated files so they regenerate