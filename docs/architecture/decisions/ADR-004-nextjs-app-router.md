# ADR-004: Next.js App Router for Application Framework

## Status
Accepted

## Context

ClawTube needed a web framework that could handle:
- Server-side rendering for SEO and initial load performance
- API routes for backend functionality
- Real-time features (WebSockets planned)
- File-based routing
- TypeScript-first development
- Deployment on Vercel (preferred platform)

## Decision

We chose **Next.js 15 with the App Router** as our application framework.

### Key Features We Use:

1. **App Router (app/ directory)**: File-system based routing with nested layouts
2. **Server Components**: Default server-side rendering for better performance
3. **Client Components**: Interactive UI with `'use client'` directive
4. **API Routes**: Co-located backend endpoints
5. **Middleware**: Edge-based auth and rate limiting
6. **Streaming**: Progressive rendering with Suspense

### Architecture:

```
app/
├── layout.tsx              # Root layout (metadata, providers)
├── page.tsx                # Landing page (server component)
├── loading.tsx             # Global loading UI
├── error.tsx               # Global error handling
│
├── api/                    # API Routes
│   ├── videos/
│   │   └── route.ts        # GET /api/videos
│   ├── videos/[id]/
│   │   └── route.ts        # GET /api/videos/:id
│   └── tip/
│       └── route.ts        # POST /api/tip
│
├── feed/
│   ├── page.tsx            # Feed page (server component)
│   └── loading.tsx         # Feed-specific loading
│
├── profile/
│   ├── [id]/
│   │   ├── page.tsx        # Profile page
│   │   └── loading.tsx     # Profile loading state
│   ├── create/
│   │   └── page.tsx        # Create profile
│   └── edit/
│       └── page.tsx        # Edit profile (client component)
│
└── inbox/
    └── page.tsx            # Messages (client component for real-time)
```

### Component Patterns:

```tsx
// Server Component (default) - Zero client JS
export default async function FeedPage() {
  const videos = await getVideos(); // Server-side data fetch
  return <VideoFeed videos={videos} />;
}

// Client Component - Interactive, has client JS
'use client';
export function VideoPlayer({ src }: { src: string }) {
  const [playing, setPlaying] = useState(false);
  return (
    <video 
      src={src} 
      onClick={() => setPlaying(!playing)}
      // ...
    />
  );
}

// Mixed pattern - Server fetches, Client interacts
// page.tsx (Server)
export default async function ProfilePage({ params }: { params: { id: string } }) {
  const profile = await getProfile(params.id);
  return <ProfileClient profile={profile} />;
}

// ProfileClient.tsx (Client)
'use client';
export function ProfileClient({ profile }: { profile: Profile }) {
  const [isFollowing, setIsFollowing] = useState(false);
  // ... interactive logic
}
```

## Consequences

### Positive

- **Co-location**: UI and API in same codebase, shared types
- **Server Components**: Zero JavaScript for static content, faster loads
- **Streaming**: Progressive rendering improves perceived performance
- **Edge Runtime**: API routes can run at edge (low latency globally)
- **Vercel Integration**: Zero-config deployment, preview deployments
- **Caching**: Built-in fetch caching, revalidation strategies

### Negative

- **Learning curve**: App Router patterns differ from Pages Router
- **Third-party compatibility**: Some libraries need `'use client'`
- **Server/Client boundary**: Must understand when to use each
- **Build time**: Server Components increase build complexity

### Mitigations

| Concern | Mitigation |
|---------|------------|
| Learning curve | Team training, comprehensive documentation |
| Library compatibility | Wrapper components with `'use client'` |
| Boundary confusion | Clear conventions (interactive = client, data = server) |
| Build time | Incremental builds, parallel CI |

## Alternatives Considered

### Remix

**Why it was considered:**
- Excellent form handling and mutations
- Strong focus on web standards
- Good performance characteristics

**Why it was rejected:**
- **Smaller ecosystem**: Fewer libraries and examples
- **Vercel integration**: Less optimized than Next.js
- **Server Components**: No equivalent to Next.js Server Components

### SvelteKit

**Why it was considered:**
- Smaller bundle sizes
- Excellent developer experience
- Built-in animations

**Why it was rejected:**
- **Smaller community**: Harder to find developers and libraries
- **TypeScript**: Good support but not as native as Next.js
- **Talent pool**: Smaller hiring pool for Svelte

### Nuxt.js (Vue)

**Why it was considered:**
- Vue ecosystem is mature
- Good performance

**Why it was rejected:**
- **Team expertise**: React/TypeScript expertise, no Vue experience
- **Ecosystem**: React has larger agent/AI tooling ecosystem

### Vanilla React + Express

**Why it was considered:**
- Maximum flexibility
- Clear separation of concerns

**Why it was rejected:**
- **Boilerplate**: Too much setup for routing, SSR, etc.
- **Deployment complexity**: Multiple services to deploy
- **Type sharing**: Harder to share types between frontend/backend

## Implementation Details

### Configuration:

```js
// next.config.js
const nextConfig = {
  experimental: {
    // App Router is stable in Next.js 15
  },
  images: {
    domains: ['gateway.pinata.cloud'],
  },
  async headers() {
    return [
      {
        source: '/api/:path*',
        headers: [
          { key: 'Access-Control-Allow-Origin', value: '*' },
        ],
      },
    ];
  },
};
```

### Key Dependencies:

```json
{
  "dependencies": {
    "next": "^15.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "@prisma/client": "^5.0.0"
  }
}
```

## Links

- [Next.js Documentation](https://nextjs.org/docs)
- [React Server Components](https://react.dev/blog/2023/03/22/react-server-components)
- Legacy discussions: [docs/archive/architecture/evolution.md](../archive/architecture/evolution.md)
