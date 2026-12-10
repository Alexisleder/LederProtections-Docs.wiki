# Dependencies

## Geyser and Floodgate

Native forms are enabled by default in `bedrock-menus.yml`. Make the Geyser or Floodgate API available on the backend running LederProtections. A proxy-only installation may leave the backend unable to detect Bedrock players. Detection uses the API, never a name prefix.

Java players keep inventory menus. Bedrock players can also use inventory fallback. Permissions are checked on the server using the connected identity. No extra forms plugin or Bedrock resource pack is required.

[Bedrock menus and protection access](https://github.com/Alexisleder/LederProtections-Docs/wiki/Release-1.6.0)

## Runtime platform

| Minecraft | Java | Notes |
|---|---|---|
| 1.21.x | Java 21 | Baseline supported generation. |
| 26.1-26.3 | Java 25 | Required by the server and current WorldEdit/WorldGuard builds. |

The LederProtections release jar uses Java 21 bytecode, so the same jar can run on Java 21 and newer runtimes. The server and its dependencies determine the minimum Java version.

## Required plugins

### WorldEdit

WorldEdit provides the region and world-operation types used by WorldGuard. Install the Bukkit build that explicitly supports the selected Minecraft version.

### WorldGuard

WorldGuard is LederProtections' protection-region backend. It must load successfully before LederProtections.

For the current compatibility matrix, the source compiles with:

- WorldEdit `7.3.14` and WorldGuard `7.0.14` on the Java 21 / Spigot API 1.21.1 baseline;
- WorldEdit `7.4.5` and WorldGuard `7.0.19` on Java 25 / Spigot API 26.3.

These are compile-verification points, not a requirement to use an old dependency on every 1.21.x patch. Prefer the newest stable dependency build that supports the exact server version.

## Optional plugins

| Plugin | Purpose |
|---|---|
| Vault | Economy bridge for purchases, upgrades, and teleport costs. |
| Economy provider | Supplies the actual currency implementation used through Vault. |
| PlaceholderAPI | Exposes `%lederprotections_*%` placeholders to other plugins. |
| LuckPerms | Permission management; LederProtections still uses Bukkit permissions. |
| CoreProtect, dynmap, BlueMap, ItemsAdder, Oraxen, MythicMobs, Citizens | Detected optional hooks; some currently provide compatibility status or a foundation for deeper integrations. |

Detection by `/lep hooks` does not mean every optional plugin has an active behavioral integration.

The bStats metrics library is bundled in LederProtections; it is not a separate
server plugin dependency. Metrics can be disabled globally in
`plugins/bStats/config.yml` with
`enabled: false`. LederProtections adds no custom player or protection data.

## Troubleshooting

If LederProtections does not load:

1. Check the Java and Minecraft version pair.
2. Confirm WorldEdit loads without errors.
3. Confirm WorldGuard loads without errors.
4. Confirm all three jars target the same Minecraft generation.
5. Run `/lep hooks` and `/lep info` after the server starts.
6. Include the complete startup log when reporting a problem.

## Next pages

- [[Installation]]
- [[Compatibility]]
- [[Configuration]]
- [[PlaceholderAPI]]
- [[Public API]]
