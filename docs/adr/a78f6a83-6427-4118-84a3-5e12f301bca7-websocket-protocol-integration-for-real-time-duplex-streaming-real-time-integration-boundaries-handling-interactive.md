---
version: 2
name: a78f6a83-6427-4118-84a3-5e12f301bca7-websocket-protocol-integration-for-real-time-duplex-streaming-real-time-integration-boundaries-handling-interactive
description: "WebSocket Protocol Integration for Real-Time Duplex Streaming: Real Time Integration Boundaries Handling Interactive"
metadata:
  actual:
    adr_id: a78f6a83-6427-4118-84a3-5e12f301bca7
    status: accepted
    candidate_group_id: 1b825f30-de13-4c4e-bd84-9951a097206e
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/live/app/**
      - examples/realtime/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# WebSocket Protocol Integration for Real-Time Duplex Streaming: Real Time Integration Boundaries Handling Interactive

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `examples/live/app/**`
- `examples/realtime/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Real-time voice and conversational integration boundaries require persistent, bidirectional communication channels between clients and backend runtime services.
- Interactive voice systems and media streaming adapters must transmit continuous audio buffers and control event envelopes with sub-second latency.
- Integration points with external telephony networks and browser interfaces demand reliable connection lifecycles, authentication handshakes, and graceful cancellation routines.

## Problem Statement

Real-time voice and conversational systems require continuous, full-duplex transmission of audio buffers, model outputs, and client events. Conventional request-response protocols introduce unacceptable connection latency and lack native mechanisms for bi-directional signaling, such as interrupting ongoing responses or streaming live audio chunks. An established architectural pattern is necessary to ensure consistent connection handshakes, structured payload envelopes, robust lifecycle cleanup, and secure resource allocation across all real-time integration surfaces.

## Decision

- **R-A78F6A83-001** MUST: Real-time integration boundaries handling interactive voice, media streams, or live agent events MUST establish asynchronous full-duplex WebSocket connections for bidirectional streaming communication.

## Policy Block

In scope:

- All service boundaries and endpoints that handle live audio streaming, media feeds, and bidirectional conversational event exchanges.
- Integration adapters connecting external telephony providers, browser clients, and real-time model communication channels.

Out of scope:

- Standard stateless REST API endpoints servicing request-response queries.
- Asynchronous background batch processing tasks where streaming latency is not an architectural requirement.

## Rationale

- Full-duplex WebSocket connections provide the requisite low-latency bidirectional pipeline for continuous audio streaming and instantaneous conversational interruption.
- Explicit handshake validation and signature verification before connection acceptance prevent unauthorized access and resource exhaustion on underlying services.
- Structured event envelopes with explicit type discriminators ensure predictable contract boundaries between diverse clients and backend agent runners.
- Shielded task cancellation guarantees that network disconnects cleanly release upstream external allocations without orphaned connections.

## Consequences

Positive:

- Enables low-latency, bidirectional streaming of continuous audio buffers and structured conversational event envelopes.
- Provides real-time barge-in and conversational interruption capabilities by allowing client-initiated control frames to cancel ongoing assistant responses.
- Reduces protocol framing and connection negotiation overhead compared to repeated HTTP transactional cycles.

Negative:

- Stateful connection management requires dedicated memory per active session and complicates horizontal load balancing.
- Handling asynchronous message interleaving, audio chunk ordering, and client interruptions increases control-flow complexity.
- Network interruptions require custom reconnection handshakes, session recovery mechanisms, and client-side retry policies.

## Alternatives

- HTTP Long-Polling or Server-Sent Events (SSE) with Separate HTTP POST Streams (rejected)
  Rejected because: Half-duplex SSE requires maintaining separate HTTP request streams for upstream audio and client commands, introducing substantial header overhead and round-trip latency incompatible with conversational interruption handling.
  When valid: Unidirectional push notifications or telemetry feeds where client upstream communication is negligible or infrequent.
- Raw TCP or UDP Sockets without Application-Layer Framing (rejected)
  Rejected because: Lacks native browser protocol compatibility, standard HTTP handshake upgrades, header authentication mechanisms, and established frame fragmentation conventions.
  When valid: Ultra-low-latency peer-to-peer transport layers where specialized binary protocols operate over custom networking runtimes.

## Risks

- Unauthenticated WebSocket connections could lead to denial of service or resource exhaustion on backend streaming services.
  Mitigation: Implement strict pre-handshake authentication, signature verification, and origin filtering prior to socket acceptance.
  Owner: engineering team
- High-frequency audio streaming from slow or malicious clients may induce memory leaks and event-loop lag.
  Mitigation: Enforce bounded inbound buffer sizes and non-blocking asynchronous queue processing with appropriate chunk drops or flow pauses when thresholds are exceeded.
  Owner: engineering team
- Sudden client disconnects or cancellation signals can abandon allocated sessions and upstream streaming resources.
  Mitigation: Wrap connection close routines inside shielded execution scopes to ensure clean deallocation even upon task cancellation.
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
- Encapsulate connection event loops within discrete session handler objects that own socket lifecycles and downstream resource allocation.
- Employ non-blocking queues or buffer pools to decouple inbound network transport from computational audio processing tasks.
- Ensure that all connection cleanup tasks use shielded scopes to prevent premature task cancellation from stranding external service sessions.

## Continuation Context

Verify commands:

- Discover and run the project test suite validating real-time streaming integration endpoints and socket lifecycle behavior.
- Discover and run the repository static analysis and type checking tools across integration boundary modules.

Accept when:

- All real-time integration boundary endpoints authenticate handshakes and reject unvalidated connections with standard closure codes before resource allocation.
- Asynchronous bidirectional event dispatchers correctly parse typed payload envelopes and process audio chunks without blocking the event loop.
- Connection termination and cancellation handling execute clean resource deallocation under shielded task scopes without connection leaks.

## Enforcement

- Verified by: Static code analysis and architectural boundary linting verifying WebSocket connection lifecycle encapsulation and cancellation shielding.
- Verified by: Automated integration test suites validating handshake authentication, payload schema validation, and socket closure semantics.
- Verified by: Peer review on all integration boundary modifications interacting with real-time media or streaming event protocols.
- Violation handling: Pull requests containing unvalidated real-time connection acceptance or unshielded termination routines are blocked from merge.
- Violation handling: Deviations discovered during code review require refactoring to conform to standardized asynchronous message loops and lifecycle management.
- Exception process: Submit an architectural exception request documenting why bidirectional real-time streaming is unneeded and detailing alternative transport latency characteristics.
- Exception process: Obtain approval from the integration architecture team and security reviewers before merging non-standard real-time boundary implementations.
