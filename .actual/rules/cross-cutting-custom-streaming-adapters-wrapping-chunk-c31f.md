---
version: 2
name: cross-cutting-custom-streaming-adapters-wrapping-chunk-c31f
description: "Standard Library io Module Stream Contract Adoption: Custom Streaming Adapters Wrapping Chunk Iterators"
metadata:
  actual:
    adr_id: c31f6aaa-3a57-49fc-8b5e-049f1fee2fdd
    status: accepted
    candidate_group_id: afe114b0-e821-45bb-90aa-3425a660feb4
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/sandbox/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library io Module Stream Contract Adoption: Custom Streaming Adapters Wrapping Chunk Iterators

Scope: applies to `examples/sandbox/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Binary data transfer operations between host processes, sandbox sessions, provider extensions, snapshot stores, and archive processing pipelines.

### Rules

- **R-C31F6AAA-001** MUST: Custom streaming adapters wrapping chunk iterators or external data sources MUST subclass io.IOBase and implement stream protocol methods including readable, read, readinto, and close to guarantee compatibility with standard library consumers.

### Verify

- Discover the project test runner and execute the unit and integration test suites validating stream adapters and archive handling.
- Discover the project type checker and execute static analysis across sandbox session interfaces to verify io.IOBase contract compliance.

**Accept when:**

- All stream adapter and session file transfer test suites complete with zero failures and confirm bounded memory consumption during large payload transfers.
- Static type analysis verifies that public read, write, persist, and hydrate signatures adhere strictly to io.IOBase interface types.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline executing test suites with memory and leak assertions.
- Verified by: Static type checking validating stream interface typing on all public session contracts.
- Verified by: Peer code review verifying stream closure, resource cleanup, and absence of unbounded memory buffering.
- Violation handling: Pull requests introducing unbounded payload buffering or violating io.IOBase contract compliance are blocked by automated continuous integration gates.
- Exception process: Exceptions for micro-payloads or synchronous diagnostic utilities must be reviewed and approved by the architecture review board with documented memory impact analysis.
</enforcement>
