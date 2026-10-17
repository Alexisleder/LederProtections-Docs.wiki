# Rule inspection — 1.5.0-SNAPSHOT

Development documentation; not available in published 1.4.1 builds.

`/lep inspect [protection-id] [page]` is a read-only, paginated report. Without an
ID, a player inspects the protection at their current position. Console must supply
an ID. An invalid ID never falls back to the current protection.

Owners/co-owners can inspect their protections. Inspecting someone else's requires
`lederprotections.inspect.others` (default: op), also included in `lederprotections.admin`.
This permission does not grant editing rights, teleport bypass or container access.
Tab completion filters IDs through the same visibility check. Nonexistent and
unauthorized protections return the same generic response.

The report separates:

- Explicit WorldGuard flags, region priority and parent. It does not flatten all
  inherited/global/overlapping WG flags into an effective access decision.
- LP environment policies, with configured override, effective value and source.
- LP action rules for each role, with configured override, effective value and source.

LP and WorldGuard both remain in use. WorldGuard stores/manages the backing region;
LP enforces detailed player-role/action and environment rules. `/rg info` only
shows WorldGuard's flags. LP's rules are not missing just because that screen does
not list them.

`passthrough: ALLOW` is intentional when `worldguard.passthrough: true`: it avoids
generic WorldGuard region protection blocking the finer LP rules. It does **not**
mean LP has disabled protection, nor does an LP ALLOW guarantee that another plugin
or overlapping WorldGuard region will permit an action.

The report shows whether LP rule/environment engines are enabled. Stored overrides
are not enforced by a disabled engine; effective values reflect that distinction.

`/lep check` now also detects differences in WG shape/bounds, owner domain, member
domain (LP members + co-owners), and passthrough mode. Named players/groups added
manually to WG domains are reported as differences. A difference is diagnostic
information, not proof that all manually configured values are erroneous.

With passthrough disabled in LP, explicit WG ALLOW is reported for review; LP does
not forcibly set DENY or erase custom flags. `/lep check` never repairs these
differences automatically. Review backups and use the existing explicit repair
commands only for the operations they support. There is no new automatic bounds or
passthrough repair.

`/lep check` also reports menu validation status and measured menu-render average/max
times since startup. These timings measure the presentation/opening stage, not a
full-server benchmark or client rendering time.

## Español

`/lep inspect [id] [página]` permite ver las reglas reales de LP y las flags
explícitas de WorldGuard por separado. El dueño y los codueños pueden consultar
sus protecciones; para consultar las de otros se necesita
`lederprotections.inspect.others` o el permiso administrativo.

Que `/rg info` muestre `passthrough: ALLOW` es normal con esa opción activada: las
reglas detalladas las controla LP. WorldGuard sigue gestionando la región. No es
necesario copiar todas las reglas de LP a flags de WG.

`/lep check` detecta diferencias en límites, dueños, miembros y passthrough, pero
no cambia datos. Los valores heredados, personalizados y efectivos aparecen en la
consulta. Otros plugins o regiones solapadas aún pueden denegar una acción.
