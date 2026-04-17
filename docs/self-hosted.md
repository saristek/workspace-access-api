# Self-hosted & Docker

## Why Self-host?

The Cloudflare Workers deployment is ideal for lightweight, zero-infra use. But self-hosting unlocks:

- **LDAP / Active Directory** integration
- **OS-level user provisioning** (SSH keys, Linux users)
- **Full audit log persistence** (Postgres)
- **Air-gapped environments** (no external dependencies)
- **Custom identity providers**

---

## Docker: Single Tenant

```bash
git clone https://github.com/saristek/workspace-access-api
cd workspace-access-api

cp .env.example .env
# fill in your values

docker compose up -d
```

`docker-compose.yml`:
```yaml
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - ADMIN_TOKEN=${ADMIN_TOKEN}
      - GITHUB_TOKEN=${GITHUB_TOKEN}
      - GITHUB_ORG=${GITHUB_ORG}
      - DATABASE_URL=sqlite:///data/access.db
    volumes:
      - ./data:/data

  # Optional: Postgres for production
  # db:
  #   image: postgres:16-alpine
  #   environment:
  #     POSTGRES_DB: workspace_access
  #     POSTGRES_USER: api
  #     POSTGRES_PASSWORD: ${DB_PASSWORD}
```

---

## Docker: Multi-tenant (Orchestrator Mode)

For an agency managing multiple client workspaces:

```yaml
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - MODE=orchestrator
      - ORCHESTRATOR_TOKEN=${ORCHESTRATOR_TOKEN}
      - DATABASE_URL=postgresql://api:${DB_PASSWORD}@db:5432/workspace_access
    volumes:
      - ./tenants:/tenants   # tenant configs

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: workspace_access
      POSTGRES_USER: api
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

Tenant config (`tenants/smpsransa.json`):
```json
{
  "workspace_id": "workspace-smpsransa",
  "github_org": "smpsransa",
  "github_repo": "saristek/workspace-smpsransa",
  "admin_token": "...",
  "allowed_roles": ["admin", "developer", "operator"],
  "allowed_external_roles": ["orchestrator"]
}
```

---

## OS-Level User Provisioning (Advanced)

When `OS_PROVISIONING=true`, the API can:

1. Create a Linux user on the target server via SSH
2. Inject their SSH public key
3. Set appropriate group membership
4. Remove user and key on revoke

```bash
# .env
OS_PROVISIONING=true
PROVISION_HOST=202.52.146.247
PROVISION_PORT=4422
PROVISION_USER=root
PROVISION_KEY_PATH=/run/secrets/provision_key
```

Flow:
```
approve request
      ↓
create Linux user: useradd -m -G developers johndoe
      ↓
inject SSH key: echo "<pubkey>" >> /home/johndoe/.ssh/authorized_keys
      ↓
log provisioning event
```

---

## LDAP Integration

```bash
# .env
IDENTITY_PROVIDER=ldap
LDAP_URL=ldap://ldap.smpsransa.sch.id:389
LDAP_BIND_DN=cn=admin,dc=smpsransa,dc=sch,dc=id
LDAP_BIND_PASSWORD=...
LDAP_BASE_DN=dc=smpsransa,dc=sch,dc=id
LDAP_ROLE_ATTRIBUTE=memberOf
```

Role mapping from LDAP groups follows the same `ROLE_MAP` config as GitHub teams.

---

## Simulation / Development

To simulate a full multi-tenant setup locally:

```bash
docker compose -f docker-compose.dev.yml up
```

This spins up:
- The API in orchestrator mode
- A mock LDAP server (osixia/openldap)
- 3 simulated tenant configs (smpsransa, syuhada, smauii)
- Postgres for persistence
- Adminer for DB inspection (localhost:8080)
