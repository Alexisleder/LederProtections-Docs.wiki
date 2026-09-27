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
    - "&6&lPROTECTION"
    - "&fOwner: &e{owner}"
    - "&fID: &7{id}"
```

- `enabled` is the global switch.
- `default-enabled` applies only when a protection's individual state is
  `DEFAULT`.
- At most 12 lines are loaded, with at most 256 characters per line.
- Height, view distance and line width are validated to safe ranges.

See [[Holograms]] for variables and behavior.

## Recommended workflow

1. Stop or stage the server.
2. Back up `plugins/LederProtections/` and the world.
3. Edit YAML with spaces, never tabs.
4. Start the server or run `/lep reload`.
5. Review validation warnings and run `/lep check`.
6. Test creation, access rules, teleport and any enabled integrations.
