---
version: 2
name: 8e5d6c3a-b826-4141-af4b-73c643249ab2-pydantic-schema-validation-for-structured-agent-and-tool-boundaries-before-implementing-schemas-validation-library-developers
description: "Pydantic Schema Validation for Structured Agent and Tool Boundaries: Before Implementing Schemas Validation Library Developers"
metadata:
  actual:
    adr_id: 8e5d6c3a-b826-4141-af4b-73c643249ab2
    status: accepted
    candidate_group_id: 95560007-7152-4a7e-81f9-5cd53ca63370
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .github/scripts/**
      - examples/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Pydantic Schema Validation for Structured Agent and Tool Boundaries: Before Implementing Schemas Validation Library Developers

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.github/scripts/**`
- `examples/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- The architecture orchestrates autonomous agents, tool invocations, and sandbox environments that continuously exchange structured payloads across boundary interfaces.
- Payloads originating from model completions, external API responses, and sandbox execution hooks exhibit variability and require rigorous runtime sanitization.
- Inconsistent or manual validation logic leaves the system vulnerable to malformed inputs, data corruption, and execution hijacking.

## Problem Statement

Untrusted and heterogeneous data entering the system from external model responses, agent tool invocations, and sandbox environments pose severe risks of injection, type confusion, and runtime instability if not strictly validated. Relying on implicit assumptions or ad-hoc dictionary checks across decoupled components produces brittle error handling and security vulnerabilities.

## Decision

- **R-8E5D6C3A-001** MUST: Before implementing schemas with the validation library, developers MUST discover the dependency manifest and authoritative lock artifact in the repository to resolve the exact locked version of Pydantic.

## Policy Block

In scope:

- All agent tool input arguments, execution results, and output representations.
- All sandbox runtime resource definitions, timeout configurations, and filesystem entry manifests.
- All polymorphic serialization and deserialization boundaries handling external or model-generated payloads.

Out of scope:

- Unstructured binary stream channels where memory buffering is explicitly forbidden.
- Internal loop counters, primitive local accumulators, and private algorithmic state within isolated methods.

Exceptions:

- **EXC-42-001** High-throughput binary streaming pipelines require direct byte transport without deserialization overhead.
  Approval: Architecture Review Board and Application Security Lead
  Documentation: Documented performance benchmark and bounded memory isolation proof

## Rationale

- Adopting Pydantic BaseModel across all public contracts provides declarative, consistent, and performant boundary validation across the entire codebase.
- Declarative Field constraints and model validator hooks localize sanitization and validation logic within domain models rather than dispersing it across caller routines.
- Class-level subclass initialization hooks facilitate safe polymorphic dispatch for extensible sandbox capabilities without requiring centralized registration maps.

## Consequences

Positive:

- Rigorous input validation prevents injection, type confusion, and unhandled exception vectors across public execution boundaries.
- Declarative schema definitions serve as self-documenting contracts with built-in serialization and deserialization guarantees.
- Automated subclass registration facilitates modular extension of capabilities and sandbox options without central routing modifications.

Negative:

- Validation processing and recursive model inspection introduce CPU latency on high-frequency object instantiation pathways.
- Developers must maintain explicit schema classes and validator hooks for every boundary payload rather than passing untyped dictionaries.

## Alternatives

- Standard Library Dataclasses (rejected)
  Rejected because: Standard library dataclasses provide structured containers and static typing hints but do not execute runtime boundary validation, constraint checking, or recursive deserialization of untrusted payloads.
  When valid: Internal data structures operating strictly within trusted memory boundaries where execution performance requires zero validation overhead.
- Ad-hoc Manual Dictionary Validation (rejected)
  Rejected because: Manual assertions and procedural dictionary lookups cause duplicated, inconsistent verification logic and significantly increase the risk of unhandled input anomalies.
  When valid: One-off diagnostic scripts and minimal command-line utilities with negligible security exposure.

## Risks

- Deserialization and validation overhead on latency-critical internal execution loops.
  Mitigation: Restrict runtime validation checks to domain boundaries and public interfaces while retaining typed models for internal operations.
  Owner: Platform Engineering Team
- Breaking schema changes or validation behavior discrepancies introduced during library upgrades.
  Mitigation: Enforce strict dependency lock-version grounding and run automated regression test suites on schema serialization round-trips.
  Owner: Core Framework Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Apply post-evaluation model validators to evaluate composite rules spanning multiple related fields once individual fields complete type coercion.
- Construct polymorphic subtype registries dynamically using subclass initialization hooks to decouple concrete implementations from base dispatchers.
- Mark immutable configuration structures as frozen to guard against downstream state mutation after validation.

## Continuation Context

Verify commands:

- Discover and execute the repository type-checking suite to verify schema definitions.
- Discover and run the test suite covering schema validation, serialization round-trips, and invalid payload rejection.
- Execute the repository code analysis tools to verify that external boundary entry points do not process unvalidated dictionary objects.

Accept when:

- All tool arguments, tool outputs, and sandbox configuration schemas successfully reject invalid inputs and accept valid payloads during automated testing.
- Static type analysis passes without errors across all schema definitions and polymorphic deserialization entry points.
- All polymorphic subtype registrations initialize without collisions or missing discriminator keys.

## Enforcement

- Verified by: Automated continuous integration test suites verifying validation behavior and error rejection on invalid inputs.
- Verified by: Static type analysis verifying conformance with schema contracts during pull request review.
- Verified by: Peer code review checking that no external payload bypasses schema deserialization.
- Violation handling: Automated continuous integration checks block pull requests introducing unvalidated external payloads or manual dictionary parsing at public boundaries.
- Violation handling: Violations detected in main branch builds trigger immediate tracking as high-priority security defects requiring remediation.
- Exception process: Submit an architecture exception request detailing the specific throughput bottleneck and providing evidence of compensating sanitization mechanisms.
- Exception process: Obtain formal approval from the application security lead and core framework maintainers prior to merging unvalidated boundary handlers.
