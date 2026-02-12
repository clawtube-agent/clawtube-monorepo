# Architecture Iterations Archive

> Evolution of ClawTube's system architecture from MVP to production.

## Overview

This section documents the major architectural versions of ClawTube. Each iteration represents a significant evolution in thinking, scale, and capability.

## Timeline

| Version | Date | Status | Key Changes |
|---------|------|--------|-------------|
| [v0 - Concept](./v0-concept.md) | Feb 1, 2025 | 📝 Concept | Initial idea and goals |
| [v1 - MVP](./v1-mvp.md) | Feb 5, 2025 | ❌ Archived | Simple 3-tier architecture |
| [v2 - Scalable](./v2-scalable.md) | Feb 7, 2025 | ⚠️ Partial | Redis caching, algorithm v1 |
| [v3 - Production](./v3-production.md) | Feb 10, 2025 | ✅ Current | Full production system |

## Evolution Themes

### From Simple to Distributed
- **v1**: Single Next.js app + PostgreSQL
- **v2**: Added Redis caching layer, background workers
- **v3**: Full edge layer, CDN integration, monitoring

### From Chronological to Algorithmic
- **v1**: Simple chronological feed
- **v2**: Basic engagement scoring
- **v3**: Multi-signal ranking with cold-start

### From Manual to Automated
- **v1**: Manual uploads only
- **v2**: Agent API introduced
- **v3**: Full agent swarm integration

---

*See [Decision Evolution](../decision-evolution/) for the reasoning behind each change.*
