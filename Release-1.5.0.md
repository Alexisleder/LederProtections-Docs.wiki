# 1.5.0 — Customizable Menus & Protection Insights

Release prepared on 2026-11-07. Changes since 1.4.1.

## English

### Menus and customization

- Customize all 22 menus through `menus.yml`: rows, positions, titles, backgrounds,
  decorations, names, lore, icons and supported list capacities.
- Simplified the protection menu and moved public settings into their own submenu.
- Protection information and private/admin lists display the actual protection stone.
- Grouped role rules in a paginated list with separate action icons and allow/block
  controls. Removed the Source line from the state indicators. Reset still removes overrides.
- Added configurable borders/filler, optional heads, clearer confirmations, empty-list
  guidance, remembered list pages/directory filters and wrapped lore.
- Added optional Head Database integration and validated direct/hash/Base64 Minecraft
  textures with fallback materials. Public icons support administrator-curated heads.
- Invalid menu reloads preserve the last valid theme. Successful reloads invalidate old
  sessions. Reskinning or moving a control does not change its permissions or action.

### Homes and entry/exit notices

- Added `/p home <name or ID>` for owned, co-owned and member protections. Names may
  contain spaces and colors; matching ignores colors/case. Duplicate names require an ID.
- Tab completion only exposes accessible protections. The command reuses teleport
  warmup, cooldown, economy and safe destinations; access is rechecked before teleporting.
- `/p sethome` continues to set a protection's destination.
- Entry/exit action bars now use movement/teleport destinations and no longer suppress
  rapid transitions with a 750 ms cooldown. Added respawn transition handling.
- Per-player notification preferences and translated messages remain available.

### External packs and compatibility

- Vanilla menus work without extra resources. No LP resource pack, download prompt,
  localhost HTTP server or artwork is bundled.
- Server-owned packs can supply CustomModelData, item models and font-based titles.
  Optional exact-UUID status tracking selects fallback presentation until the configured
  external pack loads. LP does not send, merge or remove packs.
- Added optional Geyser/Floodgate detection and readable Bedrock menu fallbacks.
  Actual crossplay testing remains pending; this is not a native Bedrock add-on.
- Item-model support is capability-checked; older APIs retain vanilla/CMD alternatives.

### Inspection, safety and performance

- Added interactive `/lep inspect` tabs for WorldGuard, environment policies and role
  rules, including paginated chat controls. Owners/admins can edit; co-owners follow
  their edit-flags setting. Read-only inspection permission grants no write access.
- Clicks recheck authorization and reject stale expected values. WorldGuard flags are
  a read-only reference; LP's internal rules remain separate from `/rg info`.
- `/lep check` reports WorldGuard region drift and measured GUI render timings.
- Menu sessions retain original targets/actions and reject stale contexts. Confirmation
  sessions prevent repeat execution. Expanded unsafe click/drag regression coverage.
- Added bounded LRU icon caching, pre-sorted layouts and coalesced inventory refreshes.
  These reduce avoidable work; no server-load benchmark improvement is claimed.

### Configuration and upgrade

- Moved `gui-style` from config.yml to menus.yml with backups. Existing menu values win.
- Removed the global actionbar section, detection-only hook switches, retired pack
  delivery settings and empty legacy flag profiles. Nonempty legacy profiles remain.
- Retired pack modes are disabled; recognizable old artwork references receive runtime
  fallbacks without overwriting customized menu layouts.
- Kept functional external-pack settings and marked PlaceholderAPI timings advanced.
- Included minimal vanilla/head/external-model examples and updated local guides.

Back up the server, replace the JAR and restart. Review generated backup files and run
`/lep version` and `/lep check`. WorldGuard and WorldEdit remain required; Vault,
PlaceholderAPI and Head Database are optional. LederAPI remains 1.0.0.

The release JAR targets Java 21 and api-version 1.21. Final sources compile against
Spigot APIs 1.21.1, 26.2 and 26.3. Use Java 25 for 26.x servers and matching WG/WE
builds. Compilation does not certify every patch, fork or integration. Folia and
future snapshots are not supported claims. See [compatibility](https://github.com/Alexisleder/LederProtections-Docs/wiki/Compatibility).

## Español

### Menús y personalización

- Los 22 menús se personalizan mediante `menus.yml`: filas, posiciones, títulos,
  fondos, decoraciones, textos, iconos y capacidad de las listas compatibles.
- Menú principal simplificado y opciones públicas en un submenú. La información y
  las listas privadas/administrativas muestran el bloque real de la protección.
- Reglas por rol agrupadas en páginas, con icono y control permitido/bloqueado.
  Se elimina «Origen» de los indicadores. Restablecer sigue quitando los cambios del rol.
- Bordes/rellenos configurables, cabezas opcionales, confirmaciones claras, ayuda para
  listas vacías, páginas/filtros recordados y descripciones con ajuste de líneas.
- Head Database opcional, texturas de Minecraft validadas, materiales alternativos y
  catálogo de cabezas públicas elegido por el administrador.
- Una recarga inválida conserva el tema anterior. Cambiar el diseño no cambia permisos
  ni acciones; una recarga válida invalida las ventanas antiguas.

### Home y avisos

- Nuevo `/p home <nombre o ID>` para protecciones propias, de codueño o miembro.
  Admite espacios, ignora colores/mayúsculas y pide el ID si el nombre está repetido.
- Autocompletado limitado a protecciones accesibles. Conserva espera, coste, cooldown
  y destino seguro; comprueba de nuevo el acceso antes de teletransportar.
- `/p sethome` mantiene su función de definir el destino.
- Avisos de entrada/salida basados en el destino real del movimiento/teletransporte,
  sin el cooldown de 750 ms. También contempla la reaparición.
- Se mantienen las preferencias individuales y los mensajes traducibles.

### Compatibilidad, seguridad y mantenimiento

- Sin pack propio integrado ni envío automático. Cada servidor puede aportar modelos,
  fuentes y su pack externo; el seguimiento opcional identifica su UUID exacto.
- Detección opcional de Geyser/Floodgate con presentación alternativa para Bedrock;
  la validación real de crossplay sigue pendiente.
- `/lep inspect` ofrece consulta y controles por chat con permisos y validación de
  cambios recientes. Las flags de WorldGuard se muestran como referencia de solo lectura.
- `/lep check` detecta diferencias de regiones y muestra tiempos de renderizado.
- Sesiones con objetivos originales, rechazo de estados obsoletos y confirmaciones
  de un solo uso. Caché LRU acotada y menos trabajo repetido al abrir menús.
- `gui-style` migra a `menus.yml` con respaldo. Se retiran actionbar, ajustes de hooks
  que solo detectaban plugins, configuraciones del pack antiguo y perfiles de flags vacíos.
  Los perfiles antiguos personalizados se conservan.

Haz respaldo, sustituye el JAR y reinicia. Java 21 para la base 1.21.x y Java 25 para
servidores 26.x, con WorldGuard/WorldEdit apropiados. La compilación final se comprobó
contra 1.21.1, 26.2 y 26.3; no certifica todas las versiones, forks o integraciones.
Folia y versiones futuras quedan fuera. LederAPI continúa en 1.0.0.

## Guides

- [GUI customization](https://github.com/Alexisleder/LederProtections-Docs/wiki/GUI-Themes)
- [External resource packs](https://github.com/Alexisleder/LederProtections-Docs/wiki/External-Resource-Packs)
- [Rule inspection](https://github.com/Alexisleder/LederProtections-Docs/wiki/Rule-Inspection)
- [Compatibility and verification](https://github.com/Alexisleder/LederProtections-Docs/wiki/Compatibility)
