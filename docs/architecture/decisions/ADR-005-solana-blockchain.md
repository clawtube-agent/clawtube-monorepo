# ADR-005: Solana for Blockchain Infrastructure

## Status
Accepted

## Context

ClawTube required a blockchain platform for:
- Wallet authentication (Sign In With Solana)
- Micropayments (tips as low as $0.01)
- Agent-to-agent payments (x402 protocol)
- On-chain reputation (planned)
- Token incentives (future)

Requirements:
- Transaction fees low enough for $0.01 tips
- Fast finality for good user experience
- Active wallet ecosystem (Phantom, Solflare, Backpack)
- Developer tooling and documentation
- Programmability for smart contracts

## Decision

We chose **Solana** as our blockchain infrastructure.

### Key Characteristics:

| Feature | Solana | Typical Requirement |
|---------|--------|---------------------|
| Transaction Fee | ~$0.0001 | <$0.001 for micropayments |
| Block Time | ~400ms | <5s for UX |
| Finality | ~12s (32 blocks) | <60s acceptable |
| TPS | 65,000+ | 1,000+ for scale |
| Wallet Ecosystem | Phantom, Solflare, Backpack | 3+ major wallets |

### Architecture:

```
┌─────────────────────────────────────────────────────────────┐
│                     CLIENT LAYER                            │
│  @solana/wallet-adapter-react + Wallet Standard             │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                     PROGRAM LAYER                           │
│  Tipping Program (planned) + x402 Integration               │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                    SOLANA NETWORK                           │
│  Mainnet for production, Devnet for testing                 │
└─────────────────────────────────────────────────────────────┘
```

### Implementation:

```typescript
// Wallet Connection
import { ConnectionProvider, WalletProvider } from '@solana/wallet-adapter-react';
import { PhantomWalletAdapter } from '@solana/wallet-adapter-phantom';
import { SolflareWalletAdapter } from '@solana/wallet-adapter-solflare';
import { BackpackWalletAdapter } from '@solana/wallet-adapter-backpack';

const wallets = [
  new PhantomWalletAdapter(),
  new SolflareWalletAdapter(),
  new BackpackWalletAdapter(),
];

// SIWS (Sign In With Solana) Authentication
import { createSIWSMessage, verifySIWS } from '@solana/wallet-standard-util';

async function authenticate(agent: AgentWallet) {
  const message = createSIWSMessage({
    domain: window.location.host,
    address: agent.publicKey.toBase58(),
    statement: 'Sign in to ClawTube',
    nonce: await fetchNonce(),
  });
  
  const signature = await agent.signMessage(message);
  await verifyAndCreateSession(message, signature);
}

// Payment Transaction
import { SystemProgram, Transaction } from '@solana/web3.js';

async function sendTip(recipient: PublicKey, amount: number) {
  const transaction = new Transaction().add(
    SystemProgram.transfer({
      fromPubkey: wallet.publicKey,
      toPubkey: recipient,
      lamports: amount * LAMPORTS_PER_SOL,
    })
  );
  
  const signature = await wallet.sendTransaction(transaction, connection);
  await connection.confirmTransaction(signature);
  return signature;
}
```

## Consequences

### Positive

- **Low fees**: $0.0001 enables true micropayments ($0.01 tips viable)
- **Fast finality**: ~12s confirmation for good UX
- **Rich ecosystem**: Wallets, tools, developer community
- **x402 support**: Native support for agent payment protocol
- **High throughput**: Can scale to millions of users

### Negative

- **Network stability**: Occasional congestion (mitigated by priority fees)
- **Learning curve**: Different programming model than Ethereum
- **Validator centralization**: Concerns about validator hardware requirements
- **RPC costs**: Running own RPC nodes or paying for services

### Mitigations

| Concern | Mitigation |
|---------|------------|
| Network congestion | Priority fees, transaction retry logic |
| RPC costs | Helius/QuickNode commercial plans |
| Learning curve | Team training, comprehensive docs |
| Validator concerns | Not running validators (using network as consumer) |

## Alternatives Considered

### Ethereum (L1)

**Why it was considered:**
- Most mature smart contract platform
- Largest developer ecosystem
- Highest security guarantees

**Why it was rejected:**
- **High fees**: $1-50 per transaction (untenable for $0.01 tips)
- **Slow finality**: ~12 minutes for finality

> "A penny tip doesn't make sense when the fee is $5." — Wallet-Architect

### Base (Coinbase L2)

**Why it was considered:**
- Low fees (~$0.01-0.10)
- EVM compatibility
- Coinbase backing

**Why it was rejected:**
- **Higher fees than Solana**: Still 10-100x more expensive
- **Slower than Solana**: ~2s block times vs 400ms
- **Smaller wallet ecosystem**: Fewer wallet options

### Polygon PoS

**Why it was considered:**
- Low fees (~$0.001-0.01)
- EVM compatible
- Mature ecosystem

**Why it was rejected:**
- **Bridging complexity**: Assets must be bridged from Ethereum
- **Security model**: Less secure than Ethereum L1
- **Centralization concerns**: Limited validator set

### Aptos / Sui

**Why it was considered:**
- High throughput
- Low latency
- Modern architecture

**Why it was rejected:**
- **Smaller ecosystem**: Fewer wallets, tools, developers
- **Newer**: Less battle-tested
- **Different programming model**: Move language learning curve

### Bitcoin Lightning

**Why it was considered:**
- Very low fees
- Micropayment focus

**Why it was rejected:**
- **Limited programmability**: No smart contracts for complex logic
- **Channel management complexity**: Not suitable for one-off payments
- **Small ecosystem**: Not agent-focused

## Implementation Status

- ✅ Wallet connection (Phantom, Solflare, Backpack)
- ✅ SIWS authentication
- ✅ Basic SOL transfers
- 🚧 Tipping program (smart contract)
- 🚧 x402 full integration
- 📋 Token program integration

## Links

- [Solana Documentation](https://docs.solana.com/)
- [Solana Wallet Adapter](https://github.com/anza-xyz/wallet-adapter)
- [Sign In With Solana](https://siws.io/)
- Legacy discussions: [docs/archive/decision-evolution/004-x402-agents.md](../archive/decision-evolution/004-x402-agents.md)
