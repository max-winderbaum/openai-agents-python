---
version: 2
name: 46d7a999-b043-40a7-8abf-139cc62dfdc5-standard-library-logging-with-hierarchical-module-scoped-loggers-stateful-classes-service-components-accept-optional
description: "Standard Library Logging with Hierarchical Module-Scoped Loggers: Stateful Classes Service Components Accept Optional"
metadata:
  actual:
    adr_id: 46d7a999-b043-40a7-8abf-139cc62dfdc5
    status: accepted
    candidate_group_id: 060e8af7-6420-4128-83a2-109f8c8bf5ca
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/basic/**
      - examples/live/app/**
      - examples/realtime/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library Logging with Hierarchical Module-Scoped Loggers: Stateful Classes Service Components Accept Optional

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `examples/basic/**`
- `examples/live/app/**`
- `examples/realtime/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Subsystems spanning sandbox extensions, session managers, schema generators, and server entry points require reliable diagnostic emission during execution.
- As a library and framework consumed across heterogeneous environments, introducing heavy third-party logging dependencies imposes unwanted transitive constraints on downstream consumers.
- Hierarchical module-scoped loggers allow consuming applications to selectively adjust verbosity per subsystem without modifying core code.

## Problem Statement

Uncoordinated logging practices, direct standard stream writes, or root logger mutations in library packages can cause global handler collisions, suppress critical diagnostic visibility, or impose rigid dependency constraints on consuming applications.

## Decision

- **R-46D7A999-001** SHOULD: Stateful classes and service components SHOULD accept an optional logger parameter in their constructor, defaulting to the module logger when not supplied by the caller.

## Policy Block

In scope:

- All core runtime modules, extension backends, session providers, and application entry points emitting diagnostic information.

Out of scope:

- Third-party integration shims that must adhere to foreign protocol interfaces requiring distinct logging handles.

## Rationale

- Adopting the standard library logging module ensures universal compatibility across all target execution environments without adding transitive dependencies.
- Module-scoped loggers preserve hierarchical naming structures, enabling granular log level filtering and structured routing by package namespace.
- Supporting optional logger injection in stateful classes allows test runners and hosting applications to redirect or isolate subsystem log output cleanly.

## Consequences

Positive:

- Eliminates external runtime dependencies for core observability across the SDK and extension subsystems.
- Enables fine-grained hierarchical log filtering by package, module, or component namespace.
- Facilitates unit testing and custom diagnostic capture via constructor-level logger injection.

Negative:

- Requires downstream host applications to configure appropriate handlers and formatters to achieve structured JSON output.
- Leaves log level configuration distributed across callers unless centralized via top-level application bootstrapping.

## Alternatives

- Third-party structured logging framework (rejected)
  Rejected because: Introduces mandatory external runtime dependencies and potential version incompatibilities across consumer applications integrating the library.
  When valid: When deployed exclusively as an isolated standalone service where binary distribution and external dependency weight are unconstrained.
- Direct standard output and standard error stream printing (rejected)
  Rejected because: Bypasses log level filtering, dynamic suppression, runtime routing, and diagnostic context decoration.
  When valid: When constructing minimal throwaway scripts without observability or automated operational requirements.

## Risks

- Premature or conflicting root logger configuration in library modules overriding host application settings.
  Mitigation: Restrict library modules to obtaining named loggers without mutating root handlers, leaving handler and formatter configuration to top-level application entry points.
  Owner: Engineering team
- Accidental leakage of sensitive credentials or conversation payloads into diagnostic logs.
  Mitigation: Enforce pre-log sanitization helpers and payload redaction policies across operational logging boundaries.
  Owner: Engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Instantiate module loggers at the module level using the standard module identifier name to preserve package hierarchy.
- Provide default fallback assignment when accepting optional logger instances in component constructors.
- Pass exception context to error logging functions to ensure full tracebacks are captured during failure recovery.

## Continuation Context

Verify commands:

- Discover the repository static analysis linting commands from configuration manifests and execute them to verify that all module loggers instantiate via getLogger.
- Discover the project test suite runner from the repository configuration and run the observability test suites to verify logger injection and event capture.

Accept when:

- Static analysis verifies that all module-level logger declarations invoke logging.getLogger with the module namespace or hierarchical parent identifier.
- Unit and integration test suites pass with custom logger injection verified on stateful components without unhandled log propagation errors.
- Application entry points successfully capture and format diagnostic events emitted across subsystem boundaries without root handler conflicts.

## Enforcement

- Verified by: Automated linting and static analysis rules verifying logger instantiation patterns.
- Verified by: Peer code review during pull request evaluations.
- Verified by: Automated unit test suites validating logger injection and error handling paths.
- Violation handling: Pull request rejection until direct print calls or un-scoped root logger references are removed.
- Violation handling: Static analysis check failure blocking deployment pipelines.
- Exception process: Submit an architectural review request detailing why standard library logging cannot meet component requirements.
- Exception process: Document compensation controls for log capture, format compatibility, and exception handling in the affected module.
