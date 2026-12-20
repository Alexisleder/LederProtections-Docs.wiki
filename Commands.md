# Commands

## Startup recovery in 1.6.3 (preview)

If startup enters maintenance because protection data cannot be read, restore a valid `protections.yml` and run `lep recover` in the **server console**. Players cannot run this command. Wait for confirmation that logins are enabled. If initialization fails, follow the console instructions and restart after repair.

For a failed synchronization while the server is already running, fix the data and retry `/lep sync`. See [backup and downgrade instructions](Release-1.6.3).

## Member invitations and blocking (1.6.2)

- Use Invite member or Block player in the corresponding management panel. Select an online player or search by exact name, then confirm. Blocking removes existing roles.
- `/lep member add [id] <player>` now sends an invitation instead of granting access immediately. Both players must remain online. Invitations expire after two minutes and are cleared on disconnect or restart.
- Java players can accept or decline in chat. Bedrock players can use a native prompt when available or the commands shown in chat. Only the intended recipient can use a request, once.
- Membership limits, permissions, ownership and block status are checked again before access is granted. Unblock a player before adding them as a member or co-owner.
- Duplicate invitations are blocked. Senders must wait three seconds between requests. Each player can have up to ten outgoing and five incoming invitations at once.

Use the buttons in chat or `/lep member accept <token>` and `/lep member decline <token>`. Use the token from your own invitation. In 1.6.1, adding a member granted access immediately.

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
