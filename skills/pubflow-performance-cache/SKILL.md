---
name: pubflow-performance-cache
description: Backend cache and scale patterns for Pubflow. Use one cache store only — Redis when REDIS_URL is set, otherwise a process-local LRU (or the language equivalent). Never run Redis and a local LRU together. The database remains the source of truth. Also covers stateless horizontal scaling and rate limiting on that same single store.
---

# Pubflow Cache Skill (`pubflow-performance-cache`)

Use this skill when adding cache, rate limits, or horizontal scaling to a `Flowfull` backend (`Node.js`, `Python`, `Go`, `Rust`, `Elixir`).

---

## 1. One Cache Store, Chosen at Startup

Pick **exactly one** cache. Do not stack a local LRU in front of Redis, and do not keep both warm at the same time.

| Startup check | Cache store | What not to do |
|---|---|---|
| `REDIS_URL` is set and the Redis client is used | **Redis only** | Do not also create an in-process LRU, `Map`, or second cache layer |
| `REDIS_URL` is absent | **Local LRU only** (or the language equivalent) | Do not add Redis, a `REDIS_URL`, or a Redis container just to satisfy this skill |

The database stays the source of truth in both modes. Read the chosen cache first. On a miss, load from the database and write the value into **that same store only**.

```mermaid
flowchart TD
    Start["App startup"] --> HasRedis{"REDIS_URL set?"}
    HasRedis -->|"Yes"| RedisOnly["Cache = Redis only"]
    HasRedis -->|"No"| LruOnly["Cache = local LRU only"]
    RedisOnly --> Read["Read request"]
    LruOnly --> Read
    Read --> Hit{"Chosen store hit?"}
    Hit -->|"Yes"| ReturnHit["Return cached value"]
    Hit -->|"No"| DB["Load from database"]
    DB --> WriteOne["Write into the same single store"]
    WriteOne --> ReturnFresh["Return value"]
```

### Local LRU equivalents when Redis is not configured

- **Node.js / TypeScript:** `lru-cache`, or a `Map` with TTL
- **Go:** `hashicorp/golang-lru`, or a map with TTL
- **Python:** `cachetools.TTLCache`
- **Rust:** `lru` or `moka`
- **Elixir:** `:ets` with expiration

### Shared counters and rate limits

Use the **same** store that was chosen at startup:

- **Redis mode:** sliding-window or token-bucket keys in Redis (shared across instances).
- **Local LRU mode:** an in-process counter. It applies to this process only. Durable counters that must survive restarts belong in the database, not in a second cache.

---

## 2. Stateless Application Tier

`Flowless` and `Flowfull` apps stay stateless at the process tier:

1. Do not store uploaded files or the only copy of durable business state in process memory.
2. Any instance behind a load balancer must be able to serve the next request. With Redis, shared cache and counters live in Redis. Without Redis, each instance has its own LRU and shared durable state lives in the database.
3. A Redis outage in Redis mode must not crash the request. Log the error and read from the database for that call. Do not silently switch on a parallel local LRU for the rest of the process lifetime.

---

## 3. Reference Pattern (TypeScript / Node.js)

Choose the implementation once. Do not construct both clients.

### Redis only (`REDIS_URL` is set)

```typescript
export class RedisOnlyCache {
  constructor(private redis: RedisClient) {}

  async getOrLoad<T>(key: string, ttlSec: number, fetcher: () => Promise<T | null>): Promise<T | null> {
    try {
      const raw = await this.redis.get(key);
      if (raw !== null) return JSON.parse(raw) as T;
    } catch {
      const freshOnError = await fetcher();
      return freshOnError;
    }

    const fresh = await fetcher();
    if (fresh !== null) {
      await this.redis.set(key, JSON.stringify(fresh), 'EX', ttlSec).catch(() => {});
    }
    return fresh;
  }

  async invalidate(key: string): Promise<void> {
    await this.redis.del(key).catch(() => {});
  }
}
```

### Local LRU only (`REDIS_URL` is absent)

```typescript
export class LocalLruCache {
  constructor(private lru: LRUCache<string, { value: unknown; expiresAt: number }>) {}

  async getOrLoad<T>(key: string, ttlMs: number, fetcher: () => Promise<T | null>): Promise<T | null> {
    const now = Date.now();
    const hit = this.lru.get(key);
    if (hit && hit.expiresAt > now) return hit.value as T;

    const fresh = await fetcher();
    if (fresh !== null) {
      this.lru.set(key, { value: fresh, expiresAt: now + ttlMs });
    }
    return fresh;
  }

  async invalidate(key: string): Promise<void> {
    this.lru.delete(key);
  }
}

export function createCache(redis: RedisClient | null) {
  if (process.env.REDIS_URL && redis) return new RedisOnlyCache(redis);
  return new LocalLruCache(new LRUCache({ max: 5_000 }));
}
```

`createCache` returns one implementation. Callers must not wrap the Redis client with the LRU, and must not write the same key into both.

---

## 4. Invalidation and Key Rules

1. **Scope keys to the owner.** User-specific or tenant data uses `userId`, `profileId`, or `orgId` in the key (`tenant:{orgId}:projects:list`). Never cache that payload under a global key such as `projects:list`.
2. **Short TTL for sessions.** Session validation entries expire in `5s` to `15s` in whichever store is active. On logout or a role change, delete that key from the active store only (`cache.invalidate("session:" + sessionIdHash)`).
3. **One rate limiter.** Redis sliding window when `REDIS_URL` is set. In-process token bucket when it is not. Do not run a Redis limiter and a local limiter on the same route.
