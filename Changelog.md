# Changelog

This page contains the public changelog for LederProtections.

---

## v1.0.0-beta.3

Production hardening and admin tools update.

### Added

- Added `/lep admin`, a dedicated admin GUI to browse all server protections.
- Added `lederprotections.admin.protections` permission.
- Added owner, location, type, size and member information to the admin protection browser.
- Added safer persistence handling for protection updates.
- Added better protection data recovery behavior through safer save handling.

### Changed

- `/p` now only shows protections where the player has a normal relationship, such as owner, co-owner or member.
- Admins no longer see every server protection in the normal player menu.
- Global protection browsing is now separated into `/lep admin`.
- Improved command permission handling.
- Improved optional protection ID behavior in commands.
- Improved economy transaction safety for shop purchases, upgrades and teleport costs.

### Fixed

- Fixed shop purchases with full inventory. The player is no longer charged and the item is no longer dropped on the ground.
- Fixed PvP denial behavior to prevent unwanted knockback.
- Reduced PvP denial message spam.
- Improved protection update handling so commands and GUIs no longer show success if saving fails.
- Improved consistency between protection data, lookup index and WorldGuard updates.

### Security and Stability

- Hardened command permissions.
- Hardened optional protection ID parsing.
- Hardened persistence handling for protection updates.
- Hardened economy transactions.
- Hardened GUI and admin browsing behavior.
- Improved safe handling of failed protection saves.

### Supported

- Spigot 1.21.x
- Paper 1.21.x
- Purpur 1.21.x
- Pufferfish 1.21.x
- Java 21
- WorldGuard
- WorldEdit
- Vault
- PlaceholderAPI

### Notes

- Paper is recommended for production servers.
- Folia is not supported yet.
- Older Minecraft versions before 1.21 are not officially supported.
- This is still a beta release. Testing on a staging server is recommended before production usage.

## v1.0.0-beta.2

Compatibility and stability update for Minecraft 1.21.x.

### Added

- Tested support for Spigot 1.21.x.
- Confirmed compatibility with Paper 1.21.x.
- Confirmed compatibility with Purpur 1.21.x.
- Confirmed compatibility with Pufferfish 1.21.x.
- Added `/lep info`, `/lep status` and `/lep version` diagnostic commands.
- Added runtime platform detection.
- Added improved compatibility documentation.

### Changed

- Migrated the visual layer to Bukkit/Spigot-compatible APIs.
- Removed the mandatory Adventure/Paper runtime requirement for messages, GUIs and items.
- Updated compatibility target from Paper-only to Spigot/Paper/Purpur/Pufferfish 1.21.x.
- Paper is now recommended instead of required.
- Updated release documentation for public beta usage.

### Fixed

- Fixed startup failure on Spigot caused by missing `net.kyori.adventure.text.Component`.
- Improved GUI protection against shift-click, drag, hotbar swap, double click and ghost items.
- Improved inventory synchronization when closing GUIs quickly on Spigot.
- Improved overall stability for menus, shop, members, rules and confirmation screens.

### Supported

- Spigot 1.21.x
- Paper 1.21.x
- Purpur 1.21.x
- Pufferfish 1.21.x
- Java 21
- WorldGuard
- WorldEdit
- Vault
- PlaceholderAPI

### Notes

- Paper is recommended for production servers.
- Folia is not supported yet.
- Older Minecraft versions before 1.21 are not officially supported in this beta.
- This is still a beta release. Testing on a staging server is recommended before production usage.

---

## v1.0.0-beta.1

Initial public beta release.

### Added

- Protection stones.
- Configurable protection sizes.
- WorldGuard region integration.
- WorldEdit dependency support.
- Protection creation by placing stones.
- Protection removal when breaking stones.
- Configurable return of protection stones.
- Configurable protection shop.
- Vault economy support.
- Teleport system.
- Teleport warmup.
- Teleport movement cancellation.
- Protection border preview.
- GUI-based protection management.
- Protection list GUI.
- Protection management GUI.
- Members GUI.
- Co-owner support.
- Visitor rules.
- Blocked player support.
- Role-based protection rules.
- Protection upgrades.
- PlaceholderAPI support.
- English language file.
- Spanish language file.
- Configuration validation.
- Anti-exploit protections.
- Protection diagnostics.
- Repair commands.
- Debug logging options.

### Supported

- Java 21
- Minecraft 1.21.x
- WorldGuard
- WorldEdit
- Vault
- PlaceholderAPI

### Notes

- This was the first public beta.
- Paper was the original recommended target.