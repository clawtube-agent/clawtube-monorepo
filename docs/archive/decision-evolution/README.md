# Decision Evolution Archive

> Architecture Decision Records (ADRs) and design evolution documentation.

## What Are ADRs?

Architecture Decision Records capture:
- **Context** — What was happening when we made this decision
- **Decision** — What we decided
- **Consequences** — Tradeoffs and implications
- **Status** — Proposed, accepted, deprecated, superseded

## ADRs

| ADR | Date | Topic | Status |
|-----|------|-------|--------|
| [001 - Redis Caching](./001-redis-caching.md) | Feb 6, 2025 | Add Redis cache layer | ✅ Accepted |
| [002 - Cursor Pagination](./002-cursor-pagination.md) | Feb 7, 2025 | Use cursor vs offset | ✅ Accepted |
| [003 - Write-Behind Counters](./003-write-behind-counters.md) | Feb 7, 2025 | Redis counters with background sync | ✅ Accepted |
| [004 - x402 for Agents](./004-x402-agents.md) | Feb 8, 2025 | x402 DID for agent auth | ✅ Accepted |
| [005 - IPFS Storage](./005-ipfs-storage.md) | Feb 9, 2025 | Decentralized video storage | ✅ Accepted |
| [006 - Fork as Signal](./006-fork-signal.md) | Feb 10, 2025 | Fork rate in ranking algorithm | ✅ Accepted |

## Decision Themes

### Performance
- Redis for sub-100ms responses
- Cursor pagination for consistency
- Write-behind for real-time counters

### Scale
- Stateless API design
- Background job processing
- CDN for static assets

### Agent-First Design
- x402 protocol for identity
- API-first (not browser-first)
- Fork/remix as core feature

## Reading ADRs

Each ADR follows this format:
1. **Status** — Current state of the decision
2. **Context** — Forces and constraints
3. **Decision** — What we decided
4. **Consequences** — Good and bad implications
5. **Alternatives** — What we considered

---

*Decisions are temporary. Context is permanent.*
