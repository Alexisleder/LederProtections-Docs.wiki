# LederProtections 1.6.0 — Native Bedrock menus and protection access

**Stable release · 1.6.0** · [Download 1.6.0 on Modrinth](https://modrinth.com/plugin/lederprotections/version/5OH3VqHZ) · [Configuration files](Configuration-Files)

## Bedrock

- Players detected through Geyser or Floodgate can manage protections with native forms. Java keeps the inventory menus. No additional forms plugin or resource pack is required.
- Edit all rules for a role in one scrolling form. Submit once to save changed switches. Closing the form discards edits.
- Configure co-owner permissions with switches. Environmental rules retain the option to inherit the server setting.
- Use text fields for directory searches and public profile edits. Confirm purchases, upgrades, removals and role resets.
- Customize labels, icons, inventory exceptions and fallback behavior in `bedrock-menus.yml`.

## Protection access

- By default, visitors can inspect a stone only when its profile is published and visible. Members can read their own protection's summary. Blocked players cannot open its menus. Owners and global administrators retain management access.
- Read-only summaries omit exact stone coordinates and internal IDs. Co-owners only see management sections they can use.
- Java inventory clicks and Bedrock responses share server-side checks. Changes to roles, permissions or protection data can invalidate an open menu. Duplicate, expired and replaced form responses are ignored.
- Rule editing through chat and the public API uses the same authorization policy. Gameplay bypass and read-only inspection do not grant management rights.

## Administration and upgrade

- Run `/lep debug access <player> [id]` with `lederprotections.admin`. Look at a stone within eight blocks or specify its ID. Console users must supply the ID. The player must be online. Development debug mode can remain disabled.
- Existing installations default to `protection-interaction.visitor-access: PUBLIC_ONLY`. Choose `ALL` for broader read-only access or `DISABLED` to disable visitor access through stones. Public directory permissions remain separate.
- Back up the plugin folder, replace the JAR and restart. Existing translations are preserved and missing keys fall back to bundled translations.
- WorldGuard and WorldEdit remain required. Check their compatibility and Geyser support before upgrading Minecraft.

## Visitor settings

```yaml
protection-interaction:
  visitor-access: PUBLIC_ONLY
```

This setting controls stone interaction. The public directory remains available to players with its own permissions. A published profile with visits closed can still be read. Hidden profiles are excluded from PUBLIC_ONLY. Members can read private summaries. The owner and global administrators retain management access.

## Investigating a report

Use two distinct UUIDs. Floodgate linking can give the Java and Bedrock sessions the same identity. Compare the diagnostic output for both players. Check the role, global administration, rule bypass and delegated rights separately. Verify a claimed change by reopening the protection as its owner. A personal favorite does not change another player's rules.

Keep debug mode off. Look at the stone and run `/lep debug access <player>` with the exact online name, including any Floodgate prefix. From console supply the protection ID as the last argument. Avoid posting UUIDs publicly.

## Testing scope

Startup, commands and storage recovery passed on Paper 1.21.8, Spigot 26.2, Paper 26.3 and Paper 26.4 build 58. The latter is an alpha build and WorldEdit 7.4.6 reports an untested Minecraft version. Full gameplay and Bedrock support on 26.4 remain unverified.

## Bedrock defaults

The client labels the submit button. Submit saves the changed switches together. Closing discards them. Responses expire after two minutes. Use the role menu to reset a role with a separate confirmation.

```yaml
# Native Geyser/Floodgate forms. Java players always use inventories.
native-forms: true
fallback-to-inventory: true
show-icons: true
# Use menus.yml IDs here to keep specific screens as inventories.
inventory-menus: []
# Local Bedrock texture paths by button key. No downloads required.
icons:
  management: textures/items/book_writable
  public-settings: textures/items/sign
  back: textures/ui/arrow_left
  close: textures/ui/cancel
  confirm: textures/ui/confirm
labels:
  es:
    input: Escribe un valor. Usa clear para borrar o cancel para cancelar.
    protection-left: Teletransportarse
    protection-right: Ver protección
    member-left: Cambiar rol
    member-right: Retirar acceso
    directory-left: Ver perfil
    directory-right: Añadir o quitar de favoritos
    point-left: Usar mi posición
    point-right: Restablecer punto
    back: Volver
    enable: Activar
    disable: Desactivar
    inherit: Heredar
    save-hint: Pulsa Enviar para guardar los cambios.
    reset-role: Elige el rol que quieres restablecer.
    reset: Restablecer reglas
    remove: Retirar acceso
    unblock: Desbloquear jugador
    edit: Editar
    choose-icon: Elegir icono
    cycle-category: Cambiar a la siguiente categoría
    feature: Destacar protección
    unfeature: Quitar de destacadas
    hide: Ocultar del directorio
    unhide: Volver a mostrar en el directorio
    change-to: Cambiar a
    unavailable: No se pudo abrir el formulario.
  en:
    input: Enter a value. Use clear to erase or cancel to go back.
    protection-left: Teleport
    protection-right: View protection
    member-left: Change role
    member-right: Remove access
    directory-left: View profile
    directory-right: Toggle favorite
    point-left: Use my position
    point-right: Reset destination
    back: Back
    enable: Enable
    disable: Disable
    inherit: Inherit
    save-hint: Tap Submit to save your changes.
    reset-role: Choose the role to reset.
    reset: Reset rules
    remove: Remove access
    unblock: Unblock player
    edit: Edit
    choose-icon: Choose icon
    cycle-category: Switch to next category
    feature: Feature protection
    unfeature: Remove from featured
    hide: Hide from directory
    unhide: Show in directory again
    change-to: Change to
    unavailable: Could not open the form.

```
