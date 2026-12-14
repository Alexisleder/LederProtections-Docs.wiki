# Protection Stones

## Stone settings in 1.6.2

In each existing `stones.yml` entry, `enabled: false` retires a type while keeping its definition for existing stones. Use `placement-enabled: false` to stop new placements only. The shop has its own `economy.shop-enabled` setting.

Set `max-members` and `max-co-owners` separately. Each defaults to `-1` for unlimited. Changing material or radius does not migrate existing blocks or regions. [Example with one stone](https://github.com/Alexisleder/LederProtections-Docs/tree/main/resources/v1.6.2/examples/stones-single.yml)

## Single-stone setup in 1.6.2

Keep one entry under `stones`, set its `max-protections` to `1` and disable upgrades. The [tested example](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.2/examples/stones-single.yml) uses coal ore, a 9 x 9 area and a shop price of 5000. Save it as `stones.yml` after backing up your file.

Keep `limits.enabled` and `limits.per-type.use-stones-max-protections` enabled. Test with a regular account because administrators bypass limits by default. For a total cap across multiple tiers, use `limits.global.max-protections`.

If existing protections reference a removed ID, restore its original entry and material before breaking those stones. To retire a tier from the shop while preserving returns, keep its entry and set `economy.shop-enabled` to `false`.

Protection stones are the core feature of **LederProtections**.

Players place a special item in the world to create a protected region.

---

## Default Stone Types

Default types:

| Type | Radius |
|---|---:|
| `4` | 4 blocks |
| `8` | 8 blocks |
| `16` | 16 blocks |
| `32` | 32 blocks |
| `64` | 64 blocks |

These are configured in:

```text
plugins/LederProtections/stones.yml
```

---

## Basic Stone Configuration

Example:

```yaml
4:
  display-name: "&f&lLeder&b&lProtections &8| &7Piedra &ax4"
  material: COAL_ORE
  radius-x: 4
  radius-y: 4
  radius-z: 4
  permission: "lederprotections.stone.4"
  max-protections: 3
```

---

## Display Name

```yaml
display-name: "&f&lLeder&b&lProtections &8| &7Piedra &ax4"
```

This is the item name shown to players.

---

## Material

```yaml
material: COAL_ORE
```

The material is the physical block used as the protection stone.

Use valid Bukkit/Paper material names.

---

## Radius

```yaml
radius-x: 4
radius-y: 4
radius-z: 4
```

The radius controls the size of the protection.

If full-height protection is enabled in `config.yml`, vertical radius may be replaced by full world height.

---

## Permission

```yaml
permission: "lederprotections.stone.4"
```

Players need this permission to use the stone.

---

## Maximum Protections

```yaml
max-protections: 3
```

This controls how many protections of this type a player can have.

Use:

```yaml
max-protections: -1
```

for unlimited.

---

## Economy

```yaml
economy:
  price: 5000
  shop-enabled: true
```

`price` controls the shop price.

`shop-enabled` controls whether the stone appears in the shop.

Vault is required for paid stones.

---

## Upgrades

```yaml
upgrade:
  enabled: true
  next: "8"
```

This means this stone can be upgraded to type `8`.

Example upgrade chain:

```text
4 → 8 → 16 → 32 → 64
```

---

## Lore

Lore supports placeholders:

```yaml
lore:
  - "&7Protection size: &a{size_x}x{size_z}"
  - "&7Price: &a{price}"
  - "&7Upgrade: &b{next_upgrade}"
```

---

## Available Placeholders

Stone lore supports:

| Placeholder | Description |
|---|---|
| `{id}` | Stone type ID |
| `{radius_x}` | X radius |
| `{radius_y}` | Y radius |
| `{radius_z}` | Z radius |
| `{size_x}` | Full X size |
| `{size_y}` | Full Y size |
| `{size_z}` | Full Z size |
| `{height}` | Height |
| `{area}` | Area |
| `{material}` | Material name |
| `{price}` | Price |
| `{shop_enabled}` | Shop status |
| `{upgrade_enabled}` | Upgrade status |
| `{next_upgrade}` | Next upgrade |
| `{upgrade_cost}` | Upgrade cost |

---

## Security

Protection stones are validated using PersistentDataContainer.

This means players cannot create fake protection stones just by renaming an item or copying lore.

LederProtections does not trust item names or lore for validation.

---

## Recommended Design

For a balanced survival server:

| Type | Suggested Usage |
|---|---|
| x4 | Starter players |
| x8 | Small bases |
| x16 | Normal bases |
| x32 | Advanced players |
| x64 | Large bases or premium ranks |

---

## Important Notes

Changing stone IDs after players already created protections is not recommended.

If you change materials, old placed stones may no longer match the expected material for repair checks.
