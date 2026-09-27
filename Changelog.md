# Changelog

## LederProtections 1.4.1

GUI, hologram and metrics refinement release.

### Visual improvements

- Replaced repeated icons in the main protection menu with clearer, distinct
  materials.
- Added configurable custom Minecraft skin heads for each public directory
  category. Built-in category textures are provided; a material icon remains
  the fallback.
- Removed the default rectangular background behind protection holograms while
  retaining text shadow for readability.
- Changed the default hologram to welcome the viewer and show the protection's
  name, owner (`{owner}`), description, world and stone coordinates; the generic
  heading and click prompt are removed. Custom `holograms.lines` remain supported.
- `{user}` now identifies the player viewing the hologram; `{owner}` identifies
  the protection owner. Holograms containing `{user}` use private per-viewer
  displays, created only nearby and cleaned up on exit/quit without tick scans.
- Documented all native hologram variables in `config.yml`, legacy `&`
  color/format codes, and optional PlaceholderAPI tokens (still evaluated in
  the protection owner's context for compatibility).
- Upgrade note: change `{user}` to `{owner}` in any existing custom line that
  used it for the protection owner. Custom lines are preserved automatically.

### Metrics

- Integrated bStats plugin ID `34348` for aggregated server and compatibility
  charts. LederProtections does not add custom player or protection metrics.
- Relocated bStats classes inside the plugin JAR to prevent dependency
  conflicts. Server owners can opt out globally through
  `plugins/bStats/config.yml`.

### Compatibility

- Continues to compile against the supported Spigot API matrix and uses Bukkit
  player-profile and `TextDisplay` APIs.
- No additional server plugin is required for metrics or category heads.

## LederProtections 1.4.0

Public protection profiles, a player-facing warp directory, Bukkit-native holograms, environmental policies, broader PlaceholderAPI coverage, and a standalone public API.

### Highlights

- Opt-in public profiles and the `/warps` directory.
- Search, categories, sorting, favorites, visit counters, featured entries, and pagination.
- Safe public visits with warmup, cooldown, movement/damage cancellation, cross-world control, and destination validation.
- Bukkit `TextDisplay` holograms with global, default, and per-protection state.
- Environmental policies for hostile spawning, TNT, creepers, other explosions, and fire.
- Expanded PlaceholderAPI coverage for plugin, player, type, current protection, public profile, and hologram data.
- Standalone `LederAPI` project and `com.alexisleder:lederprotections-api:1.0.0` artifact.

### Quality of life

- Existing protections remain private after upgrading and must be published explicitly.
- Public destinations can be found without granting visitors build, container, member, or management access.
- Public icon selector titles no longer show raw material identifiers.
- `/lep reload` refreshes optional hooks, the directory, holograms, and the PlaceholderAPI expansion.
- Missing configuration and language keys are merged without replacing customized values.

### Personalization

- Configure directory categories, allowed icons, public visit rules, teleport safety, and featured entries.
- Customize profile titles, descriptions, welcome messages, visibility, visit points, and hologram state.
- Configure hologram lines, height, view distance, line width, colors, and global/default behavior.
- Choose global environmental defaults and override them per protection with `DEFAULT`, `ALLOW`, or `DENY`.

### Public API and PlaceholderAPI

- Added public checks for opening containers, breaking blocks, placing blocks, and supported block interactions.
- API checks fail closed for invalid or unavailable locations and do not force chunk loads.
- The API remains available through Bukkit's `ServicesManager`; addons do not access private plugin classes.
- Placeholder work is cached, deduplicated, bounded, and transferred safely to the primary thread when needed.
- Unknown placeholders follow PlaceholderAPI behavior and return `null`.

See [Public API](Public-API) and [PlaceholderAPI](PlaceholderAPI) for integration details.

### Security and performance

- Native YAML imports are limited to 16 MiB and 50,000 protections, with validation for text, identifiers, roles, bounds, stone locations, and world height.
- Update-check responses are capped at 1 MiB.
- Placeholder caches, pending async requests, and addon tab-completion results are bounded.
- Audit appends are serialized to prevent concurrent write corruption.
- Holograms avoid per-tick world scans and use targeted loaded-chunk cleanup.
- Repository mutations are coalesced so API events observe coherent data and spatial-index state.

### Fixed

- Fixed `directory.favorite.yes` and `directory.favorite.no` being interpreted as YAML boolean keys on upgrades.
- Removed visible raw identifiers such as `GRASS_BLOCK`, `SPAWNER`, and `WHEAT` from the icon selector.
- Changed the default Spanish hologram heading to `PROTECCIÓN` and the English fallback to `PROTECTION`.

### Compatibility

- The default release compiles against Spigot API 1.21.1 and Java 21.
- The same sources compile against Spigot API 26.3, WorldGuard 7.0.19, WorldEdit 7.4.5, and Java 25.
- Does not require Paper-only, Adventure, CraftBukkit, or NMS classes at runtime.
- Holograms use the Bukkit/Spigot `TextDisplay` API.
- Spigot, Paper, Purpur, and Pufferfish 1.21.x and compatible 26.x builds are supported targets.
- Java 21 is used for 1.21.x; Java 25 is required for Minecraft 26.1+.
- Matching WorldGuard and WorldEdit builds are required.
- Paper is recommended when a stable build exists; Folia is not supported yet.

See [Compatibility](Compatibility) for the complete platform matrix and [Holograms](Holograms) for configuration.

### Upgrade notes

1. Stop the server and create a backup.
2. Replace the old jar without deleting existing configuration or language files.
3. Start the server, confirm `/lep version`, and run `/lep check`.
4. Test one public protection, one hologram, and each environmental policy used by the server.
5. Confirm visitors receive no additional build, container, or management access.

No manual protection-data migration is required. Customized values and customized `holograms.lines` are preserved.

### Future improvement areas

These are roadmap candidates and are not part of the 1.4.0 promise:

- Runtime regression tests on real Spigot, Paper, Purpur, and Pufferfish servers.
- Full Folia scheduler and region-thread support.
- Public Maven hosting, automated API releases, signed artifacts, and compatibility checks.
- Deeper behavior for optional hooks that currently provide detection or limited integration.
- Configurable placeholder boolean/empty output formats.
- More profiling, timings, and integration tests for very large protection networks.

## Older releases

- `1.3.0`: versioned public API, snapshots, lifecycle events, safe-location API, and `/p` command extensions.
- `1.2.1`: container, automation, and protection-boundary hardening.
- `1.2.0`: entity rules and safe configuration updates.
- `1.1.0`: migration and native export/import tools.
- `1.0.0`: first stable release.
