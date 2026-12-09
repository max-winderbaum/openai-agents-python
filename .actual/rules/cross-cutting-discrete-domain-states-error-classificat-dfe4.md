---
version: 2
name: cross-cutting-discrete-domain-states-error-classificat-dfe4
description: "Adoption of Standard Library enum for Discrete Domain States and Classifications: Discrete Domain States Error Classifications Strategy"
metadata:
  actual:
    adr_id: dfe4a6bf-c848-4425-a62e-d586bc453309
    status: accepted
    candidate_group_id: 787494de-e69e-45fe-91bc-7bd19b4d73e8
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - integration_tests/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of Standard Library enum for Discrete Domain States and Classifications: Discrete Domain States Error Classifications Strategy

Scope: applies to `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Domain models, runtime interfaces, configuration structures, error hierarchies, and contract definitions containing discrete finite values.

### Rules

- **R-DFE4A6BF-001** MUST: All discrete domain states, error classifications, strategy selections, and fixed category sets MUST be defined using classes inheriting from the standard library Enum or compound string Enum classes.

### Verify

- Discover the project's static analysis and type checker entry points from repository configuration and execute them across all source modules to verify enumeration type conformity.
- Discover and run the project test runner to execute the test suite, confirming all enumeration member references and serialization conversions pass validation.

**Accept when:**

- Static type analysis passes with zero type mismatch errors regarding enumeration argument parameters across all modules.
- All unit and integration test suites pass without regression in data serialization, error classification, or contract validation.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static type analysis and linting executed during continuous integration workflows.
- Verified by: Mandatory peer code review for all modifications affecting domain models, interfaces, or error definitions.
- Violation handling: Automated pull request checks fail upon detecting raw string or integer substitutions for established enumeration types.
- Violation handling: Code review requires refactoring untyped scalar constants into designated enumeration members before approval.
- Exception process: Submit an architectural review request documenting why an open-ended scalar type is mandatory for external interoperation.
- Exception process: Approved exceptions must be scoped strictly to ingestion boundary layers with immediate normalization into internal enumeration types.
</enforcement>
