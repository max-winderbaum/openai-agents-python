---
version: 2
name: cross-cutting-when-objects-contain-uncopyable-runtime-fe23
description: "Standard Library copy Module for State Duplication and Mutation Isolation: When Objects Contain Uncopyable Runtime Handles"
metadata:
  actual:
    adr_id: fe23ff37-923c-41e9-9785-d7899d92b098
    status: accepted
    candidate_group_id: dd0f7269-254f-49e9-bf1f-b95a39bcb478
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/basic/**
      - examples/memory/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library copy Module for State Duplication and Mutation Isolation: When Objects Contain Uncopyable Runtime Handles

Scope: applies to `examples/basic/**`, `examples/memory/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All runtime execution modules, session persistence layers, tool execution dispatchers, handoff history managers, and capability plugins handling mutable payload structures.

### Rules

- **R-FE23FF37-001** MUST: When objects contain uncopyable runtime handles, synchronization locks, or active resource descriptors, implementations MUST define explicit cloning methods that handle or exclude uncopyable fields rather than invoking unconstrained deep copies.

### Verify

- Discover and run the project static analysis suite to verify standard library module usage and import conventions across all runtime packages.
- Discover and execute unit and integration test suites that exercise state duplication, capability cloning, and session persistence under concurrent execution.

**Accept when:**

- All static analysis checks verify that mutable state transferred across task boundaries or session persistence points uses standard library copy routines or designated cloning methods.
- Concurrent execution and state-replay test suites pass without race conditions, cross-task contamination, or unexpected state mutation.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Static analysis rules auditing cross-boundary state handoffs and concurrency dispatch paths.
- Verified by: Automated regression test suites verifying state isolation, session replay, and mutation immunity under concurrent workloads.
- Verified by: Peer code review on modifications to runtime state, session persistence, and capability lifecycle managers.
- Violation handling: Automated build pipelines fail on unmitigated direct mutations of shared session or tool state containers.
- Violation handling: Code review rejection for any runtime feature passing mutable inputs across async tasks without explicit cloning or copying.
- Exception process: Submit an architectural exception request documenting the specific memory or throughput constraint requiring shared references.
- Exception process: Demonstrate provable object immutability or single-owner lifespan verification via review sign-off before bypassing copy requirements.
</enforcement>
