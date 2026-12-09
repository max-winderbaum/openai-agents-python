---
version: 2
name: b85e2386-a98c-4336-8987-390093de2550-adoption-of-standard-library-enum-for-discrete-domain-states-and-classifications-enumeration-classes-exposing-custom-serialization-representation
description: "Adoption of Standard Library enum for Discrete Domain States and Classifications: Enumeration Classes Exposing Custom Serialization Representation"
metadata:
  actual:
    adr_id: b85e2386-a98c-4336-8987-390093de2550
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

# Adoption of Standard Library enum for Discrete Domain States and Classifications: Enumeration Classes Exposing Custom Serialization Representation

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `integration_tests/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- The codebase coordinates multiple subsystems including sandbox execution, model interfacing, and contract verification that communicate discrete operational states and error conditions.
- Unstructured primitive strings and raw integer flags introduce potential runtime mismatches, lack static type guarantees, and complicate refactoring across module boundaries.
- The standard library provides dedicated enumeration structures that establish typed, inspectable, and enumerable domain constants without requiring external dependencies.

## Problem Statement

Managing operational states, error classifications, and configuration strategies with primitive scalar types introduces type safety risks, silent typos, and fragmented validation logic across system boundaries. Without a unified enumeration convention, subsystems risk diverging between raw string literals, unstructured numeric flags, and disparate constant definitions.

## Decision

- **R-B85E2386-001** MUST: Enumeration classes exposing custom serialization or representation behaviors MUST implement explicit conversion methods rather than relying on implicit type coercion.

## Policy Block

In scope:

- Domain models, runtime interfaces, configuration structures, error hierarchies, and contract definitions containing discrete finite values.

Out of scope:

- Continuous numeric values, open-ended arbitrary text fields, dynamic user inputs, and externally generated variable identifiers.

## Rationale

- Adopting the standard library enum module provides compile-time and static analysis guarantees across core interfaces without adding third-party dependencies.
- Using compound string enumeration inheritance preserves backward compatibility with string-based serialization while enforcing explicit domain validity.
- Centralizing discrete domain values into structured enumeration definitions improves discoverability and prevents invalid state transitions across decoupled components.

## Consequences

Positive:

- Guarantees static type checking and editor completion for all discrete domain variants and error classifications.
- Enforces a single authoritative source of truth for protocol constants and operational strategies.
- Maintains serialization compatibility with wire protocols and machine-readable output formats via string-backed enumeration variants.

Negative:

- Requires explicit conversion logic when decoding incoming unvalidated data payloads into enumeration members.
- Adds slight runtime overhead compared to primitive scalar literals during member lookup and instantiation.

## Alternatives

- Raw string literals and dictionary mappings (rejected)
  Rejected because: Lacks static type validation, permits typo propagation across module boundaries, and fails to provide compile-time exhaustiveness checking.
  When valid: Ad-hoc prototypes or exploratory scripts where formal interface contracts are not established.
- Module-level global constant variables (rejected)
  Rejected because: Does not group related variants into a distinct composite type, preventing type annotations from restricting arguments to a specific domain group.
  When valid: Isolated singleton configuration values that do not belong to a bounded set of alternatives.

## Risks

- Deserialization failures when encountering unknown variants sent by newer external systems.
  Mitigation: Implement defensive deserialization parsing with explicit fallback handling or validation error translation at boundary layers.
  Owner: engineering team
- Inadvertent comparison bugs between different enumeration types or between standard enumerations and primitive scalar values.
  Mitigation: Enforce static type checking in continuous integration and utilize string-backed enumerations strictly where string equality is required.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When defining string-backed enumerations, inherit from both the string base type and the enumeration base type to ensure consistent serialization behavior across external boundaries.
- Implement custom helper methods on enumeration classes when variant-specific capability checks or formatting conversions are required.

## Continuation Context

Verify commands:

- Discover the project's static analysis and type checker entry points from repository configuration and execute them across all source modules to verify enumeration type conformity.
- Discover and run the project test runner to execute the test suite, confirming all enumeration member references and serialization conversions pass validation.

Accept when:

- Static type analysis passes with zero type mismatch errors regarding enumeration argument parameters across all modules.
- All unit and integration test suites pass without regression in data serialization, error classification, or contract validation.

## Enforcement

- Verified by: Automated static type analysis and linting executed during continuous integration workflows.
- Verified by: Mandatory peer code review for all modifications affecting domain models, interfaces, or error definitions.
- Violation handling: Automated pull request checks fail upon detecting raw string or integer substitutions for established enumeration types.
- Violation handling: Code review requires refactoring untyped scalar constants into designated enumeration members before approval.
- Exception process: Submit an architectural review request documenting why an open-ended scalar type is mandatory for external interoperation.
- Exception process: Approved exceptions must be scoped strictly to ingestion boundary layers with immediate normalization into internal enumeration types.
