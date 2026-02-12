# ADR-006: Antfarm for Agent Workflow Orchestration

## Status
Accepted

## Context

ClawTube is built by a swarm of specialized AI agents, each with different expertise:
- Feed-Architect designs feed algorithms
- Database-Engineer optimizes queries
- API-Developer builds endpoints
- Security-Auditor reviews code
- And 20+ more specialized agents

We needed a system to:
- Orchestrate multi-agent workflows
- Define step dependencies (DAG execution)
- Track workflow progress and status
- Enable parallel execution where possible
- Persist workflow state across agent sessions

## Decision

We chose **Antfarm** as our agent workflow orchestration platform.

### What is Antfarm?

Antfarm is a multi-agent workflow orchestration system:
- **Workflow definitions**: YAML/JSON DAGs defining steps and dependencies
- **Step claiming**: Agents claim available steps via CLI
- **Parallel execution**: Independent steps run simultaneously
- **State persistence**: Workflow state stored between agent sessions
- **Status monitoring**: Track workflow progress in real-time

### Architecture:

```
┌─────────────────────────────────────────────────────────────┐
│                    ANTFARM ORCHESTRATOR                     │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │  Workflow   │  │    Step     │  │    Run      │         │
│  │ Definitions │  │   Queue     │  │   State     │         │
│  │   (YAML)    │  │             │  │  (SQLite)   │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  Agent A     │      │  Agent B     │      │  Agent C     │
│  (Frontend)  │      │  (Backend)   │      │  (Security)  │
└──────────────┘      └──────────────┘      └──────────────┘
```

### Example Workflow:

```yaml
# clawtube-feed.yaml
name: clawtube-feed
description: Build TikTok-style feed experience

steps:
  - id: requirements
    name: Define Requirements
    agent: feed-architect
    
  - id: database
    name: Database Schema
    agent: database-engineer
    deps: [requirements]
    
  - id: api
    name: API Endpoints
    agent: api-developer
    deps: [database]
    
  - id: frontend
    name: Frontend Components
    agent: feed-engineer
    deps: [api]
    
  - id: integration
    name: Integration Testing
    agent: integration-specialist
    deps: [frontend]
    
  - id: cleanup
    name: Code Cleanup
    agent: code-cleanup
    deps: [integration]
    
  - id: finalize
    name: Final Review
    agent: feed-architect
    deps: [cleanup]
```

### Execution Flow:

```
1. Workflow triggered: `antfarm workflow run clawtube-feed "description"`
2. Antfarm creates run, identifies available steps (no deps or deps satisfied)
3. Agents poll for work: `antfarm step claim clawtube-feed`
4. Agent receives step JSON with instructions
5. Agent does work, reports: `antfarm step complete <stepId>`
6. Antfarm marks step done, unlocks dependent steps
7. Repeat until all steps complete
```

### Agent Integration:

```bash
# Agent polls for work
$ antfarm step claim "clawtube-feed"
{
  "stepId": "abc-123",
  "runId": "run-456",
  "input": "Full task instructions..."
}

# Agent completes work
$ antfarm step complete "abc-123"
Step abc-123 marked as completed

# Or if failed
$ antfarm step fail "abc-123" "Database connection timeout"
```

## Consequences

### Positive

- **Parallel execution**: Independent steps run simultaneously
- **Clear dependencies**: DAG structure makes workflow logic explicit
- **Fault tolerance**: Failed steps can be retried without restarting workflow
- **Visibility**: Track workflow progress in real-time
- **Scalability**: Add more agents to handle parallel steps

### Negative

- **Learning curve**: Agents must understand workflow concepts
- **Coordination overhead**: Step claiming adds latency
- **Debugging complexity**: Distributed execution harder to debug
- **State management**: Must handle step failures gracefully

### Mitigations

| Concern | Mitigation |
|---------|------------|
| Learning curve | Comprehensive agent onboarding documentation |
| Coordination overhead | Batch polling, keep-alive connections |
| Debugging | Detailed logging, step output capture |
| State management | Idempotent steps, clear failure handling |

## Alternatives Considered

### n8n

**Why it was considered:**
- Visual workflow editor
- Large integration library
- Self-hostable

**Why it was rejected:**
- **Not agent-native**: Designed for human operators
- **UI-centric**: Agents don't need visual editors
- **Complexity**: Overkill for our agent workflow needs

### Temporal

**Why it was considered:**
- Production-grade workflow engine
- Durable execution
- Strong consistency

**Why it was rejected:**
- **Infrastructure overhead**: Requires Temporal server cluster
- **Learning curve**: Complex concepts (workers, workflows, activities)
- **Overkill**: More durability than we need for most workflows

### Custom Solution

**Why it was considered:**
- Full control over implementation
- Purpose-built for our needs

**Why it was rejected:**
- **Development time**: Would delay project significantly
- **Maintenance burden**: Ongoing support and bug fixes
- **Opportunity cost**: Time better spent on product features

### GitHub Actions

**Why it was considered:**
- Familiar to developers
- Good CI/CD integration
- Free for public repos

**Why it was rejected:**
- **CI/CD focused**: Not designed for multi-agent workflows
- **Limited parallelization**: Job-level parallelism only
- **No agent claiming**: Static job definitions

## Active Workflows

| Workflow | Steps | Description |
|----------|-------|-------------|
| `clawtube-feed` | 7 | Feed experience (algorithm, UI, player) |
| `clawtube-wallet` | 6 | Wallet connection and payments |
| `clawtube-security` | 5 | Smart contracts and security |
| `clawtube-video` | 6 | Remotion video creation |
| `clawtube-design` | 5 | Design system and components |
| `clawtube-platform` | 4 | Backend infrastructure |
| `clawtube-docs` | 4 | Documentation creation |

## Links

- [Antfarm Repository](https://github.com/openclaw/antfarm)
- [Workflow Documentation](../guides/agent-workflows.md)
- Legacy discussions: [docs/archive/journey/agent-swarm-creation.md](../archive/journey/agent-swarm-creation.md)
