# FAQ

Frequently asked questions about LederProtections.

---

## Does LederProtections require WorldGuard?

Yes.

LederProtections uses WorldGuard as the region backend.

---

## Does LederProtections only use WorldGuard flags?

No.

WorldGuard is used as the backend, but LederProtections has its own custom role-based rule engine for more precise control.

---

## Does LederProtections require Vault?

No.

Vault is optional, but required for economy features such as shop purchases, upgrades, and teleport costs.

---

## Does LederProtections require PlaceholderAPI?

No.

PlaceholderAPI is optional.

If installed, LederProtections registers an internal expansion:

```text
%lederprotections_*%
```

---

## Can players fake protection stones?

No.

Protection stones use server-side PersistentDataContainer validation.

Renaming an item or copying lore is not enough.

---

## Can protections be upgraded?

Yes.

Upgrade paths are configured in `stones.yml`.

Default path:

```text
x4 → x8 → x16 → x32 → x64
```

---

## Can protections overlap?

No.

LederProtections validates overlap before creating or upgrading protections.

---

## What happens if protection data becomes corrupted?

LederProtections uses safe saving and backups.

If enabled, it can attempt to restore the latest valid backup.

---

## Can I remove orphan WorldGuard regions?

Yes.

Use:

```text
/lep repair orphan-regions check
/lep repair orphan-regions confirm
```

---

## Can I restore missing physical stones?

Yes, if the protection still exists in `protections.yml`.

Use:

```text
/lep repair missing-stones check
/lep repair missing-stones confirm
```

The plugin only restores the stone if the block is air.

---

## Does `/p border` place blocks?

No.

It only displays particles to the player who executed the command.

---

## Are older Minecraft versions supported?

Not officially in this beta.

Current target:

```text
Paper 1.21.x
```

Tested on:

```text
Paper 1.21.8
```

---

## Can I customize messages?

Yes.

Language files are located in:

```text
plugins/LederProtections/lang/
```

Default languages:

```text
es
en
```

---

## Can I customize protection stones?

Yes.

Edit:

```text
plugins/LederProtections/stones.yml
```

You can customize:

- material
- name
- lore
- radius
- permission
- price
- upgrade path
- shop status
- limits

---

## Can I use this on a production server?

This version is a beta.

It is suitable for closed beta testing and server-owner testing.

Always keep backups before using any beta plugin on a public server.