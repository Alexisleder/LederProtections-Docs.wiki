# LederProtections 1.6.2 | Member Invitations, Menus & Shop Limits

**Previous release 1.6.2** | [Download 1.6.2 on Modrinth](https://modrinth.com/plugin/lederprotections/version/ZfVzsYP9)

[Configuration files](https://github.com/Alexisleder/LederProtections-Docs/tree/main/resources/v1.6.2) | [Single-stone example](https://github.com/Alexisleder/LederProtections-Docs/tree/main/resources/v1.6.2/examples/stones-single.yml) | [Modrinth versions](https://modrinth.com/plugin/lederprotections/versions)

## Member invitations and blocking

- Use Invite member or Block player in the corresponding management panel. Select an online player or search by exact name, then confirm. Blocking removes existing roles.
- `/lep member add [id] <player>` now sends an invitation instead of granting access immediately. Both players must remain online. Invitations expire after two minutes and are cleared on disconnect or restart.
- Java players can accept or decline in chat. Bedrock players can use a native prompt when available or the commands shown in chat. Only the intended recipient can use a request, once.
- Membership limits, permissions, ownership and block status are checked again before access is granted. Unblock a player before adding them as a member or co-owner.
- Duplicate invitations are blocked. Senders must wait three seconds between requests. Each player can have up to ten outgoing and five incoming invitations at once.

## Protection menus

- Open Area to preview the border or return home. Open Public settings directly from the protection menu to edit the listing and preview the visitor view.
- The directory opens a compact card with the protection name, owner, size, category and description. Visits and favorites follow server settings. Moderation has its own staff panel.
- Java and Bedrock share navigation and permission checks. Bedrock shows details in the form body. Previous default layouts migrate automatically. Check custom slot assignments after upgrading.

## Shop and limits

- Java menus and Bedrock forms use the same checkout rules. If the price changes, the player must confirm again. Revoked permissions and newly reached limits are checked before payment.
- The shop now blocks purchases at the player's global or stone-specific cap by default. Set `shop.prevent-purchase-at-limit` to `false` to allow buying at capacity. Placement limits still apply. Inventory items do not count toward either cap.
- Use `shop.hide-locked-stones` and `shop.hide-limit-reached-stones` to hide entries. Both default to false. Inventory space is always checked before payment.
- Fixed nested permission overrides for dotted permission names. Transfers check the recipient's allowance. Offline recipients use base limits because live permission bonuses are unavailable.
- Shop counts now use owner and stone-type indexes instead of scanning every protection for every displayed stone.
- Corrected the Spanish purchase hint when buying is blocked, duplicate price lines and the full-height label. Decorative glass panes now hide tooltips.

## Stone management

- Each entry in `stones.yml` supports `enabled`, `placement-enabled`, `max-members` and `max-co-owners`. Both role caps default to `-1` (unlimited).
- Existing marked items with a missing type or mismatched material can no longer be accidentally placed as ordinary ore. Reloading warns about material or radius changes. Existing regions are not automatically resized.
- Upgrades check the online owner's target permission, target type cap and role capacities. Upgrading does not consume another global slot. The owner must be online even when an administrator upgrades their protection.
- The settings `upgrades.require-target-permission`, `upgrades.respect-target-limits` and `upgrades.require-confirmation` default to true.
- Personal and public teleports cannot overlap during warmup.

## Configuration migration

- Startup adds missing settings even when there is no previous defaults snapshot. Changed files are backed up under `backups/config-updates/`.
- Existing stone types receive the four new options without restoring deleted types or sample upgrade paths.
- Existing Java menu layouts keep their custom slots. Obsolete panels are converted separately with a backup. Missing Bedrock settings and English and Spanish messages are filled in.

## Before updating

Back up your plugin folder, stop the server, replace the JAR and restart. Keep your existing YAML files. Review the new shop default if your players buy stones for other players. Test checkout with a non-admin account on both Java and Bedrock.

## Resumen en español

Invita a jugadores desde Miembros o con `/lep member add [id] <jugador>`. El acceso requiere aceptar la solicitud en dos minutos. Ambos deben permanecer conectados. En Java se responde desde el chat y en Bedrock hay un formulario cuando está disponible. Bloquear a un jugador elimina sus roles en esa protección.

La tienda bloquea por defecto las compras cuando el jugador alcanza su límite global o por tipo. Si quieres permitir compras para regalar piedras, usa `shop.prevent-purchase-at-limit: false`. El límite de colocación sigue activo. Las piedras del inventario no cuentan. Una mejora conserva el total de protecciones y comprueba el límite del tipo de destino.

Haz una copia de seguridad, apaga el servidor, sustituye el JAR e inicia de nuevo. Conserva tus YAML. El actualizador agrega las opciones nuevas a las piedras existentes sin recuperar las que eliminaste.
