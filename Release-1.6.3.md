# LederProtections 1.6.3 — Protection integrity and directory performance

**Stable release 1.6.3** | [Download 1.6.3 on Modrinth](https://modrinth.com/plugin/lederprotections/version/GhKSGjF7) | [Configuration files and examples](https://github.com/Alexisleder/LederProtections-Docs/tree/main/resources/v1.6.3) | [Previous release 1.6.2](Release-1.6.2)

## Protection and recovery

- If protection data cannot be read at startup, LederProtections blocks logins while the server operator repairs the file. Run `lep recover` from the server console after restoring valid data. If the plugin itself cannot load, keep the server in maintenance externally.
- Stone placement now respects build restrictions and handles late cancellations. Breaking a stone rechecks the protection before removing it.
- Public profiles now track the protection instance to prevent a newly created protection from inheriting an old listing when an ID is reused.
- Improved shop payment recovery when item delivery fails. Expired Bedrock form sessions are cleared, and ambiguous cached player names are rejected.

## Menus and configuration

- Clear all directory filters from an empty search while keeping the selected sort order. Filters that are no longer available after a reload are cleared automatically.
- Directory entries now use the protection selected when the menu opened. If it changes or becomes unavailable, the menu refreshes before another action can be taken.
- Bedrock players can choose between opening a profile and changing a favorite from a directory entry. Disabling favorites removes the corresponding hints and actions.
- Updated Spanish and English directory messages and configuration comments. Existing settings and custom translations are preserved during upgrades.

## Performance

- Favorites and public directory updates now use incremental writes. A background task periodically consolidates the changes into the main directory file.
- Favorite clicks and scheduled visit saves are batched off the server thread. A favorite is confirmed only after its change has been saved. Closing the menu or moving to a different screen prevents a late response from reopening it.
- One favorite change can be pending per player. If the disk is busy, wait for confirmation before clicking again.
- Reduced work when reloading public profiles and unchanged protection records.
- Indexed private protection lists and home lookups. Cached offline player lookups for a limited time.
- Reduced repeated configuration reads, empty chunk allocations and unnecessary index rebuilds for holograms. Static holograms skip movement updates.
- Reused a bounded buffer for protection saves and checksum verification. The primary YAML file and backup format remain unchanged.

## Before updating

Stop the server and back up the entire LederProtections folder, including hidden files, along with WorldGuard data. Replace the plugin JAR and restart. Review the startup log and check existing public listings.

Keep `public-protections.pending/` with `public-protections.yml` in all future backups. The YAML file alone may be missing recent changes. To downgrade to 1.6.2, stop the server and restore the complete pre-upgrade backup.
