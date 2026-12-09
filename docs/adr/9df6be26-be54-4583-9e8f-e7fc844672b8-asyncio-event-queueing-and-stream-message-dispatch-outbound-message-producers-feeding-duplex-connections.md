---
version: 2
name: 9df6be26-be54-4583-9e8f-e7fc844672b8-asyncio-event-queueing-and-stream-message-dispatch-outbound-message-producers-feeding-duplex-connections
description: "asyncio Event Queueing and Stream Message Dispatch: Outbound Message Producers Feeding Duplex Connections"
metadata:
  actual:
    adr_id: 9df6be26-be54-4583-9e8f-e7fc844672b8
    status: accepted
    candidate_group_id: 59dd8a77-fa82-44bd-9181-8e03c6fb6998
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/live/app/**
      - examples/realtime/app/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# asyncio Event Queueing and Stream Message Dispatch: Outbound Message Producers Feeding Duplex Connections

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `examples/live/app/**`
- `examples/realtime/app/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Realtime duplex streaming integrations require continuous bidirectional message exchange between local runtime components and external streaming endpoints.
- Handling concurrent incoming events alongside sequential outbound command dispatch demands non-blocking queuing mechanisms to avoid thread exhaustion and race conditions.
- Standardizing asynchronous event sequencing across transport boundaries isolates networking protocols from internal delegation workflows.

## Problem Statement

Realtime streaming integrations and bidirectional conversational protocols must coordinate concurrent incoming events with ordered outbound transmissions without blocking the event loop or introducing race conditions.

## Decision

- **R-9DF6BE26-001** MUST: Outbound message producers feeding duplex connections MUST format payloads into structured event dictionaries before placing them onto transmission queues or calling transport send routines.

## Policy Block

In scope:

- All duplex streaming adapters, realtime server endpoints, and agent delegation dispatchers handling event streams.
- In-process message coordination between incoming network frames and outbound dispatch queues.

Out of scope:

- Stateless unary request-response HTTP endpoint handlers.
- Offline batch file transformation scripts that do not maintain active transport connections.

Exceptions:

- **EXC-27-001** A streaming protocol transport adapter is strictly limited to synchronous third-party drivers that execute within a dedicated background thread pool.
  Approval: Integration Architecture Lead
  Documentation: Record the synchronous boundary in the module docstring detailing thread pool sizing and worker cleanup semantics.

## Rationale

- Standardizing on native non-blocking queueing and coroutine dispatch provides deterministic message ordering across streaming boundaries without external message broker overhead.
- Asyncio primitives integrate natively with language coroutine lifecycles, enabling clean teardown and error propagation when transport connections disconnect.

## Consequences

Positive:

- Eliminates blocking thread pool contention across concurrent duplex client and server sessions.
- Enables structured event dispatching and ordered payload processing with native coroutine cooperation.
- Keeps streaming integration decoupled from heavy external message broker dependencies for local connection lifetimes.

Negative:

- Requires disciplined cancellation and lifetime management to prevent coroutine leaks when connections terminate unexpectedly.
- Unbounded in-memory queues risk memory exhaustion if backpressure throttling is omitted during high-rate incoming event bursts.

## Alternatives

- External distributed message broker infrastructure (rejected)
  Rejected because: Introduces substantial operational overhead, network latency, and deployment complexity that is disproportionate for process-local connection multiplexing and point-to-point streaming event routing.
  When valid: Valid when multiple independent service nodes must persist and share distributed task queues across decoupled cluster topologies.
- Thread-based blocking queues with multi-threaded socket workers (rejected)
  Rejected because: Consumes excessive operating system thread resources under high numbers of concurrent streaming sessions and complicates cooperative cancellation semantics.
  When valid: Valid when integrating with legacy synchronous blocking socket drivers that lack native non-blocking coroutine support.

## Risks

- Memory exhaustion caused by unbounded queue accumulation during transport stalls or consumer slowdown.
  Mitigation: Apply bounded queue sizes or consumer throttling mechanisms when processing bursts from high-throughput streaming producers.
  Owner: Integration Engineering Team
- Dangling coroutines and task leaks resulting from uncaught cancellation during sudden transport disconnects.
  Mitigation: Wrap queue worker tasks in structured task groups or explicit cleanup handlers that drain queues on transport disconnect.
  Owner: Integration Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Encapsulate queue consumers within supervised task loops that catch cancellation signals and clean up attached session state.
- Normalize outbound payloads into typed structured event envelopes before placing them on asynchronous queues or transport send buffers.

## Continuation Context

Verify commands:

- Discover the project static analysis runner and execute it against integration modules to check for blocking calls within asynchronous handlers.
- Discover the test execution runner and run streaming integration test suites to verify ordered event dispatch and clean session shutdown.

Accept when:

- Static analysis confirms all duplex connection streaming handlers and delegation workers route outbound messages through asyncio asynchronous event queues or coroutine send calls.
- Automated test suites pass with mock and live streaming connection fixtures demonstrating orderly teardown and absence of unhandled queue backpressure exceptions.

## Enforcement

- Verified by: Automated linting rules verifying non-blocking queue method invocation in asynchronous transport handlers.
- Verified by: Architecture conformance checks during pull request review.
- Verified by: Integration test validation of connection lifecycle management and cancellation handling.
- Violation handling: Pull requests introducing blocking queue calls or unmanaged background queue consumers are blocked at continuous integration.
- Violation handling: Identified violations must be refactored to use non-blocking asynchronous event coordination before deployment.
- Exception process: Submit an architecture variance request documenting the transport driver constraints that prevent non-blocking coroutine integration.
- Exception process: Obtain approval from integration architecture maintainers prior to merging alternate synchronization mechanisms.
