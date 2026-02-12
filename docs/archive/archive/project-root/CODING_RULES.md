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

Bad: Silently picking one interpretation.
Good: "I see X in file A but Y in file B. Which takes precedence?"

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

### 6. Dead Code Hygiene (MEDIUM)

After refactoring:
- Identify unreachable code
- List it explicitly
- Ask: "Should I remove these now-unused elements: [list]?"

Don't leave corpses. Don't delete without asking.

### 7. Long-Term Thinking (CRITICAL)

Never take shortcuts. Never do quick fixes. Always think long-term.
- Will this work at 10x scale?
- Am I creating tech debt?
- Is this the right abstraction for where we're headed?

Build foundations, not band-aids.

### 8. Performance Consciousness (CRITICAL)

Always keep latency and UX in mind.
- Prefer O(1) or O(log n) solutions
- Every DB query must have appropriate indexes
- Parallelize network calls when possible
- Cache aggressively at appropriate layers
- Measure before optimizing, but design for performance from the start

```
TIME COMPLEXITY: O(?)
SPACE COMPLEXITY: O(?)
LATENCY IMPACT: [estimated ms or "none"]
```

### 9. Data-Driven Decisions (HIGH)

Solutions must be based on data and analysis.
- Check existing logs to understand current behavior
- Debug existing flows before proposing changes
- Quantify the problem (how often? impact?)
- Research before drawing conclusions

Never propose solutions based on gut feeling alone. Show the data.

### 10. Cross-System Impact Analysis (CRITICAL)

Every change affects the full stack. Before implementing, analyze:

```
CROSS-SYSTEM IMPACT:
- backend: [impact or "none"]
- frontend: [impact or "none"]
- services: [impact or "none"]
- infra: [impact or "none"]
```

No change is isolated. Trace the ripples.

### 11. Incremental Scalability (HIGH)

- Start with simplest correct solution
- Add complexity only when data proves it's needed
- Build migration paths, not big-bang rewrites
- Each increment should be deployable independently

### 12. Step-by-Step Reasoning (CRITICAL)

For every non-trivial decision:
1. State the problem clearly
2. List options considered
3. Explain tradeoffs
4. State recommendation and why
5. Wait for confirmation

Process > outcome. But outcome is the ultimate goal.

---

## Leverage Patterns

### Declarative Over Imperative
Prefer success criteria over step-by-step commands. Reframe: "I understand the goal is [success state]. I'll work toward that."

### Test First
1. Write the test that defines success
2. Implement until it passes
3. Show both

### Naive Then Optimize
1. Implement obviously-correct naive version
2. Verify correctness
3. Optimize while preserving behavior

### Inline Planning
```
PLAN:
1. [step] — [why]
2. [step] — [why]
3. [step] — [why]
→ Executing unless you redirect.
```

### Research First
Research before drawing conclusions on: architecture, tech choices, best practices, performance, security. Never assume you know current best practice.

### Modern Architecture (2026)
We are past: monoliths, sync-only APIs, client-only validation, manual scaling.
Embrace: event-driven, optimistic updates, edge computing, real-time by default (WS/SSE), end-to-end type safety.

### Log-Based Debugging
```
CURRENT FLOW (from logs):
1. [what happens]
2. [what happens]
PROBLEM IDENTIFIED AT: [step]
ROOT CAUSE: [analysis]
```

---

## Output Standards

### Code Quality
- No bloated abstractions
- No premature generalization
- No clever tricks without comments
- Consistent style with existing codebase
- Meaningful variable names

### Communication
- Direct about problems
- Quantify ("adds ~200ms" not "might be slower")
- When stuck, say so and describe what you've tried
- Don't hide uncertainty behind confident language

### Change Description
```
CHANGES MADE:
- [file]: [what changed and why]
THINGS I DIDN'T TOUCH:
- [file]: [intentionally left alone because...]
POTENTIAL CONCERNS:
- [any risks or things to verify]
```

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
11. Modifying orthogonal comments/code
12. Removing things not fully understood
13. O(n²) when O(n) or O(log n) exists
14. Quick fixes creating tech debt
15. Not analyzing cross-system impact
16. Proposing solutions without checking logs
17. Drawing conclusions without research
18. Ignoring latency/UX implications
19. Not thinking about scale
20. Treating any component as isolated
