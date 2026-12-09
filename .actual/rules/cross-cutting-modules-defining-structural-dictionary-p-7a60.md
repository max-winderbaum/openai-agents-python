---
version: 2
name: cross-cutting-modules-defining-structural-dictionary-p-7a60
description: "Adoption of typing_extensions for Structural Type Contracts and Compatibility: Modules Defining Structural Dictionary Payloads Wire"
metadata:
  actual:
    adr_id: 7a60ce63-1ea2-4dfa-aaa4-7d82ecbb4f27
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

# Adoption of typing_extensions for Structural Type Contracts and Compatibility: Modules Defining Structural Dictionary Payloads Wire

Scope: applies to `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All module interfaces declaring structural message schemas, configuration dictionaries, or fluent method returns.
- Type definitions for wire contracts, lifecycle callbacks, and tool definitions across core and integration modules.

### Rules

- **R-7A60CE63-001** MUST: Modules defining structural dictionary payloads, wire event messages, or advanced type specifications MUST import structural typing constructs from typing_extensions.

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
