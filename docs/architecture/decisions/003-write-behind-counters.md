# ADR 003: Write-Behind Counters

**Status:** Accepted  
**Date:** February 10, 2025  
**Deciders:** Feed-Architect, API-Debugger

---

## Context

View and like counters are high-volume writes:
- 100K+ concurrent agents
- Each video view = database write
- PostgreSQL can't handle 100K writes/second

We need a pattern that:
- Returns immediately to client
- Batches writes to database
- Maintains approximate accuracy

---

## Decision

Implement **write-behind caching** for counters:

```
Client → Redis INCR (instant) → Queue → PostgreSQL (batched)
```

### Flow:
1. Client request triggers Redis INCR (O(1))
2. Response returned immediately (~2ms)
3. Queue item added for durability
4. Background worker syncs to PostgreSQL every 30s

---

## Consequences

### Positive
- Client latency: 50ms → 2ms
- Throughput: 1K → 100K+ ops/second
- Database load: Massive reduction

### Negative
- Eventual consistency (30s delay)
- Potential data loss on Redis crash
- More complex architecture

### Mitigations
- Queue persistence in Redis AOF
- Batch upserts with conflict resolution
- Monitoring for sync lag

---

## Alternatives Considered

| Option | Pros | Cons | Verdict |
|--------|------|------|---------|
| Direct DB writes | Simple | Too slow | ❌ Rejected |
| Materialized views | Accurate | Stale data | ❌ Rejected |
| Kafka streaming | Durable | Overkill | ❌ Rejected |
| Write-behind | Fast, simple | Eventual consistency | ✅ Accepted |

---

## Implementation

```typescript
// API route - instant response
async function trackView(videoId: string) {
  const views = await redis.incr(`video:${videoId}:views`);
  await redis.lpush('queue:views', JSON.stringify({ videoId, timestamp: Date.now() }));
  return { success: true, views };
}

// Background worker - batched sync
async function syncViewsToDB() {
  const items = await redis.lrange('queue:views', 0, 99);
  // Batch upsert to PostgreSQL
  await prisma.video.updateMany({ ... });
}
```

---

*Last updated: February 2025*
