---
schema: pubflow-blueprint/v3
template_id: music-streaming-spotify
template_mode: blueprint_base
available_modes: ["blueprint_base", "full_pack"]
title: PulseWave — Music & Audio Streaming Platform (Spotify Blueprint Base)
scope: project
primary_app_type: native
schema_version: "2026-10-14"
---

# BLUEPRINT: PulseWave — Music & Audio Streaming Platform

> **Blueprint Template**: `music-streaming-spotify` (`templates/bases/music-streaming-spotify/`)  
> **Ways to Build**:  
> - **Pure `Blueprint Base`**: Use `/blueprint/*.md` as the architectural contract in any IDE or agent.  
> - **`Blueprint Base` (Swappable Framework in `apps`)**: Default stack (`React/Vite` + `React Native` + `Node.js/Hono`), swappable in `apps` to `Go`, `Python`, `Rust`, `Elixir`, or `Next.js` to generate on demand.  
> - **`Full Pack`**: Pre-built repositories (`web-player-react` + `mobile-audio-expo` + `audio-api-node` + `Flowless` Auth) ready to clone and run.

---

## 1. System Topology Map

```mermaid
flowchart LR
    subgraph Roles ["User Roles (02-roles-and-policies.md)"]
        RFree["role:listener_free"]
        RPrem["role:listener_premium"]
        RArtist["role:verified_artist"]
    end

    subgraph Screens ["Web & Mobile Screens (06-ui-screens-and-flows.md)"]
        SMixes["screen:home_daily_mixes"]
        SQueue["screen:now_playing_queue"]
        SPlaylist["screen:collaborative_playlist"]
        SArtist["screen:artist_studio"]
    end

    subgraph Routes ["Flowfull Audio API (05-api-contracts.md)"]
        A1["GET /api/v1/discover/mixes"]
        A2["POST /api/v1/streams/token"]
        A3["POST /api/v1/playlists/:id/items"]
        A4["POST /api/v1/artist/releases"]
    end

    subgraph DataLayer ["Flowless + Single-Store Cache + Multi-DB (04-data-model.md)"]
        Flowless["Flowless Bridge Validation"]
        Cache["Single Cache Store (Queue & Skip Counters)"]
        DB[("Multi-DB: users (Flowless Core), artists, albums, tracks, playlists, play_events")]
    end

    RFree & RPrem --> SMixes
    RFree & RPrem --> SQueue
    RPrem --> SPlaylist
    RArtist --> SArtist

    SMixes --> A1
    SQueue --> A2
    SPlaylist --> A3
    SArtist --> A4

    A1 & A2 & A3 & A4 --> Flowless
    A1 & A2 --> Cache
    Cache --> DB
```

---

## 2. Apps, Swappable Frameworks & Full Pack Repos (`03-apps-and-architecture.md`)

| App ID | Surface Role | Default Framework | Swappable Frameworks (Swap & Generate from Base) | Pre-Built Full Pack Repo |
|---|---|---|---|---|
| `app:audio-api` | `backend` | `node-backend` (Node.js + Hono) | `node-backend`, `go-backend`, `python-backend`, `rust-backend`, `elixir-backend` | `pubflow-templates/spotify-audio-api-node` |
| `app:web-player` | `web` | `react` (Vite + React) | `react`, `nextjs` | `pubflow-templates/spotify-web-player-react` |
| `app:mobile-audio` | `mobile` | `react-native` (Expo) | `react-native` | `pubflow-templates/spotify-mobile-expo` |

---

## 3. User Roles & Security Policies (`02-roles-and-policies.md`)

| Role ID | User Type | Auth Level | Permissions | Description |
|---|---|---|---|---|
| `role:listener_free` | `listener_free` | `authenticated` | `audio:stream_standard`, `playlist:create` | Ad-supported listener with 160kbps stream quality and hourly skip limits. |
| `role:listener_premium` | `listener_premium` | `authenticated` | `audio:stream_lossless`, `audio:offline_sync`, `playlist:collaborate` | Paid subscriber with unlimited skips, lossless audio, and offline downloads. |
| `role:verified_artist` | `artist` | `authenticated` | `artist:upload_tracks`, `artist:read_royalties` | Verified creator publishing albums/tracks and viewing real-time stream counts. |

### Active Security Policies ("The AI Policy Counsel")
- **`policy:tier_bitrate_and_skips`**: Enforced on `POST /api/v1/streams/token`. Grants lossless FLAC URLs and unlimited skips to `role:listener_premium`; enforces max 6 skips/hour in the active cache store (Redis in multi-instance deployments) for `role:listener_free`.
- **`policy:playlist_collaborator_acl`**: Enforced on `POST /api/v1/playlists/:id/items`. Allows mutation only if `playlist.owner_id == req.user.id` or `req.user.id IN playlist.collaborator_ids`.
- **`policy:artist_catalog_ownership`**: Enforced on `POST /api/v1/artist/releases` and track edits. Verifies `artist_profile.user_id == req.user.id`.

---

## 4. Data Model (`Flowless` `users` Anchor + Multi-DB `/schema`) & Single-Store Cache (`04-data-model.md`)

- **`entity:users` (`origin: flowless_core`)**: Canonical 27-column `Flowless` base table (`id TEXT PRIMARY KEY`, `email` [`sensitive (pii)`], `user_type`, `password_hash` [`hashed (never_return)`], etc. from `pubflow.com/schema`).
- **`entity:artists`**: `id TEXT PK`, `user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE`, `stage_name TEXT`, `verified BOOLEAN`, `monthly_listeners_cached INTEGER`, `payout_vault_ref TEXT` [`managed (external_vault)`].
- **`entity:albums`**: `id TEXT PK`, `artist_id TEXT NOT NULL REFERENCES artists(id) ON DELETE CASCADE`, `title TEXT`, `cover_art_url TEXT`, `release_date TEXT`, `album_type TEXT`.
- **`entity:tracks`**: `id TEXT PK`, `album_id TEXT NOT NULL REFERENCES albums(id) ON DELETE CASCADE`, `artist_id TEXT NOT NULL REFERENCES artists(id) ON DELETE CASCADE`, `title TEXT`, `duration_ms INTEGER`, `audio_aac_key TEXT` [`encrypted (server_only)`], `audio_flac_key TEXT` [`encrypted (server_only)`], `stream_count INTEGER`.
- **`entity:playlists`**: `id TEXT PK`, `owner_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE`, `title TEXT`, `is_public BOOLEAN`, `is_collaborative BOOLEAN`, `collaborator_ids JSON`.
- **`entity:play_events`**: `id TEXT PK`, `user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE`, `track_id TEXT NOT NULL REFERENCES tracks(id) ON DELETE CASCADE`, `listened_ms INTEGER`, `counted_as_royalty_stream BOOLEAN` (`listened_ms >= 30000`), `created_at TIMESTAMP`.

---

## 5. API Contracts (`05-api-contracts.md`)

| Route ID | Method & Path | Owner App | Middleware / Policy | Purpose |
|---|---|---|---|---|
| `route:get_mixes` | `GET /api/v1/discover/mixes` | `app:audio-api` | `requireAuth` | Personalized Daily Mixes and top charts cached in the single cache store. |
| `route:stream_token` | `POST /api/v1/streams/token` | `app:audio-api` | `requireAuth` + `policy:tier_bitrate_and_skips` | Issues signed audio stream URL matching user tier and records 30s royalty threshold. |
| `route:add_playlist_track` | `POST /api/v1/playlists/:id/items` | `app:audio-api` | `requireAuth` + `policy:playlist_collaborator_acl` | Appends a track to an owned or collaborative playlist. |
| `route:publish_release` | `POST /api/v1/artist/releases` | `app:audio-api` | `requireUserType("artist")` + `policy:artist_catalog_ownership` | Uploads a new single or album to the catalog. |
