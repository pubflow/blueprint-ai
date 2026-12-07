# 01 — Vision, Target Users & Feature Backlog (`video-streaming-netflix`)

> **Maps to `ir_json`**: `product_brief`, `discovery_answers`, `features`

---

## 1. Product Brief

### Problem Statement
Independent media networks, niche streaming services, and creator collectives need a Netflix-caliber Subscription Video on Demand (SVOD) platform across Web/Smart TV and Mobile. When built with unguided AI prompts, teams end up with hardcoded video URLs anyone can scrape, broken household profile isolation, missing parental maturity checks, and zero enforcement of concurrent stream limits per subscription tier.

### Value Proposition
**StreamVault** provides a complete, multi-application video streaming architecture out of the box:
- **Household Multi-Profile Isolation**: Up to 5 profiles per subscriber account, each with its own maturity rank (`G`, `PG`, `PG-13`, `R`, `TV-MA`), optional 4-digit parental PIN, and isolated watch history.
- **Zero-Leak Signed Playback**: Clients never receive raw storage bucket URLs; playback requires passing maturity and concurrent-stream policy gates to receive a short-lived signed HLS manifest token.
- **Cross-Device Continuity**: Sub-second *"Continue Watching"* synchronization between `app:web-tv` and `app:mobile-player`.

### Target Users
1. **Account Owners (`role:subscriber_owner`)**: Paying subscribers who manage their plan tier (`Basic`, `Standard`, `Premium`), create household profiles, and configure Kids mode / parental PINs.
2. **Household Viewers (`role:profile_viewer`)**: Family members browsing age-appropriate catalogs and streaming across Web TV and Mobile.
3. **Studio Content Admins (`role:content_admin`)**: Media operations staff uploading HLS master manifests, poster artwork, seasons/episodes, and maturity ratings.

### Success Metrics
- **Catalog Billboard P95 Latency**: `< 50ms` via the single-store cache (Redis).
- **Playback Session Authorization P95**: `< 120ms` including `Flowless` Bridge Validation and Redis concurrent stream lock check.
- **Security Invariant**: `0` unsigned HLS manifest URLs exposed to unauthenticated or maturity-restricted profiles.

---

## 2. Architectural Discovery Decisions (`discovery_answers`)

| Discovery Question | Architectural Answer |
|---|---|
| **Who owns authentication & MFA?** | `Flowless` Managed Identity. Clients hold only an opaque `sessionId` and pass `X-Session-ID` + `X-Profile-ID` to `app:streaming-api`. |
| **How are maturity ratings enforced?** | Numeric rank (`10 = G/TV-Y`, `20 = PG`, `30 = PG-13/TV-14`, `40 = R/TV-MA`). Enforced at both SQL query level (`WHERE maturity_rank <= profile.max_maturity_rank`) and playback token issuance (`policy:maturity_gate`). |
| **How are concurrent stream limits enforced across stateless API instances?** | Redis lease keys (`stream_lease:{account_user_id}:{lease_id}`) with a `60s` TTL renewed by the `POST /api/v1/watch-progress` heartbeat every `15s` (`policy:concurrent_streams`). |
| **What happens if Redis is temporarily unreachable?** | The API reads from PostgreSQL for the affected requests (no parallel local LRU, per `pubflow-performance-cache`) so catalog browsing and playback continue without downtime. |

---

## 3. Prioritized Feature Matrix (`features`)

| Feature ID | Name | Priority | Allowed Roles | Mapped Screens & Routes | Description |
|---|---|---|---|---|---|
| `feat:household_profiles` | **Household Profile Switcher & Parental Controls** | `P0` | `role:subscriber_owner`, `role:profile_viewer` | `screen:profile_switcher` $\rightarrow$ `route:create_profile` | Create up to 5 profiles per account, toggle Kids flag (`max_maturity_rank = 20`), and set a 4-digit PIN lock. |
| `feat:maturity_filtered_billboard` | **Maturity-Filtered Billboard & Genre Rows** | `P0` | `role:subscriber_owner`, `role:profile_viewer` | `screen:home_billboard` $\rightarrow$ `route:get_billboard` | Hero trailer billboard + *"Continue Watching"* + genre carousels automatically filtered by the active profile's `max_maturity_rank`. |
| `feat:concurrent_stream_guard` | **Signed HLS Playback & Concurrent Stream Guard** | `P0` | `role:subscriber_owner`, `role:profile_viewer` | `screen:adaptive_player` $\rightarrow$ `route:start_playback` | Verifies active subscription, checks maturity rank, acquires a Redis stream slot (`1`, `2`, or `4` max streams), and issues a 2-hour signed HLS URL. |
| `feat:continue_watching` | **Cross-Device Watch Progress Heartbeat** | `P0` | `role:subscriber_owner`, `role:profile_viewer` | `screen:adaptive_player` $\rightarrow$ `route:save_progress` | Saves `position_sec` every 15 seconds, refreshes the active Redis stream lease, and marks episodes `completed` at `>= 92%` duration. |
| `feat:studio_ingest` | **Studio Title & Episode Publishing Console** | `P1` | `role:content_admin` | `screen:studio_ingest` $\rightarrow$ `route:studio_publish` | Admin interface to register movies/series, assign `maturity_rank`, attach HLS master keys, and invalidate catalog cache keys on publish. |
| `feat:offline_mobile_downloads` | **Mobile Offline Download Queue** | `P2` | `role:subscriber_owner`, `role:profile_viewer` | `screen:adaptive_player` (`app:mobile-player`) | Allows Standard/Premium subscribers on `app:mobile-player` to cache encrypted HLS segments locally on device. |
