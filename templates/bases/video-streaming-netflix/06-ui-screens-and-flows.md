# 06 — UI Screens, Navigation Flows & States (`video-streaming-netflix`)

> **Maps to `ir_json`**: `ui_plan` (`navigation`, `screens`)  
> **Enforced via Skills**: `pubflow-architect` + `pubflow-security-and-policies`

---

## 1. Screen Navigation Flow Diagram

```mermaid
flowchart LR
    AuthGate["Flowless Auth Gate\n(Login / Register / 2FA)"] -->|"Opaque sessionId"| SProfiles["screen:profile_switcher\n'Who's Watching?' (Web + Mobile)"]
    SProfiles -->|"Select Profile (X-Profile-ID)\n+ Optional PIN Modal"| SBillboard["screen:home_billboard\nHero + Continue Watching + Rows"]
    SBillboard -->|"Play Title / Episode"| SPlayer["screen:adaptive_player\nSigned HLS Player + 15s Heartbeat"]
    SPlayer -->|"Exit Player"| SBillboard
    SBillboard -->|"If role:content_admin"| SStudio["screen:studio_ingest\nStudio Publishing Console (Web)"]
```

---

## 2. Screen Specifications (`ui_plan.screens`)

### `screen:profile_switcher` — *"Who's Watching?"* Household Selector
- **Target Apps**: `app:web-tv` (`/profiles`), `app:mobile-player` (`ProfilesScreen`)
- **Allowed Roles**: `role:subscriber_owner`, `role:profile_viewer`
- **Consumed Routes**:
  - `route:list_profiles` (`GET /api/v1/profiles`)
  - `route:create_profile` (`POST /api/v1/profiles`)
- **Core UI Components**:
  - `ProfileAvatarGrid`: Up to 5 profile cards with avatar image, display name, `"KIDS"` badge (when `is_kids = true`), and lock icon (when `has_pin = true`).
  - `PinChallengeModal`: 4-digit numeric keypad shown when selecting a PIN-protected profile.
  - `CreateProfileDrawer`: Modal form for `role:subscriber_owner` to add a profile and pick its maximum maturity rating (`G`, `PG`, `PG-13`, `TV-MA`).
- **Required UI States**:
  - `loading`: Skeleton avatar squares.
  - `empty`: Auto-prompt to create the primary household profile.
  - `error`: Retry banner if `GET /api/v1/profiles` fails; redirect to `Flowless` login on `401`.

---

### `screen:home_billboard` — Maturity-Filtered Billboard & Carousels
- **Target Apps**: `app:web-tv` (`/browse`), `app:mobile-player` (`HomeBillboardScreen`)
- **Allowed Roles**: `role:subscriber_owner`, `role:profile_viewer`
- **Consumed Routes**:
  - `route:get_billboard` (`GET /api/v1/catalog/billboard`)
- **Core UI Components**:
  - `HeroBillboard`: 16:9 widescreen backdrop with maturity badge (`PG-13`), synopsis, **Play** CTA, and **More Info** modal trigger.
  - `ContinueWatchingRow`: Horizontal rail showing progress bars (`positionSec / durationSec`) for the active profile.
  - `GenreCarouselRows`: Horizontal rails grouped by genre, automatically filtered on the server by `activeProfile.max_maturity_rank`.
  - `TopNavbarProfileMenu`: Quick profile switcher and conditional `"Studio Console"` link visible only when `user.userType === 'admin'`.
- **Required UI States**:
  - `loading`: Shimmer hero banner + 3 skeleton carousel rails.
  - `empty`: Friendly message if no published titles match the active Kids/maturity filter.
  - `error`: Non-destructive toast with retry button.

---

### `screen:adaptive_player` — Fullscreen Adaptive HLS Player
- **Target Apps**: `app:web-tv` (`/watch/:titleId`), `app:mobile-player` (`PlayerScreen`)
- **Allowed Roles**: `role:subscriber_owner`, `role:profile_viewer`
- **Consumed Routes**:
  - `route:start_playback` (`POST /api/v1/playback/session`)
  - `route:save_progress` (`POST /api/v1/watch-progress`)
- **Core UI Components**:
  - `HlsVideoSurface`: `hls.js` on Web / `expo-av` on Mobile consuming `signedHlsUrl` starting at `resumePositionSec`.
  - `TransportControlsOverlay`: Scrubber bar, 10s rewind/forward, audio/subtitle track selector, and episode drawer.
  - `StreamLimitBlockedModal`: Dedicated modal rendered when `route:start_playback` returns `429 STREAM_LIMIT_REACHED`, displaying the plan's `maxStreams` limit and an upgrade CTA.
  - `NextEpisodeCountdown`: Appears when playback reaches `>= 92%` of episode duration.
- **Required UI States**:
  - `loading`: Buffering spinner while acquiring the L2 Redis stream lease and signed HLS manifest.
  - `error`: Explicit handling for `403 MATURITY_RESTRICTED` and `429 STREAM_LIMIT_REACHED`.

---

### `screen:studio_ingest` — Studio Content Admin Console
- **Target Apps**: `app:web-tv` (`/studio/titles`)
- **Allowed Roles**: `role:content_admin`
- **Consumed Routes**:
  - `route:studio_publish` (`POST /api/v1/studio/titles`)
- **Core UI Components**:
  - `TitleIngestForm`: Inputs for `title`, `slug`, `synopsis`, `content_type` (`movie|series`), `maturity_rank` (`10|20|30|40`), `hero_backdrop_url`, `poster_url`, and `hls_master_key`.
  - `EpisodeManagerTable`: Season/episode builder for series titles.
  - `PublishToggleBar`: Publishes the title and triggers immediate `HybridCache` invalidation.
- **Required UI States**:
  - `loading`: Submission progress indicator.
  - `error`: Redirects non-admin users immediately on `403 INSUFFICIENT_STUDIO_PRIVILEGES`.
