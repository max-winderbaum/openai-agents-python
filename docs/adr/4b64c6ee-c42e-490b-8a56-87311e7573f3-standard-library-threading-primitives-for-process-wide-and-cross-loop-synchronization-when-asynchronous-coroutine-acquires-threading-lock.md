---
version: 2
name: 4b64c6ee-c42e-490b-8a56-87311e7573f3-standard-library-threading-primitives-for-process-wide-and-cross-loop-synchronization-when-asynchronous-coroutine-acquires-threading-lock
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

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `examples/memory/**`
- `examples/realtime/cli/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Multiple components manage shared state, connection pools, and initialization registries across concurrent asynchronous workflows and multiple worker threads.
- Asynchronous synchronization primitives are strictly bound to the specific event loop that instantiates them, triggering runtime failures when accessed across different event loops or thread boundaries.
- Coroutine task cancellation during lock acquisition in asynchronous contexts can leave synchronization mechanisms stranded in an acquired state, causing system-wide deadlocks.
- The standard library threading module provides event-loop-independent synchronization primitives suitable for process-level and thread-local state coordination.

## Problem Statement

Concurrent execution within asynchronous agent runtimes requires coordinating shared class-level registries, schema initialization routines, and database connection pools that may be accessed simultaneously across differing event loops or worker threads. Using loop-scoped asynchronous synchronization creates runtime failures when coroutines execute on alternate loops, while synchronous blocking in coroutines risks deadlocks and lock stranding under coroutine cancellation. A unified synchronization strategy using standard library threading primitives is necessary to coordinate cross-loop resources safely without compromising asynchronous task cancellation.

## Decision

- **R-4B64C6EE-001** MUST: When an asynchronous coroutine acquires a threading lock, the coroutine MUST acquire the lock non-blockingly within a polling loop that yields control to the event loop between attempts to prevent blocking the event loop and avoid stranding the lock upon task cancellation.

## Policy Block

In scope:

- Shared in-memory registries, class-level caches, and schema initialization guards.
- Database connection managers and connection pools accessed across multiple threads or event loops.
- Concurrency guards and session state coordinators spanning asynchronous agent executions.

Out of scope:

- State strictly isolated to a single coroutine execution context without shared concurrency.
- Stateless transformation functions and pure data modeling routines.

Exceptions:

- **EXC-20-001** A database driver or native client provides built-in internal thread-safe pooling and cross-loop connection multiplexing.
  Approval: Architectural review
  Documentation: Record the third-party client thread-safety guarantees in the component documentation.

## Rationale

- Standard library threading primitives operate independently of the running event loop, eliminating loop mismatch errors when tasks migrate between worker threads or separate event loops.
- Polling non-blocking lock acquisition alongside asynchronous sleep prevents cancelled coroutines from stranding acquired locks in background worker tasks.
- Thread-local storage combined with explicit lock tracking guarantees that database connections are not accessed concurrently by competing threads while enabling timely reclamation.

## Consequences

Positive:

- Prevents runtime errors caused by accessing loop-bound locks across heterogeneous event loops.
- Protects shared registries and initialization procedures from data corruption and race conditions across threads.
- Eliminates stranded lock states during coroutine cancellation through non-blocking acquisition loops.

Negative:

- Introduces polling overhead and brief sleep latency during contested lock acquisition in coroutines.
- Requires explicit finalizers and tracking mechanisms to clean up resources associated with dead threads or garbage-collected clients.
- Demands rigorous discipline to prevent holding synchronous locks across blocking operations.

## Alternatives

- Exclusively using asynchronous event-loop locks for all synchronization (rejected)
  Rejected because: Asynchronous locks bind to the instantiating event loop and raise runtime errors when accessed from alternate loops or worker threads, making them unsuitable for process-wide registries.
  When valid: Valid only in strictly single-threaded applications with a single, permanent event loop.
- Blocking synchronous acquisition of threading locks within coroutines (rejected)
  Rejected because: Blocking the main thread stops event loop progress for all concurrent coroutines and risks permanent stranding if the coroutine is cancelled while blocked.
  When valid: Valid only in dedicated worker threads decoupled from the asynchronous event loop.

## Risks

- Contended non-blocking polling loops could consume unnecessary CPU cycles if sleep intervals are misconfigured.
  Mitigation: Enforce fixed, non-zero cooperative yield intervals during lock polling.
  Owner: Engineering team
- Thread-local connections retained after worker thread termination can lead to descriptor exhaustion.
  Mitigation: Maintain active connection registries with alive checks to close and prune connections owned by terminated threads.
  Owner: Engineering team
- Failure to release locks in error or cancellation paths could cause deadlocks.
  Mitigation: Enforce the use of context managers and structured try-finally blocks around every lock acquisition.
  Owner: Engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When coroutines must synchronize on a shared threading lock, invoke the non-blocking acquire method inside a loop that awaits a minimal cooperative sleep until the lock is secured, ensuring clean release within a finally block.
- Pair class-level registration dictionaries with finalizer callbacks linked to the underlying engine or client instance to prevent key reuse collisions and stale memory accumulation.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the test suite covering concurrent session access, memory providers, and runtime synchronization.
- Discover and run static analysis directives to verify proper context manager usage and absence of loop-bound locks in shared class-level state.

Accept when:

- All unit and integration tests testing concurrent session management and thread-safe registries pass without lock stranding or deadlocks.
- Static analysis reports zero improper cross-loop lock bindings or unhandled acquisition paths.

## Enforcement

- Verified by: Automated continuous integration test suites executing concurrency and multi-threaded test suites.
- Verified by: Peer code review verifying correct application of threading primitives and lock acquisition guards.
- Violation handling: Rejection of pull requests containing loop-bound locks on shared class registries or unprotected multi-threaded state access.
- Exception process: Submit an architectural review request detailing driver-level concurrency guarantees justifying an alternative synchronization approach.
