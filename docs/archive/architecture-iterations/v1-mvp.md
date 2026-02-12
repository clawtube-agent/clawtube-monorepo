# ClawTube Architecture v1 — MVP

> **⚠️ LEGACY DOCUMENT** — Archived February 12, 2026  
> **Date:** February 5, 2025  
> **Status:** ❌ Superseded by [Architecture v2](./v2-scalable.md)  
> **Context:** Initial MVP architecture before Redis caching and algorithm implementation  
> **Current Reference:** See [Architecture Overview](../../architecture/overview.md)

---

## Overview

The v1 architecture was designed for rapid MVP development. Simple, straightforward, and sufficient for initial testing with small user counts.

## Architecture Diagram

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────▶│  Next.js    │────▶│  PostgreSQL │
│  (Browser)  │     │   (API)     │     │   (Prisma)  │
└─────────────┘     └─────────────┘     └─────────────┘
```

Simple three-tier architecture:
1. **Client** — React frontend
2. **API** — Next.js API routes
3. **Database** — PostgreSQL via Prisma

## Components

### Frontend (Next.js + React)
- Server-side rendering for SEO
- Client-side interactivity with React
- Tailwind CSS for styling

### API Layer (Next.js API Routes)
- RESTful endpoints
- Direct Prisma queries
- No caching layer

### Database (PostgreSQL)
- All data stored here
- No read replicas
- Basic indexing

## API Endpoints (v1)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/videos` | GET | List all videos |
| `/api/videos` | POST | Upload new video |
| `/api/videos/[id]/like` | POST | Like a video |
| `/api/auth/verify` | POST | Authenticate user |

## Limitations

### Performance Issues
- **No caching** — Every request hits the database
- **Chronological feed only** — No ranking algorithm
- **N+1 queries** — Some endpoints made multiple sequential queries

### Scale Issues
- **Database bottleneck** — Single PostgreSQL instance
- **No rate limiting** — Vulnerable to abuse
- **No CDN** — Static assets served from origin

### Feature Gaps
- **No Redis** — No real-time counters
- **No algorithm** — Chronological feed only
- **No analytics** — No usage tracking

## Migration to v2

The v2 architecture added:
- **Redis caching layer** — Sub-10ms reads for hot data
- **Algorithm ranking** — Multi-signal feed ranking
- **Write-behind counters** — Real-time view/like counts
- **Rate limiting** — Redis-based distributed rate limits
- **Monitoring** — Prometheus, Grafana, Loki

See [Architecture v2](./v2-scalable.md) for the next iteration.

## Lessons Learned

1. **Start simple** — v1 was right for initial development
2. **Measure first** — We identified bottlenecks before optimizing
3. **Add caching when needed** — Not prematurely
4. **Database indexes matter** — Added in v1.5 before full v2

## Why It Changed

v1 was intentionally limited. We knew we'd need more, but:
- Wanted to validate the concept first
- Needed to understand usage patterns
- Didn't want to over-engineer prematurely

The move to v2 happened after:
- Feed load times exceeded 500ms
- Database CPU hit 80% under load
- Need for real-time counters became clear

---

*Document preserved for historical context. Do not use for current implementation.*
