# Borders

LederProtections includes visual borders using particles.

Borders help players see the area covered by a protection.

---

## Command

```text
/p border
```

or:

```text
/lep border
```

---

## Visibility

The border is visible only to the player who runs the command.

It does not place blocks and does not modify the world.

---

## Configuration

Border settings are in `config.yml`.

Example:

```yaml
border:
  enabled: true
  duration-seconds: 30
  cooldown-seconds: 5
```

---

## Performance

The border system is designed to avoid unnecessary tick-heavy logic.

Particles are limited and configurable.

---

## Permission

Players need:

```text
lederprotections.border
```

Admins can bypass with:

```text
lederprotections.admin
```

---

## Usage

Stand inside a protection and run:

```text
/p border
```

Run it again to toggle the border off.

---

## Notes

If the player is not inside a protection, the command will not show a border.

If the border system is disabled in config, the command will not work.