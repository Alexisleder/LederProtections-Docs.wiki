# Upgrades

LederProtections supports protection upgrades.

An upgrade increases the size of an existing protection by changing it to a larger stone type.

---

## Default Upgrade Path

Default path:

```text
x4 → x8 → x16 → x32 → x64
```

---

## Configuration

Upgrade paths are configured in `stones.yml`.

Example:

```yaml
4:
  upgrade:
    enabled: true
    next: "8"
```

This means type `4` can upgrade to type `8`.

---

## Upgrade Cost

Upgrade cost is calculated as:

```text
next price - current price
```

Example:

```text
x4 price: 5000
x8 price: 15000
upgrade cost: 10000
```

---

## Upgrade Requirements

Before upgrading, LederProtections validates:

- upgrade system is enabled
- player has permission
- player owns the protection or has admin access
- next upgrade type exists
- upgrade cost is valid
- player has enough money
- new region does not overlap another protection
- WorldGuard can update the region
- physical stone can be replaced
- data can be saved safely

---

## GUI Upgrade

Open:

```text
/p
```

Then:

1. Right-click a protection.
2. Open management.
3. Click upgrade.
4. Review confirmation.
5. Confirm.

---

## Physical Stone Replacement

When upgraded, the physical stone block changes to the new type.

Example:

```text
x4 stone → x8 stone
```

---

## Overlap Protection

The plugin prevents upgrades if the new larger area overlaps another protection.

This avoids region conflicts and accidental griefing.

---

## Economy Safety

If money is withdrawn but a critical operation fails, LederProtections attempts to refund the player automatically.

---

## No Merge System

LederProtections does not currently merge adjacent protections.

Each protection upgrades individually.

This keeps behavior predictable and safe.