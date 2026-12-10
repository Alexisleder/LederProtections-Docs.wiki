# Configuration files — 1.6.0

These are exact defaults from the built LederProtections 1.6.0 JAR, not a running
server's private data. No protections, player UUID lists, tokens or server credentials
are included. Versioned copies remain under `resources/v1.6.0/`; `resources/` tracks
the documented current version.

| File | Links |
|---|---|
| `config.yml` | [View](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.0/config.yml) · [Raw/download](https://raw.githubusercontent.com/Alexisleder/LederProtections-Docs/main/resources/v1.6.0/config.yml) |
| `menus.yml` | [View](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.0/menus.yml) · [Raw/download](https://raw.githubusercontent.com/Alexisleder/LederProtections-Docs/main/resources/v1.6.0/menus.yml) |
| `bedrock-menus.yml` | [View](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.0/bedrock-menus.yml) · [Raw/download](https://raw.githubusercontent.com/Alexisleder/LederProtections-Docs/main/resources/v1.6.0/bedrock-menus.yml) |
| `stones.yml` | [View](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.0/stones.yml) · [Raw/download](https://raw.githubusercontent.com/Alexisleder/LederProtections-Docs/main/resources/v1.6.0/stones.yml) |
| `lang/es.yml` | [View](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.0/lang/es.yml) · [Raw/download](https://raw.githubusercontent.com/Alexisleder/LederProtections-Docs/main/resources/v1.6.0/lang/es.yml) |
| `lang/en.yml` | [View](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.0/lang/en.yml) · [Raw/download](https://raw.githubusercontent.com/Alexisleder/LederProtections-Docs/main/resources/v1.6.0/lang/en.yml) |
| `plugin.yml` | [View](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.0/plugin.yml) · [Raw/download](https://raw.githubusercontent.com/Alexisleder/LederProtections-Docs/main/resources/v1.6.0/plugin.yml) |

`plugin.yml` is metadata/permissions reference only; do not install it as a separate
configuration file. Place config, menus and stones under `plugins/LederProtections/`,
and language files under its `lang/` directory. Back up existing files before editing.
Restart after updating the JAR. Use `/lep reload` for supported configuration edits;
invalid menus retain their last valid configuration.

## Menu examples

- [Vanilla materials](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.0/examples/menus-vanilla.yml)
- [Optional Minecraft head](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.0/examples/menus-heads.yml)
- [External pack model](https://github.com/Alexisleder/LederProtections-Docs/blob/main/resources/v1.6.0/examples/menus-external-pack.yml)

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
