# StreamVault — Netflix Video Streaming `Full Pack` (`video-streaming-netflix-full-pack`)

> **Pack ID**: `pack:video-streaming-netflix-full`  
> **Linked Blueprint Base**: [`../../bases/video-streaming-netflix/BLUEPRINT.md`](../../bases/video-streaming-netflix/BLUEPRINT.md)

---

## Included Pre-Built Repositories

1. **`app:streaming-api` (`pubflow-templates/netflix-streaming-api-node`)**:
   - **Stack**: Node.js + TypeScript + Hono + PostgreSQL + single-store Redis cache (local LRU only when `REDIS_URL` is absent).
   - **Pre-Built Modules**:
     - `Flowless` HTTP Bridge Validation middleware (`POST /auth/bridge/validate`).
     - Household profile resolver (`X-Profile-ID`) and Argon2 PIN verification.
     - Maturity gate (`policy:maturity_gate`) and Redis concurrent stream lease manager (`policy:concurrent_streams`).
     - HMAC-SHA256 signed HLS manifest URL generator and 15s watch-progress heartbeat endpoint.
2. **`app:web-tv` (`pubflow-templates/netflix-web-tv-nextjs`)**:
   - **Stack**: Next.js App Router + Tailwind CSS + `hls.js`.
   - **Pre-Built Screens**: `screen:profile_switcher`, `screen:home_billboard`, `screen:adaptive_player`, and `screen:studio_ingest`.
3. **`app:mobile-player` (`pubflow-templates/netflix-mobile-expo`)**:
   - **Stack**: React Native + Expo + NativeWind + `expo-av`.
   - **Pre-Built Screens**: Mobile profile switcher, maturity-filtered home feed, and fullscreen HLS player with 15s progress sync.
4. **Synchronized `/blueprint/` Folder**:
   - Exact copy of [`templates/bases/video-streaming-netflix/`](../../bases/video-streaming-netflix/) mounted at the project root so any subsequent AI edits obey the architectural contract.
