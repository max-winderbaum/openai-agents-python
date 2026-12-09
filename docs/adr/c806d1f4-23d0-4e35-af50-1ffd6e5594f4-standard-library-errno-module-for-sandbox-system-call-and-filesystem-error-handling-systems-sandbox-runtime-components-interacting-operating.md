---
version: 2
name: c806d1f4-23d0-4e35-af50-1ffd6e5594f4-standard-library-errno-module-for-sandbox-system-call-and-filesystem-error-handling-systems-sandbox-runtime-components-interacting-operating
description: "Standard Library errno Module for Sandbox System Call and Filesystem Error Handling: Systems Sandbox Runtime Components Interacting Operating"
metadata:
  actual:
    adr_id: c806d1f4-23d0-4e35-af50-1ffd6e5594f4
    status: accepted
    candidate_group_id: 27574296-0d86-489a-9855-80091ecae1f3
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/sandbox/**
---

# Standard Library errno Module for Sandbox System Call and Filesystem Error Handling: Systems Sandbox Runtime Components Interacting Operating

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `src/agents/sandbox/**`

## Context

- Sandbox execution backends and artifact managers interact directly with host operating system primitives including file descriptors, process streams, and filesystem entries.
- System calls and input/output operations encounter platform-level failure modes that require distinct recovery or propagation behaviors.
- Standard library error representation provides symbolic constants mapped directly to operating system error numbers across platforms.

## Problem Statement

Sandbox execution engines and filesystem artifact handlers execute low-level operating system calls that can fail for diverse reasons, from missing files and permission faults to interrupted system calls. Relying on message string parsing or coarse exception catching causes brittle runtime behavior across diverse deployment environments. A consistent, dependency-free mechanism is required to reliably inspect and branch on operating system error conditions.

## Decision

- **R-C806D1F4-001** MUST: Systems and sandbox runtime components interacting with operating system primitives MUST use the standard library errno module symbolic error codes to identify and handle operating system errors.

## Policy Block

In scope:

- Subsystems managing low-level process isolation, container lifecycles, and sandbox execution environments.
- Filesystem manipulation, workspace entry provisioning, and artifact synchronization modules performing system calls.
- Error handling blocks catching operating system exceptions from file descriptor, stream, or process operations.

Out of scope:

- High-level domain orchestration workflows that do not interact directly with operating system primitives or system calls.
- Pure data serialization and domain modeling routines devoid of system-level input/output operations.

Exceptions:

- **EXC-20-001** A third-party client interface encapsulates operating system calls and provides typed exception hierarchies that already distinguish failure causes without exposing raw error numbers.
  Approval: Architecture review by the backend engineering team.
  Documentation: Document the encapsulated exception mapping in the relevant subsystem documentation.

## Rationale

- Direct inspection of symbolic error constants from the errno module ensures deterministic error discrimination across host platforms and local execution environments.
- Parsing exception message strings is fragile, sensitive to locale variations, and susceptible to silent regression across runtime versions.
- Adopting standard library facilities maintains zero external dependency overhead while adhering strictly to standard operating system error handling conventions.

## Consequences

Positive:

- Ensures deterministic, locale-independent handling of system call outcomes across sandbox backends and artifact handlers.
- Eliminates fragility caused by parsing platform-variant or localized error message strings.
- Maintains zero external dependency footprint by relying exclusively on standard library facilities.

Negative:

- Couples error discrimination logic directly to operating system error number semantics.
- Requires engineering awareness of platform variances when operating system error codes differ across host kernels.

## Alternatives

- String matching on operating system exception messages (rejected)
  Rejected because: Error messages vary across operating systems, runtime versions, and system localization settings, creating fragile error handling branches.
  When valid: Never valid in production runtime code.
- Catching broad operating system exceptions without inspecting error numbers (rejected)
  Rejected because: Indiscriminately catching broad operating system exceptions risks masking critical permission faults, missing dependencies, or unrecoverable filesystem conditions.
  When valid: Only acceptable in non-critical cleanup routines where failures are explicitly ignorable.

## Risks

- Certain error numbers may not be defined or may behave differently across divergent host kernels.
  Mitigation: Verify error symbol availability and pair platform-dependent error handling with explicit environment capability guards.
  Owner: Engineering team
- Unchecked re-raising of low-level operating system errors may leak internal host infrastructure details to higher-level consumers.
  Mitigation: Translate low-level error numbers into structured domain errors at the public boundary of the sandbox subsystem.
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
- When catching operating system exceptions, extract the error number attribute and compare it directly against symbolic constants from the standard library errno module.
- Ensure platform compatibility checks precede operating system operations that depend on platform-specific error numbers or file descriptor controls.

## Continuation Context

Verify commands:

- Discover the project test runner configuration from the repository manifest and execute test suites targeting sandbox runtime and filesystem error conditions.
- Locate the repository static analysis configuration and run static type checking to verify error code symbol references.

Accept when:

- All unit and integration test suites validating system error conditions and sandbox error handling pass successfully.
- Static type checking across sandbox and filesystem modules reports zero unresolved error symbols.
- Static code analysis confirms no operating system exception handling relies on error message string parsing.

## Enforcement

- Verified by: Continuous integration static analysis rules checking for prohibited string matching on operating system exceptions.
- Verified by: Peer review on pull requests touching sandbox backends, worker processes, and filesystem operations.
- Violation handling: Continuous integration pipeline failure when string matching on operating system error messages is detected.
- Violation handling: Rejection of pull requests that catch operating system exceptions without inspecting symbolic error codes or re-raising.
- Exception process: Submit an architecture review request justifying why symbolic error code discrimination cannot be applied for a specific runtime interface.
- Exception process: Document approved exceptions in the repository exception catalog with clear scope boundaries.
