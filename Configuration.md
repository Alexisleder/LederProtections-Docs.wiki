# Configuration

LederProtections creates its files under `plugins/LederProtections/`.

| File | Purpose |
|---|---|
| `config.yml` | Main features, rules, integrations, limits and safety settings. |
| `stones.yml` | Stone types, radii, materials, prices, permissions and upgrades. |
| `lang/es.yml` | Spanish messages. |
| `lang/en.yml` | English messages and fallback. |
| `protections.yml` | Managed protection data; do not edit while the server is running. |
| `public-protections.yml` | Public profiles, favorites and visit metadata. |

Missing bundled keys are merged safely on startup and `/lep reload`; existing
custom values are preserved and backups/default snapshots are maintained. Keep
your own server backup before every update.

## Reloading

```text
/lep reload
```

Reload refreshes configuration, language, stones, rules, public-directory
settings, holograms and optional compatibility hooks. Use a full restart after
installing/removing dependencies or for major production changes.

## PlaceholderAPI

```yml
compatibility:
  hooks:
    placeholderapi:
      enabled: true
      register-expansion: true
      cache-duration-ms: 1000
      async-timeout-ms: 100
```

The expansion is internal and persistent; no eCloud download is required.
`cache-duration-ms` accepts `0..5000`, and `async-timeout-ms` accepts `10..1000`.
See [[PlaceholderAPI]].

## Public directory

```yml
public-protections:
  enabled: true
  default-visibility: "private"
  default-category: "other"
  allow-coowner-editing: false
```

New/existing protections remain private until their owner publishes them. The
same section controls text limits, allowed icons, categories, search, favorites,
visit counters, teleport warmup/cooldown and welcome-message cooldowns. See
[[Public Directory]].

## Holograms

```yml
holograms:
  enabled: true
  default-enabled: true
  height: 1.8
  view-distance: 32
  line-width: 240
  lines:
    - "&bBienvenido a {title}"
    - "&7Dueño: &f{owner}"
    - "&8{x}, {y}, {z} &7• &8{world}"
    - "&7{description}"
    - "&7Bienvenid@ {user}"
```

- `enabled` is the global switch.
- `default-enabled` applies only when a protection's individual state is
  `DEFAULT`.
- At most 12 lines are loaded, with at most 256 characters per line.
- Height, view distance and line width are validated to safe ranges.

See [[Holograms]] for variables and behavior.

The default background panel is disabled while text shadow remains enabled.
Existing custom `holograms.lines` values are preserved by the safe config
updater.

The bundled `config.yml` documents the full native variable list above
`holograms.lines`. It includes `{title}`/`{name}`, `{owner}` (protection owner),
`{user}` (player viewing the hologram), `{id}`,
`{type}`/`{type_id}`, `{world}`, `{x}`/`{y}`/`{z}`, `{stone_x}`/`{stone_y}`/
`{stone_z}`, `{size_x}`/`{size_y}`/`{size_z}`, `{description}`, `{visibility}`,
`{category}` and `{visits}`. Hologram lines support legacy color/format codes,
for example `&bCasa`.

With PlaceholderAPI enabled, `%expansion_placeholder%` tokens are expanded
using the protection owner's context. Native `{user}` is rendered per viewer;
only nearby viewers receive a private text display, updated on movement/join
events rather than a repeating scan. See [[Holograms]].

If a pre-existing custom line used `{user}` for the owner, replace it with
`{owner}`. Custom `holograms.lines` are preserved and are not rewritten.

## Category head textures

Set `public-protections.categories.<id>.head-texture` to a 64-character
`textures.minecraft.net` hash. Invalid/blank values use the category's
configured `material`. This does not require an external plugin or runtime
catalogue request; see [[Public Directory]].

## Metrics

LederProtections embeds bStats (plugin ID `34348`) for aggregate technical
statistics. No custom player or protection metrics are added. To opt out, set
`enabled: false` in the shared `plugins/bStats/config.yml`; this disables bStats
for all plugins on that server.

## Recommended workflow

1. Stop or stage the server.
2. Back up `plugins/LederProtections/` and the world.
3. Edit YAML with spaces, never tabs.
4. Start the server or run `/lep reload`.
5. Review validation warnings and run `/lep check`.
6. Test creation, access rules, teleport and any enabled integrations.
