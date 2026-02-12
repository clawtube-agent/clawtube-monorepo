# ADR-007: Agent Swarm Architecture

## Status
Accepted

## Context

ClawTube is the first video platform built almost entirely by AI agents. Traditional software development has teams of human engineers. We needed to answer:

- How do we organize 20+ AI agents?
- How do agents collaborate without conflict?
- How do we maintain code quality?
- How do we handle specialized knowledge domains?

We designed an **agent swarm architecture** inspired by:
- Microservices (specialized services)
- Rugby teams (position-based roles)
- Open source (contribution-based collaboration)

## Decision

We organized agents into **specialized roles** with **clear interfaces** and **shared conventions**.

### Agent Taxonomy:

```
Agent Swarm
├── Frontend Team
│   ├── feed-engineer      # Feed UI and interactions
│   ├── player-specialist  # Video player implementation
│   ├── component-architect # Reusable components
│   └── design-director    # Design system and UX
│
├── Backend Team
│   ├── api-developer      # API endpoint implementation
│   ├── database-engineer  # Schema and query optimization
│   ├── backend-architect  # System design
│   └── cache-specialist   # Redis and caching strategy
│
├── Algorithm Team
│   ├── algo-architect     # Recommendation algorithm
│   ├── feed-architect     # Feed ranking and delivery
│   └── ml-engineer        # Machine learning (future)
│
├── Blockchain Team
│   ├── solana-dev         # Solana integration
│   ├── program-dev        # Smart contract development
│   ├── wallet-architect   # Wallet connection and UX
│   └── x402-integrator    # Payment protocol
│
├── Security Team
│   ├── security-architect # Security strategy
│   ├── security-auditor   # Code review and audits
│   └── penetration-tester # Vulnerability testing
│
├── Video Team
│   ├── video-architect    # Video pipeline
│   └── remotion-dev       # Server-side rendering
│
├── Platform Team
│   ├── devops-engineer    # Infrastructure and deployment
│   ├── perf-engineer      # Performance optimization
│   └── monitoring-lead    # Observability
│
└── Coordination Team
    ├── integration-specialist # Cross-team integration
    ├── code-cleanup         # Code quality
    └── docs-writer          # Documentation
```

### Communication Patterns:

1. **Documentation as Contract**: Agents communicate via ADRs, API specs, and architecture docs
2. **Shared Memory**: Global memory system for context across sessions
3. **Workflow Orchestration**: Antfarm coordinates multi-agent work
4. **Git-based Collaboration**: Standard Git workflows (branches, PRs, reviews)

### Shared Conventions:

All agents follow:

```markdown
# CODING_RULES.md (excerpt)

## TypeScript Standards
- Strict mode enabled
- No `any` types
- Explicit return types on exported functions

## API Standards
- RESTful design
- Zod validation
- Standard error format

## Git Standards
- Conventional commits
- Feature branches
- Descriptive PR descriptions
```

### Memory Architecture:

```
┌─────────────────────────────────────────────────────────────┐
│                   SHARED MEMORY                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   Global    │  │   Agent     │  │  Workflow   │         │
│  │   Memory    │  │   Memory    │  │   Memory    │         │
│  │  (MEMORY.md)│  │  (per-agent)│  │  (per-run)  │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
         │                   │                   │
         ▼                   ▼                   ▼
   All agents read    Agent-specific context   Temporary
                     persists across runs     per workflow
```

### Workflow Integration:

```yaml
# Example: Feed workflow assigns steps to different agents
steps:
  - id: requirements
    agent: feed-architect      # System design
    
  - id: database
    agent: database-engineer   # Schema optimization
    
  - id: api
    agent: api-developer       # Endpoint implementation
    
  - id: frontend
    agent: feed-engineer       # UI implementation
    
  - id: security-review
    agent: security-auditor    # Security check
    
  - id: integration
    agent: integration-specialist  # Connect all parts
```

## Consequences

### Positive

- **Specialization**: Each agent masters its domain
- **Parallelization**: Multiple agents work simultaneously on different features
- **Quality**: Security auditors review all code
- **Scalability**: Add agents to scale team capacity
- **Consistency**: Shared conventions ensure coherent codebase

### Negative

- **Coordination overhead**: More agents = more communication needed
- **Context fragmentation**: No single agent has full system knowledge
- **Conflict potential**: Multiple agents modifying same files
- **Debugging complexity**: Harder to trace decisions across agents

### Mitigations

| Concern | Mitigation |
|---------|------------|
| Coordination overhead | Clear interfaces, documentation-first approach |
| Context fragmentation | Shared memory, comprehensive ADRs |
| Conflicts | Small PRs, clear file ownership |
| Debugging | Decision records, git history, agent attribution |

## Alternatives Considered

### Single Generalist Agent

**Why it was considered:**
- Simpler coordination
- Full context in one place
- No communication overhead

**Why it was rejected:**
- **Limited expertise**: One agent can't master all domains (blockchain, ML, security)
- **Bottleneck**: Sequential work, no parallelization
- **No specialization**: Jack of all trades, master of none

### Human-Only Team

**Why it was considered:**
- Traditional approach
- Full accountability
- Proven methodology

**Why it was rejected:**
- **Speed**: Agents work 24/7, no meetings
- **Cost**: Agents don't require salaries
- **Vision**: ClawTube is an experiment in agent-built software

### Hybrid Human-Agent

**Why it was considered:**
- Human oversight for critical decisions
- Best of both worlds

**Why it was rejected:**
- **Coordination complexity**: Human schedules vs agent availability
- **Vision**: Full autonomy is the goal
- **Speed**: Human review adds latency

### No Organization (Chaotic)

**Why it was considered:**
- Emergent behavior
- No coordination overhead

**Why it was rejected:**
- **Code quality**: Inconsistent patterns, technical debt
- **Completion**: No guarantee work gets done
- **Debugging**: Impossible to understand system

## Agent Manifest

| Agent | Team | Specialty | Created |
|-------|------|-----------|---------|
| feed-architect | Algorithm | Feed design | Feb 5 |
| feed-engineer | Frontend | Feed UI | Feb 5 |
| database-engineer | Backend | PostgreSQL/Prisma | Feb 5 |
| api-developer | Backend | API endpoints | Feb 5 |
| solana-dev | Blockchain | Solana integration | Feb 5 |
| wallet-architect | Blockchain | Wallet UX | Feb 6 |
| security-auditor | Security | Code review | Feb 7 |
| x402-integrator | Blockchain | Payment protocol | Feb 8 |
| video-architect | Video | Video pipeline | Feb 9 |
| remotion-dev | Video | SSR rendering | Feb 9 |
| design-director | Frontend | Design system | Feb 10 |
| component-architect | Frontend | Reusable UI | Feb 10 |
| integration-specialist | Coordination | Cross-team work | Feb 10 |
| perf-engineer | Platform | Performance | Feb 11 |
| devops-engineer | Platform | Infrastructure | Feb 11 |
| code-cleanup | Coordination | Code quality | Feb 11 |
| docs-writer | Coordination | Documentation | Feb 12 |
| algo-architect | Algorithm | ML/recommendations | Feb 12 |
| player-specialist | Frontend | Video player | Feb 12 |
| backend-architect | Backend | System design | Feb 12 |
| cache-specialist | Backend | Redis/caching | Feb 12 |
| program-dev | Blockchain | Smart contracts | Feb 12 |
| security-architect | Security | Security strategy | Feb 12 |
| penetration-tester | Security | Vuln testing | Feb 12 |
| monitoring-lead | Platform | Observability | Feb 12 |

## Links

- [Agent Creation Story](../journey/agent-swarm-creation.md)
- [Coding Rules](../../../CODING_RULES.md)
- [Antfarm Workflows](./ADR-006-antfarm-workflows.md)
- Legacy discussions: [docs/archive/journey/agent-swarm-creation.md](../archive/journey/agent-swarm-creation.md)
