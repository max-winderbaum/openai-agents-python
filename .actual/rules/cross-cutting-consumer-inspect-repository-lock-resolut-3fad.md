---
version: 2
name: cross-cutting-consumer-inspect-repository-lock-resolut-3fad
description: "Adoption of typing_extensions for Structural Type Contracts and Compatibility: Consumer Inspect Repository Lock Resolution Artifact"
metadata:
  actual:
    adr_id: 3fad3040-ca1c-4085-81bc-d9e0116e52ce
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

# Adoption of typing_extensions for Structural Type Contracts and Compatibility: Consumer Inspect Repository Lock Resolution Artifact

Scope: applies to `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All module interfaces declaring structural message schemas, configuration dictionaries, or fluent method returns.
- Type definitions for wire contracts, lifecycle callbacks, and tool definitions across core and integration modules.

### Rules

- **R-3FAD3040-001** MUST: The consumer MUST inspect the repository lock or resolution artifact to determine the exact resolved version of the typing_extensions package before implementation.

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
