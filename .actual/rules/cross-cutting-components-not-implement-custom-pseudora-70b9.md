---
version: 2
name: cross-cutting-components-not-implement-custom-pseudora-70b9
description: "Standard Library uuid Module Adoption for Distributed Entity and Session Identification: Components Not Implement Custom Pseudorandom String"
metadata:
  actual:
    adr_id: 70b97e79-9e31-46a7-8b4b-93a83fc256af
    status: accepted
    candidate_group_id: f07c2184-b5b1-4556-a966-e377249f0b00
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/agent_patterns/**
      - examples/customer_service/**
      - examples/live/app/**
      - examples/sandbox/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library uuid Module Adoption for Distributed Entity and Session Identification: Components Not Implement Custom Pseudorandom String

Scope: applies to `examples/agent_patterns/**`, `examples/customer_service/**`, `examples/live/app/**`, `examples/sandbox/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Lifecycle models, state persistence schemas, and session containers requiring cross-process identification.
- Distributed audit event streams, task delegations, and execution tracing contexts.

### Rules

- **R-70B97E79-001** MUST_NOT: Components MUST_NOT implement custom pseudorandom string generators or sequential counters for distributed session or event identity.

### Verify

- Discover the project test runner and execute the test suite covering session state and event identity validation.
- Discover the project static type checker and run type validation across modules defining identifier schemas.
- Discover the project static analysis linter and inspect codebases for unauthorized custom identifier generation routines.

**Accept when:**

- All unit and integration tests asserting session and event identifier generation and deserialization pass with zero errors.
- Static type checking completes with zero errors on all identifier attributes.
- Static analysis confirms no custom pseudorandom string routines or uncoordinated sequential identifier generators are used in domain identity models.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites and static type validation.
- Verified by: Peer code review for pull requests modifying domain entities, session states, or event models.
- Violation handling: Continuous integration failure for type errors or unauthorized identifier generation routines.
- Violation handling: Rejection of pull requests introducing custom random string generators or external identifier allocation dependencies.
- Exception process: Submit an architectural review request detailing the external boundary constraints requiring non-standard identifier formats.
- Exception process: Obtain explicit sign-off from the architecture review board prior to merging boundary adapter exceptions.
</enforcement>
