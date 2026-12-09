---
version: 2
name: f4848e7e-80f1-4a9e-81fd-c45973151201-standard-library-contextlib-adoption-for-contextual-scoping-and-resource-lifecycle-management-asynchronous-stream-consumers-wrap-streaming-generators
description: "Standard-Library contextlib Adoption for Contextual Scoping and Resource Lifecycle Management: Asynchronous Stream Consumers Wrap Streaming Generators"
metadata:
  actual:
    adr_id: f4848e7e-80f1-4a9e-81fd-c45973151201
    status: accepted
    candidate_group_id: 649b320b-5f63-4a49-befc-5aed782453d4
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/mcp/manager_example/**
      - examples/realtime/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard-Library contextlib Adoption for Contextual Scoping and Resource Lifecycle Management: Asynchronous Stream Consumers Wrap Streaming Generators

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `examples/mcp/manager_example/**`
- `examples/realtime/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Runtime components, execution loops, and sandbox managers require robust, deterministic resource allocation and teardown across diverse operational workflows.
- Asynchronous streaming and task execution across agent boundaries necessitate guaranteed finalization when operations complete or encounter cancellation.
- Across twenty-seven core runtime files, contextual scoping and resource cleanup rely uniformly on standard-library context management primitives rather than ad-hoc exception handling.

## Problem Statement

Managing transient execution state, asynchronous stream closure, and resource cleanup through disparate try-finally structures introduces code duplication, inconsistent cancellation recovery, and elevated risk of resource leakage.

## Decision

- **R-F4848E7E-001** MUST: Asynchronous stream consumers MUST wrap streaming generators with contextlib.aclosing to ensure prompt resource finalization upon early termination, iteration completion, or error propagation.

## Policy Block

In scope:

- All runtime execution contexts, tracing span boundaries, and streaming session wrappers.
- Sandbox resource allocation, configuration management, and session lifetime routines.
- Asynchronous generator consumers and stream iteration pipelines.

Out of scope:

- Pure stateless data transformations and numerical calculation routines without side effects.
- External operating system daemon processes whose lifecycles are governed externally to the host runtime.

## Rationale

- Adopting standard-library contextlib establishes an idiomatic, uniform protocol for managing execution contexts, tracing scopes, and streaming lifecycles without third-party dependencies.
- Evidence across runtime engines demonstrates that contextlib abstractions prevent dangling coroutines and guarantee prompt resource disposal during unexpected task termination.
- Standard context abstractions significantly reduce source complexity by encapsulating setup and teardown mechanics within composable functional units.

## Consequences

Positive:

- Guarantees deterministic resource cleanup and state reversion across synchronous and asynchronous execution boundaries.
- Eliminates repetitive try-finally boilerplate across session runners, streaming consumers, and span context management.
- Ensures safe asynchronous stream termination and task cancellation handling without orphaned background operations.

Negative:

- Improper usage of suppression primitives can silently obscure unexpected operational failures if exception types are scoped too broadly.
- Generator-based context managers incur minimal frame allocation overhead relative to inlined procedural statements.

## Alternatives

- Manual try-finally blocks across execution and streaming call sites (rejected)
  Rejected because: Manual try-finally structures introduce repetitive boilerplate, increase cognitive load, and risk inconsistent exception handling or resource leakage during early cancellation.
  When valid: Low-level primitive routines interacting directly with raw operating system handles where context managers introduce unwanted abstraction overhead.
- Class-based context manager implementations implementing standard enter and exit dunder protocols for all lifecycle scopes (rejected)
  Rejected because: Creating bespoke classes for transient scopes introduces unnecessary structural ceremony compared to concise generator-based context management functions.
  When valid: Complex contextual states requiring state inspection, re-entrant context reuse, or persistent data accumulation across independent context entrances.

## Risks

- Unintended suppression of critical runtime errors when employing exception suppression primitives carelessly.
  Mitigation: Enforce strict linting rules and code review policies prohibiting broad exception types in suppression blocks.
  Owner: Runtime Architecture Team
- Dangling background tasks or unclosed network streams if asynchronous stream finalizers are omitted.
  Mitigation: Mandate asynchronous stream finalizer wrapping on all stream consumers via architectural lint rules and automated tests.
  Owner: Framework Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Standardize contextual execution boundaries around generator functions decorated with context management decorators to pair acquisition and cleanup logic.
- Wrap consumed asynchronous streams with asynchronous stream closing utilities to ensure prompt finalizer execution upon loop exit.

## Continuation Context

Verify commands:

- Discover and run the repository static analysis and linting suite to verify compliance with context manager conventions.
- Discover and execute the repository test runner to validate deterministic resource cleanup across runtime and session lifecycles.

Accept when:

- Static analysis confirms that scoped execution boundaries and asynchronous generator streams employ standard contextlib abstractions instead of manual cleanup boilerplate.
- Automated test suites pass across all runtime and session components with zero resource leak warnings or dangling task states upon completion or cancellation.

## Enforcement

- Verified by: Automated static analysis and lint inspection integrated into continuous validation suites.
- Verified by: Mandatory peer code review for all modifications affecting runtime lifecycles and stream management.
- Violation handling: Automated validation failures block integration for manual try-finally boilerplate where standard context managers apply.
- Violation handling: Code review rejection for unshielded or unmanaged asynchronous streaming iterations.
- Exception process: Submit an architectural deviation request detailing why standard contextlib abstractions are insufficient for the specific resource lifecycle.
- Exception process: Obtain approval from runtime engineering maintainers before merging non-standard resource cleanup patterns.
