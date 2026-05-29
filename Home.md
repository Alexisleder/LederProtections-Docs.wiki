# LederProtections
LederProtections is a premium-style protection stone plugin for Minecraft servers, designed to protect lands, bases, chests, players and builds using a clean GUI system, WorldGuard regions, Vault economy support and a custom role-based rule engine.

The plugin is built with a strong focus on:

- Security
- Performance
- Anti-exploit protection
- Clean user experience
- Server-owner control
- Spigot/Paper/Purpur/Pufferfish compatibility

> Current version: v1.0.0-beta.2  
> Target compatibility: Minecraft 1.21.x  
> Tested on: Spigot, Paper, Purpur and Pufferfish 1.21.x  
> Recommended server software: Paper  
> Required Java version: Java 21  
> Folia support: Not supported yet

---

## Main Features

### Protection Stones

Players can create protected areas by placing configurable protection stones.

Default protection sizes:

| Stone | Radius |
|---|---:|
| x4 | 4 blocks |
| x8 | 8 blocks |
| x16 | 16 blocks |
| x32 | 32 blocks |
| x64 | 64 blocks |

Each stone can have:

- Custom material
- Custom display name
- Custom lore
- Custom price
- Custom permission
- Custom maximum protections
- Upgrade target
- Shop availability

---

## WorldGuard Backend

LederProtections uses **WorldGuard** as the region backend, but it does not depend only on WorldGuard flags for gameplay rules.

Instead, it includes its own custom rule engine on top of WorldGuard, giving server owners more precise control over what each role can do inside a protection.

---

## Role-Based Rule System

Each protection supports different roles:

| Role | Description |
|---|---|
| Owner | Main owner of the protection |
| Co-owner | Trusted player with configurable management permissions |
| Member | Allowed player with normal access |
| Visitor | Any player without special access |
| Blocked | Player explicitly blocked from the protection |
| Admin | Player with global bypass permission |

Rules can control actions such as:

- Breaking blocks
- Placing blocks
- Opening containers
- Using doors, buttons, levers and trapdoors
- PvP
- Item pickup/drop
- Entity interaction
- Hopper interaction
- Redstone interaction
- Projectile access
- And more

---

## GUI Management

Players can manage their protections using a clean inventory GUI.

Main GUI features:

- Protection list
- Teleport to protection
- Protection management menu
- Member management
- Co-owner management
- Blocked player management
- Rule configuration
- Protection upgrades
- Shop access
- Visual border display

Default command:

```text
/p