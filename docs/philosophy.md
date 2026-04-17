# Philosophy & Vision

## Credits

This idea, architecture, and vision was conceived by **[sandikodev](https://github.com/sandikodev)** — founder of [PT Koneksi Jaringan Indonesia](https://konxc.space) — as part of building a scalable digital backbone for institutions and organizations across Indonesia.

The workspace-as-seed model, the orchestrator-tenant pattern, and the role-as-first-class-citizen philosophy all originate from real operational experience managing multi-site infrastructure for schools, agencies, and digital teams.

> *"Access is a function of identity × role × context — not just membership."*
> — sandikodev

Most access control tools are built around **tools** — who has access to this repo, this server, this dashboard. We think that's backwards.

Access should be built around **people and their relationships** — who they are, what organization they belong to, what role they hold, and how that role correlates to the work at hand.

`workspace-access-api` is built on one core belief:

> **Access is a function of identity × role × context — not just membership.**

---

## The Workspace as a Seed

A workspace is not just a folder of files. It is a **living context** — a structured environment that carries:

- The knowledge of a system (docs, architecture, decisions)
- The tools to operate it (SSH config, scripts, agent guides)
- The rules of engagement (steering, role definitions)
- The history of who did what and why

When a new institution onboards, they don't start from scratch. They **clone a seed** — a workspace template that already knows how to think about hosting, deployment, access, and collaboration.

The seed grows into something specific to that institution. But it can always trace its roots back to the original pattern.

---

## The Orchestrator Model

In a multi-tenant ecosystem, there are two kinds of actors:

**Tenants** — institutions that own their workspace:
- They focus on their own business direction
- They manage their own team and access
- Their workspace is private and self-contained

**Orchestrators** — agencies or platforms that manage multiple tenants:
- They build and maintain the backbone
- They analyze performance, data, and health across tenants
- They have cross-tenant visibility — but not cross-tenant interference
- They are invited in, not forced in

This API enforces that boundary. An orchestrator token gives audit visibility. It does not give deploy access to a tenant's server.

---

## Role as a First-Class Citizen

In most systems, roles are an afterthought — a label attached to a user after the fact.

Here, **role is the primary key of access**:

1. A user has a role within an organization
2. A workspace has a required role for each access level
3. The API checks: does this user's role correlate to this workspace's requirement?
4. If yes — and only if yes — access is granted

No role correlation = no access. Even if you're in the same GitHub org.

---

## Toward OS-Level Integration

The current implementation uses GitHub as the identity provider. But the architecture is designed to grow:

```
Phase 1: GitHub OAuth + GitHub repo access
Phase 2: Self-hosted Docker + local user management
Phase 3: LDAP / Active Directory integration
Phase 4: OS-level user provisioning (useradd, SSH key injection)
Phase 5: Full workspace-as-environment (containerized per user)
```

At scale, a workspace is not just a repo — it is a **provisioned environment** where a user's OS account, SSH access, file permissions, and tool configurations are all derived from their role.

---

## Open Source, But Purposeful

This project is open source because the pattern is universal. Any organization — school, company, NGO, government — can benefit from role-aware workspace access.

But "open" does not mean "unstructured." The philosophy is:

- **Forkable** — take it, adapt it, make it yours
- **Composable** — plug it into your existing identity system
- **Auditable** — every access decision is logged and explainable
- **Reversible** — access can always be revoked cleanly
