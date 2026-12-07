# 07 — Build Sequence, Architectural Decisions & Deployment (`video-streaming-netflix`)

> **Maps to `ir_json`**: `build_plan`, `deployment_plan`, `decisions`, `risks`  
> **Enforced via Skills**: `pubflow-architect` + `pubflow-ecosystem` + `pubflow-performance-cache`

---

## 1. Deterministic Build Sequence (`build_plan`)

Whether generating from this `Blueprint Base` (using the default frameworks or after swapping a framework in [`03-apps-and-architecture.md`](./03-apps-and-architecture.md)) or customizing the `Full Pack`, execute these steps in order:

1. **Step 1 — Scaffold Applications & Environment Contract**:
   - Initialize `app:streaming-api` (default `node-backend`, or swapped `go-backend` / `python-backend` / `rust-backend` / `elixir-backend`), `app:web-tv` (`nextjs` or `react`), and `app:mobile-player` (`react-native`).
   - Configure `FLOWLESS_URL`, `BRIDGE_VALIDATION_SECRET`, `DATABASE_URL`, `REDIS_URL`, and `HLS_SIGNING_SECRET` per `03-apps-and-architecture.md`.
2. **Step 2 — Database Schema & Indexes (`04-data-model.md`)**:
   - Create migrations for `subscriptions`, `profiles`, `titles`, `episodes`, and `watch_history` along with all 5 performance indexes.
   - Seed initial sample catalog titles across maturity ranks (`10 = G`, `20 = PG`, `30 = PG-13`, `40 = TV-MA`).
3. **Step 3 — `Flowless` Bridge Validation & Single-Store Cache (`02` & `04`)**:
   - Implement the single-store cache from `pubflow-performance-cache`: Redis when `REDIS_URL` is set (required for multi-instance stream leases), otherwise local LRU. PostgreSQL stays the source of truth; on a Redis error, read from the database for that request.
   - Implement `requireAuth`, `requireUserType`, and `resolveHouseholdProfile` (`X-Profile-ID` scoped by `account_user_id = req.user.id`).
4. **Step 4 — Security Policy Guards (`02-roles-and-policies.md`)**:
   - Implement `policy:profile_ownership`, `policy:maturity_gate`, `policy:concurrent_streams` (Redis lease keys `stream_lease:{account_user_id}:{lease_id}` with `60s` TTL), and `policy:studio_admin_only`.
5. **Step 5 — Backend API Routes (`05-api-contracts.md`)**:
   - Implement `GET /api/v1/profiles`, `POST /api/v1/profiles`, `GET /api/v1/catalog/billboard`, `POST /api/v1/playback/session`, `POST /api/v1/watch-progress`, and `POST /api/v1/studio/titles`.
6. **Step 6 — Web & Smart TV Portal (`app:web-tv` — `06-ui-screens-and-flows.md`)**:
   - Build `screen:profile_switcher`, `screen:home_billboard`, `screen:adaptive_player` (with `hls.js` + 15s progress heartbeat + `429 STREAM_LIMIT_REACHED` modal), and `screen:studio_ingest`.
7. **Step 7 — Mobile Companion App (`app:mobile-player` — `06-ui-screens-and-flows.md`)**:
   - Build mobile `screen:profile_switcher`, `screen:home_billboard`, and `screen:adaptive_player` sharing the exact `X-Session-ID` and `X-Profile-ID` headers.

---

## 2. Architectural Decision Records (`decisions`)

- **`ADR-01` (`Flowless` Opaque Session + `X-Profile-ID` Header)**:
  - *Decision*: `Flowless` authenticates the account holder (`X-Session-ID`), while the active household sub-profile is passed in `X-Profile-ID` and verified against `profiles.account_user_id == req.user.id`.
  - *Why*: Avoids creating separate email/password credentials for children or household members while keeping per-profile watch history and maturity ratings strictly isolated on the server.
- **`ADR-02` (Redis Lease Keys with 15s Heartbeat for Concurrent Streams)**:
  - *Decision*: Track active streams using expiring Redis keys (`TTL = 60s`) refreshed every `15s` by `POST /api/v1/watch-progress` instead of permanent database booleans.
  - *Why*: If a user closes their browser tab or loses mobile connectivity without clicking "Stop", the stream slot automatically releases within 60 seconds without manual support intervention.
- **`ADR-03` (Short-Lived HMAC-Signed HLS Manifests)**:
  - *Decision*: Store only internal `hls_master_key` / `hls_manifest_key` paths in PostgreSQL and issue signed CDN URLs (`exp = +2h`) only inside `POST /api/v1/playback/session`.
  - *Why*: Prevents direct hotlinking and guarantees every playback session passes `policy:maturity_gate` and `policy:concurrent_streams`.
- **`ADR-04` (Swappable Framework Contract in `03-apps-and-architecture.md`)**:
  - *Decision*: Keep all domain rules in `02`, `04`, and `05` independent of the backend runtime so teams can swap `node-backend` for `go-backend`, `python-backend`, `rust-backend`, or `elixir-backend`.

---

## 3. Risk Register & Mitigations (`risks`)

| Risk | Impact | Mitigation |
|---|---|---|
| **Orphaned stream locks when client crashes** | Subscriber locked out of starting a new stream | Redis lease keys expire automatically after `60s` without a heartbeat; starting playback on the same `(profile_id, device_id)` reuses the existing lease key. |
| **Redis cluster transient network blip** | Billboard or playback authorization could fail | The cache layer catches Redis errors and reads from PostgreSQL for that request, without switching on a parallel local LRU (`watch_history.updated_at > now() - interval '60 seconds'`). |
| **Client spoofing `account_user_id` or `maturity_rank`** | Privilege escalation or Kids profile bypass | `app:streaming-api` never reads `account_user_id` or `max_maturity_rank` from client payloads on read/play routes; both are resolved server-side from `req.user.id` and `profiles`. |
