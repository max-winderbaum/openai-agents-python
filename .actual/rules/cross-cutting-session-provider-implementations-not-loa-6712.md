---
version: 2
name: cross-cutting-session-provider-implementations-not-loa-6712
description: "Standard Library io Module Stream Contract Adoption: Session Provider Implementations Not Load Complete"
metadata:
  actual:
    adr_id: 6712735a-1658-431b-b0f6-8b4b4cbbcfcd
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

# Standard Library io Module Stream Contract Adoption: Session Provider Implementations Not Load Complete

Scope: applies to `examples/sandbox/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Binary data transfer operations between host processes, sandbox sessions, provider extensions, snapshot stores, and archive processing pipelines.

### Rules

- **R-6712735A-001** MUST_NOT: Session and provider implementations MUST_NOT load complete archive payloads or unbounded file contents into contiguous memory buffers during read, write, checksumming, or extraction workflows.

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
