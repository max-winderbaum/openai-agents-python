---
version: 2
name: 2452973c-bcb5-4401-81dd-9c5265178008-standard-library-hashlib-for-deterministic-content-fingerprinting-and-cryptographic-hashing-components-requiring-content-addressing-cache-key
description: "Standard Library hashlib for Deterministic Content Fingerprinting and Cryptographic Hashing: Components Requiring Content Addressing Cache Key"
metadata:
  actual:
    adr_id: 2452973c-bcb5-4401-81dd-9c5265178008
    status: accepted
    candidate_group_id: cedf4120-3e18-417e-8875-7ef71a720947
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .agents/skills/**
      - .github/scripts/**
      - examples/sandbox/healthcare_support/**
      - examples/tools/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library hashlib for Deterministic Content Fingerprinting and Cryptographic Hashing: Components Requiring Content Addressing Cache Key

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.agents/skills/**`
- `.github/scripts/**`
- `examples/sandbox/healthcare_support/**`
- `examples/tools/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- The codebase performs frequent content addressing, artifact verification, snapshot caching, session history compaction, and prompt cache resolution across multiple core subsystems.
- A reliable, zero-dependency mechanism is required to compute deterministic cryptographic digests across both small structured payloads and large binary file streams.
- Standardizing on a single cryptographic digest implementation prevents disparate hashing algorithms and serialization discrepancies across boundaries.

## Problem Statement

Subsystems across runtime execution, sandbox environments, and artifact pipelines require deterministic content addressing, snapshot deduplication, and cache key derivation without incurring third-party dependency vulnerabilities or inconsistent hashing behaviors.

## Decision

- **R-2452973C-001** MUST: Components requiring content addressing, cache key resolution, artifact verification, or state fingerprinting MUST use the standard library hashlib module rather than third-party hashing libraries or non-cryptographic checksum utilities.

## Policy Block

In scope:

- All subsystems performing content fingerprinting, snapshot caching, artifact checksum verification, session history compaction indexing, and prompt cache key resolution.

Out of scope:

- In-memory collection hashing where transient object identity suffices and persistence or cross-boundary verification is not required.

## Rationale

- The standard library hashlib module provides robust cryptographic digest primitives implemented in optimized C with zero third-party dependency overhead.
- Employing standardized cryptographic digest routines guarantees deterministic identity across sessions, container snapshots, and tool approvals.
- Enforcing uniform chunked processing patterns protects runtime memory during large binary and archive hashing operations.

## Consequences

Positive:

- Zero external dependency footprint and reduced supply-chain surface for core integrity and fingerprinting features.
- Deterministic content addressing across sandbox snapshots, runtime session compaction, prompt cache resolution, and artifact validation.
- Constant memory consumption during large artifact and snapshot hashing via standard incremental chunk streaming.

Negative:

- Chunked stream reads require manual iteration handling compared to high-level monolithic string readers.
- Serialization structures require strict normalization and sorted key ordering to avoid subtle digest mismatches across execution environments.

## Alternatives

- Adopting third-party cryptographic hashing packages (rejected)
  Rejected because: The standard library provides comprehensive cryptographic digest algorithms with native acceleration and introduces zero external dependency or supply-chain overhead.
  When valid: When specialized post-quantum or hardware-accelerated algorithms absent from the standard library are explicitly required.
- Using process-level randomized object hash functions (rejected)
  Rejected because: Process-level object hashing is non-cryptographic and salted per process launch, preventing deterministic persistence and cross-boundary digest matching.
  When valid: When performing transient in-memory hash table lookups within a single isolated process execution.
- Employing non-cryptographic cyclic redundancy checks (rejected)
  Rejected because: Cyclic redundancy checks exhibit weak collision resistance unsuitable for content-addressed snapshot deduplication and cryptographic integrity verification.
  When valid: When verifying transmission errors over physical communication links where malicious collision resistance is unnecessary.

## Risks

- Memory exhaustion when computing digests on large workspace files or container archives if chunked streaming is bypassed.
  Mitigation: Enforce fixed-size chunk streaming across all binary stream digest utility implementations.
  Owner: Engineering Team
- Inconsistent digest calculation for structured payloads across platforms due to non-canonical serialization.
  Mitigation: Enforce canonical key sorting and byte encoding before computing object digests.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Standard library digest instances should be updated sequentially and cleared once hexadecimal digest strings are generated.
- When serializing structured dictionary objects for digest generation, consumers must apply consistent sorting and standardized character byte encodings.
- Streaming reads for large binary buffers should operate using fixed-size byte increments to maintain predictable runtime memory usage.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and linting checks to confirm hashing implementations use the standard library hashlib module.
- Discover and execute test suites validating deterministic digest computation and snapshot fingerprinting across streaming inputs.

Accept when:

- All content fingerprinting and checksum operations calculate consistent hexadecimal digests via standard library hashlib algorithms.
- Automated test suites pass with zero non-deterministic digest mismatches across serialized structures and streaming inputs.

## Enforcement

- Verified by: Automated static analysis and code linters verifying imports and digest utility invocations.
- Verified by: Peer architectural reviews during change proposals affecting runtime caching, artifact handling, and session state.
- Verified by: Automated integration suites verifying byte-for-byte reproducibility of fingerprints.
- Violation handling: Static analysis violations blocking merge checks when unauthorized hashing approaches or non-standard hashing libraries are detected.
- Violation handling: Code review rejections for hashing logic that loads unbounded binary files directly into memory instead of streaming chunks.
- Exception process: Exceptions requiring non-standard hashing algorithms must be reviewed and approved by core system architects.
- Exception process: All approved exceptions must document cryptographic security assessments and cross-environment determinism requirements.
