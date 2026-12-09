---
version: 2
name: cross-cutting-asynchronous-stream-consumers-wrap-strea-f484
description: "Standard-Library contextlib Adoption for Contextual Scoping and Resource Lifecycle Management: Asynchronous Stream Consumers Wrap Streaming Generators"
metadata:
  actual:
    adr_id: f4848e7e-80f1-4a9e-81fd-c45973151201
    status: accepted
    candidate_group_id: 649b320b-5f63-4a49-befc-5aed782453d4
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/mcp/manager_example/**
      - examples/realtime/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard-Library contextlib Adoption for Contextual Scoping and Resource Lifecycle Management: Asynchronous Stream Consumers Wrap Streaming Generators

Scope: applies to `examples/mcp/manager_example/**`, `examples/realtime/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All runtime execution contexts, tracing span boundaries, and streaming session wrappers.
- Sandbox resource allocation, configuration management, and session lifetime routines.
- Asynchronous generator consumers and stream iteration pipelines.

### Rules

- **R-F4848E7E-001** MUST: Asynchronous stream consumers MUST wrap streaming generators with contextlib.aclosing to ensure prompt resource finalization upon early termination, iteration completion, or error propagation.

### Verify

- Discover and run the repository static analysis and linting suite to verify compliance with context manager conventions.
- Discover and execute the repository test runner to validate deterministic resource cleanup across runtime and session lifecycles.

**Accept when:**

- Static analysis confirms that scoped execution boundaries and asynchronous generator streams employ standard contextlib abstractions instead of manual cleanup boilerplate.
- Automated test suites pass across all runtime and session components with zero resource leak warnings or dangling task states upon completion or cancellation.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and lint inspection integrated into continuous validation suites.
- Verified by: Mandatory peer code review for all modifications affecting runtime lifecycles and stream management.
- Violation handling: Automated validation failures block integration for manual try-finally boilerplate where standard context managers apply.
- Violation handling: Code review rejection for unshielded or unmanaged asynchronous streaming iterations.
- Exception process: Submit an architectural deviation request detailing why standard contextlib abstractions are insufficient for the specific resource lifecycle.
- Exception process: Obtain approval from runtime engineering maintainers before merging non-standard resource cleanup patterns.
</enforcement>
