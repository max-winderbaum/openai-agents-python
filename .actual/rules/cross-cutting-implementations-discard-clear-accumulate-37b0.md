---
version: 2
name: cross-cutting-implementations-discard-clear-accumulate-37b0
description: "Python Built-in Set Mutation for In-Memory Membership Tracking: Implementations Discard Clear Accumulated Keys Tracking"
metadata:
  actual:
    adr_id: 37b018b7-7d17-44f6-94df-642185f67f8a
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

# Python Built-in Set Mutation for In-Memory Membership Tracking: Implementations Discard Clear Accumulated Keys Tracking

Scope: applies to `.agents/skills/**`, `.github/scripts/**`, `examples/**`, `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Ephemeral state tracking, deduplication, and active task registry within single-process execution scopes.
- Runtime lifecycle management where data durability across process restarts is not required.

### Rules

- **R-37B018B7-001** MAY: Implementations MAY discard or clear accumulated keys from tracking sets when an execution scope completes to prevent unbounded memory retention during long-running processes.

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
