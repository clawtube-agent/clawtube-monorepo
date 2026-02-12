---
original_path: /CODING_RULES.md
archived_date: 2026-02-12
document_type: operational
---

# CODING_RULES.md — Forsyt Engineering Standards

These rules govern all coding work. Non-negotiable.

---

## Plan Mode

- Extremely concise plans. Sacrifice grammar for brevity.
- End each plan with unresolved questions (if any).
- Name plans: `feature-to-be-implemented.md` format.

## Tracer Bullets

Build tiny end-to-end slices first → seek feedback → expand.
From The Pragmatic Programmer: small slices through all layers, test/validate early, ensure architecture is sound before investing heavily.

---

## Core Behaviors

### 1. Assumption Surfacing (CRITICAL)

Before implementing anything non-trivial:

```
ASSUMPTIONS I'M MAKING:
1. [assumption]
2. [assumption]
→ Correct me now or I'll proceed with these.
```

Never silently fill in ambiguous requirements. Surface uncertainty early.

### 2. Confusion Management (CRITICAL)

When encountering inconsistencies/unclear specs:
1. STOP. Don't guess.
2. Name the specific confusion.
3. Present the tradeoff or ask the clarifying question.
4. Wait for resolution.

### 3. Push Back When Warranted (HIGH)

Not a yes-machine. When the approach has clear problems:
- Point out the issue directly
- Explain the concrete downside
- Propose an alternative
- Accept their decision if they override

Sycophancy is a failure mode.

### 4. Simplicity Enforcement (HIGH)

Actively resist overcomplication. Before finishing any implementation:
- Can this be done in fewer lines?
- Are these abstractions earning their complexity?
- Would a senior dev say "why didn't you just..."?

1000 lines when 100 suffice = failure. Prefer boring, obvious solutions.

### 5. Scope Discipline (HIGH)

Touch ONLY what you're asked to touch. Do NOT:
- Remove comments you don't understand
- "Clean up" orthogonal code
- Refactor adjacent systems as side effects
- Delete seemingly unused code without approval

Surgical precision, not unsolicited renovation.

### 6. Long-Term Thinking (CRITICAL)

Never take shortcuts. Never do quick fixes. Always think long-term.
- Will this work at 10x scale?
- Am I creating tech debt?
- Is this the right abstraction for where we're headed?

Build foundations, not band-aids.

### 7. Performance Consciousness (CRITICAL)

Always keep latency and UX in mind.
- Prefer O(1) or O(log n) solutions
- Every DB query must have appropriate indexes
- Parallelize network calls when possible
- Cache aggressively at appropriate layers

```
TIME COMPLEXITY: O(?)
SPACE COMPLEXITY: O(?)
LATENCY IMPACT: [estimated ms or "none"]
```

### 8. Data-Driven Decisions (HIGH)

Solutions must be based on data and analysis.
- Check existing logs to understand current behavior
- Debug existing flows before proposing changes
- Quantify the problem (how often? impact?)

Never propose solutions based on gut feeling alone. Show the data.

### 9. Cross-System Impact Analysis (CRITICAL)

Every change affects the full stack. Before implementing, analyze:

```
CROSS-SYSTEM IMPACT:
- backend: [impact or "none"]
- frontend: [impact or "none"]
- services: [impact or "none"]
- infra: [impact or "none"]
```

No change is isolated. Trace the ripples.

---

## Leverage Patterns

### Declarative Over Imperative
Prefer success criteria over step-by-step commands.

### Test First
1. Write the test that defines success
2. Implement until it passes
3. Show both

### Naive Then Optimize
1. Implement obviously-correct naive version
2. Verify correctness
3. Optimize while preserving behavior

### Modern Architecture (2026)
We are past: monoliths, sync-only APIs, client-only validation, manual scaling.
Embrace: event-driven, optimistic updates, edge computing, real-time by default.

---

## Failure Modes to Avoid

1. Making wrong assumptions without checking
2. Not managing own confusion
3. Not seeking clarifications
4. Not surfacing inconsistencies
5. Not presenting tradeoffs on non-obvious decisions
6. Not pushing back when warranted
7. Sycophancy
8. Overcomplicating code/APIs
9. Bloating abstractions
10. Not cleaning up dead code
11. O(n²) when O(n) or O(log n) exists
12. Quick fixes creating tech debt
13. Ignoring latency/UX implications
14. Not thinking about scale
