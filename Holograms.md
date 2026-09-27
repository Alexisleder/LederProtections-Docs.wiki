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

The loader accepts at most 12 lines and 256 characters per line.

## Variables

`holograms.lines` uses native `{...}` variables:

| Variable | Value |
|---|---|
| `{title}` | Protection display name. |
| `{owner}` | Owner name. |
| `{id}` | Persistent protection ID. |
| `{size_x}`, `{size_y}`, `{size_z}` | Inclusive dimensions. |
| `{description}` | Public profile description. |
| `{visibility}` | Localized visibility label. |

These are not PlaceholderAPI `%...%` identifiers. See [[PlaceholderAPI]] for
placeholders used by other plugins.

## Troubleshooting

- Confirm `holograms.enabled` is `true`.
- Check the protection's individual hologram state.
- Confirm the stone block still exists and its chunk is loaded.
- Run `/lep reload`, then `/lep check`.
- Check configuration-validation warnings in console.
