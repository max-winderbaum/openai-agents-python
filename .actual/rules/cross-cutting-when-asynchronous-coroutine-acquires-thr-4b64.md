---
version: 2
name: cross-cutting-when-asynchronous-coroutine-acquires-thr-4b64
description: "Standard Library Threading Primitives for Process-Wide and Cross-Loop Synchronization: When Asynchronous Coroutine Acquires Threading Lock"
metadata:
  actual:
    adr_id: 4b64c6ee-c42e-490b-8a56-87311e7573f3
    status: accepted
    candidate_group_id: 84fee8ff-dbc3-4745-a717-e81ade56b293
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/memory/**
      - examples/realtime/cli/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library Threading Primitives for Process-Wide and Cross-Loop Synchronization: When Asynchronous Coroutine Acquires Threading Lock

Scope: applies to `examples/memory/**`, `examples/realtime/cli/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Shared in-memory registries, class-level caches, and schema initialization guards.
- Database connection managers and connection pools accessed across multiple threads or event loops.
- Concurrency guards and session state coordinators spanning asynchronous agent executions.

### Rules

- **R-4B64C6EE-001** MUST: When an asynchronous coroutine acquires a threading lock, the coroutine MUST acquire the lock non-blockingly within a polling loop that yields control to the event loop between attempts to prevent blocking the event loop and avoid stranding the lock upon task cancellation.

### Verify

- Discover the project test runner and execute the test suite covering concurrent session access, memory providers, and runtime synchronization.
- Discover and run static analysis directives to verify proper context manager usage and absence of loop-bound locks in shared class-level state.

**Accept when:**

- All unit and integration tests testing concurrent session management and thread-safe registries pass without lock stranding or deadlocks.
- Static analysis reports zero improper cross-loop lock bindings or unhandled acquisition paths.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing concurrency and multi-threaded test suites.
- Verified by: Peer code review verifying correct application of threading primitives and lock acquisition guards.
- Violation handling: Rejection of pull requests containing loop-bound locks on shared class registries or unprotected multi-threaded state access.
- Exception process: Submit an architectural review request detailing driver-level concurrency guarantees justifying an alternative synchronization approach.
</enforcement>
