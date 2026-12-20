# Configuration files

**Stable release 1.6.2** | [Download 1.6.2 on Modrinth](https://modrinth.com/plugin/lederprotections/version/ZfVzsYP9)

**1.6.3 preview / Vista previa** | [Release notes](https://github.com/Alexisleder/LederProtections-Docs/wiki/Release-1.6.3) | [Configuration files / Configuraciones](https://github.com/Alexisleder/LederProtections-Docs/tree/main/resources/v1.6.3)

## Updating to 1.6.2

[Download the versioned files](https://github.com/Alexisleder/LederProtections-Docs/tree/main/resources/v1.6.2) or [review the changes](Release-1.6.2). Back up the plugin folder, stop the server, replace the JAR and restart. Keep your existing files.

Startup fills missing settings in `config.yml`, both menu files and the bundled English and Spanish language files. It adds four fields to existing stone types without restoring deleted IDs. Backups of changed files are in `backups/config-updates/`. Custom menu slots are preserved. Use `/lep reload` to validate later edits.

## Single-stone setup in 1.6.2

Keep one entry under `stones`, set its `max-protections` to `1` and disable upgrades. The [tested example](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.2/examples/stones-single.yml) uses coal ore, a 9 x 9 area and a shop price of 5000. Save it as `stones.yml` after backing up your file.

Keep `limits.enabled` and `limits.per-type.use-stones-max-protections` enabled. Test with a regular account because administrators bypass limits by default. For a total cap across multiple tiers, use `limits.global.max-protections`.

If existing protections reference a removed ID, restore its original entry and material before breaking those stones. To retire a tier from the shop while preserving returns, keep its entry and set `economy.shop-enabled` to `false`.

## Published 1.6.2 defaults

These are exact defaults from the built LederProtections 1.6.2 JAR, not a running
server's private data. No protections, player UUID lists, tokens or server credentials
are included. Versioned copies remain under `resources/v1.6.2/`; `resources/` tracks
the documented current version.

| File | Links |
|---|---|
| `config.yml` | [View](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.2/config.yml) · [Raw/download](https://raw.githubusercontent.com/Alexisleder/LederProtections-Docs/main/resources/v1.6.2/config.yml) |
| `menus.yml` | [View](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.2/menus.yml) · [Raw/download](https://raw.githubusercontent.com/Alexisleder/LederProtections-Docs/main/resources/v1.6.2/menus.yml) |
| `bedrock-menus.yml` | [View](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.2/bedrock-menus.yml) · [Raw/download](https://raw.githubusercontent.com/Alexisleder/LederProtections-Docs/main/resources/v1.6.2/bedrock-menus.yml) |
| `stones.yml` | [View](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.2/stones.yml) · [Raw/download](https://raw.githubusercontent.com/Alexisleder/LederProtections-Docs/main/resources/v1.6.2/stones.yml) |
| `lang/es.yml` | [View](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.2/lang/es.yml) · [Raw/download](https://raw.githubusercontent.com/Alexisleder/LederProtections-Docs/main/resources/v1.6.2/lang/es.yml) |
| `lang/en.yml` | [View](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.2/lang/en.yml) · [Raw/download](https://raw.githubusercontent.com/Alexisleder/LederProtections-Docs/main/resources/v1.6.2/lang/en.yml) |
| `plugin.yml` | [View](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.2/plugin.yml) · [Raw/download](https://raw.githubusercontent.com/Alexisleder/LederProtections-Docs/main/resources/v1.6.2/plugin.yml) |

`plugin.yml` is metadata/permissions reference only; do not install it as a separate
configuration file. Place config, menus and stones under `plugins/LederProtections/`,
and language files under its `lang/` directory. Back up existing files before editing.
Restart after updating the JAR. Use `/lep reload` for supported configuration edits;
invalid menus retain their last valid configuration.

## Menu examples

- [Vanilla materials](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.2/examples/menus-vanilla.yml)
- [Optional Minecraft head](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.2/examples/menus-heads.yml)
- [External pack model](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.2/examples/menus-external-pack.yml)

Examples are alternatives and inherit omitted defaults. The external model key is
illustrative: create it in your own pack and configure its actual UUID before use.
No LP pack, assets or automatic download is included. See [[GUI Themes]] and
[[External Resource Packs]].

## Español

Descarga el archivo desde **Raw/download** y conserva su nombre. Haz respaldo antes
de editar: no sustituyas tus archivos personalizados sin revisar las diferencias.
`gui-style` ahora está en `menus.yml`; la migración respalda los archivos y respeta
los valores ya definidos allí. Los datos de jugadores/protecciones no son plantillas
ni deben copiarse desde otra instalación. `plugin.yml` solo sirve como referencia.

Los ejemplos de menús son opciones separadas. El de pack externo necesita recursos
creados por tu servidor; el plugin no incluye texturas propias. Tras cambiar el JAR,
reinicia; para cambios de configuración compatibles usa `/lep reload`.
