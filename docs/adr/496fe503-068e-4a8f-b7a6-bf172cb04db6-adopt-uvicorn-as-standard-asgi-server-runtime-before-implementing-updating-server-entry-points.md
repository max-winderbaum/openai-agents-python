---
version: 2
name: 496fe503-068e-4a8f-b7a6-bf172cb04db6-adopt-uvicorn-as-standard-asgi-server-runtime-before-implementing-updating-server-entry-points
description: "Adopt Uvicorn as Standard ASGI Server Runtime: Before Implementing Updating Server Entry Points"
metadata:
  actual:
    adr_id: 496fe503-068e-4a8f-b7a6-bf172cb04db6
    status: accepted
    candidate_group_id: 75840400-8507-40e7-bb84-b3944cea6f88
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/live/app/**
      - examples/mcp/manager_example/**
      - examples/realtime/twilio/**
---

# Adopt Uvicorn as Standard ASGI Server Runtime: Before Implementing Updating Server Entry Points

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `examples/live/app/**`
- `examples/mcp/manager_example/**`
- `examples/realtime/twilio/**`

## Context

- Multiple service modules require simultaneous support for low-latency HTTP request-response endpoints and long-lived bidirectional WebSocket streams.
- Asynchronous event-driven I/O is necessary to prevent blocking operations during real-time media streaming and protocol negotiation.
- A standardized ASGI server implementation is needed to host application endpoints and provide unified lifecycle management.

## Problem Statement

Real-time services and streaming endpoints require a high-performance, asynchronous server runtime capable of multiplexing long-lived WebSocket connections and standard HTTP requests concurrently. Relying on inconsistent or synchronous server runtimes risks thread exhaustion, socket leakage, and degraded responsiveness under streaming workloads.

## Decision

- **R-496FE503-001** MUST: Before implementing or updating server entry points, developers MUST inspect the repository lock artifact to resolve the exact version of the adopted ASGI server library.

## Policy Block

In scope:

- All service modules exposing asynchronous HTTP, REST, or real-time WebSocket endpoints.
- Application initialization and entry point routines coordinating server process lifespans.

Out of scope:

- Stand-alone command-line tools without network listening capabilities.
- Batch processing tasks executed purely as scheduled background jobs without HTTP or WebSocket entry points.

Exceptions:

- **EXC-20-001** A standalone utility script or isolated background worker executes outside an HTTP or WebSocket server context.
  Approval: Platform architecture team review
  Documentation: Recorded in the component architecture decision log

## Rationale

- Evidence across three service entry points demonstrates consistent adoption of Uvicorn to serve ASGI applications handling both HTTP and WebSocket protocols.
- Uvicorn delivers standardized ASGI protocol support, allowing seamless execution of asynchronous lifespan events and streaming handlers.
- Consolidating on a single ASGI runtime across services establishes uniform connection handling, lifecycle guarantees, and operational behavior.

## Consequences

Positive:

- Provides high-throughput asynchronous execution for both standard HTTP endpoints and persistent WebSocket streams.
- Enables standardized ASGI lifespan protocol compliance for deterministic resource initialization and teardown.
- Maintains consistent application server semantics across real-time streaming and tool integration services.

Negative:

- Requires strict enforcement against blocking calls to prevent event loop starvation across concurrent streams.
- Demands structured exception handling and explicit cancellation shielding for WebSocket disconnect lifecycles.
- Increases complexity when integrating with legacy synchronous database drivers and libraries.

## Alternatives

- Synchronous WSGI server runtime (rejected)
  Rejected because: Cannot natively support bidirectional WebSocket connections and asynchronous streaming without worker thread exhaustion.
  When valid: Stateless request-response HTTP services with exclusively synchronous business logic.
- Custom low-level socket protocol implementation (rejected)
  Rejected because: Incurs massive maintenance overhead and lacks standardized ASGI middleware and routing interoperability.
  When valid: Specialized non-standard transport protocols where ASGI specification overhead cannot be tolerated.

## Risks

- Inadvertent invocation of blocking synchronous functions in request handlers can starve the single-threaded event loop.
  Mitigation: Enforce static analysis rules and code review standards that mandate offloading blocking work to worker threads or external task processors.
  Owner: Engineering team
- Premature client disconnections during streaming can cause unhandled exceptions and dangling connection state.
  Mitigation: Encapsulate socket cleanup logic inside cancellation shields and structured try-finally blocks.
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
- Configure server worker instances and event loop policies using environment variables discovered from project deployment manifests.
- Structure server lifecycle hooks around asynchronous lifespan context managers to ensure reliable resource reclamation.
- Implement cancellation shielding for streaming cleanup routines to guarantee graceful socket termination during cancellation cascades.

## Continuation Context

Verify commands:

- Discover and run the project test runner to execute server integration and connection lifecycle test suites.
- Discover and run the project static analysis and linting tools to verify ASGI entry point configurations and async handler signatures.

Accept when:

- All server entry points and endpoints run asynchronously on the adopted ASGI runtime without unhandled blocking I/O warnings.
- Automated test suites covering HTTP and WebSocket lifecycle events pass under the discovered project test runner.
- Verification directives for static analysis and type checking pass with zero rule violations.

## Enforcement

- Verified by: Automated continuous integration checks executing repository test and lint suites.
- Verified by: Static analysis scanning server initialization patterns and coroutine definitions.
- Verified by: Peer code reviews verifying compliance with asynchronous execution and cancellation shielding standards.
- Violation handling: Continuous integration builds fail upon detection of non-compliant server runtimes or unshielded blocking calls in server entry points.
- Violation handling: Code reviews block merges until server entry points and endpoint handlers adhere to the specified ASGI conventions.
- Violation handling: Architectural audit alerts trigger remediation tasks for non-compliant service configurations.
- Exception process: Submit an architecture review request detailing the functional limitations preventing ASGI runtime adoption.
- Exception process: Obtain written approval from the backend engineering review board prior to deploying non-standard server runtimes.
- Exception process: Document approved exceptions in the repository architecture log alongside benchmark justifications.
