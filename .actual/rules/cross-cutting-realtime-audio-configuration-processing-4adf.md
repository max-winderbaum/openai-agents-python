---
version: 2
name: cross-cutting-realtime-audio-configuration-processing-4adf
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

Scope: applies to `src/agents/realtime/**`.

These rules are ALWAYS ACTIVE for:
- Components configuring, transmitting, or transforming audio streams for realtime agent sessions.
- Modules parsing audio format specifications, calculating audio durations, or mapping audio codecs.

### Rules

- **R-4ADF8257-001** MUST: Realtime audio configuration and processing components MUST import and type audio format contracts using openai.types.realtime.realtime_audio_formats as the canonical interface for realtime audio representations.

### Verify

- Discover the project test runner and execute the test suite covering realtime audio format mapping and duration calculation.
- Discover the static type checker configured for the repository and execute type validation against the realtime agent package.
- Discover the repository linter and execute static analysis across realtime utility and configuration modules.

**Accept when:**

- All unit and integration tests covering audio format conversion and audio duration calculation pass without errors.
- Static type analysis confirms zero type discrepancies when referencing openai.types.realtime.realtime_audio_formats structures.
- Audio format mapping logic correctly identifies supported codecs and emits diagnostic logs on unsupported configurations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipeline static type checking.
- Verified by: Automated test suites validating audio format translation and calculation logic.
- Verified by: Peer code review during review workflows affecting realtime configuration or audio modules.
- Violation handling: Submissions introducing unvalidated audio formats or local shadow types will fail static type checks in continuous integration.
- Violation handling: Unmapped audio formats encountered during code review must be routed through canonical conversion utilities before merging.
- Exception process: Submit an architectural exception request detailing the necessity of custom audio formats, accompanied by fallback adapter tests and approval from the technical leads.
</enforcement>
