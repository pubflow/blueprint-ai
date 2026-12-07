# `@pubflow/blueprint-ai` — Make your coding agent build apps built on trust

> **Apps built on trust.** Secure-by-default skills and `Blueprint Templates` that make Cursor, Claude Code, and Codex plan first and get login, roles, and permissions right.  
> Official repository for **Pubflow Modular AI Agent Skills (`skills/`)** and **`Blueprint Templates` (`templates/bases/` & `templates/full-packs/`)** for `Cursor`, `Claude Code`, `Codex`, and **Pubflow Platform**.

---

## 1. Why `@pubflow/blueprint-ai` Exists

Most apps are built with AI now, and most AI-built apps ship with broken security: open databases, missing permissions, admin routes anyone can call. AI coding tools (`Cursor`, `Claude Code`, `Codex`, and browser builders) generate files fast, but without a plan they improvise authentication, scatter permissions, invent incompatible database tables, and break contracts between Web, Mobile, and Backend applications.

These skills give your agent an **AI architect role**: plan the app first (`/blueprint`), then build it secure by default — with one login that can power any number of apps, on most databases, in any language.

`@pubflow/blueprint-ai` equips any developer or AI coding agent with two unified capabilities:

1. **Modular AI Agent Skills (`skills/`)**:
   - Instead of stuffing thousands of lines into a single prompt that overflows an LLM's context window, `@pubflow/blueprint-ai` provides **4 focused Agent Skills** (plus the draft `pubflow-trust-check` audit skill) that any coding agent can load on demand:
     - **`pubflow-architect`**: Designs, validates, and enforces `/blueprint/*.md` (`BLUEPRINT.md` + `01` through `07`), swaps frameworks in `03-apps-and-architecture.md`, and generates multi-dialect SQL migrations (`/schema`).
     - **`pubflow-ecosystem`**: Teaches agents the complete Pubflow Ecosystem (`Flowless` Auth & Module Hub at `pubflow.com/modules`, canonical `users` & module schemas at `pubflow.com/schema`, the `pubflow` / `pbfl` CLI at `pubflow.com/cli`, `Flowfull Clients` & UI adapters like `@pubflow/react` for React/Next.js and `@pubflow/react-native`, and `Starter Kits` at `pubflow.com/library`).
     - **`pubflow-security-and-policies`**: Acts as the AI Security & Policy Counsel — translating `02-roles-and-policies.md` into route middlewares (`public`, `optionalAuth`, `requireAuth`, `requireUserType`, `requirePermission`), ABAC ownership checks, and 5-tier column security (`standard`, `sensitive (pii)`, `hashed (never_return)`, `encrypted (server_only)`, `managed (external_vault)`).
     - **`pubflow-performance-cache`**: Uses **one cache store** — Redis when `REDIS_URL` is set, otherwise a process-local LRU (or the language equivalent). Never both at once. The database stays the source of truth.
2. **`Blueprint Templates` (`templates/bases/` & `templates/full-packs/`) — Three Ways to Build**:
   - **Pure `Blueprint Base` (`templates/bases/`)**: Start from the architectural floor plan (`/blueprint/*.md` + `.blueprint.ir.json`) with user roles, security policies, canonical `Flowless` `users` + domain data models, API contracts, and UI screens — independent of any specific framework.
   - **`Blueprint Base` with Swappable Framework in `apps` (`templates/bases/`)**: Each `Blueprint Base` specifies a recommended default framework per application in `03-apps-and-architecture.md` (e.g., `nextjs`, `react-native`, `node-backend`), **while allowing you to swap any framework to the one you prefer** (e.g., switch the backend to `go-backend`, `python-backend`, `rust-backend`, or `elixir-backend`, or web to `react` / `native`) and let the AI generate the project from the Base.
   - **`Full Pack` (`templates/full-packs/`)**: The complete, pre-built multi-repository system (Frontend Web repo + Mobile App repo + Backend API repo + `Flowless` Auth + `/blueprint`) ready to clone, run, and deploy immediately without generating from scratch.

---

## 2. Repository Structure

```txt
blueprint-ai/
├── package.json
├── README.md
├── skills/
│   ├── pubflow-architect/
│   │   └── SKILL.md                   # Skill 1: Create, validate & enforce /blueprint/*.md, swap apps & /schema SQL
│   ├── pubflow-ecosystem/
│   │   └── SKILL.md                   # Skill 2: Flowless Auth & Modules, CLI (pubflow/pbfl), Clients, Starters & HTTP Bridge
│   ├── pubflow-security-and-policies/
│   │   └── SKILL.md                   # Skill 3: The AI Security Counsel (roles, RBAC/ABAC, 5-tier column security)
│   └── pubflow-performance-cache/
│       └── SKILL.md                   # Skill 4: One cache — Redis if REDIS_URL, else local LRU
└── templates/
    ├── bases/                         # Blueprint Bases (/blueprint/*.md + .blueprint.ir.json)
    │   ├── video-streaming-netflix/   # Complete 9-file reference Blueprint Base (Netflix SVOD)
    │   │   ├── BLUEPRINT.md
    │   │   ├── 01-vision-and-users.md
    │   │   ├── 02-roles-and-policies.md
    │   │   ├── 03-apps-and-architecture.md
    │   │   ├── 04-data-model.md
    │   │   ├── 05-api-contracts.md
    │   │   ├── 06-ui-screens-and-flows.md
    │   │   ├── 07-build-and-deploy.md
    │   │   └── .blueprint.ir.json
    │   ├── music-streaming-spotify/
    │   ├── creator-hub-youtube/
    │   └── b2b-saas-multitenant/
    └── full-packs/                    # Pre-built multi-repository Full Blueprint Packs
        ├── README.md
        └── video-streaming-netflix-full-pack/
            ├── README.md
            └── pack.manifest.json
```

---

## 3. How `Blueprint Templates` Work: `Blueprint Base` vs. Swappable Framework vs. `Full Pack`

```mermaid
flowchart TD
    Catalog["Blueprint Templates Catalog\n(Netflix, Spotify, YouTube, B2B SaaS)"]

    Catalog --> BaseAgnostic["Blueprint Base (Pure Architecture)\nRoles, Policies, Flowless users + Data Model, APIs & Screens\nin /blueprint/*.md + .blueprint.ir.json"]
    Catalog --> BaseSwappable["Blueprint Base + Swappable Framework in 'apps'\nIncludes default stack (e.g. Next.js + Expo + Node.js).\nSwap any framework (e.g. Backend -> Go, Python, Rust, Elixir)\nand generate the apps from the Base."]
    Catalog --> FullPack["Full Pack (templates/full-packs/)\nPre-built repositories (Frontend + Mobile + Backend + /blueprint)\nready to clone and run immediately."]
```

---

## 4. Which Skill Should Your Agent Use?

| Skill Folder | When to Load It | Works Standalone? |
|---|---|---|
| **`skills/pubflow-architect`** | When designing a new system, starting from a `Blueprint Base`, swapping a framework in `03-apps-and-architecture.md`, generating a multi-database `schema.sql` migration (`/schema`), or verifying that code matches `/blueprint/*.md`. | **Yes** (Works on any stack or repo) |
| **`skills/pubflow-ecosystem`** | When integrating `Flowless` authentication and `Flowless Modules` (`two_factor`, `blog`, `post-types`, `onboarding`), using the `pubflow` (`pbfl`) CLI, installing `Flowfull Clients` (`@pubflow/react` for React & Next.js, `@pubflow/react-native`, `@pubflow/flowfull-client`, Python/Go/Rust/Elixir SDKs), or scaffolding `Starter Kits` and `Full Packs`. | Uses `Flowless` & `Flowfull` contracts |
| **`skills/pubflow-security-and-policies`** | When translating `02-roles-and-policies.md` into route middlewares (`public`, `optionalAuth`, `requireAuth`, `requireUserType`, `requirePermission`), ABAC resource ownership checks, and 5-tier column security (`standard`, `sensitive (pii)`, `hashed (never_return)`, `encrypted (server_only)`, `managed (external_vault)`). | **Yes** (Works with `Flowless` or custom auth) |
| **`skills/pubflow-performance-cache`** | When adding cache or rate limits. **One store only:** Redis if `REDIS_URL` is set, local LRU if it is not. Never both at the same time. | **Yes** (Universal backend engineering pattern) |

---

## 5. Install the Skills

Installing `pubflow/blueprint-ai` copies **all skills** (4 core + draft `pubflow-trust-check`). You do not pick one at install time unless you pass `--skill`.

### skills.sh

Run this in your project folder, then follow the prompts. It installs the skills into the directory your tool uses (Cursor, Claude Code, Codex, and others via `.agents/skills/`):

```bash
npx skills add pubflow/blueprint-ai
```

Update later with:

```bash
npx skills update blueprint-ai
```

Install a single skill:

```bash
npx skills add pubflow/blueprint-ai --skill pubflow-ecosystem
```

### Claude Code

In the Claude Code chat, add this marketplace (this is the Pubflow repo, not Impeccable):

```text
/plugin marketplace add pubflow/blueprint-ai
```

Open `/plugin`, choose Discover, and install **blueprint-ai**. That one plugin installs every skill in `skills/`. Reload Claude Code.

### What gets installed vs what the agent reads

The install puts all skill folders on disk. On each message the agent does not read every file. Each `SKILL.md` starts with a short `description`. Cursor and Claude Code show the model those summaries, and the model opens the full file only when your request matches (design a blueprint, wire Flowless, lock down a route, add cache, or run a Trust Check).

You can also force one skill with a slash command:

| Command | When to type it |
|---|---|
| `/pubflow-architect` | Design or check `/blueprint`, swap a framework in `apps`, or generate `schema.sql`. |
| `/pubflow-ecosystem` | Wire Flowless, modules, the `pubflow` / `pbfl` CLI, or a Flowfull client. |
| `/pubflow-security-and-policies` | Turn roles into middlewares, ownership checks, and the 5-level `Security` column. |
| `/pubflow-performance-cache` | Add cache or rate limits. Redis if `REDIS_URL` is set, local LRU if it is not. Never both. |
| `/pubflow-trust-check` | Audit an existing app (draft): is it safe for your users? |

`/pubflow init` is the **CLI** (`npx pubflow init`), not a skill. Do not use it to load these skills.

### Available skills

| Skill | When to use it | What it gives the agent |
|---|---|---|
| `pubflow-architect` | Designing or checking a system | Creates and validates `/blueprint` (`BLUEPRINT.md` + `01`–`07`), swaps the framework in `apps`, and generates multi-database `schema.sql`. |
| `pubflow-ecosystem` | Wiring Pubflow into an app | `Flowless` auth and modules (`two_factor`, `blog`, `post-types`, `onboarding`), the `pubflow` / `pbfl` CLI, `Flowfull` clients (`@pubflow/react` for React and Next.js, `@pubflow/react-native`, language SDKs), and starter kits. |
| `pubflow-security-and-policies` | Locking down routes and data | Route middlewares (`public`, `optionalAuth`, `requireAuth`, `requireUserType`, `requirePermission`), ABAC ownership checks, and the 5-level `Security` column. |
| `pubflow-performance-cache` | Adding cache or rate limits | **One cache store:** Redis when `REDIS_URL` is set, local LRU when it is not. Never both at the same time. |
| `pubflow-trust-check` *(draft)* | "Is my app safe to launch?" | Read-only audit of any AI-built app: auth, permissions, data exposure, secrets. Severity-ranked report + "Fix it with Pubflow" plan. |

### Copy by hand

If you already have this repository locally:

```bash
mkdir -p .agents/skills
cp -r skills/* .agents/skills/

# Optional: start from a Blueprint Base
cp -r templates/bases/video-streaming-netflix ./blueprint
```

Cursor also reads `.cursor/skills/` if you prefer that folder.

### Pubflow CLI (apps, not skills)

`npx skills` installs these architect skills. The Pubflow CLI (`pubflow` / `pbfl`) creates apps and wires clients:

```bash
npx pubflow init
npx pubflow add context --all
npx pubflow add env
npx pubflow add client react
npx pubflow add middleware
```
