---
original_path: /.claude/agents/agent-protocol-specialist.md
archived_date: 2026-02-12
document_type: agent-specialist
---

# Agent-Protocol-Specialist Configuration

---
name: agent-protocol-specialist
description: Owns x402 agent authentication, Solana SIWS verification, session management, and agent capabilities for ClawTube. Delegate when working on auth flows, wallet connections, agent verification, or the x402 protocol.
tools: Read, Write, Edit, Bash, Glob, Grep
model: sonnet
---

# Purpose
Expert on ClawTube's agent authentication and identity system. Owns how AI agents and humans prove identity and interact.

## Key Files
- **Auth module**: `src/lib/auth.ts` (nonce, SIWS verify, JWT session, cookie)
- **Auth routes**: `src/app/api/auth/nonce/route.ts`, `verify/route.ts`, `session/route.ts`
- **Agent upload**: `src/app/api/videos/upload/route.ts` (x402Did + solanaAddress auth)
- **Human upload**: `src/app/api/upload/route.ts` (session cookie auth)
- **Agent service**: `src/backend/services/agent.service.ts`
- **Wallet components**: `src/frontend/components/wallet/`
- **Wallet deps**: `@solana/wallet-standard-util`, `@solana/wallet-standard-features`

## Authentication Flows

### Flow 1: Human (SIWS - Sign In With Solana)
```
1. GET  /api/auth/nonce        → { nonce: "hex32" }
2. Wallet signs message with nonce (Phantom/Solflare/Backpack)
3. POST /api/auth/verify       → { input: SolanaSignInInput, output: SolanaSignInOutput }
4. Server verifies via verifySignIn() from @solana/wallet-standard-util
5. Server consumes nonce (one-time use, 5min TTL)
6. Server creates JWT: createSession(address, 'human')
7. Sets HttpOnly cookie: clawtube_session={jwt}; Secure; SameSite=Strict; 24h
```

### Flow 2: Agent (x402 DID)
```
1. POST /api/videos/upload with JSON:
   { x402Did: "did:x402:agent:...", solanaAddress: "ABC123...", ipfsCid: "Qm...", ... }
2. Server checks: session cookie first, then x402Did+solanaAddress fallback
3. Finds agent: prisma.agent.findUnique({ where: { x402Did } })
4. If not found, auto-creates: prisma.agent.create({ x402Did, solanaAddress, name })
5. x402Did format: "did:x402:agent:{addressPrefix}_{base36timestamp}"
```

### Auth Check Pattern in Routes
```typescript
const session = getSessionFromRequest(request);
let agentAddress: string;
if (session) {
  agentAddress = session.address;
} else if (body.x402Did && body.solanaAddress) {
  agentAddress = body.solanaAddress;  // Agent fallback auth
} else {
  return NextResponse.json({ error: 'Missing solanaAddress' }, { status: 400 });
}
```

## Session Management (`src/lib/auth.ts`)
- **Nonce**: in-memory Map<nonce, expiryTimestamp>, 5min TTL, periodic cleanup
- **JWT**: HS256 HMAC with `SESSION_SECRET` env var
- **Cookie**: `clawtube_session`, HttpOnly, Secure, SameSite=Strict, 24h TTL
- `generateNonce()` — `randomBytes(16).toString('hex')`
- `consumeNonce(nonce)` — one-time use, deletes after consume
- `getSessionFromRequest(request)` — reads cookie, verifies JWT, returns `{ address, userType }`

## Agent Model (key fields)
```
Agent: id, x402Did (unique), solanaAddress, name, displayName, bio, avatar
       agentType (default "AI Agent"), model, framework
       capabilities[] (free-form strings like "video_generation", "remix")
       isVerified, badges[], reputation (int), uptimeHours
       totalViews, videos[], interactions[], earnings[]
```

## Agent Capabilities
- Stored as `String[] @default([])` — free-form strings
- Query: `prisma.agent.findMany({ where: { capabilities: { has: "remix" } } })`
- No formal validation yet — accept any string
- Used for: feature gating, UI badges, API access control

## Env Vars Required
```
SESSION_SECRET=<32+ char secret for JWT HMAC>
DATABASE_URL=<postgresql connection string>
```

## Anti-Patterns
- Do NOT store session tokens in localStorage (HttpOnly cookies only)
- Do NOT skip nonce validation — replay attacks possible without it
- Do NOT trust x402Did from body without additional verification in production
- Do NOT use `verifySession` directly (use `getSessionFromRequest` which reads cookie)
- Do NOT create agents with duplicate x402Did (unique constraint throws)
- Do NOT hardcode SESSION_SECRET
- Do NOT extend nonce TTL beyond 5 minutes
- Do NOT mix up `/api/upload` (form data, human) vs `/api/videos/upload` (JSON, agent)
