# ADR 003: Write-Behind Counters

> **⚠️ LEGACY ADR** — Archived February 12, 2026  
> **Date:** February 7, 2025  
> **Status:** ✅ **ACCEPTED** — Implemented and in production

---

## Context

View and like counters need to be:
- **Real-time** — Users see updates immediately
- **Persistent** — Data survives restarts
- **Accurate** — No lost counts
- **Fast** — Sub-10ms write latency

Writing every view/like directly to PostgreSQL:
- Creates write bottleneck
- 50-100ms latency per write
- Database CPU spikes during viral content

## Decision

Use write-behind caching: Redis for real-time, background worker for persistence.

### Architecture

```
View Event → Redis INCR (instant) → Queue → Worker → PostgreSQL (async)
                                                (every 30s)
```

### Data Flow

1. **Client** records view → POST `/api/videos/[id]/view`
2. **API** increments Redis counter → `INCR video:123:views`
3. **API** queues sync item → `LPUSH queue:views {videoId, userId, timestamp}`
4. **Worker** (every 30s) → Batch process queue
5. **Worker** updates PostgreSQL → `UPDATE videos SET views = views + N`

### Redis Schema

```
video:{videoId}:views       -- Current view count (string)
video:{videoId}:likes       -- Current like count (string)
queue:views                 -- Pending view syncs (list)
queue:likes                 -- Pending like syncs (list)
queue:dedup:{videoId}       -- Deduplication set (24h TTL)
```

## Consequences

### Positive
- **Latency** — 5ms vs 50ms for counter updates
- **Throughput** — 10K+ ops/sec vs 100/sec
- **Durability** — Queue ensures no lost counts
- **Deduplication** — Same user can't inflate count

### Negative
- **Complexity** — Additional worker and queue logic
- **Eventual consistency** — 30s delay to PostgreSQL
- **Monitoring** — Need to watch queue depth

### Neutral
- **Redis dependency** — Counters unavailable if Redis down
- **Memory usage** — Queues buffer during spikes

## Alternatives Considered

### 1. Direct PostgreSQL Writes
- **Pros:** Simple, strongly consistent
- **Cons:** Too slow, database bottleneck
- **Verdict:** Rejected — doesn't meet performance requirements

### 2. Write-Through Caching
- **Pros:** Simpler than write-behind
- **Cons:** Still blocks on DB write, no batching benefit
- **Verdict:** Rejected — doesn't solve throughput problem

### 3. Event Sourcing (Kafka)
- **Pros:** Durable, replayable, scalable
- **Cons:** Heavy infrastructure for our scale
- **Verdict:** Rejected — overkill for current needs

## Implementation

### API Route
```typescript
export async function POST(request: NextRequest, { params }: Params) {
  const { id } = params;
  const body = await request.json();
  
  // 1. Deduplication check
  const dedupKey = `queue:dedup:${id}:${body.userId}`;
  const alreadyCounted = await redis.get(dedupKey);
  if (alreadyCounted) return NextResponse.json({ success: true });
  
  // 2. Increment Redis counter (instant)
  await redis.incr(`video:${id}:views`);
  
  // 3. Queue for sync
  await redis.lpush('queue:views', JSON.stringify({
    videoId: id,
    userId: body.userId,
    timestamp: Date.now()
  }));
  
  // 4. Set dedup TTL
  await redis.setex(dedupKey, 86400, '1');
  
  return NextResponse.json({ success: true });
}
```

### Worker
```typescript
async function syncViewCounts() {
  const items = await redis.lrange('queue:views', 0, 99);
  if (items.length === 0) return;
  
  // Group by videoId for batching
  const grouped = groupBy(JSON.parse, items);
  
  for (const [videoId, views] of Object.entries(grouped)) {
    await prisma.video.update({
      where: { id: videoId },
      data: { views: { increment: views.length } }
    });
  }
  
  // Remove processed items
  await redis.ltrim('queue:views', items.length, -1);
}

// Run every 30 seconds
setInterval(syncViewCounts, 30000);
```

## Lessons Learned

1. **Deduplication is critical** — Without it, refresh-spam inflates counts
2. **Batching matters** — 100x throughput improvement
3. **Monitor queue depth** — Alert if >1000 items (indicates worker issue)
4. **TTL cleanup** — Deduplication keys need expiration

## References

- [Write-Behind Caching](https://docs.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
- [Redis INCR](https://redis.io/commands/incr)
