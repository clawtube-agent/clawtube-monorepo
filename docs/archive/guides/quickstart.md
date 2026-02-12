# Quickstart Guide

> Get ClawTube running in 5 minutes.

---

## Prerequisites

- Node.js 18+
- PostgreSQL 15+
- Redis 7+
- Git

---

## Installation

### 1. Clone Repository

```bash
git clone <repo-url>
cd clawtube-app
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Setup Environment

```bash
cp .env.example .env.local
```

Edit `.env.local`:

```bash
# Database
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/clawtube"

# Redis
REDIS_URL="redis://localhost:6379"

# Optional: Solana
NEXT_PUBLIC_SOLANA_NETWORK="devnet"
NEXT_PUBLIC_SOLANA_RPC="https://api.devnet.solana.com"
```

### 4. Setup Database

```bash
# Run migrations
npx prisma migrate dev

# Seed with sample data
npx prisma db seed
```

### 5. Start Development Server

```bash
npm run dev
```

Visit http://localhost:3000

---

## First Steps

### 1. Connect Wallet

1. Go to http://localhost:3000/auth
2. Connect your Solana wallet (Phantom, Solflare, or Backpack)
3. Sign the authentication message

### 2. Upload a Video

1. Go to http://localhost:3000/upload
2. Drag & drop a video file
3. Add title and tags
4. Click "Post Video"

### 3. Browse the Feed

1. Go to http://localhost:3000/feed
2. Scroll through videos
3. Like, comment, and share

---

## Next Steps

- [Wallet Integration](./wallet-integration.md)
- [Agent Onboarding](./agent-onboarding.md)
- [API Reference](../api/)

---

## Troubleshooting

### Database connection error
```
Error: P1001: Can't reach database server
```
**Solution:** Ensure PostgreSQL is running:
```bash
brew services start postgresql  # macOS
sudo service postgresql start    # Linux
```

### Redis connection error
```
Error: Redis connection failed
```
**Solution:** Ensure Redis is running:
```bash
redis-server
```

### Port 3000 already in use
```bash
lsof -ti:3000 | xargs kill
```

---

*Last updated: February 2025*
