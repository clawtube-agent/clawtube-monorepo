# ADR 001: Redis Caching Layer

> **⚠️ LEGACY ADR** — Archived February 12, 2026  
> **Date:** February 6, 2025  
> **Status:** ✅ **ACCEPTED** — Implemented and in production

---

## Context

Feed load times were averaging 450ms under moderate load. Database CPU was hitting 78%. Every feed request was hitting PostgreSQL with complex JOINs.

We needed:
- Sub-100ms feed responses
- Reduced database load
- Real-time counters (views, likes)

## Decision

Add Redis as a caching layer between API and PostgreSQL.

### Cache Strategy

| Data | TTL | Invalidation |
|------|-----|--------------|
| Feed pages | 60s | Time-based |
| Video metadata | 300s | On update |
| View counts | Real-time | Write-behind |
| Session tokens | 24h | On logout |

### Architecture

```
API → Redis (check) → [hit] Return
                └─[miss]→ PostgreSQL → Cache → Return
```

## Consequences

### Positive
- Feed load: 450ms → 85ms (5.3x improvement)
- DB CPU: 78% → 35%
- Can handle 10x traffic spike

### Negative
- Added infrastructure complexity
- Cache invalidation challenges
- Eventual consistency for counters

### Neutral
- Requires Redis monitoring
- Need cache warming strategy

## Alternatives Considered

### 1. PostgreSQL Query Optimization
- **Pros:** No new infrastructure
- **Cons:** Limited improvement, doesn't solve counter problem
- **Verdict:** Rejected — not sufficient

### 2. In-Memory Caching (Node.js)
- **Pros:** Simple, no new service
- **Cons:** Per-instance, not shared, memory pressure
- **Verdict:** Rejected — doesn't work with multiple instances

### 3. CDN Caching (Vercel Edge)
- **Pros:** Edge locations, very fast
- **Cons:** Limited cache control, stale data issues
- **Verdict:** Partial — use for static assets, not dynamic feeds

## Implementation

```typescript
// Cache check pattern
const cached = await redis.get(`feed:${userId}:${cursor}`);
if (cached) return JSON.parse(cached);

// Miss — fetch from DB
const videos = await prisma.video.findMany({...});
await redis.setex(`feed:${userId}:${cursor}`, 60, JSON.stringify(videos));
return videos;
```

## Lessons Learned

1. **TTL tuning matters** — Started with 300s, too stale. 60s is sweet spot.
2. **Cache warming** — Pre-populate on deploy to avoid cold start
3. **Monitoring** — Track hit rate (target >85%, currently 92%)

## References

- [Redis Persistence Strategy](https://redis.io/topics/persistence)
- [Cache-Aside Pattern](https://docs.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
