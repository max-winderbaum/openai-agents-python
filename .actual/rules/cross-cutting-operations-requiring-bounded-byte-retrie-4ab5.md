---
version: 2
name: cross-cutting-operations-requiring-bounded-byte-retrie-4ab5
description: "Standard Library io Module Stream Contract Adoption: Operations Requiring Bounded Byte Retrieval Consume"
metadata:
  actual:
    adr_id: 4ab51f9f-858a-4c38-8d31-534aef8f3d86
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

# Standard Library io Module Stream Contract Adoption: Operations Requiring Bounded Byte Retrieval Consume

Scope: applies to `examples/sandbox/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Binary data transfer operations between host processes, sandbox sessions, provider extensions, snapshot stores, and archive processing pipelines.

### Rules

- **R-4AB51F9F-001** SHOULD: Operations requiring bounded byte retrieval SHOULD consume streams through chunked windowed buffers without altering or resetting underlying stream positioning unless seek capability is explicitly verified.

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
