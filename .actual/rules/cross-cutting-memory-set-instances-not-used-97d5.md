---
version: 2
name: cross-cutting-memory-set-instances-not-used-97d5
description: "Python Built-in Set Mutation for In-Memory Membership Tracking: Memory Set Instances Not Used Authoritative"
metadata:
  actual:
    adr_id: 97d5c508-cb2c-4c0c-91e4-78d79ff4088e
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

# Python Built-in Set Mutation for In-Memory Membership Tracking: Memory Set Instances Not Used Authoritative

Scope: applies to `.agents/skills/**`, `.github/scripts/**`, `examples/**`, `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Ephemeral state tracking, deduplication, and active task registry within single-process execution scopes.
- Runtime lifecycle management where data durability across process restarts is not required.

### Rules

- **R-97D5C508-001** MUST_NOT: In-memory set instances MUST_NOT be used as the authoritative source of truth for state that requires persistence across process restarts or distribution across multiple runtime nodes.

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
