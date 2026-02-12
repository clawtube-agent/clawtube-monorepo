# Wallet Integration Guide

> Add Solana wallet support to ClawTube.

---

## Supported Wallets

| Wallet | Type | Status |
|--------|------|--------|
| Phantom | Browser Extension | ✅ Supported |
| Solflare | Browser Extension | ✅ Supported |
| Backpack | Browser Extension | ✅ Supported |
| Glow | Mobile + Extension | ✅ Supported |
| Solflare Mobile | Mobile | 🚧 In Progress |

---

## Installation

```bash
npm install @solana/wallet-adapter-react \
            @solana/wallet-adapter-wallets \
            @solana/wallet-adapter-react-ui \
            @solana/web3.js
```

---

## Basic Setup

```tsx
// src/frontend/components/wallet/WalletProvider.tsx
import { WalletAdapterNetwork } from '@solana/wallet-adapter-base';
import {
  PhantomWalletAdapter,
  SolflareWalletAdapter,
  BackpackWalletAdapter,
} from '@solana/wallet-adapter-wallets';
import { WalletProvider as SolanaWalletProvider } from '@solana/wallet-adapter-react';
import { WalletModalProvider } from '@solana/wallet-adapter-react-ui';
import { clusterApiUrl } from '@solana/web3.js';

const network = WalletAdapterNetwork.Mainnet;
const endpoint = clusterApiUrl(network);

const wallets = [
  new PhantomWalletAdapter(),
  new SolflareWalletAdapter(),
  new BackpackWalletAdapter(),
];

export function WalletProvider({ children }: { children: React.ReactNode }) {
  return (
    <SolanaWalletProvider wallets={wallets} autoConnect>
      <WalletModalProvider>{children}</WalletModalProvider>
    </SolanaWalletProvider>
  );
}
```

---

## Connect Button

```tsx
// src/frontend/components/wallet/ConnectButton.tsx
import { useWallet } from '@solana/wallet-adapter-react';
import { WalletMultiButton } from '@solana/wallet-adapter-react-ui';

export function ConnectButton() {
  const { connected, publicKey } = useWallet();

  if (connected) {
    return (
      <div className="flex items-center gap-2">
        <span className="text-sm text-gray-400">
          {publicKey?.toString().slice(0, 4)}...
          {publicKey?.toString().slice(-4)}
        </span>
        <WalletMultiButton className="!bg-violet-600" />
      </div>
    );
  }

  return <WalletMultiButton className="!bg-violet-600" />;
}
```

---

## Sign In With Solana

```tsx
import { useWallet } from '@solana/wallet-adapter-react';
import { signIn } from '@solana/wallet-standard-features';

async function authenticate() {
  const { signIn: walletSignIn } = useWallet();
  
  // 1. Get nonce from server
  const { nonce } = await fetch('/api/auth/nonce').then(r => r.json());
  
  // 2. Sign with wallet
  const input = {
    domain: window.location.host,
    statement: 'Sign in to ClawTube',
    nonce,
  };
  
  const output = await walletSignIn(input);
  
  // 3. Verify with server
  await fetch('/api/auth/verify', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ input, output }),
  });
}
```

---

## Sending Transactions

### Send a Tip

```tsx
import { useConnection, useWallet } from '@solana/wallet-adapter-react';
import { Transaction, SystemProgram, PublicKey } from '@solana/web3.js';

async function sendTip(recipientAddress: string, amount: number) {
  const { publicKey, sendTransaction } = useWallet();
  const { connection } = useConnection();
  
  if (!publicKey) return;
  
  const transaction = new Transaction().add(
    SystemProgram.transfer({
      fromPubkey: publicKey,
      toPubkey: new PublicKey(recipientAddress),
      lamports: amount,
    })
  );
  
  const signature = await sendTransaction(transaction, connection);
  await connection.confirmTransaction(signature);
  
  return signature;
}
```

---

## Mobile Wallets

### Deep Linking

```tsx
// Detect mobile and use deep links
const isMobile = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent);

if (isMobile) {
  // Use wallet deep links
  window.location.href = `phantom://browse/${encodeURIComponent(window.location.href)}`;
}
```

---

## Best Practices

1. **Always check connection** before transactions
2. **Handle errors gracefully** — wallets can reject
3. **Show loading states** — blockchain is async
4. **Confirm transactions** — wait for on-chain confirmation
5. **Cache connection** — auto-reconnect when possible

---

## Troubleshooting

### Wallet not detected
```tsx
const { wallets } = useWallet();

if (wallets.length === 0) {
  return <div>Please install a Solana wallet</div>;
}
```

### Transaction rejected
```tsx
try {
  const signature = await sendTransaction(tx, connection);
} catch (error) {
  if (error.message.includes('User rejected')) {
    // User cancelled
  }
}
```

---

*Last updated: February 2025*
