---
version: 2
name: cross-cutting-asynchronous-execution-paths-encounterin-6488
description: "Standard Library time Module Adoption for Temporal Controls and Timestamps: Asynchronous Execution Paths Encountering Transient Lock"
metadata:
  actual:
    adr_id: 64880446-a6c7-40c8-ba2e-6623310c3a65
    status: accepted
    candidate_group_id: 8b09fd56-a7f1-416f-9952-4c64ee3958ad
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/financial_research_agent/**
      - examples/realtime/twilio/**
      - examples/research_bot/**
      - examples/voice/static/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library time Module Adoption for Temporal Controls and Timestamps: Asynchronous Execution Paths Encountering Transient Lock

Scope: applies to `examples/financial_research_agent/**`, `examples/realtime/twilio/**`, `examples/research_bot/**`, `examples/voice/static/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Internal framework components performing deadline calculation, retry backoff delays, concurrency synchronization timeouts, and event timestamping.
- Session persistence adapters, execution sandbox runners, model stream converters, and realtime event trackers.

### Rules

- **R-64880446-001** SHOULD: Asynchronous execution paths encountering transient lock contention or retry limits SHOULD employ non-blocking cooperative yielding or worker-thread delegation rather than synchronous sleep on the main event thread.

### Verify

- Discover and execute the project's static analysis suite to verify compliant module imports and timing function usages across all modules.
- Discover and execute the test suites covering session storage backends, execution sandbox polling, and model streaming retry logic to confirm timing accuracy.

**Accept when:**

- All timing operations in runtime, persistence, and sandbox modules utilize standard library time routines without unapproved third-party timing dependencies.
- All automated test suites covering session storage timeouts, streaming buffers, and sandbox retry loops pass deterministically.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and linting checks in continuous integration pipelines.
- Verified by: Peer code review verification for any changes touching session storage, sandbox execution, or streaming retry loops.
- Violation handling: Pull requests introducing non-standard timing dependencies or using wall-clock functions for duration calculations are blocked until remediated.
- Exception process: Requests for exceptions require review and documented approval demonstrating why standard library temporal capabilities cannot fulfill the requirement.
</enforcement>
