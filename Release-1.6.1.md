# LederProtections 1.6.1 — Custom stones and safer configuration reloads

**Stable release 1.6.1** | [Download 1.6.1 on Modrinth](https://modrinth.com/plugin/lederprotections/version/CUzJcsZe)

## Fixes

- Administrators can keep a single protection stone or a custom catalog. Startup and `/lep reload` preserve deleted stone types, optional fields and comments in an existing `stones.yml`.
- The configuration updater uses the previous bundled defaults to distinguish deleted keys from newly introduced settings. Missing configuration and translation keys can still inherit defaults in memory.
- Breaking a protection stone now checks that its return item can be created before deleting the WorldGuard region. If its type is missing, the block and protection stay in place. The console identifies missing type IDs.
- `/lep reload` checks configuration, translations, the stone catalog and both menu formats before applying changes. A rejected reload identifies the file and keeps the previous settings active. Successful reloads report the active stone count and elapsed time.
- Stone validation catches duplicate IDs, invalid numbers and switches, and upgrade paths that lead back to smaller or equal tiers.

## Updating

Back up the plugin folder, stop the server, replace the JAR and restart. Check the console for missing stone types. Restore the original ID and material in `stones.yml` before removing an existing protection of that type.

If a previous release already restored unwanted stones, remove them again after updating. For a single tier, set `max-protections: 1` on the retained stone and `upgrade.enabled: false`. Check limit overrides and administrator bypass when testing with staff accounts.

## Single-stone setup in 1.6.1

Keep one entry under `stones`, set its `max-protections` to `1` and disable upgrades. The [tested example](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.1/examples/stones-single.yml) uses coal ore, a 9 x 9 area and a shop price of 5000. Save it as `stones.yml` after backing up your file.

Keep `limits.enabled` and `limits.per-type.use-stones-max-protections` enabled. Test with a regular account because administrators bypass limits by default. For a total cap across multiple tiers, use `limits.global.max-protections`.

If existing protections reference a removed ID, restore its original entry and material before breaking those stones. To retire a tier from the shop while preserving returns, keep its entry and set `economy.shop-enabled` to `false`.
