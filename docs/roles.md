# Role System

## Core Principle

> Access is granted when a user's role **correlates** to the workspace's required role — not just when they exist in the same organization.

Two users can be in the same GitHub org but have zero access to each other's workspaces if their roles don't correlate.

---

## Built-in Roles

| Role | Description | Typical Access |
|------|-------------|----------------|
| `orchestrator` | Cross-tenant oversight (agency/platform) | audit all tenants, no deploy |
| `admin` | Full control within a tenant | all operations |
| `developer` | Build and deploy | SSH, git push, deploy |
| `supervisor` | Oversight without operations | read-only, no SSH |
| `operator` | Day-to-day operations | limited SSH, no config changes |
| `auditor` | Compliance and review | read-only, time-limited |
| `guest` | Temporary, scoped access | specific paths only |

---

## Role Correlation Matrix

This matrix defines which roles can access which workspace types.

```
Workspace Type       │ orchestrator │ admin │ developer │ supervisor │ operator │ auditor │ guest
─────────────────────┼──────────────┼───────┼───────────┼────────────┼──────────┼─────────┼──────
production-infra     │     audit    │  full │   deploy  │  read-only │  limited │  read   │  ✗
staging-infra        │     audit    │  full │   full    │  read-only │  full    │  read   │  ✗
workspace (private)  │     audit    │  full │   full    │  read-only │  read    │  read   │  scoped
public docs          │     ✓        │  ✓    │   ✓       │  ✓         │  ✓       │  ✓      │  ✓
```

---

## Role Resolution

Roles are resolved from the user's GitHub org membership in this order:

1. **Explicit assignment** — stored in KV/DB by admin
2. **GitHub team membership** — team name maps to role (configurable)
3. **Org membership** — fallback to `guest` if in org but no team

### Team → Role Mapping (configurable in `wrangler.jsonc` vars)

```json
{
  "ROLE_MAP": {
    "admins": "admin",
    "developers": "developer",
    "supervisors": "supervisor",
    "operators": "operator"
  }
}
```

---

## Cross-Organization Roles

When a user from Org A requests access to a workspace owned by Org B:

1. Their role in Org A is resolved
2. The workspace's `allowed_external_roles` list is checked
3. If their role is in the list — and the orchestrator has linked both orgs — access can be granted

This is how the orchestrator (e.g. Koneksi) can have visibility into all tenant workspaces without each tenant needing to manually add them.

---

## Role Lifecycle

```
[no role] → request → [pending] → approve → [active role]
                                           → reject → [denied]
[active role] → revoke → [revoked]
[active role] → expires → [auto-revoked]
```

---

## Extending Roles

For enterprise deployments with LDAP/AD:

```
LDAP group: cn=developers,ou=groups,dc=smpsransa,dc=sch,dc=id
      ↓
maps to role: developer
      ↓
workspace-access-api grants access accordingly
```

The role system is intentionally simple at the API level — complexity lives in the identity provider, not here.
