---
version: 2
name: 37778354-0db9-4815-b821-e6e81149d5ee-adoption-of-posixpath-for-deterministic-sandbox-path-normalization-sandbox-guest-filesystem-paths-workspace-references
description: "Adoption of posixpath for Deterministic Sandbox Path Normalization: Sandbox Guest Filesystem Paths Workspace References"
metadata:
  actual:
    adr_id: 37778354-0db9-4815-b821-e6e81149d5ee
    status: accepted
    candidate_group_id: 1a5e434b-ef83-4dba-87b5-6e4775714715
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of posixpath for Deterministic Sandbox Path Normalization: Sandbox Guest Filesystem Paths Workspace References

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Sandbox subsystems manage guest execution environments that mandate strict POSIX filesystem semantics regardless of the host operating system.
- Host operating systems may execute on diverse platforms where default path handling introduces platform-specific separators and semantics.
- The standard library posixpath module provides cross-platform, deterministic POSIX path normalization routines independent of the host operating system.
- Cross-cutting sandbox components require invariant path sanitization, root validation, and parent traversal rejection prior to filesystem materialization.

## Problem Statement

The sandbox subsystem requires consistent POSIX path semantics across all workspace entries, mount paths, and isolation grants. Relying on host-dependent path manipulation causes cross-platform divergence, path separator mismatches on non-POSIX hosts, and traversal vulnerabilities when mapping host resources into POSIX sandbox environments.

## Decision

- **R-37778354-001** MUST: All sandbox guest filesystem paths, workspace references, and mount targets MUST be manipulated and normalized using posixpath APIs rather than host-native path routines.

## Policy Block

In scope:

- Sandbox execution subsystems managing workspace paths, path grants, and mount points.
- Entry definitions, artifact materialization pipelines, and container extension adapters handling guest filesystem paths.

Out of scope:

- Host-native process execution paths operating strictly outside the sandbox guest boundary.
- Storage backends that do not expose or rely on POSIX filesystem path semantics.

## Rationale

- Adopting the standard library posixpath module guarantees invariant POSIX path manipulation across diverse host platforms without external dependency bloat.
- Standardizing path normalization via posixpath.normpath neutralizes directory traversal exploits and canonicalization discrepancies across sandbox extensions.
- Using standard library primitives provides predictable performance and stability across asynchronous sandbox session workflows.

## Consequences

Positive:

- Ensures invariant POSIX path normalization across heterogeneous host operating systems.
- Eliminates path separator divergence and directory traversal ambiguities within containerized environments.
- Introduces zero external dependency overhead by utilizing the standard library.

Negative:

- Developers must maintain explicit distinction between host-native paths and guest sandbox paths at all boundary interfaces.
- Host-native path conveniences cannot be used directly within sandbox guest execution contracts without conversion.

## Alternatives

- Host-dependent native filesystem path resolution modules (rejected)
  Rejected because: Host-dependent path modules produce platform-specific path separators and root resolution semantics that break when orchestrating POSIX containers on non-POSIX hosts.
  When valid: Valid only when path manipulation is strictly confined to the local host environment without guest container or sandbox isolation requirements.
- Custom string replacement and ad-hoc path splitting for sandbox path normalization (rejected)
  Rejected because: Manual string manipulation introduces edge-case vulnerabilities, path canonicalization bugs, and incomplete normalization of consecutive slashes or parent segments.
  When valid: Valid only in restricted micro-runtimes lacking standard library path manipulation facilities.

## Risks

- Unnormalized host paths inadvertently passed into sandbox guest execution contexts.
  Mitigation: Enforce boundary validation contracts using automated schema validators and normalization gates before dispatching to sandbox sessions.
  Owner: engineering team
- Complex host drive prefixes or device paths causing parsing errors during host-to-guest translation.
  Mitigation: Implement validation checks that reject unsupported host path prefixes prior to guest mapping.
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
- Apply posixpath.normpath at the earliest entry point of path ingestion prior to boundary validation or filesystem resolution.
- Integrate POSIX path normalization within structured schema validators to enforce invariant path contracts across asynchronous execution sessions.

## Continuation Context

Verify commands:

- Discover the repository test runner and execute the test suite covering sandbox path validation and entry materialization.
- Discover the repository static analysis suite and verify that sandbox modules exclusively invoke POSIX path manipulation routines for guest paths.

Accept when:

- All automated test suites for sandbox path grants, entry materialization, and workspace resolution pass without errors.
- Static analysis confirms that guest filesystem path operations within sandbox boundaries utilize POSIX path normalization routines exclusively.

## Enforcement

- Verified by: Continuous integration test suites validating path grant constraints and entry materialization contracts.
- Verified by: Static code analysis checks monitoring import boundaries and disallowing non-POSIX path operations in sandbox contexts.
- Verified by: Mandatory architectural code reviews for modifications to sandbox filesystem path management.
- Violation handling: Continuous integration builds fail upon detection of non-POSIX path routines within sandbox boundary modules.
- Violation handling: Pull requests introducing unnormalized path handling into sandbox entry points are blocked from merging.
- Exception process: Exceptions require formal architectural review demonstrating that host-specific path representations do not leak into sandbox guest environments.
- Exception process: Any deviation must include documented mitigating isolation barriers and explicit automated regression tests.
