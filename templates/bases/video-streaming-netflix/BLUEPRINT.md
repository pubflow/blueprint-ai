---
schema: pubflow-blueprint/v3
template_id: video-streaming-netflix
template_mode: blueprint_base
available_modes: ["blueprint_base", "full_pack"]
title: StreamVault — Multi-Profile Video Streaming Platform (Netflix Archetype)
scope: project
primary_app_type: native
schema_version: "2026-10-14"
---

# BLUEPRINT: StreamVault — Multi-Profile Video Streaming Platform

> **Blueprint Template**: `video-streaming-netflix` (`templates/bases/video-streaming-netflix/`)  
> **Goal**: Deliver adaptive HLS video streaming across Web TV and Mobile with household profiles, parental maturity gates, concurrent stream enforcement, and studio content ingestion.  
> **Summary**: Coordinated Catalog & Playback API (`app:streaming-api`), Web & Smart TV Portal (`app:web-tv`), and Mobile Companion App (`app:mobile-player`) sharing `Flowless` managed identity and a single-store cache (Redis when `REDIS_URL` is set, otherwise local LRU) in front of PostgreSQL.

---

## 1. Ways to Build with This Blueprint Template

1. **Pure `Blueprint Base` (`templates/bases/video-streaming-netflix/`)**:
   - Use these 8 Markdown files + `.blueprint.ir.json` as your architectural contract in any IDE or agent (`Cursor`, `Claude Code`, `Codex`, or Pubflow).
2. **`Blueprint Base` with Swappable Framework in `apps` ([`03-apps-and-architecture.md`](./03-apps-and-architecture.md))**:
   - Comes pre-configured with `node-backend` (API), `nextjs` (Web), and `react-native` (Mobile).
   - You can **swap any framework** in `03-apps-and-architecture.md` (for example, switch `app:streaming-api` to `go-backend`, `python-backend`, `rust-backend`, or `elixir-backend`, or `app:web-tv` to `react`) and generate the project from this Base while keeping all roles, policies, database tables, and API contracts identical.
3. **`Full Pack` (`templates/full-packs/video-streaming-netflix-full-pack/`)**:
   - Clone the pre-built multi-repository system (`netflix-streaming-api-node`, `netflix-web-tv-nextjs`, `netflix-mobile-expo` + `/blueprint`) ready to run immediately.

---

## 2. System Topology Map

```mermaid
flowchart LR
    subgraph Roles ["User Roles (02-roles-and-policies.md)"]
        RSub["role:subscriber_owner\n(user_type: subscriber)"]
        RProf["role:profile_viewer\n(user_type: viewer)"]
        RAdmin["role:content_admin\n(user_type: admin)"]
    end

    subgraph Screens ["Web & Mobile Screens (06-ui-screens-and-flows.md)"]
        SProfiles["screen:profile_switcher\n(Web + Mobile)"]
        SBillboard["screen:home_billboard\n(Web + Mobile)"]
        SPlayer["screen:adaptive_player\n(Web + Mobile)"]
        SStudio["screen:studio_ingest\n(Web Admin)"]
    end

    subgraph API ["Flowfull Streaming API (05-api-contracts.md)"]
        R1["route:get_billboard\nGET /api/v1/catalog/billboard"]
        R2["route:create_profile\nPOST /api/v1/profiles"]
        R3["route:start_playback\nPOST /api/v1/playback/session"]
        R4["route:save_progress\nPOST /api/v1/watch-progress"]
        R5["route:studio_publish\nPOST /api/v1/studio/titles"]
    end

    subgraph TrustAndData ["Flowless Trust + Single-Store Cache + Multi-DB (04-data-model.md)"]
        Flowless["Flowless Identity\nPOST /auth/bridge/validate"]
        Cache["Single Cache Store\nRedis if REDIS_URL, else local LRU (Stream Locks need Redis)"]
        DB[("Database (LibSQL / D1 / PG / MySQL / Cockroach)\nusers (Flowless Core), subscriptions, profiles, titles, episodes, watch_history")]
    end

    RSub --> SProfiles & SBillboard & SPlayer
    RProf --> SBillboard & SPlayer
    RAdmin --> SStudio

    SProfiles --> R2
    SBillboard --> R1
    SPlayer --> R3 & R4
    SStudio --> R5

    R1 & R2 & R3 & R4 & R5 --> Flowless
    R1 & R3 --> Cache
    Cache --> DB
    R2 & R4 & R5 --> DB
```

---

## 3. Complete Blueprint File Index

| File | Architectural Layer | Key Canonical IDs Defined |
|---|---|---|
| **[`01-vision-and-users.md`](./01-vision-and-users.md)** | Product Brief, Personas, Discovery & Features (`P0`–`P2`) | `feat:household_profiles`, `feat:adaptive_hls_player`, `feat:concurrent_stream_guard`, `feat:continue_watching`, `feat:studio_ingest` |
| **[`02-roles-and-policies.md`](./02-roles-and-policies.md)** | User Roles (`user_types`), Security Policies, ABAC & `Flowless` Bridge Contract | `role:subscriber_owner`, `role:profile_viewer`, `role:content_admin`, `policy:maturity_gate`, `policy:concurrent_streams`, `policy:profile_ownership`, `policy:studio_admin_only` |
| **[`03-apps-and-architecture.md`](./03-apps-and-architecture.md)** | Applications, Swappable Frameworks, Stateless Topology & Env Vars | `app:streaming-api`, `app:web-tv`, `app:mobile-player` |
| **[`04-data-model.md`](./04-data-model.md)** | ER Diagram, `Flowless` `users` Anchor, 7-Column SQL-Migrator Tables (`References (FK)` + `Security`), `/schema` Multi-DB Migration & Single-Store Cache | `entity:users`, `entity:subscriptions`, `entity:profiles`, `entity:titles`, `entity:episodes`, `entity:watch_history` |
| **[`05-api-contracts.md`](./05-api-contracts.md)** | HTTP Endpoints, Middlewares, Request/Response Schemas & Error Codes | `route:get_billboard`, `route:create_profile`, `route:start_playback`, `route:save_progress`, `route:studio_publish` |
| **[`06-ui-screens-and-flows.md`](./06-ui-screens-and-flows.md)** | Screen Navigation Graph, Components, UI States & Consumed Routes | `screen:profile_switcher`, `screen:home_billboard`, `screen:adaptive_player`, `screen:studio_ingest` |
| **[`07-build-and-deploy.md`](./07-build-and-deploy.md)** | Deterministic Build Order, ADRs, Risk Register & Self-Hosting Checklist | Build Steps `1`–`7`, ADRs `ADR-01`–`ADR-04` |
| **[`.blueprint.ir.json`](./.blueprint.ir.json)** | Deterministic Machine-Readable IR (`pubflow-blueprint/v3`) | 1:1 Database `blueprint_versions.ir_json` snapshot |

---

## 4. Golden Rules for Coding Agents (`pubflow-architect` Skill)

1. **Progressive Context Loading**: Read only the numbered file (`01`..`07`) required for your current task.
2. **Never Redefine Native Authentication**: `Flowless` owns login, registration, password reset, and 2FA. `app:streaming-api` validates `X-Session-ID` via `POST {FLOWLESS_URL}/auth/bridge/validate` with `X-Bridge-Secret`.
3. **Honor Swapped Frameworks**: If a developer changes `app_type` in `03-apps-and-architecture.md` (e.g., from `node-backend` to `go-backend` or `python-backend`), generate idiomatic code in that target framework while preserving the exact database schema in `04-data-model.md` and HTTP route contracts in `05-api-contracts.md`.
4. **Enforce Every Policy**: Never implement a route in `05-api-contracts.md` without its mapped `policy:*` guard from `02-roles-and-policies.md`.
