---
version: 2
name: fe23ff37-923c-41e9-9785-d7899d92b098-standard-library-copy-module-for-state-duplication-and-mutation-isolation-when-objects-contain-uncopyable-runtime-handles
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `examples/basic/**`
- `examples/memory/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Asynchronous agent execution coordinates multiple concurrent tasks, nested tool invocations, and multi-turn state transitions that share mutable data structures.
- Without explicit duplication, modifications to tool inputs, conversation history items, or session persistence payloads leak across operational boundaries and retry attempts.
- The standard library copy module provides standard mechanisms for shallow and deep object replication to isolate state transitions safely.

## Problem Statement

In multi-turn, concurrent agent runtimes, passing mutable configuration, tool payload, and session history structures across asynchronous tasks and execution boundaries causes unintended side effects, state pollution during retries, and race conditions. An established, standardized mechanism is required to duplicate and isolate state cleanly across runtime boundaries.

## Decision

- **R-FE23FF37-001** MUST: When objects contain uncopyable runtime handles, synchronization locks, or active resource descriptors, implementations MUST define explicit cloning methods that handle or exclude uncopyable fields rather than invoking unconstrained deep copies.

## Policy Block

In scope:

- All runtime execution modules, session persistence layers, tool execution dispatchers, handoff history managers, and capability plugins handling mutable payload structures.

Out of scope:

- Pure mathematical functions, immutable value objects, and internal primitive calculations operating exclusively within a single synchronous stack frame.

## Rationale

- The standard library copy module provides built-in, reliable shallow and deep duplication without relying on third-party dependencies or external serialization overhead.
- Thirty distinct codebase modules explicitly leverage copy routines to protect execution boundaries, session records, and tool payloads against unintended in-place mutation.
- Clear guidelines on shallow versus deep duplication enable developers to balance mutation safety against recursive object graph traversal overhead.

## Consequences

Positive:

- Eliminates state contamination and race conditions between concurrent tasks, resumed turns, and tool executions.
- Guarantees repeatable, deterministic state compaction, session persistence, and handoff history replay without unexpected side effects.
- Standardizes on language-level built-in modules without introducing external runtime dependencies for data duplication.

Negative:

- Deep copying complex, deeply nested object hierarchies introduces additional memory allocations and CPU overhead.
- Naive deep copying can fail when objects contain uncopyable runtime attributes such as thread locks, open streams, or socket descriptors, necessitating custom clone logic.

## Alternatives

- Relying on in-place mutations without copying and assuming caller ownership discipline (rejected)
  Rejected because: Shared mutable references inevitably lead to race conditions, unexpected side effects during retries, and corrupted session histories in concurrent asynchronous execution environments.
  When valid: Only in strictly isolated, single-threaded contexts where performance overhead is completely prohibitive and ownership is provably linear.
- Mandating universal serialization and deserialization cycles for every state duplication boundary (rejected)
  Rejected because: Serializing through text or intermediate format representations introduces substantial CPU serialization latency and loses in-memory object types or runtime semantics.
  When valid: When persisting state across process, network, or persistent storage boundaries rather than in-process task boundaries.

## Risks

- Performance degradation from excessive deep copying of large or deeply nested conversational history graphs.
  Mitigation: Profile hot runtime loops and prefer shallow copies or immutable views where nested mutations are structurally prohibited.
  Owner: engineering team
- Runtime failures when deep copying objects that reference non-picklable or active system handles.
  Mitigation: Implement custom cloning methods on complex objects that exclude non-duplicable attributes such as locks, processes, or file descriptors.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Distinguish carefully between shallow copying and deep copying; apply shallow replication where inner items are immutable primitives, and deep copying where nested structures undergo downstream mutations.
- When designing models and capability classes that manage system handles or synchronization locks, implement tailored clone methods that replicate domain configuration while excluding or re-initializing runtime handles.

## Continuation Context

Verify commands:

- Discover and run the project static analysis suite to verify standard library module usage and import conventions across all runtime packages.
- Discover and execute unit and integration test suites that exercise state duplication, capability cloning, and session persistence under concurrent execution.

Accept when:

- All static analysis checks verify that mutable state transferred across task boundaries or session persistence points uses standard library copy routines or designated cloning methods.
- Concurrent execution and state-replay test suites pass without race conditions, cross-task contamination, or unexpected state mutation.

## Enforcement

- Verified by: Static analysis rules auditing cross-boundary state handoffs and concurrency dispatch paths.
- Verified by: Automated regression test suites verifying state isolation, session replay, and mutation immunity under concurrent workloads.
- Verified by: Peer code review on modifications to runtime state, session persistence, and capability lifecycle managers.
- Violation handling: Automated build pipelines fail on unmitigated direct mutations of shared session or tool state containers.
- Violation handling: Code review rejection for any runtime feature passing mutable inputs across async tasks without explicit cloning or copying.
- Exception process: Submit an architectural exception request documenting the specific memory or throughput constraint requiring shared references.
- Exception process: Demonstrate provable object immutability or single-owner lifespan verification via review sign-off before bypassing copy requirements.
