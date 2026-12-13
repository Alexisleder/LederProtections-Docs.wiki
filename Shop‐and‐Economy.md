# Shop and Economy

## Buying at the limit in 1.6.2

```yaml
shop:
  prevent-purchase-at-limit: true
  hide-locked-stones: false
  hide-limit-reached-stones: false
```

Only placed protections count. With a global cap of one, a player who already owns a protection cannot buy another stone by default. Set the first option to `false` to allow purchases for gifts. Keep the last option disabled so those stones remain visible. Placement still checks both limits.

Checkout always checks inventory space. Permission changes take effect before payment and changed prices require another confirmation.

LederProtections supports a GUI shop and Vault economy integration.

---

## Requirements

Economy features require:

- Vault
- A Vault-compatible economy plugin

If Vault is not available, paid economy features will be disabled or blocked safely.

---

## Opening the Shop

Players can open the shop with:

```text
/lep shop
```

or:

```text
/lep tienda
```

The shop can also be opened from the `/p` GUI.

---

## Shop Configuration

Main shop settings are in `config.yml`:

```yaml
shop:
  enabled: true
  command-enabled: true
```

Individual stones are configured in `stones.yml`:

```yaml
economy:
  price: 5000
  shop-enabled: true
```

---

## Buying Protection Stones

When a player buys a stone:

1. The plugin validates the stone type.
2. It checks if the shop is enabled.
3. It checks permissions.
4. It checks player limits.
5. It checks Vault availability.
6. It checks player balance.
7. It creates the protection stone item.
8. It withdraws money safely.
9. It gives the item to the player.

---

## Free Stones

A stone can be free by setting:

```yaml
economy:
  price: 0
```

The plugin handles free payments safely.

---

## Invalid Prices

LederProtections validates prices to prevent:

- negative costs
- NaN values
- infinite values
- invalid config values

Invalid costs are blocked safely.

---

## Refund Protection

For critical operations, LederProtections attempts to refund players if money was withdrawn but the operation fails.

This is especially important for:

- upgrades
- teleports
- critical data failures

---

## Upgrade Cost

Upgrade cost is calculated as:

```text
next stone price - current stone price
```

Example:

```text
x4 price: 5000
x8 price: 15000
upgrade cost: 10000
```

---

## Economy Formatting

Money values are formatted through the internal economy service.

This keeps GUI, lore, messages, and logs consistent.

---

## Recommended Settings

For a survival server, example prices:

| Type | Price |
|---|---:|
| x4 | 5,000 |
| x8 | 15,000 |
| x16 | 40,000 |
| x32 | 100,000 |
| x64 | 250,000 |

Balance these values according to your server economy.

---

## Security Notes

LederProtections does not give items before validating the purchase.

It also does not trust client-side inventory actions.

Shop GUIs are protected against item stealing and GUI manipulation.