---
version: 2
name: cross-cutting-data-models-schemas-capturing-temporal-b11a
description: "Standard Library datetime Module Adoption for Temporal State and Event Auditing: Data Models Schemas Capturing Temporal Fields"
metadata:
  actual:
    adr_id: b11ac707-4f88-4490-9a1c-72ccef30e2b2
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

# Standard Library datetime Module Adoption for Temporal State and Event Auditing: Data Models Schemas Capturing Temporal Fields

Scope: applies to `examples/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Domain models, session persistence layers, audit event schemas, and orchestration coordinators that generate, persist, or evaluate timestamps.

### Rules

- **R-B11AC707-001** SHOULD: Data models and schemas capturing temporal fields SHOULD define field defaults using UTC factory callables rather than static timestamps.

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
