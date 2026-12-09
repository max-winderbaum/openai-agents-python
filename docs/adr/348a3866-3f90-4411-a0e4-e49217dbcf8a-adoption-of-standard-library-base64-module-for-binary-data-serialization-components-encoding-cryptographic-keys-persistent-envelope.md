---
version: 2
name: 348a3866-3f90-4411-a0e4-e49217dbcf8a-adoption-of-standard-library-base64-module-for-binary-data-serialization-components-encoding-cryptographic-keys-persistent-envelope
description: "Adoption of Standard-Library base64 Module for Binary Data Serialization: Components Encoding Cryptographic Keys Persistent Envelope"
metadata:
  actual:
    adr_id: 348a3866-3f90-4411-a0e4-e49217dbcf8a
    status: accepted
    candidate_group_id: 0e3fcd1c-f08c-43c8-9d00-598797dee0f3
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .github/scripts/**
      - examples/basic/**
      - examples/realtime/**
      - examples/sandbox/**
      - examples/tools/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of Standard-Library base64 Module for Binary Data Serialization: Components Encoding Cryptographic Keys Persistent Envelope

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.github/scripts/**`
- `examples/basic/**`
- `examples/realtime/**`
- `examples/sandbox/**`
- `examples/tools/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Multimodal agent workflows require passing binary assets such as images, audio frames, and documents across text-oriented protocols and messaging interfaces.
- Cryptographic session persistence requires encoding derived keys and encrypted payload envelopes into string formats suitable for storage.
- External client boundaries and WebSocket protocols mandate string-safe payloads for event payloads and streaming artifacts.

## Problem Statement

Transmitting binary data across text-oriented protocols and storage mechanisms causes character encoding corruption or requires ad-hoc third-party dependencies unless standardized on a built-in serialization module.

## Decision

- **R-348A3866-001** MUST: Components encoding cryptographic keys or persistent envelope tokens that may appear in identifiers MUST use URL-safe base64 encoding functions.

## Policy Block

In scope:

- All components serializing raw binary media into JSON payloads, data URLs, or WebSocket frames.
- All components serializing cryptographic keys and encrypted session storage envelopes into string formats.

Out of scope:

- Internal low-level operations operating strictly within raw byte buffers and binary socket streams.
- Direct operating system file system operations that do not transmit data over text protocols.

## Rationale

- Adopting the standard-library base64 module avoids introducing external dependencies for standard binary serialization tasks.
- Base64 encoding provides consistent data URL formatting and message envelope encapsulation across agent boundaries and browser automation layers.
- The standard library functions provide predictable cross-platform reliability without version churn.

## Consequences

Positive:

- Provides dependency-free, uniform binary serialization across network boundaries and text serialization formats.
- Eliminates protocol corruption risks when transmitting raw binary media through text-only messaging pipelines.
- Ensures cross-platform interoperability by relying on standardized language runtime built-in modules.

Negative:

- Payload size increases by approximately thirty-three percent relative to raw binary representations.
- CPU overhead is incurred during encoding and decoding passes on high-frequency streaming media buffers.

## Alternatives

- Third-party binary-to-text encoding libraries (rejected)
  Rejected because: Adds external dependency overhead and maintenance burden without providing significant throughput advantages over the standard-library base64 implementation.
  When valid: When specialized high-throughput SIMD-accelerated encoding is strictly required by performance profiling.
- Hexadecimal encoding for binary payloads (rejected)
  Rejected because: Hexadecimal encoding introduces a hundred percent payload size expansion compared to thirty-three percent for base64 encoding.
  When valid: When human readability of low-level byte arrays or cryptographic hashes is prioritized over payload size efficiency.

## Risks

- Memory consumption and CPU overhead when encoding large binary media streams.
  Mitigation: Avoid repetitive encode and decode cycles in internal pipeline stages, restricting base64 transformations strictly to boundary ingress and egress points.
  Owner: engineering team
- Character set incompatibilities between standard base64 and URL-safe transmission requirements.
  Mitigation: Standardize on urlsafe base64 encoding variants for identifier and storage fields, and standard base64 encoding for media data URLs.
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
- Encode raw byte streams to string representations immediately prior to serialization across external protocol boundaries.
- Apply standard URL-safe base64 functions whenever encoded payloads are passed within storage identifiers or query parameters.

## Continuation Context

Verify commands:

- Discover the repository test runner from project configuration and execute tests covering binary encoding and decoding routines.
- Discover the project static analysis and linting configuration to verify standard library usage rules across boundary modules.

Accept when:

- All static analysis checks and test suites pass with zero unresolved binary encoding or serialization errors.
- Binary media transfers and session encryption routines consistently use the standard-library base64 functions across all text boundary interfaces.

## Enforcement

- Verified by: Automated linting and static analysis rules verifying standard module imports for binary-to-text transformations.
- Verified by: Mandatory peer code review for all new multimodal data ingestion and session persistence pipelines.
- Violation handling: Flag non-compliant imports and custom encoding routines during automated integration checks.
- Violation handling: Block pull request merge until binary data serialization complies with standard library base64 conventions.
- Exception process: Submit an architectural variance request detailing throughput benchmarks and profile data demonstrating standard library limitations.
- Exception process: Obtain approval from the technical architecture review team before introducing alternate serialization modules.
