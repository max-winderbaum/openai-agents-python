---
version: 2
name: 59fdc6d1-0171-478d-94d2-31a59b24cd65-pydantic-polymorphic-subclass-registration-and-deserialization-extensible-domain-entities-provider-configurations-requiring
description: "Pydantic Polymorphic Subclass Registration and Deserialization: Extensible Domain Entities Provider Configurations Requiring"
metadata:
  actual:
    adr_id: 59fdc6d1-0171-478d-94d2-31a59b24cd65
    status: accepted
    candidate_group_id: 461fde91-798e-47d3-8d13-68efbc8b1963
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Pydantic Polymorphic Subclass Registration and Deserialization: Extensible Domain Entities Provider Configurations Requiring

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- The system requires extensible, polymorphic representation of domain entities such as sandbox entries and storage mount providers.
- Incoming configurations and serialized payloads must be dynamically resolved and validated against the correct concrete schema based on discriminator fields.
- Centralized registration tables create tight coupling and require continuous modification when adding new provider implementations.

## Problem Statement

Polymorphic domain models requiring deserialization from external configurations need a robust, decentralized mechanism to register concrete subclasses and dispatch payloads dynamically without introducing centralized bottleneck registries or error-prone manual dispatch trees.

## Decision

- **R-59FDC6D1-001** MUST: All extensible domain entities and provider configurations requiring runtime polymorphic dispatch MUST extend a base schema class that inherits from Pydantic BaseModel and incorporates automated subclass registration via class initialization hooks.

## Policy Block

In scope:

- Extensible domain models and provider configurations requiring polymorphic serialization and deserialization.
- Subsystems where dynamic dispatch is driven by a discriminator field in input payloads.

Out of scope:

- Static data transfer objects with fixed, non-polymorphic schemas.
- Simple scalar validation without class hierarchies or polymorphic behavior.

## Rationale

- Automated subclass registration via class initialization hooks eliminates centralized dispatch tables, allowing new domain providers to be added without modifying base dispatch modules.
- Integrating registration with model validation provides immediate schema verification and guarantees type safety at the boundary of payload ingestion.
- Enforcing explicit discriminator values at class definition time catches configuration mistakes and naming collisions during startup rather than at runtime.

## Consequences

Positive:

- Enforces the open-closed principle by allowing new providers to self-register upon import without modifying existing dispatch logic.
- Guarantees strict runtime validation and type-safe instantiation of polymorphic payloads using validated schemas.
- Centralizes deserialization validation logic while decentralizing domain-specific implementation details.

Negative:

- Relies on module importation side effects to trigger class registration in the registry table.
- Introduces metaprogramming complexity within the base model initialization hooks.

## Alternatives

- Centralized manual factory mapping dictionary (rejected)
  Rejected because: Requires updating a centralized mapping file whenever a new provider or entry type is added, violating the open-closed principle.
  When valid: Acceptable for small, closed enumerations that do not evolve over time.
- Dynamic filesystem scanning and runtime module inspection (rejected)
  Rejected because: Introduces unnecessary runtime reflection overhead, complexity, and potential import side-effects compared to declarative subclass hooks.
  When valid: Acceptable when loading untrusted third-party plugins from arbitrary external directories.

## Risks

- Import order dependency where subclasses are not registered until their module is imported.
  Mitigation: Ensure all provider modules are imported during subsystem initialization or package bootstrap to guarantee registry population.
  Owner: engineering team
- Discriminator namespace collisions between independent provider implementations.
  Mitigation: Enforce strict uniqueness verification in the subclass initialization hook, throwing an explicit error on collision.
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
- Use the subclass initialization hook on the root abstract model to inspect model fields and extract discriminator defaults automatically during class creation.
- Implement class-level parse methods that validate the input structure against registry keys before executing model validation on the resolved subclass.

## Continuation Context

Verify commands:

- Discover the test runner from the project repository configuration and execute the unit and integration test suite covering polymorphic entry and mount definitions.
- Discover the type analysis tool defined in the repository configuration and run static type verification across all provider and schema modules.
- Discover the code formatting and linting script in the repository manifest and execute validation across model definitions to ensure rule adherence.

Accept when:

- All concrete provider subclasses automatically register their unique discriminator key in the subclass registry upon module import.
- Polymorphic payload deserialization parses structured data into the corresponding concrete model class without registry errors.
- Attempting to register a duplicate discriminator key without explicit override raises an immediate registration error during class definition.

## Enforcement

- Verified by: Continuous integration automated test suite running polymorphic deserialization tests.
- Verified by: Static code analysis and peer code review for new provider model additions.
- Violation handling: Pull requests introducing subclasses without valid discriminators will fail automated test suites.
- Violation handling: Duplicate discriminator registrations fail immediately during module import.
- Exception process: Proposals to bypass the registry pattern must be reviewed and approved by principal engineering through an architectural amendment.
