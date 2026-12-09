---
version: 2
name: cross-cutting-consumer-inspect-repository-lock-artifac-9fa2
description: "WebSocket Protocol Integration for Real-Time Duplex Streaming: Consumer Inspect Repository Lock Artifact Determine"
metadata:
  actual:
    adr_id: 9fa21d31-230f-47dd-b1e8-75e62e125417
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

# WebSocket Protocol Integration for Real-Time Duplex Streaming: Consumer Inspect Repository Lock Artifact Determine

Scope: applies to `examples/live/app/**`, `examples/realtime/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All service boundaries and endpoints that handle live audio streaming, media feeds, and bidirectional conversational event exchanges.
- Integration adapters connecting external telephony providers, browser clients, and real-time model communication channels.

### Rules

- **R-9FA21D31-001** MUST: The consumer MUST inspect the repository lock artifact to determine the exact resolved versions of all real-time communication and transport dependencies before implementing integration endpoints.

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
