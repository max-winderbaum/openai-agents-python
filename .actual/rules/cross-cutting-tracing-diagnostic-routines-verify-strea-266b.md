---
version: 2
name: cross-cutting-tracing-diagnostic-routines-verify-strea-266b
description: "Standard Library logging Module Adoption for Agent Tracing: Tracing Diagnostic Routines Verify Stream Handler"
metadata:
  actual:
    adr_id: 266bd3e2-4c79-4b52-933e-fec39568592c
    status: accepted
    candidate_group_id: 3b193405-ec88-4f18-b7a0-2f633c935f9e
    evidence:
      source: deep
  scope:
    root: src/agents/tracing
---

# Standard Library logging Module Adoption for Agent Tracing: Tracing Diagnostic Routines Verify Stream Handler

Scope: applies to `src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Tracing provider implementation, tracing processors, and internal observability modules that emit telemetry diagnostics.

### Rules

- **R-266BD3E2-001** MUST: Tracing diagnostic routines MUST verify stream handler validity before writing events to prevent logging failures on closed output streams.

### Verify

- Discover and execute the project verification test suite to validate logging integration across agent tracing modules.
- Run the project static analysis and linting suite to check compliance with logger namespace conventions and callable message patterns.

**Accept when:**

- All tracing test suites pass without unhandled stream handler errors or logger initialization failures.
- Static analysis confirms all diagnostic emissions within tracing components use designated namespaced logger instances.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test runs and automated static analysis rules checking logger instantiation and handler usage.
- Verified by: Peer code review verifying deferred evaluation patterns for debug-level diagnostics.
- Violation handling: Direct writes to standard streams or unnamespaced root logger calls in tracing modules will be blocked during code review and fail static analysis gates.
- Exception process: Exceptions must be submitted via architectural review issue detailing why standard library namespaced logging cannot meet the telemetry requirement.
</enforcement>
