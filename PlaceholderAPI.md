# PlaceholderAPI

LederProtections includes an internal **PlaceholderAPI** expansion.

PlaceholderAPI is optional.  
If it is not installed, LederProtections will still work normally.

---

## Expansion Identifier

All placeholders use:

```text
%lederprotections_<placeholder>%
```

---

## General Placeholders

| Placeholder | Description |
|---|---|
| `%lederprotections_version%` | Plugin version |
| `%lederprotections_protections_total%` | Total loaded protections |
| `%lederprotections_total%` | Alias for total protections |
| `%lederprotections_types_total%` | Total loaded stone types |
| `%lederprotections_vault_available%` | Whether Vault is available |
| `%lederprotections_economy_available%` | Whether economy is available |
| `%lederprotections_worldguard_available%` | Whether WorldGuard is available |
| `%lederprotections_placeholderapi_available%` | Whether PlaceholderAPI is available |

---

## Player Placeholders

| Placeholder | Description |
|---|---|
| `%lederprotections_player_uuid%` | Player UUID |
| `%lederprotections_player_name%` | Player name |
| `%lederprotections_player_protections_total%` | Player protection count |
| `%lederprotections_player_total%` | Alias for player protection count |
| `%lederprotections_player_protections_limit%` | Player global protection limit |
| `%lederprotections_player_limit%` | Alias for global limit |
| `%lederprotections_player_protections_remaining%` | Remaining protections |
| `%lederprotections_player_remaining%` | Alias for remaining protections |
| `%lederprotections_player_protections_remaining_formatted%` | Formatted remaining protections |
| `%lederprotections_player_remaining_formatted%` | Alias |
| `%lederprotections_player_is_inside_protection%` | Whether the player is inside a protection |
| `%lederprotections_inside_protection%` | Alias |

---

## Type Placeholders

Replace `<type>` with a stone type ID, such as `4`, `8`, `16`, `32`, or `64`.

| Placeholder | Description |
|---|---|
| `%lederprotections_player_type_<type>_count%` | Player protections of that type |
| `%lederprotections_player_type_<type>_total%` | Alias |
| `%lederprotections_player_type_<type>_limit%` | Limit for that type |
| `%lederprotections_player_type_<type>_remaining%` | Remaining protections for that type |
| `%lederprotections_player_type_<type>_remaining_formatted%` | Formatted remaining amount |

Examples:

```text
%lederprotections_player_type_4_count%
%lederprotections_player_type_8_limit%
%lederprotections_player_type_16_remaining%
```

---

## Current Protection Placeholders

These work when the player is standing inside a protection.

| Placeholder | Description |
|---|---|
| `%lederprotections_current_id%` | Current protection ID |
| `%lederprotections_current_name%` | Current protection name |
| `%lederprotections_current_display_name%` | Current protection display name |
| `%lederprotections_current_type%` | Current type |
| `%lederprotections_current_type_id%` | Current type ID |
| `%lederprotections_current_owner%` | Owner name |
| `%lederprotections_current_owner_uuid%` | Owner UUID |
| `%lederprotections_current_role%` | Player role |
| `%lederprotections_current_world%` | World name |
| `%lederprotections_current_members%` | Member count |
| `%lederprotections_current_coowners%` | Co-owner count |
| `%lederprotections_current_blocked%` | Blocked player count |
| `%lederprotections_current_stone_x%` | Stone X |
| `%lederprotections_current_stone_y%` | Stone Y |
| `%lederprotections_current_stone_z%` | Stone Z |
| `%lederprotections_current_min_x%` | Minimum X |
| `%lederprotections_current_min_y%` | Minimum Y |
| `%lederprotections_current_min_z%` | Minimum Z |
| `%lederprotections_current_max_x%` | Maximum X |
| `%lederprotections_current_max_y%` | Maximum Y |
| `%lederprotections_current_max_z%` | Maximum Z |
| `%lederprotections_current_size_x%` | Size X |
| `%lederprotections_current_size_y%` | Size Y |
| `%lederprotections_current_size_z%` | Size Z |

---

## Current Role Values

`%lederprotections_current_role%` can return:

```text
owner
coowner
member
visitor
blocked
admin
none
```

---

## Testing Placeholders

Use PlaceholderAPI:

```text
/papi parse me %lederprotections_version%
/papi parse me %lederprotections_player_protections_total%
/papi parse me %lederprotections_current_id%
```

For current protection placeholders, stand inside a protection first.

---

## Configuration

PlaceholderAPI support can be configured in:

```yaml
compatibility:
  hooks:
    placeholderapi:
      enabled: true
      register-expansion: true
```

---

## Notes

The expansion is internal.

You do not need to download it from the PlaceholderAPI cloud.