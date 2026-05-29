# Changelog

All notable changes to LederProtections will be documented here.

---

## v1.0.0-beta.1

Initial public beta version.

### Added

- Protection stone system
- Configurable protection types
- Default stones: x4, x8, x16, x32, x64
- WorldGuard region backend
- WorldEdit/WorldGuard integration
- Vault economy support
- Centralized economy validation
- Safe payments
- Refund handling for critical failures
- GUI protection list
- GUI protection management
- Member management
- Co-owner management
- Blocked player management
- Rule management GUI
- Protection shop GUI
- Upgrade confirmation GUI
- Visual border system
- `/p border`
- Protection upgrades
- Upgrade overlap validation
- Physical stone replacement on upgrade
- Custom role-based rule engine
- Roles: owner, co-owner, member, visitor, blocked, admin
- Configurable co-owner permissions
- Protection limits
- Global protection limits
- Per-type protection limits
- Permission-based limit overrides
- Safe protection storage
- Temporary file saving
- Automatic backups
- Optional backup restore
- Audit log system
- Audit logs per server start
- Audit log retention
- Safe audit shutdown flush
- Audit logs for admin commands
- Audit logs for member/co-owner/blocked changes
- Audit logs for creation, deletion, upgrades, purchases and teleports
- Diagnostic command `/lep check`
- Repair command `/lep repair index`
- Repair command `/lep repair worldguard-members`
- Repair command `/lep repair missing-region`
- Repair command `/lep repair orphan-regions`
- Repair command `/lep repair missing-stones`
- Anti-exploit protection for pistons
- Anti-exploit protection for fluids
- Anti-exploit protection for explosions
- Anti-exploit protection for dispensers
- Anti-exploit protection for hoppers
- Anti-exploit protection for redstone interactions
- Anti-exploit protection for ender pearls
- Anti-exploit protection for chorus fruit
- Anti-exploit protection for entities
- Anti-exploit protection for GUI manipulation
- PlaceholderAPI internal expansion
- Placeholders using `%lederprotections_*%`
- Optional hook detection
- `/lep hooks`
- Hidden unauthorized tab completions
- Spanish and English language files
- Bilingual config comments
- Release resources polish

### Supported

- Paper 1.21.x target
- Tested on Paper 1.21.8
- Java 21
- WorldGuard
- WorldEdit
- Vault
- PlaceholderAPI

### Notes

This is a beta release.

Older Minecraft versions before 1.21 are not officially supported in this beta.