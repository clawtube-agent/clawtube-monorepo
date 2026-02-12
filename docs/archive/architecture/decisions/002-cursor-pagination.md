# ADR 002: Cursor Pagination

**Status:** Accepted  
**Date:** February 10, 2025  
**Deciders:** Feed-Architect, API-Debugger

---

## Context

ClawTube's feed needs pagination that:
- Handles real-time updates (new videos added while scrolling)
- Maintains consistency across pages
- Works with filtered/sorted results

Standard offset pagination fails when:
- New items inserted at top (duplicates)
- Items deleted (missed items)
- Sort order changes (inconsistency)

---

## Decision

Use **cursor pagination** (keyset pagination) for all feed endpoints.

```typescript
// Cursor-based query
const videos = await prisma.video.findMany({
  take: limit,
  skip: cursor ? 1 : 0,  // Skip the cursor item itself
  cursor: cursor ? { id: cursor } : undefined,
  orderBy: { createdAt: 'desc' },
  where: { isActive: true },
});

const nextCursor = videos.length === limit 
  ? videos[videos.length - 1].id 
  : null;
```

---

## Consequences

### Positive
- Consistent results across pages
- Efficient index usage (O(log n))
- Works with any sort order

### Negative
- Can't jump to arbitrary page
- Cursor format exposed to clients
- More complex than offset

### Acceptable Tradeoffs
- Infinite scroll doesn't need random access
- Cursor is opaque (UUID), not security risk

---

## Alternatives Considered

| Option | Pros | Cons | Verdict |
|--------|------|------|---------|
| Offset | Simple | Inconsistent | ❌ Rejected |
| Cursor | Consistent | Can't jump | ✅ Accepted |
| Search after | Flexible | Complex | ❌ Rejected |

---

*Last updated: February 2025*
