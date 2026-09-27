# Public Directory

The `/warps` command (`/pwarps`, `/protectionwarps`) opens an opt-in directory
of public protections. Players need `lederprotections.warps`.

Publishing never grants build, container, member or management permissions. It
only controls listing and safe visiting.

## Visibility

| State | Listed | Visit allowed |
|---|---:|---:|
| `PRIVATE` | No | No |
| `PUBLIC_CLOSED` | Yes | No |
| `PUBLIC_OPEN` | Yes | Yes |

Owners configure title, description, category, icon, welcome message, visit
point and hologram state from their protection GUI. Existing protections are
private by default.

## Safety

Public visits reuse LederProtections safe-location checks. Warmup can cancel on
movement, damage, world change, game-mode change or another teleport. The
directory supports cooldowns, cross-world control and bounded destination
searches; it never creates a safe platform by modifying blocks.

## Administration

Administrators can feature or hide entries. Search, categories, favorites, visit
counters, page size, icons and player publication limits are configurable under
`public-protections` in `config.yml`.
