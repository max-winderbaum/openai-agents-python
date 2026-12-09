---
version: 2
name: 29c82626-564c-40d6-a9d5-6b90fc97a508-tarfile-standard-library-module-adoption-for-sandbox-workspace-archival-archive-processing-routines-enforce-resource-limits
description: "tarfile Standard Library Module Adoption for Sandbox Workspace Archival: Archive Processing Routines Enforce Resource Limits"
metadata:
  actual:
    adr_id: 29c82626-564c-40d6-a9d5-6b90fc97a508
    status: accepted
    candidate_group_id: bc266b9a-5e3e-4660-99a5-d93810b6dabc
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/**
      - "!src/agents/tracing/**"
---

# tarfile Standard Library Module Adoption for Sandbox Workspace Archival: Archive Processing Routines Enforce Resource Limits

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Sandbox session environments require packaging, transferring, and unpacking directory trees and filesystem mounts across isolation boundaries.
- Archive extraction across boundary interfaces presents inherent security risks including path traversal, symlink escapes, and archive resource amplification.
- Multiple sandbox extension implementations require a standardized archival protocol to transfer snapshots and workspace states reliably without bloating dependency trees.

## Problem Statement

Sandbox sessions and provider extensions need a secure, dependency-free mechanism to transfer and unpack filesystem trees, while preventing security risks inherent in archive extraction such as path traversal, symlink escapes, and resource exhaustion.

## Decision

- **R-29C82626-001** MUST: Archive processing routines MUST enforce resource limits on archive extraction, raising an archive resource limit error when cumulative uncompressed byte sizes or member counts exceed configured thresholds.

## Policy Block

In scope:

- Filesystem packaging, workspace transfer, and archive extraction within sandbox sessions.
- Sandbox provider extension integrations handling workspace snapshots, mounts, and state transfers.

Out of scope:

- Single-file text or binary payloads that do not represent directory trees or multi-member archives.
- External object storage operations utilizing native cloud SDK synchronization rather than archive streams.

Exceptions:

- **EXC-20-001** A sandbox extension requires specialized archive compression formats unsupported by the standard library.
  Approval: Architecture Review Board and Security Team
  Documentation: Document format requirements, threat modeling, and extraction validation mechanisms in the extension architecture documentation.

## Rationale

- Adopting the standard library tarfile module avoids external dependencies and ensures consistent cross-platform behavior across sandbox providers.
- Centralizing archive validation rules mitigates well-known archive extraction vulnerabilities before files touch the filesystem.
- Streaming archive compatibility supports direct memory and IO stream transfers between sandbox environments.

## Consequences

Positive:

- Eliminates external third-party dependencies for core sandbox filesystem serialization and workspace transport.
- Enforces uniform archive validation and extraction security policies across all sandbox extension providers.
- Provides predictable, cross-platform in-memory stream processing for workspace transfers.

Negative:

- Standard library tarfile extraction requires explicit, custom validation logic to prevent path traversal and symlink escalation vulnerabilities.
- Decompression resource limits must be tracked and enforced manually during stream extraction to prevent denial-of-service conditions.

## Alternatives

- Third-party archive compression and extraction libraries (rejected)
  Rejected because: Introducing external dependencies adds dependency management overhead and expands the attack surface for core sandbox runtime operations.
  When valid: Valid when specialized compression formats or multi-threaded decompression capabilities unsupported by the standard library are strictly necessary.
- Host-level archive extraction utilities invoked through process execution (rejected)
  Rejected because: Invoking host binaries introduces platform dependency divergence, external process overhead, and execution security risks.
  When valid: Valid when running in environments where in-process runtime extraction is prohibited or restricted.

## Risks

- Directory traversal and symlink vulnerabilities inherent in standard tar archive processing.
  Mitigation: Enforce strict pre-extraction member path validation, component-by-component symlink verification, and custom extraction error handling.
  Owner: Sandbox Infrastructure Team
- Archive decompression bombs causing exhaustion of sandbox memory or disk storage.
  Mitigation: Track cumulative extracted bytes and member counts against hard limits during streaming extraction.
  Owner: Sandbox Infrastructure Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Implement archive member inspection before writing bytes to disk, verifying that no member target escapes the designated extraction directory.
- Incrementally track decompressed byte totals and member counts during extraction to terminate processing immediately if configured limits are exceeded.
- Verify parent directory paths sequentially to ensure intermediate path components are not substituted by symbolic links during multi-member extraction.

## Continuation Context

Verify commands:

- Discover and execute the project automated test suite targeting archive extraction and sandbox provider extensions to verify archive member handling.
- Run the repository static analysis and security scanning pipeline to ensure archive member validation and resource limitation checks are enforced.
- Execute repository integration test suites validating sandbox workspace packaging and extraction across provider boundary implementations.

Accept when:

- All sandbox archive creation and extraction flows utilize the standard library tarfile module without external archival dependencies.
- Archive validation routines successfully reject path traversal attempts, symlink escapes, and archives exceeding resource thresholds in automated test suites.
- Sandbox workspace state synchronization and mount workflows function reliably across all supported sandbox extension providers.

## Enforcement

- Verified by: Static code analysis rules prohibiting unvalidated extraction calls across sandbox packages.
- Verified by: Automated test suites verifying security rejection of malicious archive fixtures and traversal paths.
- Verified by: Peer code reviews for all sandbox session and provider extension modifications.
- Violation handling: Build pipelines fail if unvalidated archive extraction patterns or unapproved archival libraries are introduced.
- Violation handling: Code reviews block changes that bypass symlink component inspection or resource limit checks.
- Exception process: Exceptions require formal submission detailing the specialized format requirements and a comprehensive security review of traversal and resource limits.
- Exception process: Architecture Review Board and Security Team approvals are mandatory prior to introducing any alternative archive handling implementation.
