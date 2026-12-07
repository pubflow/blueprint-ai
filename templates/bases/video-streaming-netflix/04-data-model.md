# 04 — Data Model, `Flowless` `users` Anchor, Multi-DB SQL Migrator (`/schema`) & Single-Store Cache (`video-streaming-netflix`)

> **Maps to `ir_json`**: `database_schema` (`sql_dialects`, `entities`, `relations`, `indexes`, `policies`), `architecture.cache_strategy`  
> **Enforced via Skills**: `pubflow-architect` + `pubflow-ecosystem` + `pubflow-performance-cache` + `pubflow-security-and-policies`  
> **Supported SQL Dialects (`/schema`)**: `libsql` (Turso/SQLite), `d1` (Cloudflare D1), `postgresql`, `mysql`, `cockroach`

---

## 1. Entity-Relationship Diagram (`erDiagram` Anchored on `Flowless` `USERS`)

Every table in a Pubflow application starts from the canonical `Flowless` **`users`** table (`pubflow.com/schema`):

```mermaid
erDiagram
    USERS ||--o| SUBSCRIPTIONS : "user_id"
    USERS ||--o{ PROFILES : "account_user_id"
    USERS ||--o{ TITLES : "created_by_user_id"
    PROFILES ||--o{ WATCH_HISTORY : "profile_id"
    TITLES ||--o{ EPISODES : "title_id"
    TITLES ||--o{ WATCH_HISTORY : "title_id"
    EPISODES ||--o{ WATCH_HISTORY : "episode_id"

    USERS {
        text id PK "Flowless Core ID"
        text email UK "sensitive (pii)"
        text user_name UK
        text user_type "customer | subscriber | admin"
        text password_hash "hashed (never_return)"
        integer is_verified "0 | 1 (BOOLEAN)"
        integer two_factor "0 | 1 (BOOLEAN)"
        integer first_time "1 | 0 (BOOLEAN)"
        text metadata "JSON"
        text created_at "TIMESTAMP"
    }

    SUBSCRIPTIONS {
        text id PK
        text user_id FK "REFERENCES users(id)"
        text plan_tier "basic | standard | premium"
        integer max_streams "1 | 2 | 4"
        text status "active | past_due | canceled"
        text current_period_end "TIMESTAMP"
        text created_at "TIMESTAMP"
    }

    PROFILES {
        text id PK
        text account_user_id FK "REFERENCES users(id)"
        text display_name
        text avatar_url
        integer is_kids "0 | 1 (BOOLEAN)"
        integer max_maturity_rank "10=G, 20=PG, 30=PG-13, 40=TV-MA"
        text pin_hash "hashed (never_return)"
        text created_at "TIMESTAMP"
    }

    TITLES {
        text id PK
        text slug UK
        text created_by_user_id FK "REFERENCES users(id)"
        text title
        text synopsis
        text content_type "movie | series"
        text genre
        integer release_year
        integer maturity_rank "10 | 20 | 30 | 40"
        text maturity_label "G | PG | PG-13 | TV-MA"
        text hero_backdrop_url
        text poster_url
        text hls_master_key "encrypted (server_only)"
        text drm_key_vault_ref "managed (external_vault)"
        integer duration_sec
        integer is_featured "0 | 1 (BOOLEAN)"
        integer is_published "0 | 1 (BOOLEAN)"
        text created_at "TIMESTAMP"
    }

    EPISODES {
        text id PK
        text title_id FK "REFERENCES titles(id)"
        integer season_number
        integer episode_number
        text title
        text synopsis
        integer duration_sec
        text thumbnail_url
        text hls_manifest_key "encrypted (server_only)"
        text created_at "TIMESTAMP"
    }

    WATCH_HISTORY {
        text id PK
        text profile_id FK "REFERENCES profiles(id)"
        text title_id FK "REFERENCES titles(id)"
        text episode_id FK "REFERENCES episodes(id)"
        integer position_sec
        integer duration_sec
        integer completed "0 | 1 (BOOLEAN)"
        text updated_at "TIMESTAMP"
    }
```

---

## 2. Canonical Entities & 7-Column SQL-Migrator Tables (`database_schema.entities`)

> **Column `Security` Tiers**:
> - **`-`**: Standard business attribute.
> - **`sensitive (pii)`**: Personal user data (`email`, `phone`, `dob`, `recovery_email`) — exposed only to `req.user.id == user.id` or authorized admins.
> - **`hashed (never_return)`**: Irreversible cryptographic hash (`Argon2id`, e.g., `password_hash`, `pin_hash`) — **never returned in JSON responses**.
> - **`encrypted (server_only)`**: Server-encrypted (`AES-256-GCM`) or internal storage key (`hls_master_key`) — **never exposed raw to clients**.
> - **`managed (external_vault)`**: Secret managed by an external provider (**Azure Key Vault**, **AWS KMS / Secrets Manager**, **GCP Secret Manager**, **HashiCorp Vault**) — the database column only stores the external reference URI/ID (`drm_key_vault_ref`), while the actual key lives and rotates inside the external vault.

### `entity:users` (`table: users`, `origin: flowless_core`)
Canonical `Flowless` base identity table (`pubflow.com/schema`). Provisioned automatically when `CREATE_REQUIRED_TABLES=true` or created idempotently via `CREATE TABLE IF NOT EXISTS users` in `schema.sql`.

| Column | Type (Portable) | Nullable | Default | References (FK) | Security | Notes |
|---|---|---|---|---|---|---|
| `id` | `TEXT` | `PRIMARY KEY` | - | - | `-` | Canonical `Flowless` user ID (`req.user.id`) |
| `name` | `TEXT` | `NULL` | - | - | `sensitive (pii)` | First name |
| `last_name` | `TEXT` | `NULL` | - | - | `sensitive (pii)` | Last name |
| `email` | `TEXT` | `NOT NULL UNIQUE` | - | - | `sensitive (pii)` | Primary verified login email |
| `user_type` | `TEXT` | `NOT NULL` | `'customer'` | - | `-` | Maps to `02-roles-and-policies.md` (`'subscriber'`, `'viewer'`, `'admin'`) |
| `picture` | `TEXT` | `NULL` | - | - | `-` | Profile avatar URL |
| `user_name` | `TEXT` | `UNIQUE` | - | - | `-` | Unique handle |
| `password_hash` | `TEXT` | `NULL` | - | - | `hashed (never_return)` | `Argon2id` hash managed by `Flowless`; never returned in JSON |
| `is_verified` | `BOOLEAN` | `NOT NULL` | `0` / `FALSE` | - | `-` | `INTEGER DEFAULT 0` in LibSQL/D1; `BOOLEAN DEFAULT FALSE` in PG/MySQL |
| `phone` | `TEXT` | `UNIQUE` | - | - | `sensitive (pii)` | Primary phone number |
| `two_factor` | `BOOLEAN` | `NOT NULL` | `0` / `FALSE` | - | `-` | Whether 2FA/MFA is enabled |
| `lang` | `TEXT` | `NULL` | - | - | `-` | Preferred locale (`'en'`, `'es'`) |
| `metadata` | `JSON` | `NULL` | - | - | `-` | `TEXT` in LibSQL/D1; `JSONB` in PostgreSQL/Cockroach; `JSON` in MySQL |
| `mobile` | `TEXT` | `NULL` | - | - | `sensitive (pii)` | Secondary mobile number |
| `tmz` | `TEXT` | `NULL` | - | - | `-` | IANA timezone (`'America/New_York'`) |
| `bio` | `TEXT` | `NULL` | - | - | `-` | Short user bio |
| `dob` | `TEXT` | `NULL` | - | - | `sensitive (pii)` | Date of birth (`YYYY-MM-DD`) |
| `recovery_email` | `TEXT` | `NULL` | - | - | `sensitive (pii)` | Account recovery email |
| `display_name` | `TEXT` | `NULL` | - | - | `-` | Public display name |
| `first_time` | `BOOLEAN` | `NOT NULL` | `1` / `TRUE` | - | `-` | `INTEGER DEFAULT 1` in LibSQL/D1; `BOOLEAN DEFAULT TRUE` in PG/Cockroach |
| `deleted_at` | `TEXT` | `NULL` | - | - | `-` | Soft-delete ISO timestamp |
| `deletion_reason` | `TEXT` | `NULL` | - | - | `-` | Optional soft-delete reason |
| `gender` | `TEXT` | `NULL` | - | - | `sensitive (pii)` | ISO 5218 gender code |
| `title` | `TEXT` | `NULL` | - | - | `-` | Courtesy title (`mr`, `ms`, `dr`) |
| `reference_id` | `TEXT` | `NULL` | - | - | `-` | External CRM/billing reference ID |
| `created_at` | `TIMESTAMP` | `NULL` | `CURRENT_TIMESTAMP` | - | `-` | Creation timestamp |
| `updated_at` | `TIMESTAMP` | `NULL` | `CURRENT_TIMESTAMP` | - | `-` | Last update timestamp |

### `entity:subscriptions` (`table: subscriptions`, `origin: domain`)
Stores the account holder's subscription tier and concurrent stream entitlement anchored on `users(id)`.

| Column | Type (Portable) | Nullable | Default | References (FK) | Security | Notes |
|---|---|---|---|---|---|---|
| `id` | `TEXT` | `PRIMARY KEY` | - | - | `-` | Subscription record ID (`sub_...`) |
| `user_id` | `TEXT` | `NOT NULL UNIQUE` | - | `users(id) ON DELETE CASCADE` | `-` | Owning `Flowless` user (`req.user.id`) |
| `plan_tier` | `TEXT` | `NOT NULL` | `'standard'` | - | `-` | `'basic'` (1 stream), `'standard'` (2 streams), `'premium'` (4 streams) |
| `max_streams` | `INTEGER` | `NOT NULL` | `2` | - | `-` | Concurrent playback limit enforced by `policy:concurrent_streams` |
| `status` | `TEXT` | `NOT NULL` | `'active'` | - | `-` | `'active'`, `'past_due'`, `'canceled'` |
| `current_period_end` | `TIMESTAMP` | `NOT NULL` | - | - | `-` | Billing cycle expiration timestamp |
| `created_at` | `TIMESTAMP` | `NOT NULL` | `CURRENT_TIMESTAMP` | - | `-` | Creation timestamp |

### `entity:profiles` (`table: profiles`, `origin: domain`)
Stores up to 5 isolated household viewer profiles per `account_user_id` (`users.id`).

| Column | Type (Portable) | Nullable | Default | References (FK) | Security | Notes |
|---|---|---|---|---|---|---|
| `id` | `TEXT` | `PRIMARY KEY` | - | - | `-` | Profile ID sent in `X-Profile-ID` header |
| `account_user_id` | `TEXT` | `NOT NULL` | - | `users(id) ON DELETE CASCADE` | `-` | Owning `Flowless` user (`req.user.id`) |
| `display_name` | `TEXT` | `NOT NULL` | - | - | `-` | Profile display name (`"Alex"`, `"Kids"`) |
| `avatar_url` | `TEXT` | `NOT NULL` | - | - | `-` | Avatar asset URL |
| `is_kids` | `BOOLEAN` | `NOT NULL` | `0` / `FALSE` | - | `-` | Forces `max_maturity_rank <= 20` |
| `max_maturity_rank` | `INTEGER` | `NOT NULL` | `40` | - | `-` | `10` (`G`), `20` (`PG`), `30` (`PG-13`), `40` (`TV-MA/R`) |
| `pin_hash` | `TEXT` | `NULL` | - | - | `hashed (never_return)` | Optional 4-digit PIN hashed with `Argon2id`; **never returned in JSON** |
| `created_at` | `TIMESTAMP` | `NOT NULL` | `CURRENT_TIMESTAMP` | - | `-` | Creation timestamp |

### `entity:titles` (`table: titles`, `origin: domain`)
Catalog of movies and series metadata, including internal HLS master paths and external Vault DRM key references.

| Column | Type (Portable) | Nullable | Default | References (FK) | Security | Notes |
|---|---|---|---|---|---|---|
| `id` | `TEXT` | `PRIMARY KEY` | - | - | `-` | Title ID |
| `slug` | `TEXT` | `NOT NULL UNIQUE` | - | - | `-` | URL-safe slug |
| `created_by_user_id` | `TEXT` | `NULL` | - | `users(id) ON DELETE SET NULL` | `-` | Studio admin user (`users.id`) who ingested the title |
| `title` | `TEXT` | `NOT NULL` | - | - | `-` | Display title |
| `synopsis` | `TEXT` | `NOT NULL` | - | - | `-` | Summary description |
| `content_type` | `TEXT` | `NOT NULL` | - | - | `-` | `'movie'` or `'series'` |
| `genre` | `TEXT` | `NOT NULL` | - | - | `-` | Primary genre row (`'sci-fi'`, `'action'`, `'drama'`, `'animation'`) |
| `release_year` | `INTEGER` | `NOT NULL` | - | - | `-` | Release year |
| `maturity_rank` | `INTEGER` | `NOT NULL` | - | - | `-` | Numeric rank compared against `profiles.max_maturity_rank` |
| `maturity_label` | `TEXT` | `NOT NULL` | - | - | `-` | Display badge (`'G'`, `'PG'`, `'PG-13'`, `'TV-MA'`) |
| `hero_backdrop_url` | `TEXT` | `NOT NULL` | - | - | `-` | Wide 16:9 billboard image |
| `poster_url` | `TEXT` | `NOT NULL` | - | - | `-` | Vertical poster card image |
| `hls_master_key` | `TEXT` | `NULL` | - | - | `encrypted (server_only)` | Internal storage key for movie HLS master; signed only via `route:start_playback` |
| `drm_key_vault_ref` | `TEXT` | `NULL` | - | - | `managed (external_vault)` | Reference URI in **Azure Key Vault / AWS KMS** for DRM content key rotation |
| `duration_sec` | `INTEGER` | `NULL` | - | - | `-` | Runtime in seconds (for movies) |
| `is_featured` | `BOOLEAN` | `NOT NULL` | `0` / `FALSE` | - | `-` | Eligible for hero billboard |
| `is_published` | `BOOLEAN` | `NOT NULL` | `0` / `FALSE` | - | `-` | Visible to subscribers when `1` / `TRUE` |
| `created_at` | `TIMESTAMP` | `NOT NULL` | `CURRENT_TIMESTAMP` | - | `-` | Creation timestamp |

### `entity:episodes` (`table: episodes`, `origin: domain`)
Seasons and episodes belonging to a `series` title.

| Column | Type (Portable) | Nullable | Default | References (FK) | Security | Notes |
|---|---|---|---|---|---|---|
| `id` | `TEXT` | `PRIMARY KEY` | - | - | `-` | Episode ID |
| `title_id` | `TEXT` | `NOT NULL` | - | `titles(id) ON DELETE CASCADE` | `-` | Parent series ID |
| `season_number` | `INTEGER` | `NOT NULL` | - | - | `-` | 1-based season number |
| `episode_number` | `INTEGER` | `NOT NULL` | - | - | `-` | 1-based episode number |
| `title` | `TEXT` | `NOT NULL` | - | - | `-` | Episode title |
| `synopsis` | `TEXT` | `NOT NULL` | - | - | `-` | Episode description |
| `duration_sec` | `INTEGER` | `NOT NULL` | - | - | `-` | Episode runtime in seconds |
| `thumbnail_url` | `TEXT` | `NOT NULL` | - | - | `-` | 16:9 episode still |
| `hls_manifest_key` | `TEXT` | `NOT NULL` | - | - | `encrypted (server_only)` | Internal storage path signed only via `route:start_playback` |
| `created_at` | `TIMESTAMP` | `NOT NULL` | `CURRENT_TIMESTAMP` | - | `-` | Creation timestamp |

### `entity:watch_history` (`table: watch_history`, `origin: domain`)
Per-profile playback progress for *"Continue Watching"* rows.

| Column | Type (Portable) | Nullable | Default | References (FK) | Security | Notes |
|---|---|---|---|---|---|---|
| `id` | `TEXT` | `PRIMARY KEY` | - | - | `-` | Watch history entry ID |
| `profile_id` | `TEXT` | `NOT NULL` | - | `profiles(id) ON DELETE CASCADE` | `-` | Active household profile |
| `title_id` | `TEXT` | `NOT NULL` | - | `titles(id) ON DELETE CASCADE` | `-` | Movie or series ID |
| `episode_id` | `TEXT` | `NULL` | - | `episodes(id) ON DELETE CASCADE` | `-` | Episode ID (if series) |
| `position_sec` | `INTEGER` | `NOT NULL` | `0` | - | `-` | Last saved playback second |
| `duration_sec` | `INTEGER` | `NOT NULL` | - | - | `-` | Total duration for progress bar calculation |
| `completed` | `BOOLEAN` | `NOT NULL` | `0` / `FALSE` | - | `-` | `1` / `TRUE` when `position_sec >= duration_sec * 0.92` |
| `updated_at` | `TIMESTAMP` | `NOT NULL` | `CURRENT_TIMESTAMP` | - | `-` | Last heartbeat timestamp |

---

## 3. Database Indexes (`database_schema.indexes`)

1. **Flowless Core Indexes (`users`)**:
   - `idx_users_email` ON `users(email)`
   - `idx_users_user_name` ON `users(user_name)`
   - `idx_users_user_type` ON `users(user_type)`
2. **Domain Indexes**:
   - `idx_profiles_account_user_id` ON `profiles(account_user_id)` — Fast profile switcher lookup.
   - `idx_titles_published_maturity_genre` ON `titles(is_published, maturity_rank, genre)` — Index-only scan for maturity-filtered catalog rows.
   - `idx_episodes_title_season_ep` UNIQUE ON `episodes(title_id, season_number, episode_number)` — Ordered season/episode lookup.
   - `idx_watch_history_profile_title_unique` UNIQUE ON `watch_history(profile_id, title_id)` — Upsert target for `POST /api/v1/watch-progress`.
   - `idx_watch_history_continue_watching` ON `watch_history(profile_id, completed, updated_at)` — Sub-millisecond *"Continue Watching"* carousel query.

---

## 4. Cache Strategy — One Store (`architecture.cache_strategy`, `pubflow-performance-cache`)

Exactly **one** cache store is chosen at startup: **Redis** when `REDIS_URL` is set, otherwise a **process-local LRU**. Never both at once. The database is always the source of truth; on a miss, load from the database and write into the same single store.

| Cache Key Pattern | TTL (active store) | Invalidation & Fallback Rule |
|---|---|---|
| `session:{sha256(sessionId)}` | `15 sec` | Populated on `Flowless` Bridge Validation; deleted from the active store on logout or role change. |
| `catalog:billboard:rank:{maturity_rank}` | `300 sec` (`5m`) | Shared across all profiles with the same `max_maturity_rank`. Invalidated when `route:studio_publish` publishes or updates a title. |
| `profile:{account_user_id}:{profile_id}` | `180 sec` (`3m`) | Caches verified profile ownership & `max_maturity_rank`. Invalidated on profile update. |
| `stream_lease:{account_user_id}:{lease_id}` | `60 sec` (sliding) | **Requires Redis mode** for multi-instance deployments (shared counters). Renewed every `15s` by `route:save_progress`. On a Redis error, count recent `watch_history.updated_at` in the database for that request. In local LRU mode (single instance only), leases are per-process. |

---

## 5. Executable Multi-DB SQL Migration (`/schema` Output — Portable LibSQL / D1 / SQLite & PostgreSQL Compatible)

> Generated deterministically from Section 2. For **PostgreSQL / CockroachDB**, the `/schema` migrator substitutes `INTEGER NOT NULL DEFAULT 0/1` booleans with `BOOLEAN NOT NULL DEFAULT FALSE/TRUE` and `metadata TEXT` with `metadata JSONB`.

```sql
-- =============================================================================
-- 1. FLOWLESS CORE BASE TABLE (pubflow.com/schema)
-- Automatically provisioned when CREATE_REQUIRED_TABLES=true; idempotent here.
-- =============================================================================
CREATE TABLE IF NOT EXISTS users (
  id TEXT PRIMARY KEY,
  name TEXT,                                        -- [SECURITY: sensitive (pii)]
  last_name TEXT,                                   -- [SECURITY: sensitive (pii)]
  email TEXT NOT NULL UNIQUE,                       -- [SECURITY: sensitive (pii)]
  user_type TEXT NOT NULL DEFAULT 'customer',
  picture TEXT,
  user_name TEXT UNIQUE,
  password_hash TEXT,                               -- [SECURITY: hashed (never_return)]
  is_verified INTEGER NOT NULL DEFAULT 0,
  phone TEXT UNIQUE,                                -- [SECURITY: sensitive (pii)]
  two_factor INTEGER NOT NULL DEFAULT 0,
  lang TEXT,
  metadata TEXT,

  -- Enhanced profile
  mobile TEXT,                                      -- [SECURITY: sensitive (pii)]
  tmz TEXT,
  bio TEXT,
  dob TEXT,                                         -- [SECURITY: sensitive (pii)]
  recovery_email TEXT,                              -- [SECURITY: sensitive (pii)]
  display_name TEXT,
  first_time INTEGER NOT NULL DEFAULT 1,
  deleted_at TEXT,
  deletion_reason TEXT,
  gender TEXT,                                      -- [SECURITY: sensitive (pii)]
  title TEXT,
  reference_id TEXT,

  created_at TEXT DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_users_email ON users(email);
CREATE INDEX IF NOT EXISTS idx_users_user_name ON users(user_name);
CREATE INDEX IF NOT EXISTS idx_users_user_type ON users(user_type);

-- =============================================================================
-- 2. STREAMVAULT DOMAIN TABLES (Anchored on users.id)
-- =============================================================================
CREATE TABLE IF NOT EXISTS subscriptions (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL UNIQUE,
  plan_tier TEXT NOT NULL DEFAULT 'standard',
  max_streams INTEGER NOT NULL DEFAULT 2,
  status TEXT NOT NULL DEFAULT 'active',
  current_period_end TEXT NOT NULL,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS profiles (
  id TEXT PRIMARY KEY,
  account_user_id TEXT NOT NULL,
  display_name TEXT NOT NULL,
  avatar_url TEXT NOT NULL,
  is_kids INTEGER NOT NULL DEFAULT 0,
  max_maturity_rank INTEGER NOT NULL DEFAULT 40,
  pin_hash TEXT,                                    -- [SECURITY: hashed (never_return)]
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (account_user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS titles (
  id TEXT PRIMARY KEY,
  slug TEXT NOT NULL UNIQUE,
  created_by_user_id TEXT,
  title TEXT NOT NULL,
  synopsis TEXT NOT NULL,
  content_type TEXT NOT NULL,
  genre TEXT NOT NULL,
  release_year INTEGER NOT NULL,
  maturity_rank INTEGER NOT NULL,
  maturity_label TEXT NOT NULL,
  hero_backdrop_url TEXT NOT NULL,
  poster_url TEXT NOT NULL,
  hls_master_key TEXT,                              -- [SECURITY: encrypted (server_only)]
  drm_key_vault_ref TEXT,                           -- [SECURITY: managed (external_vault)]
  duration_sec INTEGER,
  is_featured INTEGER NOT NULL DEFAULT 0,
  is_published INTEGER NOT NULL DEFAULT 0,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (created_by_user_id) REFERENCES users(id) ON DELETE SET NULL
);

CREATE TABLE IF NOT EXISTS episodes (
  id TEXT PRIMARY KEY,
  title_id TEXT NOT NULL,
  season_number INTEGER NOT NULL,
  episode_number INTEGER NOT NULL,
  title TEXT NOT NULL,
  synopsis TEXT NOT NULL,
  duration_sec INTEGER NOT NULL,
  thumbnail_url TEXT NOT NULL,
  hls_manifest_key TEXT NOT NULL,                   -- [SECURITY: encrypted (server_only)]
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (title_id) REFERENCES titles(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS watch_history (
  id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL,
  title_id TEXT NOT NULL,
  episode_id TEXT,
  position_sec INTEGER NOT NULL DEFAULT 0,
  duration_sec INTEGER NOT NULL,
  completed INTEGER NOT NULL DEFAULT 0,
  updated_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE,
  FOREIGN KEY (title_id) REFERENCES titles(id) ON DELETE CASCADE,
  FOREIGN KEY (episode_id) REFERENCES episodes(id) ON DELETE CASCADE
);

-- =============================================================================
-- 3. DOMAIN INDEXES
-- =============================================================================
CREATE INDEX IF NOT EXISTS idx_profiles_account_user_id ON profiles(account_user_id);
CREATE INDEX IF NOT EXISTS idx_titles_published_maturity_genre ON titles(is_published, maturity_rank, genre);
CREATE UNIQUE INDEX IF NOT EXISTS idx_episodes_title_season_ep ON episodes(title_id, season_number, episode_number);
CREATE UNIQUE INDEX IF NOT EXISTS idx_watch_history_profile_title_unique ON watch_history(profile_id, title_id);
CREATE INDEX IF NOT EXISTS idx_watch_history_continue_watching ON watch_history(profile_id, completed, updated_at);
```
