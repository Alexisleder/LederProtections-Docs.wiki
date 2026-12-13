# Permissions

## Protection limits in 1.6.2

Transfers check the recipient's global and per-type limits. Offline recipients use base limits. Ask a player with rank bonuses to connect before transferring. Dotted permission overrides are supported. Test with a non-admin account because `limits.admin-bypass` defaults to true. [Shop limits](Shop-and-Economy)

The access diagnostic requires `lederprotections.admin`. Read-only access does not grant permission to edit rules. · [Bedrock menus and protection access](https://github.com/Alexisleder/LederProtections-Docs/wiki/Release-1.6.0)

| Permission | Default | Purpose |
|---|---:|---|
| `lederprotections.use` | true | Basic player features. |
| `lederprotections.warps` | true | Open and visit the public directory. |
| `lederprotections.shop` | true | Use the stone shop. |
| `lederprotections.border` | true | Show protection borders. |
| `lederprotections.sethome` | true | Set allowed teleport homes. |
| `lederprotections.upgrade` | true | Upgrade owned protections. |
| `lederprotections.info` | op | Runtime and compatibility information. |
| `lederprotections.update` | op | Update notifications. |
| `lederprotections.admin` | op | Main administrator permission and child permissions. |
| `lederprotections.admin.protections` | op | Global admin browser. |
| `lederprotections.admin.migrate` | op | ProtectionStones migration. |
| `lederprotections.admin.export` | op | Native export. |
| `lederprotections.admin.import` | op | Native import. |
| `lederprotections.bypass.rules` | op | Bypass the internal rule engine. |

Stone permissions follow the configured type ID, for example
`lederprotections.stone.4`. Default bundled permissions are provided for types
`4`, `8`, `16`, `32` and `64`.

## Limits

Global limits can use `lederprotections.limit.<number>` or
`lederprotections.limit.unlimited`. Per-type limits can use patterns such as
`lederprotections.limit.x8.3` or `lederprotections.limit.type.8.3`, depending on
the configured limit rules.

## Security

Grant admin, import, migration and bypass permissions only to trusted staff.
`lederprotections.bypass.rules` is a technical bypass; it does not make a player
an owner/member in [[Public API]] role queries.
