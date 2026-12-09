---
version: 2
name: cross-cutting-user-facing-presentation-layers-client-81f5
description: "Standard Library datetime Module Adoption for Temporal State and Event Auditing: User Facing Presentation Layers Client Interfaces"
metadata:
  actual:
    adr_id: 81f5aa11-12a5-4bbb-826e-59ac627c85e5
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

# Standard Library datetime Module Adoption for Temporal State and Event Auditing: User Facing Presentation Layers Client Interfaces

Scope: applies to `examples/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Domain models, session persistence layers, audit event schemas, and orchestration coordinators that generate, persist, or evaluate timestamps.

### Rules

- **R-81F5AA11-001** MAY: User-facing presentation layers and client interfaces MAY convert UTC datetime instances to localized timezone representations for display formatting.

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
