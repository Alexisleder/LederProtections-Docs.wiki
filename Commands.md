# Commands

Administrators can run `/lep debug access <player> [id]` with `lederprotections.admin`. · [Bedrock menus and protection access](https://github.com/Alexisleder/LederProtections-Docs/wiki/Release-1.6.0)

The root command aliases are `/lederprotections`, `/lep`, `/protection`,
`/protections`, `/protecciones` and `/p`.

## Players

| Command | Purpose |
|---|---|
| `/p` | Personal protection menu. |
| `/p list` | Protection list. |
| `/p shop` | Stone shop. |
| `/p border` | Border preview. |
| `/p rename [id] <name>` | Rename an allowed protection. |
| `/p transfer [id] <player>` | Transfer ownership. |
| `/p home <name or ID>` | Teleport to an owned, co-owned or member protection. |
| `/p sethome` | Set the teleport point. |
| `/p member ...` | Manage members. |
| `/p coowner ...` | Manage co-owners. |
| `/p block ...` | Manage blocked players. |
| `/pwarps` | Public protection directory. |

Most management actions are also available through the GUI.

## Administration and diagnostics

| Command | Purpose |
|---|---|
| `/lep admin` | Browse all protections. |
| `/lep give <player> <type> <amount>` | Give stones. |
| `/lep info` or `/lep status` | Runtime information. |
| `/lep version` | Version/update status. |
| `/lep hooks` | Optional integration status. |
| `/lep check` | Diagnose data and regions. |
| `/lep sync` | Reload persisted protection state. |
| `/lep repair ...` | Targeted index, region/member or stone repairs. |
| `/lep reload` | Reload configuration and integrations. |

## Migration and transfer

| Command | Purpose |
|---|---|
| `/lep migrate protectionstones scan` | Scan compatible regions. |
| `/lep migrate protectionstones import --dry-run` | Validate without changing data. |
| `/lep migrate protectionstones import` | Import compatible regions. |
| `/lep migrate protectionstones suggest-stones` | Generate missing-tier suggestions. |
| `/lep export protections` | Write a native YAML export. |
| `/lep import protections <file> --dry-run` | Validate a native export. |
| `/lep import protections <file>` | Import validated records. |

Use a backup and dry-run before every import. See [[Migration Tools]].

Names with spaces are accepted: `/p home Casa del lago`. Matching ignores colors and case. Duplicate names require an ID; tab completion only lists accessible protections. See [[Teleportation]].
