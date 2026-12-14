# Roles and Members

## Member invitations and blocking (1.6.2 preview)

- Use Invite member or Block player in the corresponding management panel. Select an online player or search by exact name, then confirm. Blocking removes existing roles.
- `/lep member add [id] <player>` now sends an invitation instead of granting access immediately. Both players must remain online. Invitations expire after two minutes and are cleared on disconnect or restart.
- Java players can accept or decline in chat. Bedrock players can use a native prompt when available or the commands shown in chat. Only the intended recipient can use a request, once.
- Membership limits, permissions, ownership and block status are checked again before access is granted. Unblock a player before adding them as a member or co-owner.
- Duplicate invitations are blocked. Senders must wait three seconds between requests. Each player can have up to ten outgoing and five incoming invitations at once.

Use the buttons in chat or `/lep member accept <token>` and `/lep member decline <token>`. Use the token from your own invitation. In 1.6.1, adding a member still grants access immediately.

LederProtections uses a role-based system to control access inside protections.

---

## Roles

| Role | Description |
|---|---|
| Owner | Main protection owner |
| Co-owner | Trusted player with configurable management access |
| Member | Player with regular access |
| Visitor | Normal player without access |
| Blocked | Player explicitly blocked |
| Admin | Player with admin bypass |

---

## Owner

The owner has full control over the protection.

The owner can:

- rename the protection
- transfer ownership
- add/remove members
- add/remove co-owners
- block/unblock players
- configure co-owner permissions
- manage rules
- upgrade the protection
- break the protection stone

---

## Co-Owner

A co-owner is a trusted player.

Co-owner permissions can be configured per protection:

```text
can-edit-flags
can-manage-members
```

Commands:

```text
/lep coowner flags on
/lep coowner members on
```

---

## Member

A member is a normal trusted player.

Members can interact with the protection depending on the configured rules.

Members cannot manage ownership or administrative settings.

---

## Visitor

A visitor is any player who is not owner, co-owner, member, or blocked.

Visitors are controlled by visitor rules.

---

## Blocked

Blocked players are explicitly denied access.

Blocked priority is higher than member or co-owner status.

This means if a player is blocked, the blocked status takes priority for security.

---

## Admin

Admins have:

```text
lederprotections.admin
```

Admins can bypass protection restrictions and use administrative commands.

Use this permission carefully.

---

## Adding Members

```text
/lep member add <player>
```

Example:

```text
/lep member add Steve
```

---

## Removing Members

```text
/lep member remove <player>
```

---

## Listing Members

```text
/lep member list
```

---

## Adding Co-Owners

```text
/lep coowner add <player>
```

---

## Removing Co-Owners

```text
/lep coowner remove <player>
```

---

## Blocking Players

```text
/lep block add <player>
```

Blocked players lose access even if they were previously a member.

---

## Unblocking Players

```text
/lep block remove <player>
```

---

## GUI Management

Members, co-owners, and blocked players can also be managed through the GUI.

Open:

```text
/p
```

Then right-click a protection to open its management menu.

---

## Audit Logs

Member and role changes are logged in the audit system.

This helps server owners track who changed access to a protection.