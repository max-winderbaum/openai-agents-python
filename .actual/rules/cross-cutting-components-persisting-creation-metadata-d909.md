---
version: 2
name: cross-cutting-components-persisting-creation-metadata-d909
description: "Standard Library time Module Adoption for Temporal Controls and Timestamps: Components Persisting Creation Metadata Streaming Response"
metadata:
  actual:
    adr_id: d909a847-9194-480a-9efd-32db065928e4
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

# Standard Library time Module Adoption for Temporal Controls and Timestamps: Components Persisting Creation Metadata Streaming Response

Scope: applies to `examples/financial_research_agent/**`, `examples/realtime/twilio/**`, `examples/research_bot/**`, `examples/voice/static/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Internal framework components performing deadline calculation, retry backoff delays, concurrency synchronization timeouts, and event timestamping.
- Session persistence adapters, execution sandbox runners, model stream converters, and realtime event trackers.

### Rules

- **R-D909A847-001** MUST: Components persisting creation metadata or streaming response timestamps MUST generate epoch timestamps using the standard library time module.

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
