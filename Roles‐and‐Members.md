# Roles and Members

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