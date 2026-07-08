# PlaceholderAPI

This page explains how **PlaceholderAPI** support works in **LederProtections**.

LederProtections includes an internal PlaceholderAPI expansion that can expose plugin and player protection data to other plugins.

---

## Requirement

PlaceholderAPI is optional.

You only need PlaceholderAPI if you want to use LederProtections placeholders in other plugins.

Examples of plugins that may use placeholders:

- scoreboard plugins;
- tab list plugins;
- chat plugins;
- menu plugins;
- hologram plugins;
- information displays.

---

## Installation

To use LederProtections placeholders:

1. Install PlaceholderAPI.
2. Install LederProtections.
3. Start or restart the server.
4. Check the console for the expansion registration message.
5. Use LederProtections placeholders in compatible plugins.

---

## Expansion Type

LederProtections uses an internal expansion.

This means you do not need to manually download a separate expansion from PlaceholderAPI eCloud.

When PlaceholderAPI is installed, LederProtections should register its expansion automatically.

---

## Startup Message

When PlaceholderAPI is installed and detected, the console may show a message similar to:

```text
[LederProtections] PlaceholderAPI connected: expansion %lederprotections_*% registered successfully.
```

If PlaceholderAPI is not installed, LederProtections can still run normally, but placeholders will not be available.

---

## Placeholder Format

LederProtections placeholders use this format:

```text
%lederprotections_placeholder_name%
```

Example:

```text
%lederprotections_version%
```

---

## Common Placeholders

Example placeholders:

| Placeholder | Description |
|---|---|
| `%lederprotections_version%` | Shows the installed LederProtections version. |
| `%lederprotections_player_protections_total%` | Shows the player's total number of protections. |
| `%lederprotections_current_id%` | Shows the current protection ID if the player is in one. |
| `%lederprotections_current_owner%` | Shows the owner of the current protection. |
| `%lederprotections_current_role%` | Shows the player's role in the current protection. |

Available placeholders may depend on the installed LederProtections version.

---

## Version Placeholder

```text
%lederprotections_version%
```

Shows the installed LederProtections version.

Example output:

```text
1.0.0
```

Useful for:

- admin scoreboards;
- debug menus;
- server status displays.

---

## Player Protection Count

```text
%lederprotections_player_protections_total%
```

Shows how many protections the player has.

Example output:

```text
3
```

Useful for:

- player menus;
- rank displays;
- server dashboards;
- protection limit information.

---

## Current Protection ID

```text
%lederprotections_current_id%
```

Shows the ID of the protection where the player is currently located.

If the player is not inside a protection, the placeholder may return an empty value, default value or configured fallback.

This is useful for debugging and admin displays.

---

## Current Protection Owner

```text
%lederprotections_current_owner%
```

Shows the owner of the protection where the player is currently located.

Example output:

```text
Alexisleder
```

Useful for:

- region info displays;
- admin tools;
- protection status menus.

---

## Current Protection Role

```text
%lederprotections_current_role%
```

Shows the player's role in the current protection.

Possible role values may include:

| Role | Meaning |
|---|---|
| Owner | The player owns the protection. |
| Co-owner | The player is a co-owner. |
| Member | The player is a member. |
| Visitor | The player has no special access. |
| Blocked | The player is blocked from the protection. |

The exact output may depend on language and formatting configuration.

---

## Example Usage in a Scoreboard

Example scoreboard lines:

```text
Protection: %lederprotections_current_id%
Owner: %lederprotections_current_owner%
Role: %lederprotections_current_role%
Total: %lederprotections_player_protections_total%
Plugin: %lederprotections_version%
```

---

## Example Usage in a Menu Plugin

Example menu lore:

```text
Current protection: %lederprotections_current_id%
Owner: %lederprotections_current_owner%
Your role: %lederprotections_current_role%
Your protections: %lederprotections_player_protections_total%
```

---

## Testing Placeholders

You can test placeholders using PlaceholderAPI commands if available on your server.

Common PlaceholderAPI command:

```text
/papi parse me %lederprotections_version%
```

Example:

```text
/papi parse me %lederprotections_current_role%
```

If the placeholder works, PlaceholderAPI should return the parsed value.

---

## Troubleshooting

### PlaceholderAPI is installed but placeholders do not work

Check that:

- PlaceholderAPI is installed correctly;
- the server was restarted after installing PlaceholderAPI;
- LederProtections loaded successfully;
- the console shows the expansion registration message;
- the placeholder is typed correctly.

---

### Placeholder returns the original text

Example:

```text
%lederprotections_version%
```

If the placeholder returns exactly like that, PlaceholderAPI may not be parsing it.

Check that:

- the plugin using the placeholder supports PlaceholderAPI;
- PlaceholderAPI is installed;
- LederProtections registered its expansion;
- the placeholder syntax is correct.

---

### Current protection placeholders are empty

Current protection placeholders depend on player location.

Check that:

- the player is inside a LederProtections protection;
- the protection exists;
- the protection index is loaded;
- `/lep check` reports no problems.

---

### Player count placeholder is wrong

Check that:

- the player owns protections;
- the data saved correctly;
- the player is using the correct account/UUID;
- `/p` shows the expected protections;
- `/lep check` reports no problems.

---

## Best Practices

Recommended practices:

- Use simple placeholders for public displays.
- Use current-protection placeholders only where player location matters.
- Avoid overloading scoreboards with too many dynamic placeholders.
- Test placeholders after plugin updates.
- Use `/lep check` if protection data looks incorrect.
- Use `/lep version` to confirm the installed plugin version.

---

## Recommended Next Pages

- [[Dependencies]]
- [[Commands]]
- [[Configuration]]
- [[Diagnostics]]
- [[Update Checker]]
