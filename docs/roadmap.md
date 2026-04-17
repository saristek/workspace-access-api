# Roadmap

## Phase 1 — Core API (current)
- [x] Project scaffold (Hono + Cloudflare Workers)
- [ ] `POST /request` — request access with GitHub token
- [ ] `GET /status/:username` — check request status
- [ ] `POST /approve/:username` — admin approve
- [ ] `POST /revoke/:username` — admin revoke
- [ ] `GET /members` — list authorized members
- [ ] KV-based storage (Cloudflare)
- [ ] GitHub API integration (add/remove collaborator)
- [ ] Role resolution from GitHub team membership
- [ ] Audit log (KV)
- [ ] `.dev.vars.example` + documentation

## Phase 2 — Self-hosted
- [ ] Docker single-tenant setup
- [ ] SQLite storage adapter
- [ ] Postgres storage adapter
- [ ] Docker multi-tenant (orchestrator mode)
- [ ] `GET /audit` — cross-tenant audit log
- [ ] Webhook notifications (admin approval alerts)
- [ ] Access expiry (auto-revoke after N days)

## Phase 3 — Enterprise Identity
- [ ] LDAP / Active Directory integration
- [ ] Custom role mapping config
- [ ] Cross-org role correlation
- [ ] Orchestrator token with scoped cross-tenant visibility
- [ ] Dev simulation stack (mock LDAP + 3 tenants)

## Phase 4 — OS-Level Provisioning
- [ ] Linux user provisioning via SSH
- [ ] SSH key injection on approve
- [ ] SSH key removal on revoke
- [ ] Group membership management
- [ ] Provisioning audit trail

## Phase 5 — Workspace-as-Environment
- [ ] Per-user containerized workspace (Docker)
- [ ] Workspace template system (seed → instance)
- [ ] AI agent context injection per user role
- [ ] Unified dashboard for orchestrator

---

## Non-Goals

- This is not a full IAM system (use Keycloak for that)
- This is not a secrets manager (use Vault for that)
- This is not a CI/CD pipeline (use GitHub Actions for that)

It is a **thin, auditable access gateway** that knows about roles and workspaces — nothing more.
