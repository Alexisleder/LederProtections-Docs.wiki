# 1.5.0-SNAPSHOT — GUI Themes & Protection Insights

Development preview, not a stable release. These notes cover changes after 1.4.1.
Real-server validation is still required before production use.

## English

### GUI customization

- Added `menus.yml` with a versioned schema and definitions for all 21 active menus.
- Server owners can change rows, titles, button positions, list slots, backgrounds,
  decorations, names, lore and icons without recompiling the plugin.
- Named controls keep their built-in action and permissions when moved or reskinned.
- Paginated protection/member/blocked lists and the public directory adapt to the
  configured content capacity. Non-paginated selectors retain their original capacity.
- Missing settings inherit the bundled layout; existing translations and category
  settings remain in use. The existing theme file is never overwritten.
- `/lep reload` validates the entire theme before activating it. Invalid layouts
  keep the last valid configuration; successful changes invalidate old GUI sessions.

### Heads and resource packs

- Added optional Head Database support by Arcaniax, with quoted head IDs.
- Added shared icon support for vanilla materials, direct Minecraft texture hashes
  and size-limited Base64 skin data restricted to official texture URLs.
- Missing/loading providers and unknown head IDs use fallback icons. Cached
  templates are cloned per button and invalidated on reload/catalog-load events.
- Existing category `head-texture` settings remain supported. New category icon
  overrides in `menus.yml` take precedence when configured.
- Added integer CustomModelData and capability-checked namespaced item models.
- Titles can use resource-pack font glyphs. Optional `pack-aware` mode selects
  fallback titles/materials until a player reports a successfully loaded pack.
- LP does not build, distribute or verify a particular resource pack. The fallback
  tracks reported status; multi-pack setups require matching theme assets.

### Inspection and diagnostics

- Added `/lep inspect [id] [page]`, a read-only paginated report of LP role rules,
  environment policies, overrides, effective values and explicit WorldGuard flags.
- Owners/co-owners can inspect their protections; other protections require
  `lederprotections.inspect.others` or the administrative permission.
- Tab completion follows the same access restrictions. Invalid and unauthorized
  IDs return a generic response instead of revealing private protection details.
- Documented why `passthrough: ALLOW` is expected with LP's passthrough setting,
  and why `/rg info` does not list LP's internal rules.
- `/lep check` now reports mismatched WG shape/bounds, owner/member domains and
  passthrough settings without automatically modifying regions.
- Added GUI validation status and measured render/opening average and maximum
  times. These are diagnostics, not a claim of benchmark improvement.

### Safety and structure

- Separated theme compilation, icon creation, menu sessions and presentation.
- Visible item names/skins no longer determine action routing; original action
  metadata is retained inside the server-side session.
- List targets are captured when displayed, preventing a changed sort order from
  selecting a different protection/member on click.
- Context menus reject records that changed or disappeared after opening.
- Purchase, upgrade and removal confirmations use consumed sessions to reject
  repeated execution. Existing permission and transaction checks remain in place.
- Added regression coverage for layouts, reload rollback, sessions, texture input,
  HDB fallback/cache behavior, click/drag guards, inspection permissions and WG drift.

### Compatibility and upgrade

- WorldGuard and WorldEdit remain required. Head Database is optional, not bundled.
- The distributable retains Java 21 bytecode and the Spigot 1.21 baseline.
- Source compilation was checked against Spigot APIs 1.21.1 and 26.3 with matching
  Java/WorldGuard/WorldEdit targets. Compilation is not a gameplay certification.
- The public LederAPI contract remains `1.0.0`; this preview introduces no API migration.
- Back up your server, test the snapshot separately, then edit the generated
  `menus.yml` and apply changes with `/lep reload`.
- Folia, per-player drag-and-drop editors, automatic packs and custom item-registry
  adapters for ItemsAdder/Oraxen/Nexo are not included.

## Español

### Personalización y QoL

- Nuevo `menus.yml` para personalizar los 21 menús: filas, títulos, posiciones,
  contenido paginado, fondos, decoraciones, nombres, descripciones e iconos.
- Mover o cambiar un icono conserva su acción y sus permisos. Los textos traducidos
  existentes siguen siendo la referencia cuando el tema no los reemplaza.
- La recarga valida el tema completo; si hay errores conserva el último válido.
  Al aplicar un tema nuevo se invalidan las sesiones anteriores.
- Integración opcional con Head Database, texturas de Minecraft por hash/Base64,
  caché acotada y materiales alternativos si una cabeza no está disponible.
- Soporte para CustomModelData, modelos de ítems compatibles y glyphs en títulos.
  El modo `pack-aware` usa una presentación alternativa según el estado reportado
  del pack. LP no crea ni envía packs, ni verifica su contenido.

### Consulta y seguridad

- `/lep inspect [id] [página]` muestra reglas LP y flags explícitas WG por separado,
  con valores efectivos, personalizados y heredados. La consulta respeta permisos.
- `/lep check` detecta diferencias de límites, dueños, miembros y passthrough sin
  reparar automáticamente; también muestra tiempos de apertura/renderizado de GUI.
- Las sesiones guardan las acciones y objetivos originales; los contextos obsoletos
  se rechazan y las confirmaciones consumidas no se pueden ejecutar nuevamente.
- Se añadieron pruebas automatizadas y documentación de temas, diagnóstico y
  validación. Todavía faltan pruebas visuales y funcionales en un servidor real.

### Antes de actualizar

Esta es una **versión de pruebas**, no un lanzamiento estable. Conserva WorldGuard,
WorldEdit y la base Spigot/Java 21. Head Database es opcional. La API pública no cambia.
Haz copias de seguridad y prueba compras, mejoras, permisos, cabezas y packs antes
de usarla en producción. Folia y la edición individual de layouts quedan fuera.

## Guides

- [GUI themes](GUI-Themes)
- [Rule inspection](Rule-Inspection)
- [Release validation checklist](GUI-Release-Checklist)
