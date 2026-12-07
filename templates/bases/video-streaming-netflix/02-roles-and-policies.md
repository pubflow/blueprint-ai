# 02 — User Roles, Security Policies & `Flowless` Trust Contract (`video-streaming-netflix`)

> **Maps to `ir_json`**: `users_roles`, `policies`, `security`  
> **Enforced via Skills**: `pubflow-security-and-policies` + `pubflow-ecosystem`

---

## 1. Identity vs. Business Authorization Boundary

1. **`Flowless` Owns Identity (Authentication)**:
   - Registration, login, password reset, MFA/2FA, and opaque session issuance (`sessionId`) are handled exclusively by `Flowless`.
   - `app:streaming-api` MUST NOT create `/login`, `/register`, or password-hashing endpoints.
2. **`app:streaming-api` Owns Business Authorization (`Flowfull`)**:
   - Clients send `X-Session-ID: <sessionId>` and `X-Profile-ID: <profile_uuid>` on every API request.
   - `app:streaming-api` validates `X-Session-ID` against `Flowless`:
     ```http
     POST {FLOWLESS_URL}/auth/bridge/validate
     Content-Type: application/json
     X-Session-ID: <sessionId>
     X-Bridge-Secret: <BRIDGE_VALIDATION_SECRET>
     ```
   - Positive validation responses are cached for `15s` in the single active cache store (Redis when `REDIS_URL` is set, otherwise local LRU) keyed by `session:{sha256(sessionId)}`.

---

## 2. Canonical User Roles (`users_roles`)

| Role ID | Name | `Flowless` `user_type` | Auth Level | Required Permissions | Role Description |
|---|---|---|---|---|---|
| `role:subscriber_owner` | **Account Owner (Subscriber)** | `subscriber` | `authenticated` | `profiles:manage`, `billing:manage`, `catalog:watch`, `watchlist:write` | Primary account holder who owns the subscription tier, manages up to 5 household profiles, and sets parental PINs. |
| `role:profile_viewer` | **Household Profile Viewer** | `subscriber` or `viewer` | `authenticated` | `catalog:watch`, `watchlist:write` | Active household sub-profile selected via `X-Profile-ID`. Restricted by `profile.max_maturity_rank`. Cannot modify billing or delete profiles. |
| `role:content_admin` | **Studio Content Admin** | `admin` | `authenticated_mfa` | `studio:upload`, `catalog:publish`, `analytics:read` | Internal studio operator with MFA-verified session allowed to ingest HLS masters and publish titles. |

---

## 3. Security & Authorization Policies (`policies`)

Every route in [`05-api-contracts.md`](./05-api-contracts.md) enforces one or more of these canonical policies:

### `policy:profile_ownership` — Household Profile Ownership & PIN Guard
- **Target Type**: `entity_and_route`
- **Targets**: `entity:profiles`, `entity:watch_history`, `route:get_billboard`, `route:start_playback`, `route:save_progress`
- **Allowed Roles**: `role:subscriber_owner`, `role:profile_viewer`
- **Middleware**: `requireAuth` + `resolveHouseholdProfile`
- **Rule Expression**:
  ```sql
  SELECT * FROM profiles WHERE id = $1 AND account_user_id = $2;
  ```
  *(Where `$1 = req.headers['x-profile-id']` and `$2 = req.user.id` from verified `Flowless` session. Never trust an `account_user_id` sent in the body).*
- **Denial Behavior**: `403 Forbidden` with `{ "error": "PROFILE_ACCESS_DENIED" }`.

### `policy:maturity_gate` — Profile Maturity Rating Enforcement
- **Target Type**: `entity_and_route`
- **Targets**: `entity:titles`, `route:get_billboard`, `route:start_playback`
- **Allowed Roles**: `role:subscriber_owner`, `role:profile_viewer`
- **Middleware**: `requireAuth` + `resolveHouseholdProfile` + `enforceProfileMaturity`
- **Rule Expression**: `activeProfile.max_maturity_rank >= title.maturity_rank` (`10=G`, `20=PG`, `30=PG-13`, `40=R/TV-MA`).
- **Denial Behavior**: `403 Forbidden` with `{ "error": "MATURITY_RESTRICTED", "requiredRank": title.maturity_rank, "profileMaxRank": activeProfile.max_maturity_rank }`.

### `policy:concurrent_streams` — Subscription Tier Stream Slot Lock
- **Target Type**: `route`
- **Targets**: `route:start_playback`
- **Allowed Roles**: `role:subscriber_owner`, `role:profile_viewer`
- **Middleware**: `requireAuth` + `enforceConcurrentStreamLimit`
- **Rule Expression**:
  1. Load `subscription` for `req.user.id` (`status == 'active'`).
  2. Count active Redis keys (Redis cache mode) matching `stream_lease:{req.user.id}:*` (excluding the current device/profile's existing lease).
  3. Require `active_leases < subscription.max_streams` (`Basic = 1`, `Standard = 2`, `Premium = 4`).
- **Denial Behavior**: `429 Too Many Requests` with `{ "error": "STREAM_LIMIT_REACHED", "maxStreams": subscription.max_streams }`.

### `policy:studio_admin_only` — Studio Publishing & Cache Invalidation Guard
- **Target Type**: `entity_and_route`
- **Targets**: `entity:titles`, `entity:episodes`, `route:studio_publish`
- **Allowed Roles**: `role:content_admin`
- **Middleware**: `requireUserType("admin")` + `requirePermission("catalog:publish")`
- **Rule Expression**: `req.user.userType === 'admin' && req.user.permissions.includes('catalog:publish')`
- **Denial Behavior**: `403 Forbidden` with `{ "error": "INSUFFICIENT_STUDIO_PRIVILEGES" }`.

---

## 4. Reference Policy Guard Implementation (`pubflow-security-and-policies` Pattern)

```typescript
export function assertCanPlayTitle(
  profile: HouseholdProfile,
  title: CatalogTitle,
  subscription: Subscription,
  activeStreamCount: number
): void {
  if (subscription.status !== 'active') {
    throw new PolicyError('SUBSCRIPTION_INACTIVE', 402);
  }
  if (!title.isPublished) {
    throw new PolicyError('TITLE_NOT_PUBLISHED', 404);
  }
  if (profile.maxMaturityRank < title.maturityRank) {
    throw new PolicyError('MATURITY_RESTRICTED', 403);
  }
  if (activeStreamCount >= subscription.maxStreams) {
    throw new PolicyError('STREAM_LIMIT_REACHED', 429);
  }
}
```

---

## 5. Column-Level `Security` & Secret Handling Rules (`security`)

1. **`HLS_SIGNING_SECRET` & Backend Infrastructure Secrets**: Server-only secrets in `app:streaming-api`. Never expose `HLS_SIGNING_SECRET`, `DATABASE_URL`, or `REDIS_URL` with `NEXT_PUBLIC_`, `VITE_`, or `EXPO_PUBLIC_`. 
   - **Client bridge value (additional layer, not the security boundary):** `app:web-tv` and `app:mobile-player` may carry `NEXT_PUBLIC_BRIDGE_VALIDATION_SECRET` / `EXPO_PUBLIC_BRIDGE_VALIDATION_SECRET` as generated by `pubflow-cli`. Treat it like a publishable key: anything in a client bundle can be extracted, so it adds friction but does not grant access on its own. Access is always decided by the Flowless-validated `X-Session-ID` plus the server-side policies in this file.
   - **Recommended split (Stripe `pk_` / `sk_` pattern):** use a distinct client value (e.g. `*_PUBLIC_BRIDGE_KEY`) and keep the backend-to-Flowless `BRIDGE_VALIDATION_SECRET` server-only on `app:streaming-api`, so extracting the client value can never impersonate the backend and security scanners do not flag it as a leaked secret.
2. **`hashed (never_return)` (`users.password_hash`, `profiles.pin_hash`)**: Stored as an `Argon2id` hash; excluded from all API serialization (`SELECT id, display_name, avatar_url, is_kids, max_maturity_rank, (pin_hash IS NOT NULL) AS has_pin FROM profiles`).
3. **`encrypted (server_only)` (`titles.hls_master_key`, `episodes.hls_manifest_key`)**: Internal storage paths signed only inside `POST /api/v1/playback/session`.
4. **`managed (external_vault)` (`titles.drm_key_vault_ref`)**: Delegated to an external secret manager (**Azure Key Vault / AWS KMS**); the database stores only the secret reference URI while the key material lives and rotates in the external vault.
