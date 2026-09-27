# Compatibility

## Supported environment

| Target | Status | Java |
|---|---|---|
| Minecraft 1.21.x | Supported | 21 |
| Minecraft 26.1-26.3 | Supported API target | 25 |
| Spigot 1.21.x | Supported; default compile target is API 1.21.1 | 21 |
| Spigot 26.x | Compiled successfully against API 26.3 | 25 |
| Paper 1.21.x | Supported and recommended | 21 |
| Paper 26.x | Supported API target when a stable build exists | 25 |
| Purpur/Pufferfish | Supported when the fork, WorldEdit and WorldGuard support the selected game version | Matches server |
| Folia | Not currently supported | — |

WorldEdit and WorldGuard are required. Vault and PlaceholderAPI are optional.

LederProtections uses public Bukkit/Spigot APIs and does not import Paper-only,
Adventure, CraftBukkit or NMS classes. The `api-version` remains `1.21` so the
same Java 21 jar can retain the 1.21.x baseline and run on newer API-compatible
servers. Minecraft 26.x itself, plus the current WorldEdit and WorldGuard
builds for that platform, requires Java 25.

The source compatibility matrix has been compiled with:

- Spigot API `1.21.1-R0.1-SNAPSHOT`, WorldGuard `7.0.14`, WorldEdit `7.3.14`, Java 21;
- Spigot API `26.3-R0.1-SNAPSHOT`, WorldGuard `7.0.19`, WorldEdit `7.4.5`, Java 25.

The latest-platform compilation can be reproduced with:

```text
gradlew clean compileJava -PtargetJavaVersion=25 \
  -PspigotApiVersion=26.3-R0.1-SNAPSHOT \
  -PworldGuardVersion=7.0.19 \
  -PworldEditVersion=7.4.5
```

Compile verification is not a replacement for a staging-server smoke test.
Use matching WorldEdit and WorldGuard builds for the selected Minecraft version.

## Optional integrations

`/lep hooks` reports detected and enabled optional plugins. Detection does not
mean every feature is automatically integrated: Vault and PlaceholderAPI have
active integrations, while other detected plugins may currently provide only
compatibility status or a foundation for future work.

## Third-party protection-aware actions

LederProtections cannot safely intercept every action performed entirely inside
another plugin. For example, a sell-wand plugin may read and empty a chest
without firing a normal inventory-open event.

The other plugin should load [[Public API]] and call `canOpenContainer` before
reading, selling or removing items. It can similarly use `canBreakBlock`,
`canPlaceBlock` and `canInteractWithBlock`. Invalid/unloaded inputs fail closed.

If an integration does not call the API, cooperation from that plugin's author
is required; there is no reliable global listener that can infer every custom
plugin action after the fact.

## Production checks

After an update, run `/lep version`, `/lep hooks` and `/lep check`, then test
stone creation/removal, GUIs, rules, public visits, holograms and each optional
integration used by the server.
