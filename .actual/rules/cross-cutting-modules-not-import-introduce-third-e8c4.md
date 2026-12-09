---
version: 2
name: cross-cutting-modules-not-import-introduce-third-e8c4
description: "Standard Library datetime Module Adoption for Temporal State and Event Auditing: Modules Not Import Introduce Third Party"
metadata:
  actual:
    adr_id: e8c4ef32-993f-40df-8b71-d40916802515
    status: accepted
    candidate_group_id: 8f7681c3-576c-43cc-a43d-b8f8ec13d622
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library datetime Module Adoption for Temporal State and Event Auditing: Modules Not Import Introduce Third Party

Scope: applies to `examples/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Domain models, session persistence layers, audit event schemas, and orchestration coordinators that generate, persist, or evaluate timestamps.

### Rules

- **R-E8C4EF32-001** MUST_NOT: Modules MUST_NOT import or introduce third-party datetime or calendar manipulation libraries for standard timestamp recording and session tracking.

### Verify

- Discover the project test runner and execute the test suite covering session persistence and audit event serialization.
- Discover the project static type checker and run analysis to ensure all datetime fields maintain strict typing without untyped conversions.
- Discover the project linter to verify no prohibited third-party date libraries are introduced into core modules.

**Accept when:**

- All unit and integration tests for session persistence and event schemas pass without temporal conversion failures.
- Static type analysis confirms all temporal fields adhere to datetime type contracts across core modules.
- Linting and import checks report zero unauthorized date manipulation dependencies in core packages.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing static analysis and test validation suites.
- Verified by: Peer code review verifying adherence to UTC timezone conventions and standard module imports.
- Violation handling: Pull requests introducing third-party datetime libraries or naive datetime usage in core schemas will be blocked until remediated.
- Exception process: Exceptions for boundary-specific date parsing must be submitted via architectural review with documented justification.
</enforcement>
