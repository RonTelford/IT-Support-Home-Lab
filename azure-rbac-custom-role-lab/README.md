# Azure RBAC Custom Role Lab — Onboarding a Marketing Employee

Built by hand in the Azure portal (Dec 28, 2026): onboard a new Marketing employee with group-based access and a least-privilege custom role.

## What I built
1. **User** — Amy Taylor created in Microsoft Entra ID (Member, auto-generated temporary password, forced change at first sign-in).
2. **Group** — Security group **Marketing** (Assigned membership) with Amy as member. Permissions follow the group, never the person.
3. **Custom role** — **Marketing resources viewer**, cloned from Reader (`*/read`), assignable scope limited to resource group `vnet-lab_group` only.
4. **Assignment** — custom role assigned to the **Marketing group** at the resource-group scope. Amy inherits read-only access through membership.

## Key learnings
- Entra ID answers *who you are* (identity, groups); Azure RBAC answers *what you can do to resources* (roles, scopes). Two separate doors.
- Clone a built-in role as the baseline for a custom role instead of building permissions from zero.
- Assignable scope controls where a role *can* be assigned — starting from the resource group's IAM pre-scopes it tight. Least privilege by design.
- Assign roles to groups, not individuals: role changes become membership changes, and access reviews stay simple.
- Verify in IAM → Role assignments: group, role, and scope ("This resource") in one view.

## Proof
![Amy Taylor user](screenshots/01-amy-taylor-user.png)
![Marketing group members](screenshots/02-marketing-group-members.png)
![Role assignment](screenshots/03-role-assignment.png)
