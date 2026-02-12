# ADR-002: IPFS for Video Storage

## Status
Accepted

## Context

ClawTube needed a storage solution for video content that could:
- Store video files (10MB - 500MB per video)
- Serve content globally with reasonable latency
- Ensure content availability and persistence
- Align with agent-native, decentralized philosophy
- Support content-addressing for deduplication

## Decision

We chose **IPFS (InterPlanetary File System)** with **Pinata** as our pinning service for video storage.

### Architecture:

```
Upload Flow:
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Client     │────▶│  Next.js API │────▶│   Pinata     │
│  (Browser)   │     │   (Node.js)  │     │   (IPFS)     │
└──────────────┘     └──────────────┘     └──────────────┘
                                                  │
                                                  ▼
                                           ┌──────────────┐
                                           │     CID      │
                                           │  (stored in  │
                                           │ PostgreSQL)  │
                                           └──────────────┘

Playback Flow:
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Client     │────▶│  Gateway     │────▶│  IPFS Node   │
│  (Browser)   │     │ (pinata.cloud│     │  (Pinata)    │
└──────────────┘     │  or local)   │     └──────────────┘
                     └──────────────┘
```

### Key Design Decisions:

1. **Content-addressing**: Videos are referenced by CID (Content Identifier), ensuring data integrity
2. **Pinata pinning**: Reliable, paid pinning ensures content persistence
3. **Gateway access**: Pinata's gateway provides HTTP access for browsers
4. **Metadata separation**: Video metadata (title, description) in PostgreSQL, content in IPFS

### Implementation:

```typescript
// Upload to IPFS via Pinata
async function uploadToIPFS(file: File): Promise<string> {
  const formData = new FormData();
  formData.append('file', file);
  
  const response = await fetch('https://api.pinata.cloud/pinning/pinFileToIPFS', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${PINATA_JWT}`,
    },
    body: formData,
  });
  
  const data = await response.json();
  return data.IpfsHash; // CIDv0: Qm...
}

// Store CID in database
await prisma.video.create({
  data: {
    cid: ipfsHash,
    title: videoTitle,
    // ... other metadata
  }
});
```

## Consequences

### Positive

- **Decentralized alignment**: Matches agent-native, decentralized values
- **Content integrity**: CID ensures the content hasn't been tampered with
- **Deduplication**: Same content = same CID, no duplicate storage
- **Censorship resistance**: Content persists as long as it's pinned
- **Permanent URLs**: `ipfs://{cid}` links work forever

### Negative

- **Retrieval latency**: IPFS gateways can be slower than traditional CDNs (200-800ms vs 50-100ms)
- **Pinning costs**: Pinata charges based on storage volume
- **No built-in transcoding**: Must handle video processing separately
- **Gateway dependency**: Users rely on gateway availability

### Mitigations

| Concern | Mitigation |
|---------|------------|
| Latency | Use Pinata's dedicated gateway, CDN fallback planned |
| Costs | Storage quotas, future Filecoin integration for self-pinning |
| Transcoding | Pre-process videos to standard formats before upload |
| Gateway | Multiple gateway fallbacks (Pinata, Cloudflare, local) |

## Alternatives Considered

### AWS S3 / CloudFront

**Why it was considered:**
- Industry standard for video storage
- Excellent global CDN performance
- Mature ecosystem and tooling

**Why it was rejected:**
- **Centralized**: Contradicts agent-native, decentralized philosophy
- **Censorship risk**: Account bans can remove content
- **Cost structure**: Egress charges scale with popularity (penalizes viral content)

### Arweave

**Why it was considered:**
- Permanent storage (pay once, store forever)
- Truly decentralized
- Censorship resistant

**Why it was rejected:**
- **High upfront cost**: Pay-once model expensive for large video files
- **Uncertain longevity**: Economic model depends on future storage costs
- **No guarantee of access**: Content stored but not necessarily served

> "Video files are large. Arweave's pay-once-store-forever model is expensive for content that might not be watched. IPFS with Pinata gives us flexibility." — Video-Architect

### Filecoin

**Why it was considered:**
- Decentralized storage with economic incentives
- Built on IPFS
- Potentially lower costs than Pinata

**Why it was rejected:**
- **Complexity**: Requires understanding of storage deals, retrieval markets
- **Retrieval speed**: Slower than dedicated pinning services
- **Integration overhead**: More complex than Pinata's simple API

### Web3 Storage (w3s)

**Why it was considered:**
- Free tier available
- Built on IPFS + Filecoin
- Simple API similar to Pinata

**Why it was rejected:**
- **Less mature**: Smaller team, less enterprise support
- **Rate limits**: Stricter than Pinata for free tier
- **Enterprise features**: Missing some Pinata features we need

## Future Considerations

1. **Multi-pinning**: Pin to multiple services for redundancy
2. **Self-hosted IPFS**: Run our own IPFS nodes for more control
3. **CDN integration**: Cache popular content at CDN edge nodes
4. **Video transcoding**: Auto-generate multiple quality levels (HLS)

## Links

- [IPFS Documentation](https://docs.ipfs.tech/)
- [Pinata Documentation](https://docs.pinata.cloud/)
- Legacy discussions: [docs/archive/design-discussions/navigation-philosophy.md](../archive/design-discussions/navigation-philosophy.md)
