# Permissions

This page lists the main permissions used by **LederProtections**.

LederProtections works with any permissions plugin, but **LuckPerms** is recommended.

---

## Basic Permissions

| Permission | Description | Default |
|---|---|---:|
| `lederprotections.use` | Allows basic usage of `/p` and player commands | true |
| `lederprotections.shop` | Allows opening the shop | true |
| `lederprotections.border` | Allows using visual borders | true |
| `lederprotections.upgrade` | Allows upgrading protections | true |
| `lederprotections.admin` | Grants admin access and bypass | op |

---

## Stone Permissions

Each protection stone type can have its own permission.

Default examples:

| Permission | Description |
|---|---|
| `lederprotections.stone.4` | Allows using x4 stones |
| `lederprotections.stone.8` | Allows using x8 stones |
| `lederprotections.stone.16` | Allows using x16 stones |
| `lederprotections.stone.32` | Allows using x32 stones |
| `lederprotections.stone.64` | Allows using x64 stones |

These permissions are configured in `stones.yml`.

---

## Admin Permission

```text
lederprotections.admin
```

This permission grants access to:

- `/lep give`
- `/lep check`
- `/lep hooks`
- `/lep sync`
- `/lep repair`
- `/lep debug`
- `/lep reload`
- admin bypass inside protections

Use this permission carefully.

---

## Recommended LuckPerms Setup

Example default group:

```text
/lp group default permission set lederprotections.use true
/lp group default permission set lederprotections.shop true
/lp group default permission set lederprotections.border true
/lp group default permission set lederprotections.upgrade true
/lp group default permission set lederprotections.stone.4 true
```

Example VIP group:

```text
/lp group vip permission set lederprotections.stone.8 true
/lp group vip permission set lederprotections.stone.16 true
```

Example admin group:

```text
/lp group admin permission set lederprotections.admin true
```

---

## Limit Permissions

LederProtections supports permission-based limit overrides.

Global limit example:

```text
lederprotections.limit.global.vip
lederprotections.limit.global.elite
lederprotections.limit.global.unlimited
```

Type limit examples:

```text
lederprotections.limit.type.4.vip
lederprotections.limit.type.8.vip
lederprotections.limit.type.16.vip
lederprotections.limit.type.32.vip
lederprotections.limit.type.64.vip
```

These permissions must be configured in `config.yml`.

---

## Example Global Limit Config

```yaml
limits:
  global:
    max-protections: 5
    permission-overrides:
      "lederprotections.limit.global.vip": 15
      "lederprotections.limit.global.elite": 30
      "lederprotections.limit.global.unlimited": -1
```

`-1` means unlimited.

---

## Example Per-Type Limit Config

```yaml
limits:
  per-type:
    permission-overrides:
      "4":
        "lederprotections.limit.type.4.vip": 10
      "8":
        "lederprotections.limit.type.8.vip": 8
      "16":
        "lederprotections.limit.type.16.vip": 6
```

---

## Command Visibility

When enabled in config, unauthorized tab completions are hidden:

```yaml
commands:
  hide-unauthorized-tab-completions: true
```

This prevents normal players from seeing admin commands in tab completion.

---

## Security Recommendation

Do not give `lederprotections.admin` to normal players.

For trusted staff, create a separate group and only assign admin permission to users who should manage protection data, repair tools, or debug commands.