---
version: 2
name: 5bf15165-4643-4f4d-89f1-aed35c880537-standard-library-json-serialization-for-persistence-messaging-and-state-envelopes-when-serializing-payloads-session-history-relational
description: "Standard Library JSON Serialization for Persistence, Messaging, and State Envelopes: When Serializing Payloads Session History Relational"
metadata:
  actual:
    adr_id: 5bf15165-4643-4f4d-89f1-aed35c880537
    status: accepted
    candidate_group_id: 3916889a-783c-46e5-9122-16eb2a221d0b
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .agents/skills/**
      - .github/scripts/**
      - examples/**
      - integration_tests/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library JSON Serialization for Persistence, Messaging, and State Envelopes: When Serializing Payloads Session History Relational

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.agents/skills/**`
- `.github/scripts/**`
- `examples/**`
- `integration_tests/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Agent subsystems require a standardized, lightweight data interchange format across session persistence, realtime websocket communication, inter-process communication, and handoff metadata exchange.
- The standard-library json module provides universal availability across all target execution environments without adding third-party package dependencies.
- Handling payloads arriving from external boundaries or storage stores requires predictable exception handling semantics to prevent unexpected process failures.

## Problem Statement

Runtime subsystems require consistent data serialization and deserialization mechanisms across storage engines, inter-process communication channels, and protocol envelopes without introducing external dependency bloat or inconsistent error handling semantics that could destabilize active workflows.

## Decision

- **R-5BF15165-001** MUST: When serializing payloads into session history or relational storage, serialization routines MUST specify deterministic encoding options including explicit separator definitions and character configuration to guarantee portable record retrieval.

## Policy Block

In scope:

- Session storage backends, message filters, and persistence adapters serializing history data.
- Protocol adapters, inter-process communication channels, and websocket handlers exchanging structured envelopes.
- Diagnostic probes, configuration handlers, and runtime metadata export routines.

Out of scope:

- High-throughput binary streaming protocols and raw audio transmission channels where binary framing is required.
- In-memory intra-thread object sharing that does not cross network, process, or persistence boundaries.

## Rationale

- The standard-library json module provides universal availability across runtime environments without increasing external dependency surface or maintenance overhead.
- Standardizing on json.dumps and json.loads with explicit json.JSONDecodeError interception prevents runtime crashes when dealing with corrupted session entries or malformed external inputs.
- Deterministic serialization parameters provide consistent data hashing and reproducible message payloads across multi-agent handoffs and database storage backends.

## Consequences

Positive:

- Eliminates third-party serialization dependencies and reduces external attack surface across core subsystems.
- Guarantees consistent decoding error handling and serialization formatting across all persistence backends and communication channels.
- Provides broad cross-platform payload compatibility across differing execution environments and container runtimes.

Negative:

- Standard serialization performance is lower than specialized compiled libraries when handling very large data structures.
- Complex domain models require explicit conversion and normalization into primitive mappings prior to serialization.

## Alternatives

- Adopting a third-party compiled JSON parser for high-throughput serialization (rejected)
  Rejected because: Introducing external compiled libraries increases packaging complexity, compilation friction across target environments, and supply-chain risk without sufficient justification across common agent workflows.
  When valid: When profiling demonstrates that standard serialization creates a critical bottleneck in dedicated high-volume data streaming pipelines.
- Adopting binary serialization protocols for all persistence and messaging channels (rejected)
  Rejected because: Binary protocols reduce payload inspectability, complicate state debugging and auditability, and create schema evolution friction for dynamic conversational structures.
  When valid: When low-latency network constraints or strict wire size budgets mandate binary wire formats.

## Risks

- Large payloads or deeply nested data structures can introduce CPU overhead and latency spikes during serialization.
  Mitigation: Implement payload size boundaries and windowed session fetching to constrain the volume of data passed to serialization functions in a single operation.
  Owner: Core Engineering Team
- Uncaught JSONDecodeError exceptions on malformed stored records could disrupt session loading.
  Mitigation: Enforce defensive error handling patterns that skip or quarantine corrupt rows while continuing session retrieval.
  Owner: Runtime Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Configure compact separator settings and explicit encoding flags in persistence serialization routines to maintain consistent record formatting across storage backends.
- Ensure complex domain models pass through dedicated normalization helpers to convert non-primitive types into standard dictionaries prior to serialization.

## Continuation Context

Verify commands:

- Discover and run the project test suite covering serialization, session persistence, and message encoding.
- Discover and execute static analysis checks to verify correct exception handling around serialization calls.

Accept when:

- All test suites covering session persistence, protocol encoding, and data transformation pass without unhandled decoding errors.
- Static analysis checks confirm that parsing operations include appropriate exception handling around deserialization routines.

## Enforcement

- Verified by: Automated test suites verifying session persistence, message formatting, and protocol serialization.
- Verified by: Peer code review ensuring proper error handling and normalization around serialization boundaries.
- Violation handling: Code submissions that introduce unapproved third-party serialization libraries or omit error handling around decoding operations must be rejected during review.
- Violation handling: Continuous integration pipelines fail when serialization tests encounter unhandled decoding exceptions.
- Exception process: Teams requiring non-standard serialization libraries or binary formats must submit an architectural exception proposal supported by throughput benchmarks and schema management strategies.
