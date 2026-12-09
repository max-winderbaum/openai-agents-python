---
version: 2
name: d675b0bd-d4ff-4682-8f7f-6b7181592403-standard-library-time-module-adoption-for-temporal-controls-and-timestamps-internal-components-requiring-interval-measurements-deadline
description: "Standard Library time Module Adoption for Temporal Controls and Timestamps: Internal Components Requiring Interval Measurements Deadline"
metadata:
  actual:
    adr_id: d675b0bd-d4ff-4682-8f7f-6b7181592403
    status: accepted
    candidate_group_id: 8b09fd56-a7f1-416f-9952-4c64ee3958ad
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/financial_research_agent/**
      - examples/realtime/twilio/**
      - examples/research_bot/**
      - examples/voice/static/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library time Module Adoption for Temporal Controls and Timestamps: Internal Components Requiring Interval Measurements Deadline

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `examples/financial_research_agent/**`
- `examples/realtime/twilio/**`
- `examples/research_bot/**`
- `examples/voice/static/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Subsystems spanning session storage, model response streaming, process sandboxing, and realtime event tracking require reliable mechanisms for duration tracking, retry backoff, and timestamping.
- System wall-clock adjustments from network synchronization can introduce drift and discontinuities that disrupt deadline calculations and retry schedules.
- Introducing external libraries for basic timing functionality introduces unnecessary dependency management overhead and increases cold-start latency.

## Problem Statement

Runtime components across storage, streaming, and sandboxing must coordinate timeouts, lock acquisitions, retry deadlines, and metadata timestamps without introducing third-party dependency bloat or suffering from clock drift anomalies caused by system time changes.

## Decision

- **R-D675B0BD-001** MUST: All internal components requiring interval measurements, deadline tracking, lock acquisition backoff, or wall-clock timestamps MUST adopt the standard library time module as the canonical temporal interface.

## Policy Block

In scope:

- Internal framework components performing deadline calculation, retry backoff delays, concurrency synchronization timeouts, and event timestamping.
- Session persistence adapters, execution sandbox runners, model stream converters, and realtime event trackers.

Out of scope:

- High-level calendar operations, timezone conversions, or localized human-readable date formatting requiring specialized datetime structures.

## Rationale

- Adopting the standard library time module provides platform-optimized temporal primitives natively without incurring third-party packaging overhead.
- Monotonic time primitives guarantee strictly non-decreasing interval measurements immune to network time protocol adjustments or daylight saving time transitions.
- Standardizing on raw epoch timestamps for metadata serialization provides lightweight, high-performance compatibility across diverse storage backends.

## Consequences

Positive:

- Eliminates third-party dependency overhead for timing, deadline, and duration calculations across core layers.
- Guarantees timeout and retry enforcement resilient against system wall-clock adjustments through monotonic time primitives.
- Harmonizes timestamp representation across persistence backends, streaming adapters, and sandbox controllers.

Negative:

- Requires consistent developer discipline to differentiate between monotonic time for durations and epoch time for metadata.
- Synchronous sleep invocations on event-loop threads risk causing latency spikes if not properly delegated to background workers or non-blocking alternatives.

## Alternatives

- Adopting third-party datetime and time manipulation packages across all runtime layers (rejected)
  Rejected because: Introduces unnecessary external dependency footprint and packaging complexity for low-level deadline and timestamp operations natively supported by the standard library.
  When valid: Complex timezone arithmetic, calendar scheduling, or localized date parsing at user-facing boundaries.
- Relying exclusively on standard high-level datetime structures for all timing and deadline operations (rejected)
  Rejected because: High-level datetime objects introduce unnecessary object allocation overhead and lack direct monotonic guarantees required for resilient deadline arithmetic and low-level loop delays.
  When valid: Human-readable logging and ISO date serialization at API boundary contracts.

## Risks

- Inadvertent use of wall-clock time functions for relative timeout calculations, causing premature expirations during system clock steps.
  Mitigation: Enforce static analysis checks and code review standards requiring monotonic clock functions for all interval and deadline comparisons.
  Owner: engineering team
- Executing synchronous sleep routines directly on primary event loops, leading to runtime blocking and dropped concurrency events.
  Mitigation: Mandate thread delegation or asynchronous delay mechanisms for retry backoff operations in asynchronous contexts.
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
- Ensure all deadline calculations and elapsed time checks calculate deltas using monotonic clock functions rather than wall-clock timestamps.
- Ensure blocking delay functions are delegated to worker threads when executed in conjunction with asynchronous event loops.

## Continuation Context

Verify commands:

- Discover and execute the project's static analysis suite to verify compliant module imports and timing function usages across all modules.
- Discover and execute the test suites covering session storage backends, execution sandbox polling, and model streaming retry logic to confirm timing accuracy.

Accept when:

- All timing operations in runtime, persistence, and sandbox modules utilize standard library time routines without unapproved third-party timing dependencies.
- All automated test suites covering session storage timeouts, streaming buffers, and sandbox retry loops pass deterministically.

## Enforcement

- Verified by: Automated static analysis and linting checks in continuous integration pipelines.
- Verified by: Peer code review verification for any changes touching session storage, sandbox execution, or streaming retry loops.
- Violation handling: Pull requests introducing non-standard timing dependencies or using wall-clock functions for duration calculations are blocked until remediated.
- Exception process: Requests for exceptions require review and documented approval demonstrating why standard library temporal capabilities cannot fulfill the requirement.
