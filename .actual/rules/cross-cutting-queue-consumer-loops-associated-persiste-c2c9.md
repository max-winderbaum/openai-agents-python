---
version: 2
name: cross-cutting-queue-consumer-loops-associated-persiste-c2c9
description: "asyncio Event Queueing and Stream Message Dispatch: Queue Consumer Loops Associated Persistent Connections"
metadata:
  actual:
    adr_id: c2c93f11-c0cc-4fff-ae6b-a82b75576449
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

# asyncio Event Queueing and Stream Message Dispatch: Queue Consumer Loops Associated Persistent Connections

Scope: applies to `examples/live/app/**`, `examples/realtime/app/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All duplex streaming adapters, realtime server endpoints, and agent delegation dispatchers handling event streams.
- In-process message coordination between incoming network frames and outbound dispatch queues.

### Rules

- **R-C2C93F11-001** MUST: Queue consumer loops associated with persistent connections MUST handle cancellation exceptions and ensure underlying session transports are gracefully closed upon loop exit.

### Verify

- Discover the project static analysis runner and execute it against integration modules to check for blocking calls within asynchronous handlers.
- Discover the test execution runner and run streaming integration test suites to verify ordered event dispatch and clean session shutdown.

**Accept when:**

- Static analysis confirms all duplex connection streaming handlers and delegation workers route outbound messages through asyncio asynchronous event queues or coroutine send calls.
- Automated test suites pass with mock and live streaming connection fixtures demonstrating orderly teardown and absence of unhandled queue backpressure exceptions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated linting rules verifying non-blocking queue method invocation in asynchronous transport handlers.
- Verified by: Architecture conformance checks during pull request review.
- Verified by: Integration test validation of connection lifecycle management and cancellation handling.
- Violation handling: Pull requests introducing blocking queue calls or unmanaged background queue consumers are blocked at continuous integration.
- Violation handling: Identified violations must be refactored to use non-blocking asynchronous event coordination before deployment.
- Exception process: Submit an architecture variance request documenting the transport driver constraints that prevent non-blocking coroutine integration.
- Exception process: Obtain approval from integration architecture maintainers prior to merging alternate synchronization mechanisms.
</enforcement>
