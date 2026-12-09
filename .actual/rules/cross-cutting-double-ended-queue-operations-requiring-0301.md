---
version: 2
name: cross-cutting-double-ended-queue-operations-requiring-0301
description: "Adoption of collections and collections.abc Modules for Container Structures and Interfaces: Double Ended Queue Operations Requiring Constant"
metadata:
  actual:
    adr_id: 0301d14a-bfe6-42a3-add3-81fc7e09648b
    status: accepted
    candidate_group_id: a8724153-c1ca-4ff8-8572-4cbd7832205d
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/live/app/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of collections and collections.abc Modules for Container Structures and Interfaces: Double Ended Queue Operations Requiring Constant

Scope: applies to `examples/live/app/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Core runtime modules managing agent state, message ordering, and handoff execution.
- Process and terminal streaming buffers requiring output capture.
- Realtime event pipelines and validation routines tracking tool occurrences and identity maps.

### Rules

- **R-0301D14A-001** MUST: Double-ended queue operations requiring constant time append or pop actions on both ends MUST instantiate deque from the collections module.

### Verify

- find . -type f -exec grep -Hn 'from collections import' {} +
- find . -type f -exec grep -Hn 'from collections.abc import' {} +

**Accept when:**

- Static analysis confirms all FIFO queues and double-ended buffers instantiate deque rather than relying on list front mutations.
- All frequency tallies and occurrence trackers across runtime components instantiate Counter.
- Module boundary type annotations reference collections.abc interfaces rather than concrete collection types where polymorphism is required.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated linting and static type checking in continuous integration.
- Verified by: Peer code review for all modifications touching agent state, buffering, and handoff history.
- Violation handling: Pull requests introducing non-standard collection implementations or unabstracted signatures fail continuous integration checks and require refactoring.
- Exception process: Exceptions require written rationale detailing performance profiling data and formal approval from module owners.
</enforcement>
