---
version: 2
name: cross-cutting-mutations-shared-memory-set-structures-cf66
description: "Python Built-in Set Mutation for In-Memory Membership Tracking: Mutations Shared Memory Set Structures Accessed"
metadata:
  actual:
    adr_id: cf66ce3d-26cb-4005-a8c0-27b5be2534ee
    status: accepted
    candidate_group_id: 0e766fb4-18e2-48d1-a6aa-ba2968a5a4c8
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .agents/skills/**
      - .github/scripts/**
      - examples/**
      - integration_tests/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Python Built-in Set Mutation for In-Memory Membership Tracking: Mutations Shared Memory Set Structures Accessed

Scope: applies to `.agents/skills/**`, `.github/scripts/**`, `examples/**`, `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Ephemeral state tracking, deduplication, and active task registry within single-process execution scopes.
- Runtime lifecycle management where data durability across process restarts is not required.

### Rules

- **R-CF66CE3D-001** SHOULD: Mutations to shared in-memory set structures accessed concurrently across asynchronous tasks or threads SHOULD be guarded by synchronization primitives or confined to thread-confined contexts.

### Verify

- Discover the project test runner and execute the automated test suite covering state management and concurrency to verify collection integrity.
- Discover the static analysis tool configured in the repository and run type and lint checks across state tracking modules.

**Accept when:**

- Automated unit and integration test suites pass without race conditions or memory leaks during state tracking operations.
- Static analysis reports zero type errors or invalid collection mutations across runtime modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executed during continuous integration workflows.
- Verified by: Peer review focusing on state lifecycle boundaries and concurrency safety.
- Violation handling: Continuous integration check failures block pull request merging.
- Violation handling: Code review flags requiring remediation before deployment.
- Exception process: Architectural review and written approval documenting the need for alternate state tracking mechanisms.
</enforcement>
