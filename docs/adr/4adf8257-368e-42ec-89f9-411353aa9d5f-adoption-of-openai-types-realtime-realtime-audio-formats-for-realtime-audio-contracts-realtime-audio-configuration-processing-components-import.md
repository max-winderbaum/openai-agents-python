---
version: 2
name: 4adf8257-368e-42ec-89f9-411353aa9d5f-adoption-of-openai-types-realtime-realtime-audio-formats-for-realtime-audio-contracts-realtime-audio-configuration-processing-components-import
description: "Adoption of openai.types.realtime.realtime_audio_formats for Realtime Audio Contracts: Realtime Audio Configuration Processing Components Import"
metadata:
  actual:
    adr_id: 4adf8257-368e-42ec-89f9-411353aa9d5f
    status: accepted
    candidate_group_id: a7b4d157-075f-49b1-b48e-ca4b2533a021
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/realtime/**
---

# Adoption of openai.types.realtime.realtime_audio_formats for Realtime Audio Contracts: Realtime Audio Configuration Processing Components Import

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `src/agents/realtime/**`

## Context

- Realtime client communication requires strict agreement on audio streaming formats, codecs, sampling rates, and frame durations across client and server boundaries.
- The project implements realtime session handling and needs canonical type definitions to represent audio formats without maintaining diverging duplicate schemas.
- The external client SDK provides dedicated audio format typing within the openai.types.realtime.realtime_audio_formats module to represent supported realtime audio structures.
- Audio conversion and normalization functions require deterministic validation against recognized audio specifications to prevent runtime streaming format incompatibilities.

## Problem Statement

Realtime conversational audio streaming requires rigid protocol compatibility with upstream model endpoints. In the absence of a standardized contract definition, audio configuration schemas, sample rate mappings, and length calculations risk fragmentation, leading to unvalidated payload structures and runtime codec mismatches during bidirectional streaming sessions.

## Decision

- **R-4ADF8257-001** MUST: Realtime audio configuration and processing components MUST import and type audio format contracts using openai.types.realtime.realtime_audio_formats as the canonical interface for realtime audio representations.

## Policy Block

In scope:

- Components configuring, transmitting, or transforming audio streams for realtime agent sessions.
- Modules parsing audio format specifications, calculating audio durations, or mapping audio codecs.

Out of scope:

- Static audio file storage, offline batch transcription, or non-realtime audio processing pipelines.
- Internal message routing and transport layers that treat audio payloads as opaque binary streams without inspecting codec types.

Exceptions:

- **EXC-20-001** A custom audio codec or proprietary streaming container is required that has not yet been introduced into openai.types.realtime.realtime_audio_formats.
  Approval: Architecture Review Board and Realtime Lead
  Documentation: Document the custom codec adapter specification and upstream compatibility mapping in the component design documentation.

## Rationale

- Adopting openai.types.realtime.realtime_audio_formats aligns local audio type contracts with the external provider protocol, eliminating drift between client definitions and backend expectations.
- Centralizing audio codec normalization and duration calculations prevents fragmented codec parsing across multiple modules.
- Static type enforcement via canonical format types surfaces audio format errors at development and validation time rather than during active audio streaming.

## Consequences

Positive:

- Guarantees protocol consistency between realtime client audio configurations and provider wire expectations.
- Consolidates audio format validation and duration calculation logic into reusable utility functions.
- Reduces the risk of runtime audio frame corruption or malformed streaming session initialization.

Negative:

- Introduces direct coupling to upstream provider type definitions for realtime audio formatting.
- Requires periodic review and alignment whenever provider audio protocol schemas evolve.

## Alternatives

- Maintain independent internal audio format enum and schema definitions decoupled from the provider SDK (rejected)
  Rejected because: Creating custom shadow schemas introduces maintenance overhead and synchronization drift whenever upstream audio options or parameters change.
  When valid: Valid when building a multi-provider gateway where an internal vendor-neutral audio abstraction is strictly required across heterogeneous models.
- Pass unvalidated dictionary and raw string literals for audio formats without static typing (rejected)
  Rejected because: Eliminates compile-time type safety and allows malformed audio rates or unknown formats to produce silent failures at runtime during audio sessions.
  When valid: Never valid in production realtime streaming systems.

## Risks

- Upstream provider updates may deprecate or modify audio format signatures in newer library releases.
  Mitigation: Pin exact provider library releases via the project lock artifact and verify type compatibility before upgrading dependencies.
  Owner: Realtime Core Engineering Team
- Unsupported audio sample rates or formats supplied by third-party clients could cause silent decoding errors.
  Mitigation: Ensure to_realtime_audio_format logs explicit diagnostic warnings and raises controlled translation exceptions when unmapped formats are encountered.
  Owner: Realtime Core Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Use to_realtime_audio_format to translate incoming audio configuration dictionaries before passing them to realtime session initializers.
- Incorporate calculate_audio_length_ms when calculating audio playback or buffering metrics to ensure consistent byte-to-duration conversions across all supported audio codecs.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the test suite covering realtime audio format mapping and duration calculation.
- Discover the static type checker configured for the repository and execute type validation against the realtime agent package.
- Discover the repository linter and execute static analysis across realtime utility and configuration modules.

Accept when:

- All unit and integration tests covering audio format conversion and audio duration calculation pass without errors.
- Static type analysis confirms zero type discrepancies when referencing openai.types.realtime.realtime_audio_formats structures.
- Audio format mapping logic correctly identifies supported codecs and emits diagnostic logs on unsupported configurations.

## Enforcement

- Verified by: Continuous integration pipeline static type checking.
- Verified by: Automated test suites validating audio format translation and calculation logic.
- Verified by: Peer code review during review workflows affecting realtime configuration or audio modules.
- Violation handling: Submissions introducing unvalidated audio formats or local shadow types will fail static type checks in continuous integration.
- Violation handling: Unmapped audio formats encountered during code review must be routed through canonical conversion utilities before merging.
- Exception process: Submit an architectural exception request detailing the necessity of custom audio formats, accompanied by fallback adapter tests and approval from the technical leads.
