# 03 — Coordinated Applications, Swappable Frameworks & Architecture (`video-streaming-netflix`)

> **Maps to `ir_json`**: `apps`, `full_pack`, `architecture`, `resources`, `integrations`  
> **Enforced via Skills**: `pubflow-architect` + `pubflow-ecosystem` + `pubflow-performance-cache`

---

## 1. Coordinated Applications & Swappable Frameworks (`apps`)

This `Blueprint Base` defines three coordinated application surfaces. Each surface specifies a **Default Framework** so you can generate immediately, plus **Swappable Frameworks** if you prefer to generate the project in another language or framework while keeping the exact same contracts in `02`, `04`, `05`, and `06`:

| App ID | Name | Surface Role | Default Framework (`app_type`) | Swappable Frameworks (Swap & Generate from Base) | Full Pack Pre-Built Repo (`full_pack_repo`) | Core Responsibility |
|---|---|---|---|---|---|---|
| `app:streaming-api` | **Catalog & Playback API** | `backend` | `node-backend` *(Node.js + TypeScript + Hono)* | `node-backend`, `go-backend`, `python-backend`, `rust-backend`, `elixir-backend` | `pubflow-templates/netflix-streaming-api-node` | Validates `Flowless` sessions via HTTP Bridge Validation, enforces maturity & concurrent stream policies, manages the single-store cache (Redis or local LRU), and signs HLS playback URLs. |
| `app:web-tv` | **Web & Smart TV Portal** | `web` | `nextjs` *(Next.js App Router + Tailwind + HLS.js)* | `nextjs`, `react` | `pubflow-templates/netflix-web-tv-nextjs` | Household profile switcher, auto-playing hero billboard, adaptive HLS video player, and Studio Admin ingest console. |
| `app:mobile-player` | **Mobile Companion App** | `mobile` | `react-native` *(Expo + NativeWind + expo-av)* | `react-native` | `pubflow-templates/netflix-mobile-expo` | Mobile catalog browsing, picture-in-picture HLS playback, 15s progress heartbeats, and offline downloads queue. |

---

## 2. How to Swap a Framework in This `Blueprint Base`

Because the Pubflow Trust Layer (`POST {FLOWLESS_URL}/auth/bridge/validate`), database schema (`04-data-model.md`), and HTTP routes (`05-api-contracts.md`) are 100% language-agnostic:

- **Example — Swapping `app:streaming-api` from `node-backend` to `go-backend` or `python-backend`**:
  1. Change `app_type` on `app:streaming-api` in this file (and `.blueprint.ir.json`) to `"go-backend"` (or `"python-backend"`).
  2. The AI Software Architect (or `Cursor` / `Claude Code` using `skills/pubflow-architect` and `skills/pubflow-ecosystem`) scaffolds the backend on top of the `go-backend` / `python-backend` starter.
  3. All routes (`/api/v1/catalog/billboard`, `/api/v1/playback/session`, `/api/v1/watch-progress`, `/api/v1/studio/titles`) and policies (`policy:maturity_gate`, `policy:concurrent_streams`) remain 100% compatible with `app:web-tv` and `app:mobile-player` without touching a single line of frontend or mobile code.

---

## 3. Stateless Horizontal Scaling Topology (`architecture`)

```mermaid
flowchart TD
    Clients["app:web-tv (Next.js/React) & app:mobile-player (Expo)"] --> LB["Load Balancer (Stateless HTTP Routing)"]
    LB --> API1["app:streaming-api (Instance 1)"]
    LB --> API2["app:streaming-api (Instance 2)"]
    API1 & API2 -->|"POST /auth/bridge/validate"| Flowless["Flowless Managed Identity"]
    API1 & API2 -->|"Single shared cache & stream locks"| Redis[("Redis (REDIS_URL set)")]
    API1 & API2 -->|"Source of truth"| Postgres[("PostgreSQL")]
```

- **Stateless Application Tier**: Neither `app:streaming-api` nor `app:web-tv` stores durable state or sole-source session locks in local memory. Any user request can hit Instance 1 on request A and Instance 2 on request B.
- **Single-Store Cache Resilience** (`pubflow-performance-cache`): Multi-instance deployments run in Redis mode (one shared store). If Redis errors on a request, `app:streaming-api` logs a warning and reads from PostgreSQL for that call — it does not switch on a parallel local LRU. Single-instance deployments without `REDIS_URL` use a process-local LRU only.

---

## 4. Environment Variable Contract (`resources` & `integrations`)

### `app:streaming-api` (`.env` — Server Only)
```env
PORT=3001
FLOWLESS_URL=https://your-instance.flowless.pubflow.com
BRIDGE_VALIDATION_SECRET=fl_bridge_sec_replace_me
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/streamvault
REDIS_URL=redis://localhost:6379
HLS_CDN_BASE_URL=https://cdn.streamvault.example.com
HLS_SIGNING_SECRET=hls_hmac_secret_replace_me
```

### `app:web-tv` (`.env.local`)
```env
# Next.js (or VITE_* if swapped to react)
NEXT_PUBLIC_FLOWLESS_URL=https://your-instance.flowless.pubflow.com
NEXT_PUBLIC_FLOWFULL_API_URL=http://localhost:3001
```

### `app:mobile-player` (`.env`)
```env
EXPO_PUBLIC_FLOWLESS_URL=https://your-instance.flowless.pubflow.com
EXPO_PUBLIC_FLOWFULL_API_URL=http://localhost:3001
```
