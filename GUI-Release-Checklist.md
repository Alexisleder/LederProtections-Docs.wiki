# GUI/QoL release validation

Target: 1.5.0-SNAPSHOT. Do not mark a platform as runtime-tested based on compilation.

## Automated

Run `gradle test shadowJar` with the project's dependencies. Tests cover layouts,
malformed input, protected slot mappings, reload rollback, texture URL validation,
optional HDB/cache/clone behavior with mocks, unsafe click types, inspection
permissions and read-only WG comparisons. Mock tests are not gameplay tests.

## Required before stable release (not yet performed)

- Start a disposable Spigot server with compatible WorldEdit/WorldGuard. Confirm
  all 21 menu definitions load; create a protection and open every reachable menu.
- Repeat on a supported Paper build. Record exact MC/Java/WG/WE versions.
- Reorder main/management controls, shrink paginated lists and navigate all pages;
  confirm the selected protection/member always matches what was displayed.
- Change ownership/members while another player has a menu open. Their old view
  must close/reject actions; no stale permission or stale record is persisted.
- Try shift-click, number keys, offhand swap, double click, drop, drag and creative
  interactions. No icons can leave menus and player inventory contents stay intact.
- Repeatedly confirm shop purchases/upgrades, test insufficient funds/full inventory,
  and inspect final money/item counts. Changing a display icon must never change
  the purchased protection stone or its persistent metadata.
- Test HDB absent, installed/loading, ready, invalid ID and catalog reload. Review
  fallback icons, warning rate and recovery on the next opening.
- Test direct texture hash/Base64 on a real client, including a cold texture cache.
- Send a matching resource pack; test accepted, declined and failed download.
  Check glyph alignment and fallback titles/materials on each targeted client version.
- Edit `menus.yml` with a collision/unknown action; reload must preserve the previous
  valid theme. Restore valid config and verify old windows close.
- Test `/lep inspect` as owner/co-owner/member/visitor/admin and from console;
  unauthorized IDs must not appear in completion. Modify WG data manually in the
  test server and confirm `/lep check` reports drift without repairing it.
- Measure normal and head-themed menu openings using the menu timings in `/lep check`.
  Record counts and average/max; compare under similar server load. No benchmark
  improvement is claimed until these measurements are performed.

Folia, custom item-provider adapters, pack distribution and per-player layout
editing are outside this release scope.
