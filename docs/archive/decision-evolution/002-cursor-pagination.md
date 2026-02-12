# ADR 002: Cursor Pagination

> **⚠️ LEGACY ADR** — Archived February 12, 2026  
> **Date:** February 7, 2025  
> **Status:** ✅ **ACCEPTED** — Implemented and in production

---

## Context

The feed uses offset pagination (`?page=2&limit=20`). Under load, this causes:
- **Inconsistent results** — New uploads shift offsets
- **Performance degradation** — `OFFSET 10000` is slow
- **Duplicate/missing items** — User sees same video twice or misses one

We needed consistent, performant pagination for the infinite scroll feed.

## Decision

Use cursor-based pagination with opaque cursors.

### How It Works

```
First request:
GET /api/videos?limit=20
→ Returns videos[0..19] + nextCursor="abc123"

Next request:
GET /api/videos?limit=20&cursor=abc123
→ Returns videos[20..39] + nextCursor="def456"
```

### Cursor Format

Opaque cursor encoding video ID + timestamp:
```typescript
// Encode
const cursor = Buffer.from(`${video.id}:${video.createdAt}`).toString('base64');

// Decode
const [id, createdAt] = Buffer.from(cursor, 'base64').toString().split(':');
```

### Database Query

```typescript
const videos = await prisma.video.findMany({
  take: limit,
  skip: cursor ? 1 : 0,  // Skip the cursor item itself
  cursor: cursor ? { id: decodedId } : undefined,
  orderBy: { createdAt: 'desc' },
  where: { isActive: true },
});
```

## Consequences

### Positive
- **Consistency** — No duplicates or gaps, even with new uploads
- **Performance** — O(log n) using index, vs O(n) for large offsets
- **Real-time friendly** — New items appear naturally

### Negative
- **No random access** — Can't jump to "page 50"
- **Complexity** — Cursor encoding/decoding logic
- **Not human-friendly** — URLs are opaque

### Neutral
- Works seamlessly with infinite scroll
- Enables consistent caching per cursor

## Alternatives Considered

### 1. Offset Pagination (Status Quo)
- **Pros:** Simple, human-readable URLs, random access
- **Cons:** Inconsistent under writes, slow for large offsets
- **Verdict:** Rejected — doesn't meet consistency requirements

### 2. Seek Pagination (Timestamp Only)
- **Pros:** Simpler than cursor, still consistent
- **Cons:** Fails with duplicate timestamps (common with batch uploads)
- **Verdict:** Rejected — timestamp collisions break it

### 3. Cursor with Exposed IDs
- **Pros:** Debuggable, no encoding overhead
- **Cons:** Leaks internal IDs, users can manipulate
- **Verdict:** Rejected — prefer opaque cursors

## Implementation Notes

### Index Requirements
```sql
-- Required for cursor pagination performance
CREATE INDEX idx_videos_feed_cursor ON videos(isActive, createdAt DESC, id DESC);
```

### Edge Cases
1. **Deleted items** — Cursor points to deleted video, skip and continue
2. **Cursor expiration** — Old cursors may return empty, client should refresh
3. **Empty results** — Return `nextCursor: null` to indicate end

### Client Handling
```typescript
// React Query example
const { data, fetchNextPage, hasNextPage } = useInfiniteQuery({
  queryKey: ['feed'],
  queryFn: ({ pageParam }) => fetchFeed(pageParam),
  getNextPageParam: (lastPage) => lastPage.nextCursor,
});
```

## Lessons Learned

1. **Always include ID in cursor** — Timestamp alone isn't unique
2. **Skip the cursor item** — Prevents duplicate at page boundary
3. **Handle cursor expiration gracefully** — Don't crash, just refresh

## References
n- [Pagination: Offset vs Cursor](https://uxdesign.cc/why-facebook-says-cursor-pagination-is-better-than-offset-660e8d7cacc0)
- [GraphQL Cursor Connections](https://relay.dev/graphql/connections.htm)
