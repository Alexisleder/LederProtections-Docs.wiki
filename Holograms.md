# Holograms

LederProtections uses Bukkit `TextDisplay` entities. It does not require a
hologram plugin or NMS. Displays are tagged with persistent data, are not saved
as permanent world entities, and synchronize only with loaded chunks—there is no
per-tick world scan.

## Global switch

```yml
holograms:
  enabled: false
```

Run `/lep reload` after changing the setting. Disabling it removes loaded
LederProtections displays and prevents new ones from spawning.

`default-enabled` controls protections whose individual setting remains
`DEFAULT`. An owner/admin can choose `ENABLED`, `DISABLED` or `DEFAULT` from the
protection's public settings.

## Display settings

| Setting | Meaning |
|---|---|
| `height` | Vertical offset above the protection stone. |
| `view-distance` | Approximate view distance in blocks. |
| `line-width` | Text wrapping width used by `TextDisplay`. |
| `lines` | Ordered text lines; colors use `&` codes. |

The 1.4.1 defaults are a subtle three-line display with the protection name,
owner, stone coordinates and world. The default `TextDisplay`
background panel is disabled; text shadow remains enabled. This leaves the text
readable without a large translucent rectangle behind it.

```yml
holograms:
  lines:
    - "&b{title}"
    - "&7Owner: &f{user}"
    - "&8{x}, {y}, {z} &7• &8{world}"
```

The loader accepts at most 12 lines and 256 characters per line.

## Variables

`holograms.lines` uses native `{...}` variables:

| Variable | Value |
|---|---|
| `{title}`, `{name}` | Protection display name. |
| `{user}`, `{owner}` | Protection owner name. |
| `{id}` | Persistent protection ID. |
| `{type}`, `{type_id}` | Protection-stone type ID. |
| `{world}` | Name of the world containing the stone. |
| `{x}`, `{y}`, `{z}` | Protection-stone coordinates. |
| `{stone_x}`, `{stone_y}`, `{stone_z}` | Aliases for the stone coordinates. |
| `{size_x}`, `{size_y}`, `{size_z}` | Inclusive dimensions. |
| `{description}` | Public profile description. |
| `{visibility}` | Localized visibility label. |
| `{category}` | Public-directory category name. |
| `{visits}` | Public-directory visit count. |

These are not PlaceholderAPI `%...%` identifiers. See [[PlaceholderAPI]] for
placeholders used by other plugins.

### Colors and PlaceholderAPI

Legacy Bukkit codes are supported: `&0`-`&9`, `&a`-`&f`, `&k`-`&o` and `&r`.
For example, `"&bCasa"` shows “Casa” in aqua. Formatting such as `&l` (bold)
and `&o` (italic) is also supported.

When PlaceholderAPI is installed and enabled in LederProtections' compatibility
settings, hologram lines can also contain tokens such as `%player_name%`,
`%vault_prefix%` or `%lederprotections_version%`. Because a `TextDisplay` is
shared by all viewers, these are evaluated once using the protection owner's
context—not separately for each viewer. Player-only placeholders may not
resolve while the owner is offline. Tokens from unavailable expansions may
remain unchanged.

## Troubleshooting

- Confirm `holograms.enabled` is `true`.
- Check the protection's individual hologram state.
- Confirm the stone block still exists and its chunk is loaded.
- Run `/lep reload`, then `/lep check`.
- Check configuration-validation warnings in console.
