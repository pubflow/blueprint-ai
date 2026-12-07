# 05 — API Contracts & Policy Enforcement (`video-streaming-netflix`)

> **Maps to `ir_json`**: `api_plan`  
> **Enforced via Skills**: `pubflow-architect` + `pubflow-security-and-policies` + `pubflow-ecosystem`  
> **Note**: Native authentication endpoints (`/login`, `/register`, `/2fa`, `/password-reset`) are owned by `Flowless` and are intentionally excluded from `app:streaming-api`.

---

## 1. Endpoint Summary Table

| Route ID | Method & Path | Owner App | Auth Middleware | Enforced Policies | Allowed Roles | Purpose |
|---|---|---|---|---|---|---|
| `route:list_profiles` | `GET /api/v1/profiles` | `app:streaming-api` | `requireAuth` | `policy:profile_ownership` | `role:subscriber_owner`, `role:profile_viewer` | Lists household profiles belonging to `req.user.id` (`pin_hash` redacted). |
| `route:create_profile` | `POST /api/v1/profiles` | `app:streaming-api` | `requireAuth` | `policy:profile_ownership` | `role:subscriber_owner` | Creates a household profile (max 5 per account) with maturity rank and optional PIN. |
| `route:get_billboard` | `GET /api/v1/catalog/billboard` | `app:streaming-api` | `requireAuth` | `policy:profile_ownership`, `policy:maturity_gate` | `role:subscriber_owner`, `role:profile_viewer` | Returns featured hero title, *"Continue Watching"* row for `X-Profile-ID`, and maturity-filtered genre rows. |
| `route:start_playback` | `POST /api/v1/playback/session` | `app:streaming-api` | `requireAuth` | `policy:profile_ownership`, `policy:maturity_gate`, `policy:concurrent_streams` | `role:subscriber_owner`, `role:profile_viewer` | Acquires a Redis stream lease and returns a 2-hour signed HLS manifest URL + resume timestamp. |
| `route:save_progress` | `POST /api/v1/watch-progress` | `app:streaming-api` | `requireAuth` | `policy:profile_ownership` | `role:subscriber_owner`, `role:profile_viewer` | 15-second heartbeat that upserts `watch_history` and extends the active Redis stream lease TTL. |
| `route:studio_publish` | `POST /api/v1/studio/titles` | `app:streaming-api` | `requireUserType("admin")` | `policy:studio_admin_only` | `role:content_admin` | Creates/publishes a movie or series and invalidates `catalog:billboard:*` in the active cache store. |

---

## 2. Detailed Route Specifications

### `route:create_profile` — `POST /api/v1/profiles`
- **Headers**: `X-Session-ID: <sessionId>`
- **Request Body**:
  ```json
  {
    "displayName": "Maya",
    "avatarUrl": "https://cdn.streamvault.example.com/avatars/astronaut.png",
    "isKids": false,
    "maxMaturityRank": 30,
    "pin": "4812"
  }
  ```
- **Validation & Security Rules**:
  - Derive `account_user_id` strictly from `req.user.id` (verified by `Flowless`).
  - If `isKids === true`, force `maxMaturityRank = Math.min(maxMaturityRank, 20)`.
  - Reject with `409 PROFILE_LIMIT_EXCEEDED` if `COUNT(*) FROM profiles WHERE account_user_id = req.user.id >= 5`.

---

### `route:get_billboard` — `GET /api/v1/catalog/billboard`
- **Headers**: `X-Session-ID: <sessionId>`, `X-Profile-ID: <profile_uuid>`
- **Response (`200 OK`)**:
  ```json
  {
    "activeProfile": {
      "id": "b7f2c910-81c4-4f92-9a14-0192837465ab",
      "displayName": "Maya",
      "isKids": false,
      "maxMaturityRank": 30
    },
    "heroTitle": {
      "id": "c1a9f001-1122-4334-8556-77889900aabb",
      "slug": "orbital-horizon",
      "title": "Orbital Horizon",
      "synopsis": "A deep-space relay crew discovers a signal older than the solar system.",
      "contentType": "series",
      "maturityLabel": "PG-13",
      "heroBackdropUrl": "https://cdn.streamvault.example.com/backdrops/orbital-horizon.jpg"
    },
    "continueWatching": [
      {
        "titleId": "c1a9f001-1122-4334-8556-77889900aabb",
        "episodeId": "e901a002-3344-4556-9778-112233445566",
        "title": "Orbital Horizon — S1:E3",
        "positionSec": 1420,
        "durationSec": 2700
      }
    ],
    "genreRows": [
      {
        "genre": "sci-fi",
        "label": "Sci-Fi & Cyberpunk",
        "titles": []
      }
    ]
  }
  ```

---

### `route:start_playback` — `POST /api/v1/playback/session`
- **Headers**: `X-Session-ID: <sessionId>`, `X-Profile-ID: <profile_uuid>`
- **Request Body**:
  ```json
  {
    "titleId": "c1a9f001-1122-4334-8556-77889900aabb",
    "episodeId": "e901a002-3344-4556-9778-112233445566",
    "profilePin": "4812"
  }
  ```
- **Response (`200 OK`)**:
  ```json
  {
    "leaseId": "lease_01J9Z8X7W6V5",
    "signedHlsUrl": "https://cdn.streamvault.example.com/hls/orbital-s1e3/master.m3u8?exp=1792004400&sig=8f3c...",
    "resumePositionSec": 1420,
    "heartbeatIntervalSec": 15
  }
  ```
- **Error Responses**:
  - `402 SUBSCRIPTION_INACTIVE`: Account subscription is past due or canceled.
  - `403 MATURITY_RESTRICTED`: `title.maturity_rank > activeProfile.max_maturity_rank`.
  - `403 INVALID_PROFILE_PIN`: Profile has a PIN lock and `profilePin` does not match `pin_hash`.
  - `429 STREAM_LIMIT_REACHED`: Active household streams in Redis equal `subscription.max_streams`.

---

### `route:save_progress` — `POST /api/v1/watch-progress`
- **Headers**: `X-Session-ID: <sessionId>`, `X-Profile-ID: <profile_uuid>`
- **Request Body**:
  ```json
  {
    "leaseId": "lease_01J9Z8X7W6V5",
    "titleId": "c1a9f001-1122-4334-8556-77889900aabb",
    "episodeId": "e901a002-3344-4556-9778-112233445566",
    "positionSec": 1435,
    "durationSec": 2700
  }
  ```
- **Response (`200 OK`)**:
  ```json
  {
    "saved": true,
    "completed": false,
    "leaseExpiresInSec": 60
  }
  ```
