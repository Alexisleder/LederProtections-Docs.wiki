# FAQ

Frequently asked questions about LederProtections.

---

## What is LederProtections?

LederProtections is a protection-stone plugin for Minecraft servers.

Players can protect their builds by placing configurable protection stones.

The plugin includes GUI management, WorldGuard integration, Vault economy support, role-based rules, member management, upgrades and anti-exploit protection.

---

## What Minecraft versions are supported?

LederProtections supports:

```text
Minecraft 1.21.x
```

Older Minecraft versions before 1.21 are not officially supported.

---

## What server software is supported?

LederProtections supports:

```text
Spigot 1.21.x
Paper 1.21.x
Purpur 1.21.x
Pufferfish 1.21.x
```

Paper is recommended for production servers.

---

## Does LederProtections support Folia?

Not yet.

Folia requires additional scheduler and region-thread safety validation.

LederProtections currently supports Spigot, Paper, Purpur and Pufferfish on Minecraft 1.21.x.

---

## Does LederProtections support Fabric, Forge or NeoForge?

No.

LederProtections is a Bukkit/Spigot-style plugin and does not support Fabric, Forge or NeoForge.

---

## Does LederProtections require Paper?

No.

Paper is recommended, but not required.

LederProtections supports Spigot, Paper, Purpur and Pufferfish on Minecraft 1.21.x.

---

## Does LederProtections require WorldGuard?

Yes.

WorldGuard is required because LederProtections uses WorldGuard as the region backend.

WorldEdit is also required because WorldGuard depends on it.

---

## Does LederProtections require Vault?

No.

Vault is optional.

Vault is only required if you want to use economy features such as:

- Protection shop
- Protection upgrades
- Teleport costs

---

## Does LederProtections require PlaceholderAPI?

No.

PlaceholderAPI is optional.

If PlaceholderAPI is installed, LederProtections registers its placeholders.

---

## Why is Paper recommended?

Paper is recommended because it generally provides better performance and stability for production servers.

LederProtections works on Spigot, Paper, Purpur and Pufferfish, but Paper is the recommended platform.

---

## How do players create a protection?

Players create a protection by placing a valid protection stone.

The protection stone creates a protected region using WorldGuard.

---

## Can players manage protections with a GUI?

Yes.

Players can use:

```text
/p
```

to open the main protection menu.

---

## Can players buy protection stones?

Yes, if the shop is enabled.

Players can use:

```text
/p shop
```

Economy features require Vault and an economy plugin.

---

## Can protections be upgraded?

Yes.

Protection upgrades can be configured in `stones.yml`.

Upgrades can require payment if Vault economy support is enabled.

---

## Can players see protection borders?

Yes.

Players can use:

```text
/p border
```

The border is shown only to the player who executed the command.

---

## What should I do if the plugin does not work?

Use:

```text
/lep info
```

to check platform, dependencies and runtime status.

Also check:

```text
/lep check
```

to detect protection data issues.

---

## What should I include when reporting a bug?

Include:

- Server software and version
- Minecraft version
- LederProtections version
- WorldGuard version
- WorldEdit version
- Vault version if used
- PlaceholderAPI version if used
- Economy plugin if used
- Output of `/lep info`
- Console error logs
- Steps to reproduce the issue

---

## Is LederProtections stable?

LederProtections is currently in beta.

It has been tested on Spigot, Paper, Purpur and Pufferfish 1.21.x, but server owners should still test each release on a staging server before using it in production.

---

## Is LederProtections free?

Yes.

LederProtections is designed to provide a premium-style protection experience for free.