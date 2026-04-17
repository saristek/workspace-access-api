# workspace-access-api

> Role-based access gateway for organization workspaces.

A Hono + Cloudflare Workers API (also self-hostable via Docker) that controls who can access private workspace repositories — based on role and organizational relationship, not just GitHub membership.

Designed to be the **backbone** of a multi-tenant workspace ecosystem where:
- Each organization (tenant) manages their own workspace independently
- An orchestrator (e.g. a digital agency) can oversee and integrate all tenants
- Access is always role-aware, org-aware, and auditable

---

## Core Concept

```
┌─────────────────────────────────────────────────────┐
│                   ORCHESTRATOR                       │
│         (e.g. PT Koneksi Jaringan Indonesia)         │
│   manages backbone, analytics, performance, data     │
└────────────────────┬────────────────────────────────┘
                     │ oversees
        ┌────────────┼────────────┐
        ▼            ▼            ▼
   [Tenant A]   [Tenant B]   [Tenant C]
   SMP N 1      SMP IT        SMA UII
   Srandakan    Syuhada       Yogyakarta
        │            │            │
        ▼            ▼            ▼
  workspace-   workspace-   workspace-
  smpsransa    syuhada      smauii
  (private)    (private)    (private)
```

Each workspace is a **seed** — an independent, self-contained unit that can:
1. Run standalone (the institution manages itself)
2. Plug back into the orchestrator for unified oversight

`workspace-access-api` is the **gateway** that enforces who can enter each workspace.

---

## The Problem

Simply adding GitHub collaborators breaks down when:

- A contractor should access Project A but not Project B
- A supervisor needs read-only visibility, not deploy access
- An external auditor needs temporary, expiring access
- Access should reflect the org chart, not just GitHub teams
- You need a clear trail of who requested and who approved
- The orchestrator needs cross-tenant visibility without exposing tenant internals

---

## How It Works

```
User requests access
      ↓
workspace-access-api
  → verify identity (GitHub OAuth)
  → resolve role from org membership
  → check role ↔ workspace correlation
  → if authorized: grant repo access via GitHub API
  → log to audit trail
      ↓
User receives collaborator invite
```

---

## Quick Start

```bash
git clone https://github.com/saristek/workspace-access-api
cd workspace-access-api
bun install
cp .dev.vars.example .dev.vars
# fill in your tokens
bun run dev
```

---

## API Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | `/request` | GitHub token | Request workspace access |
| `GET` | `/status/:username` | public | Check request status |
| `POST` | `/approve/:username` | admin token | Approve a request |
| `POST` | `/revoke/:username` | admin token | Revoke access |
| `GET` | `/members` | admin token | List authorized members |
| `GET` | `/audit` | orchestrator token | Cross-tenant audit log |

---

## Deployment Options

| Mode | Stack | Use Case |
|------|-------|----------|
| Cloudflare Workers | Hono + KV | Lightweight, zero-infra |
| Self-hosted | Docker + SQLite/Postgres | Full control, LDAP integration |
| Orchestrator | Multi-tenant Docker Compose | Agency managing multiple clients |

---

## Documentation

- [Philosophy & Vision](docs/philosophy.md)
- [Architecture](docs/architecture.md)
- [Role System](docs/roles.md)
- [Self-hosted / Docker](docs/self-hosted.md)
- [Roadmap](docs/roadmap.md)

---

## Credits

Conceived and architected by **[sandikodev](https://github.com/sandikodev)** — founder of [PT Koneksi Jaringan Indonesia](https://konxc.space).

---

## License

MIT
