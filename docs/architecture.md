# Architecture

## Overview

```
┌──────────────────────────────────────────────────────────────┐
│                        CLIENT                                 │
│  (user browser / CLI / AI agent / another service)           │
└─────────────────────────┬────────────────────────────────────┘
                          │ HTTPS
                          ▼
┌──────────────────────────────────────────────────────────────┐
│                  workspace-access-api                         │
│                                                               │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────┐ │
│  │   /request  │  │  /approve    │  │  /audit             │ │
│  │   /status   │  │  /revoke     │  │  (orchestrator only)│ │
│  └──────┬──────┘  └──────┬───────┘  └──────────┬──────────┘ │
│         │                │                      │            │
│  ┌──────▼────────────────▼──────────────────────▼──────────┐ │
│  │                   Core Logic                             │ │
│  │  identity resolver → role checker → access executor     │ │
│  └──────────────────────────┬───────────────────────────────┘ │
│                             │                                 │
│  ┌──────────────────────────▼───────────────────────────────┐ │
│  │                    Storage Layer                          │ │
│  │  KV (Cloudflare) / SQLite / Postgres (self-hosted)       │ │
│  └──────────────────────────────────────────────────────────┘ │
└─────────────────────────┬────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
    GitHub API       LDAP/AD         OS Layer
  (repo access)   (enterprise)   (user provisioning)
```

## Request Lifecycle

```
1. POST /request { github_token, workspace_id }
      ↓
2. Verify GitHub token → resolve GitHub username
      ↓
3. Fetch user's org memberships & teams from GitHub API
      ↓
4. Resolve role from org membership
      ↓
5. Check: does role correlate to workspace_id?
      ↓
6a. No correlation → 403 Forbidden, log attempt
      ↓
6b. Correlation found → create pending request in KV/DB
      ↓
7. Notify admin (webhook / email)
      ↓
8. Admin calls POST /approve/:username
      ↓
9. GitHub API: add collaborator to workspace repo
      ↓
10. Log to audit trail, notify user
```

## Storage Schema

### Requests (KV key: `request:<username>`)
```json
{
  "username": "johndoe",
  "workspace_id": "workspace-smpsransa",
  "role": "developer",
  "status": "pending | approved | rejected | revoked",
  "requested_at": "2026-04-17T00:00:00Z",
  "resolved_at": null,
  "resolved_by": null
}
```

### Whitelist (KV key: `member:<username>`)
```json
{
  "username": "johndoe",
  "workspace_id": "workspace-smpsransa",
  "role": "developer",
  "granted_at": "2026-04-17T00:00:00Z",
  "granted_by": "sandikodev",
  "expires_at": null
}
```

### Audit Log (KV key: `audit:<timestamp>:<username>`)
```json
{
  "action": "access_granted | access_revoked | access_denied",
  "actor": "sandikodev",
  "target": "johndoe",
  "workspace_id": "workspace-smpsransa",
  "reason": "role:developer correlates to workspace",
  "timestamp": "2026-04-17T00:00:00Z"
}
```

## Multi-tenant Mode

When running as an orchestrator, each tenant is a separate `workspace_id`. The orchestrator token can query `/audit?workspace_id=all` for cross-tenant visibility.

Tenant admin tokens are scoped — they can only approve/revoke within their own `workspace_id`.

## Environment Variables

```bash
# Required
ADMIN_TOKEN=           # secret token for admin endpoints
GITHUB_TOKEN=          # GitHub PAT with repo + org:read scope
GITHUB_ORG=            # default org to resolve roles from

# Optional
ORCHESTRATOR_TOKEN=    # elevated token for cross-tenant audit
WEBHOOK_URL=           # notify admin on new requests
ACCESS_EXPIRY_DAYS=    # auto-revoke after N days (0 = never)
```
