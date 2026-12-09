---
version: 2
name: 7a60ce63-1ea2-4dfa-aaa4-7d82ecbb4f27-adoption-of-typing-extensions-for-structural-type-contracts-and-compatibility-modules-defining-structural-dictionary-payloads-wire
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

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `integration_tests/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- The codebase defines extensive protocol contracts, configuration dictionaries, and wire-format client messages across realtime transports, tools, and runtime hooks.
- Multiple subsystem boundaries require precise structural typing for dictionary payloads that include optional and required keys.
- Static typing features such as NotRequired, Required, and Self are required across module boundaries to ensure consistent static analysis.

## Problem Statement

Public interfaces and transport boundaries across agent lifecycle, tool identity, and realtime messaging require structured schema contracts for dictionary payloads, but relying purely on baseline interpreter typing constructs causes divergence across runtime environments and limits static type expressiveness for optional and required dictionary fields.

## Decision

- **R-7A60CE63-001** MUST: Modules defining structural dictionary payloads, wire event messages, or advanced type specifications MUST import structural typing constructs from typing_extensions.

## Policy Block

In scope:

- All module interfaces declaring structural message schemas, configuration dictionaries, or fluent method returns.
- Type definitions for wire contracts, lifecycle callbacks, and tool definitions across core and integration modules.

Out of scope:

- Internal modules that rely exclusively on primitive scalar types without structured dictionary contracts.
- Runtime components that explicitly enforce schema boundaries using dedicated runtime data validation models.

## Rationale

- The IR evidence demonstrates consistent usage of typing_extensions across fourteen modules spanning configuration, transports, lifecycle hooks, guardrails, and testing support.
- Structural typing using TypedDict, NotRequired, and Required allows zero-overhead type validation for high-frequency transport payloads while maintaining developer feedback through static analysis.
- Standardizing on typing_extensions provides forward-compatible typing syntax across heterogeneous environment baselines.

## Consequences

Positive:

- Establishes consistent type checking for structural payloads across heterogeneous runtime targets.
- Enables precise optionality modeling for loose dictionary payloads via TypedDict, NotRequired, and Required without runtime parsing costs.
- Provides type safety for method chaining and fluent builders via Self.

Negative:

- Adds an external package dependency that must be resolved, tracked, and updated across project lockfiles.
- Developers must distinguish when to import typing constructs from typing_extensions versus the language standard library.

## Alternatives

- Rely solely on built-in typing module imports without typing_extensions (rejected)
  Rejected because: Built-in typing module capabilities vary across target runtime baselines, lacking uniform support for NotRequired, Required, and Self across supported interpreter environments.
  When valid: When the project targets an environment where all required typing constructs are guaranteed present in the core standard library.
- Replace structural dictionary types entirely with heavyweight runtime validation models (rejected)
  Rejected because: Introducing full schema parsing on every message boundary adds execution latency and serialization overhead to latency-sensitive realtime event streaming.
  When valid: When external inputs require deep schema validation and mutation guards rather than zero-overhead shape typing.

## Risks

- Inconsistencies between resolved package versions across environments may cause type checking drift.
  Mitigation: Maintain lockfile discipline and run automated static analysis across all supported target environments.
  Owner: engineering team
- Developers may attempt runtime validation on TypedDict instances which only provide static compile-time checking.
  Mitigation: Establish clear coding standards delineating when to use lightweight structural TypedDict definitions versus runtime validation models.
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
- Import advanced typing constructs from typing_extensions rather than assuming standard library availability when targeting multiple runtime environments.
- Define structural payload schemas using TypedDict with explicit NotRequired and Required field annotations to ensure static checkers enforce dictionary shapes.

## Continuation Context

Verify commands:

- Find the repository lock artifact and verify the resolved version of the typing extensions dependency.
- Execute the project static type analysis script to verify conformance across all declared typing contracts.

Accept when:

- All structural contracts defined with TypedDict, NotRequired, Required, and Self pass static type analysis without unbound or inconsistent type errors.
- Lock resolution files confirm the resolved dependency version matches repository constraints and provides all referenced typing constructs.

## Enforcement

- Verified by: Automated static type analysis checks run during continuous integration.
- Verified by: Pull request code review enforcing structural typing standards on public APIs and message shapes.
- Violation handling: Static type analysis failures block merge in continuous integration pipelines.
- Violation handling: Code review rejections require converting unvalidated dictionary typings or incompatible type constructs to standardized typing_extensions contracts.
- Exception process: Submit an architectural request to the project maintainers justifying alternative type definition patterns when typing_extensions constructs are inadequate.
- Exception process: Document any temporary type exclusions in the affected module configuration.
