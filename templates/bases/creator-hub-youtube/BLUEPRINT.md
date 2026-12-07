---
schema: pubflow-blueprint/v3
template_id: creator-hub-youtube
template_mode: blueprint_base
available_modes: ["blueprint_base", "full_pack"]
title: CreatorCast — Video Publishing, Community & Live Hub (YouTube Blueprint Base)
scope: project
primary_app_type: native
schema_version: "2026-10-14"
---

# BLUEPRINT: CreatorCast — Creator Video & Live Hub

> **Blueprint Template**: `creator-hub-youtube` (`templates/bases/creator-hub-youtube/`)  
> **Ways to Build**:  
> - **Pure `Blueprint Base`**: Use `/blueprint/*.md` as the architectural contract in any IDE or agent.  
> - **`Blueprint Base` (Swappable Framework in `apps`)**: Default stack (`Next.js` + `React` + `React Native` + `Python/FastAPI`), swappable in `apps` to `Node.js`, `Go`, `Rust`, or `Elixir` to generate on demand.  
> - **`Full Pack`**: Pre-built repositories (`watch-web-nextjs` + `creator-studio-react` + `mobile-feed-expo` + `video-api-python` + `Flowless` Auth) ready to clone and run.

---

## 1. System Topology Map

```mermaid
flowchart LR
    subgraph Roles ["User Roles (02-roles-and-policies.md)"]
        RViewer["role:viewer"]
        RCreator["role:channel_creator"]
        RMod["role:channel_moderator"]
    end

    subgraph Screens ["Web, Studio & Mobile Screens (06-ui-screens-and-flows.md)"]
        SFeed["screen:watch_feed"]
        SWatch["screen:video_watch_page"]
        SStudio["screen:creator_analytics_studio"]
        SModQueue["screen:moderation_queue"]
    end

    subgraph Routes ["Flowfull Video Backend (05-api-contracts.md)"]
        V1["GET /api/v1/videos/feed"]
        V2["GET /api/v1/videos/:id"]
        V3["POST /api/v1/videos/:id/comments"]
        V4["DELETE /api/v1/comments/:id"]
    end

    subgraph DataLayer ["Flowless + Single-Store Cache + Multi-DB (04-data-model.md)"]
        Flowless["Flowless Bridge Validation"]
        Cache["Single Cache Store (View Counters & Rate Limits)"]
        DB[("Multi-DB: users (Flowless Core), channels, videos, comments, subscriptions")]
    end

    RViewer --> SFeed & SWatch
    RCreator --> SStudio
    RMod --> SModQueue

    SFeed --> V1
    SWatch --> V2 & V3
    SModQueue --> V4

    V1 & V2 & V3 & V4 --> Flowless
    V1 & V2 --> Cache
    Cache --> DB
```

---

## 2. Apps, Swappable Frameworks & Full Pack Repos (`03-apps-and-architecture.md`)

| App ID | Surface Role | Default Framework | Swappable Frameworks (Swap & Generate from Base) | Pre-Built Full Pack Repo |
|---|---|---|---|---|
| `app:video-api` | `backend` | `python-backend` (Python + FastAPI) | `python-backend`, `node-backend`, `go-backend`, `rust-backend`, `elixir-backend` | `pubflow-templates/youtube-video-api-python` |
| `app:watch-web` | `web` | `nextjs` (Next.js App Router) | `nextjs`, `react` | `pubflow-templates/youtube-watch-web-nextjs` |
| `app:creator-studio` | `web` | `react` (Vite + React SPA) | `react`, `nextjs` | `pubflow-templates/youtube-creator-studio-react` |
| `app:mobile-feed` | `mobile` | `react-native` (Expo) | `react-native` | `pubflow-templates/youtube-mobile-expo` |

---

## 3. User Roles & Security Policies (`02-roles-and-policies.md`)

| Role ID | User Type | Auth Level | Permissions | Description |
|---|---|---|---|---|
| `role:viewer` | `viewer` | `optional_auth` | `video:watch_public`, `comment:create`, `channel:subscribe` | Browses feed, watches public/unlisted videos, comments when signed in. |
| `role:channel_creator` | `creator` | `authenticated` | `channel:manage`, `video:upload`, `analytics:view_own` | Owns a channel, uploads videos, sets visibility (`public`, `unlisted`, `private`), appoints moderators. |
| `role:channel_moderator` | `moderator` | `authenticated` | `comment:moderate_assigned_channel` | Delegated moderator who can hide or delete abusive comments on assigned channels. |

### Active Security Policies ("The AI Policy Counsel")
- **`policy:video_visibility_acl`**: Enforced on `GET /api/v1/videos/:id`. Public and unlisted videos are viewable by anyone with the ID; `private` videos require `video.channel_owner_id == req.user.id`.
- **`policy:delegated_comment_moderation`**: Enforced on `DELETE /api/v1/comments/:id`. Permits deletion if actor is the comment author, the channel owner, or listed in `channel.moderator_user_ids`.
- **`policy:comment_rate_limit`**: Enforced on `POST /api/v1/videos/:id/comments`. Limits each `user.id` to max 10 comments/minute via a Redis sliding window (in-process token bucket when `REDIS_URL` is absent).

---

## 4. Data Model (`Flowless` `users` Anchor + Multi-DB `/schema`) (`04-data-model.md`)

- **`entity:users` (`origin: flowless_core`)**: Canonical 27-column `Flowless` base table (`id TEXT PRIMARY KEY`, `email` [`sensitive (pii)`], `user_type`, `password_hash` [`hashed (never_return)`], etc. from `pubflow.com/schema`).
- **`entity:channels`**: `id TEXT PK`, `owner_user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE`, `handle TEXT UNIQUE`, `moderator_user_ids JSON`, `stream_ingest_key_hash TEXT` [`hashed (never_return)`].
- **`entity:videos`**: `id TEXT PK`, `channel_id TEXT NOT NULL REFERENCES channels(id) ON DELETE CASCADE`, `title TEXT`, `visibility TEXT` (`'public' | 'unlisted' | 'private'`), `hls_master_key TEXT` [`encrypted (server_only)`], `view_count INTEGER`.
- **`entity:comments`**: `id TEXT PK`, `video_id TEXT NOT NULL REFERENCES videos(id) ON DELETE CASCADE`, `author_user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE`, `body TEXT`, `created_at TIMESTAMP`.

