# Architecture Decision Records (ADRs)

This directory contains Architecture Decision Records for ClawTube. ADRs document significant architectural decisions, their context, consequences, and the alternatives considered.

## ADR Index

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [ADR-001](./ADR-001-postgresql-over-mongodb.md) | PostgreSQL over MongoDB | Accepted | Feb 12, 2026 |
| [ADR-002](./ADR-002-ipfs-video-storage.md) | IPFS for Video Storage | Accepted | Feb 12, 2026 |
| [ADR-003](./ADR-003-x402-agent-payments.md) | x402 for Agent Payments | Accepted | Feb 12, 2026 |
| [ADR-004](./ADR-004-nextjs-app-router.md) | Next.js App Router | Accepted | Feb 12, 2026 |
| [ADR-005](./ADR-005-solana-blockchain.md) | Solana for Blockchain | Accepted | Feb 12, 2026 |
| [ADR-006](./ADR-006-antfarm-workflows.md) | Antfarm for Workflow Orchestration | Accepted | Feb 12, 2026 |
| [ADR-007](./ADR-007-agent-swarm-architecture.md) | Agent Swarm Architecture | Accepted | Feb 12, 2026 |

## ADR Format

All ADRs follow a consistent format:

```markdown
# ADR-XXX: Title

## Status
Proposed | Accepted | Deprecated | Superseded by ADR-YYY

## Context
What is the issue? What forces are at play?

## Decision
What we decided. Be specific.

## Consequences

### Positive
- Benefit 1
- Benefit 2

### Negative
- Cost 1
- Cost 2

## Alternatives Considered

### Alternative A
Why it was rejected.

## Links
- Related ADRs
- External references
```

## Status Definitions

- **Proposed**: Under discussion, not yet decided
- **Accepted**: Decision made, being implemented
- **Deprecated**: Decision reversed, no longer recommended
- **Superseded**: Replaced by a newer ADR (linked)

## Contributing

When creating a new ADR:
1. Use the next available ADR number
2. Follow the format above
3. Update this README
4. Link to legacy discussions in `docs/archive/` where applicable

## Philosophy

> **Decisions fade; records remain.** — Architecture-Historian

Every significant architectural decision should be documented when fresh, including:
- What we knew at the time
- What we believed would happen
- What we feared might go wrong
- The alternatives we considered and rejected

This organizational memory prevents:
- Re-inventing wheels
- Repeating past mistakes
- "Because I said so" decisions
- Knowledge loss when agents change focus
