<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Commands</h1><p>This page lists the main commands available in <strong>LederProtections</strong>.</p><p>Some commands are available to normal players, while others require administrative permissions.</p><hr><h2>Main Player Commands</h2>
Command | Description
-- | --
/p | Opens the player's personal protection menu.
/protections | Alias for the protection menu.
/protecciones | Spanish alias for the protection menu.
/p border | Shows or hides the visual border of a protection.

<p>Available aliases may depend on the final plugin configuration.</p><hr><h2>Recommended Player Commands</h2><p>For normal players, the most important commands are:</p><pre><code class="language-text">/p
/p border
/lep shop
</code></pre><hr><h2>Recommended Admin Commands</h2><p>For administrators, the most important commands are:</p><pre><code class="language-text">/lep admin
/lep give &lt;player&gt; &lt;radius&gt; &lt;amount&gt;
/lep check
/lep version
/lep info
/lep status
/lep reload
</code></pre><hr><h2>Notes</h2><ul><li><p><code inline="">/p</code> is the personal player protection menu.</p></li><li><p><code inline="">/lep admin</code> is the server-wide administrative protection browser.</p></li><li><p><code inline="">/lep check</code> is for protection diagnostics.</p></li><li><p><code inline="">/lep version</code> is for version and update-checker status.</p></li><li><p>Some commands require permissions.</p></li></ul>

## Migration Commands

| Command | Description |
|---|---|
| `/lep migrate protectionstones scan` | Scans for ProtectionStones regions. |
| `/lep migrate protectionstones scan --verbose` | Scans with detailed output. |
| `/lep migrate protectionstones scan --region <regionId>` | Scans one ProtectionStones region. |
| `/lep migrate protectionstones scan --region <regionId> --world <world>` | Scans one region in a specific world. |
| `/lep migrate protectionstones import --dry-run` | Shows what would be imported without changing anything. |
| `/lep migrate protectionstones import` | Imports compatible ProtectionStones regions. |
| `/lep migrate protectionstones import --region <regionId>` | Imports one region. |
| `/lep migrate protectionstones import --mode exact` | Imports only exact radius matches. |
| `/lep migrate protectionstones import --mode nearest` | Advanced mode; may resize protections. |
| `/lep migrate protectionstones import --place-stones` | Places missing stones when the source location is air. |
| `/lep migrate protectionstones import --keep-source-stones` | Keeps original source blocks instead of converting them. |
| `/lep migrate protectionstones import --keep-source-flags` | Keeps old source WorldGuard flags. |
| `/lep migrate protectionstones suggest-stones` | Generates suggested `stones.yml` tiers for missing radii. |
| `/lep migrate protectionstones import --dry-run --suggest-missing-tiers` | Dry-run and generate suggestions for missing tiers. |

---

## Native Export/Import Commands

| Command | Description |
|---|---|
| `/lep export protections` | Exports all LederProtections protections. |
| `/lep import protections <file> --dry-run` | Validates an export file without importing. |
| `/lep import protections <file>` | Imports protections from an export file. |

---

## Examples

Scan all ProtectionStones regions:

```text
/lep migrate protectionstones scan
```

Dry-run import:

```text
/lep migrate protectionstones import --dry-run --verbose
```

Generate missing tier suggestions:

```text
/lep migrate protectionstones suggest-stones
```

Import one region:

```text
/lep migrate protectionstones import --region ps428x71y-39z
```

Import one region in a specific world:

```text
/lep migrate protectionstones import --region ps428x71y-39z --world world
```

Export LederProtections data:

```text
/lep export protections
```

Dry-run native import:

```text
/lep import protections protections-2026-07-11-02-00-00.yml --dry-run
```

---

## Notes

- Exact mode is the default.
- Nearest mode is advanced and may resize protections.
- Missing tiers are skipped by default.
- Suggested tiers do not modify `stones.yml` automatically.
- Source ProtectionStones blocks are converted to LederProtections stone materials by default during import.
- Use `--keep-source-stones` to preserve original source blocks.

<hr><h2>Recommended Next Pages</h2><ul><li><p>[[Permissions]]</p></li><li><p>[[Configuration]]</p></li><li><p>[[Protection Stones]]</p></li><li><p>[[Roles and Members]]</p></li><li><p>[[Update Checker]]</p></li><li><p>[[Diagnostics]]</p></li></ul></body></html><!--EndFragment-->
</body>
</html>