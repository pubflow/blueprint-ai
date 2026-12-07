---
schema: pubflow-blueprint/v3
template_id: b2b-saas-multitenant
template_mode: blueprint_base
available_modes: ["blueprint_base", "full_pack"]
title: TenantCore — Multi-Tenant B2B SaaS, RBAC & Field Operations (B2B SaaS Blueprint Base)
scope: project
primary_app_type: native
schema_version: "2026-10-14"
---

# BLUEPRINT: TenantCore — Multi-Tenant B2B SaaS & Operations

> **Blueprint Template**: `b2b-saas-multitenant` (`templates/bases/b2b-saas-multitenant/`)  
> **Ways to Build**:  
> - **Pure `Blueprint Base`**: Use `/blueprint/*.md` as the architectural contract in any IDE or agent.  
> - **`Blueprint Base` (Swappable Framework in `apps`)**: Default stack (`Next.js` + `React Native` + `Node.js/Hono`), swappable in `apps` to `Go`, `Python`, `Rust`, `Elixir`, or `React` to generate on demand.  
> - **`Full Pack`**: Pre-built repositories (`tenant-portal-nextjs` + `field-mobile-expo` + `core-api-node` + `Flowless` Auth) ready to clone and run.

---

## 1. System Topology Map

```mermaid
flowchart LR
    subgraph Roles ["Organization Roles (02-roles-and-policies.md)"]
        ROwner["role:org_owner"]
        RManager["role:ops_manager"]
        RTech["role:field_member"]
        RAuditor["role:compliance_auditor"]
    end

    subgraph Screens ["Web & Mobile Screens (06-ui-screens-and-flows.md)"]
        SDash["screen:tenant_command_center"]
        SApprovals["screen:work_order_approvals"]
        SMobileJob["screen:mobile_assigned_jobs"]
        SAudit["screen:immutable_audit_log"]
    end

    subgraph Routes ["Flowfull Multi-Tenant API (05-api-contracts.md)"]
        B1["GET /api/v1/orgs/:orgId/work-orders"]
        B2["PATCH /api/v1/orgs/:orgId/work-orders/:id/status"]
        B3["POST /api/v1/orgs/:orgId/work-orders/:id/approve"]
        B4["GET /api/v1/orgs/:orgId/audit-logs"]
    end

    subgraph DataLayer ["Flowless + Single-Store Cache + Multi-DB (04-data-model.md)"]
        Flowless["Flowless Bridge Validation"]
        Cache["Single Cache Store (Tenant Membership)"]
        DB[("Multi-DB: users (Flowless Core), organizations, memberships, work_orders, audit_logs")]
    end

    ROwner & RManager --> SDash & SApprovals
    RTech --> SMobileJob
    ROwner & RAuditor --> SAudit

    SDash --> B1
    SMobileJob --> B2
    SApprovals --> B3
    SAudit --> B4

    B1 & B2 & B3 & B4 --> Flowless
    B1 & B2 & B3 & B4 --> Cache
    Cache --> DB
```

---

## 2. Apps, Swappable Frameworks & Full Pack Repos (`03-apps-and-architecture.md`)

| App ID | Surface Role | Default Framework | Swappable Frameworks (Swap & Generate from Base) | Pre-Built Full Pack Repo |
|---|---|---|---|---|
| `app:core-api` | `backend` | `node-backend` (Node.js + Hono) | `node-backend`, `go-backend`, `python-backend`, `rust-backend`, `elixir-backend` | `pubflow-templates/b2b-saas-core-api-node` |
| `app:tenant-portal` | `web` | `nextjs` (Next.js App Router) | `nextjs`, `react` | `pubflow-templates/b2b-saas-portal-nextjs` |
| `app:field-mobile` | `mobile` | `react-native` (Expo) | `react-native` | `pubflow-templates/b2b-saas-field-mobile-expo` |

---

## 3. User Roles & Security Policies (`02-roles-and-policies.md`)

| Role ID | User Type | Auth Level | Permissions | Description |
|---|---|---|---|---|
| `role:org_owner` | `org_owner` | `authenticated_mfa` | `org:admin`, `members:manage`, `orders:approve`, `audit:read` | Full tenant administrator with billing, member management, and audit access. |
| `role:ops_manager` | `manager` | `authenticated` | `orders:assign`, `orders:approve`, `orders:read_all` | Assigns work orders to field technicians and approves high-cost estimates. |
| `role:field_member` | `technician` | `authenticated` | `orders:read_assigned`, `orders:update_assigned` | Mobile field technician who can view and update only jobs assigned to them. |
| `role:compliance_auditor` | `auditor` | `authenticated` | `orders:read_all`, `audit:read` | Read-only compliance role with zero mutation permissions. |

### Active Security Policies ("The AI Policy Counsel")
- **`policy:strict_tenant_isolation`**: Enforced on every `/api/v1/orgs/:orgId/*` route. Verifies active membership in `memberships(org_id, user_id)` (cached `15s` in the single active cache store) and scopes every SQL query by `WHERE org_id = $1`.
- **`policy:assigned_technician_only`**: Enforced on `PATCH /api/v1/orgs/:orgId/work-orders/:id/status`. If actor has `role:field_member`, requires `work_order.assigned_to_user_id == req.user.id`.
- **`policy:immutable_audit_trail`**: Every state transition inserts an append-only row into `entity:audit_logs` inside the same database transaction.

---

## 4. Data Model (`Flowless` `users` Anchor + Multi-DB `/schema`) (`04-data-model.md`)

- **`entity:users` (`origin: flowless_core`)**: Canonical 27-column `Flowless` base table (`id TEXT PRIMARY KEY`, `email` [`sensitive (pii)`], `user_type`, `password_hash` [`hashed (never_return)`], etc. from `pubflow.com/schema`).
- **`entity:organizations`**: `id TEXT PK`, `slug TEXT UNIQUE`, `owner_user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE`, `sso_key_vault_ref TEXT` [`managed (external_vault)`].
- **`entity:memberships`**: `id TEXT PK`, `org_id TEXT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE`, `user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE`, `role TEXT` (`'org_owner' | 'ops_manager' | 'field_member' | 'compliance_auditor'`).
- **`entity:work_orders`**: `id TEXT PK`, `org_id TEXT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE`, `assigned_to_user_id TEXT NULL REFERENCES users(id) ON DELETE SET NULL`, `status TEXT`, `estimate_cents INTEGER`.
- **`entity:audit_logs`**: `id TEXT PK`, `org_id TEXT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE`, `actor_user_id TEXT NOT NULL REFERENCES users(id) ON DELETE RESTRICT`, `action TEXT`, `ip_address TEXT` [`sensitive (pii)`], `created_at TIMESTAMP`.

