---
version: 2
name: cross-cutting-boundary-serialization-adapters-accept-c-088b
description: "Standard Library uuid Module Adoption for Distributed Entity and Session Identification: Boundary Serialization Adapters Accept Canonical Hyphenated"
metadata:
  actual:
    adr_id: 088b9467-f994-45f5-9ba0-40cc23d6bd31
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

# Standard Library uuid Module Adoption for Distributed Entity and Session Identification: Boundary Serialization Adapters Accept Canonical Hyphenated

Scope: applies to `examples/agent_patterns/**`, `examples/customer_service/**`, `examples/live/app/**`, `examples/sandbox/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Lifecycle models, state persistence schemas, and session containers requiring cross-process identification.
- Distributed audit event streams, task delegations, and execution tracing contexts.

### Rules

- **R-088B9467-001** MAY: Boundary serialization adapters MAY accept canonical hyphenated string representations and coerce them into native identifier types during deserialization.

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
