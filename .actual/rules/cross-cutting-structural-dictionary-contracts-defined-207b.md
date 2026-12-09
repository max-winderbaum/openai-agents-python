---
version: 2
name: cross-cutting-structural-dictionary-contracts-defined-207b
description: "Adoption of typing_extensions for Structural Type Contracts and Compatibility: Structural Dictionary Contracts Defined Total Set"
metadata:
  actual:
    adr_id: 207b8e52-fe93-40b9-9796-c9d620a90bc5
    status: accepted
    candidate_group_id: f24617b3-174c-49df-b0a6-2479eaa3bfc4
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - integration_tests/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of typing_extensions for Structural Type Contracts and Compatibility: Structural Dictionary Contracts Defined Total Set

Scope: applies to `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All module interfaces declaring structural message schemas, configuration dictionaries, or fluent method returns.
- Type definitions for wire contracts, lifecycle callbacks, and tool definitions across core and integration modules.

### Rules

- **R-207B8E52-001** MUST: Structural dictionary contracts defined with total set to false that contain mandatory properties MUST use Required from typing_extensions to enforce mandatory keys.

### Verify

- Find the repository lock artifact and verify the resolved version of the typing extensions dependency.
- Execute the project static type analysis script to verify conformance across all declared typing contracts.

**Accept when:**

- All structural contracts defined with TypedDict, NotRequired, Required, and Self pass static type analysis without unbound or inconsistent type errors.
- Lock resolution files confirm the resolved dependency version matches repository constraints and provides all referenced typing constructs.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static type analysis checks run during continuous integration.
- Verified by: Pull request code review enforcing structural typing standards on public APIs and message shapes.
- Violation handling: Static type analysis failures block merge in continuous integration pipelines.
- Violation handling: Code review rejections require converting unvalidated dictionary typings or incompatible type constructs to standardized typing_extensions contracts.
- Exception process: Submit an architectural request to the project maintainers justifying alternative type definition patterns when typing_extensions constructs are inadequate.
- Exception process: Document any temporary type exclusions in the affected module configuration.
</enforcement>
