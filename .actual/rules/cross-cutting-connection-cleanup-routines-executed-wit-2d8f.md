---
version: 2
name: cross-cutting-connection-cleanup-routines-executed-wit-2d8f
description: "WebSocket Protocol Integration for Real-Time Duplex Streaming: Connection Cleanup Routines Executed Within Shielded"
metadata:
  actual:
    adr_id: 2d8fc6f4-56b6-470a-8391-beb33fb78a30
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

# WebSocket Protocol Integration for Real-Time Duplex Streaming: Connection Cleanup Routines Executed Within Shielded

Scope: applies to `examples/live/app/**`, `examples/realtime/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All service boundaries and endpoints that handle live audio streaming, media feeds, and bidirectional conversational event exchanges.
- Integration adapters connecting external telephony providers, browser clients, and real-time model communication channels.

### Rules

- **R-2D8FC6F4-001** MUST: Connection cleanup routines MUST be executed within shielded cancellation scopes upon disconnection to guarantee that all allocated session tasks and upstream resources are reliably terminated.

### Verify

- Discover and run the project test suite validating real-time streaming integration endpoints and socket lifecycle behavior.
- Discover and run the repository static analysis and type checking tools across integration boundary modules.

**Accept when:**

- All real-time integration boundary endpoints authenticate handshakes and reject unvalidated connections with standard closure codes before resource allocation.
- Asynchronous bidirectional event dispatchers correctly parse typed payload envelopes and process audio chunks without blocking the event loop.
- Connection termination and cancellation handling execute clean resource deallocation under shielded task scopes without connection leaks.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Static code analysis and architectural boundary linting verifying WebSocket connection lifecycle encapsulation and cancellation shielding.
- Verified by: Automated integration test suites validating handshake authentication, payload schema validation, and socket closure semantics.
- Verified by: Peer review on all integration boundary modifications interacting with real-time media or streaming event protocols.
- Violation handling: Pull requests containing unvalidated real-time connection acceptance or unshielded termination routines are blocked from merge.
- Violation handling: Deviations discovered during code review require refactoring to conform to standardized asynchronous message loops and lifecycle management.
- Exception process: Submit an architectural exception request documenting why bidirectional real-time streaming is unneeded and detailing alternative transport latency characteristics.
- Exception process: Obtain approval from the integration architecture team and security reviewers before merging non-standard real-time boundary implementations.
</enforcement>
