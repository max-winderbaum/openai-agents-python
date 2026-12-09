---
version: 2
name: 78cc7087-a729-4c7f-b507-cdac0f7a6f2f-agents-tracing-span-interface-for-operation-lifecycle-telemetry-and-data-access-when-tracing-deactivated-runtime-substitute-noopspan
description: "agents.tracing.Span Interface for Operation Lifecycle Telemetry and Data Access: When Tracing Deactivated Runtime Substitute Noopspan"
metadata:
  actual:
    adr_id: 78cc7087-a729-4c7f-b507-cdac0f7a6f2f
    status: accepted
    candidate_group_id: 799a4e87-d91b-4213-8a57-35c555d4f5cc
    evidence:
      source: deep
  scope:
    root: src/agents/tracing
---

# agents.tracing.Span Interface for Operation Lifecycle Telemetry and Data Access: When Tracing Deactivated Runtime Substitute Noopspan

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `src/agents/tracing`

Applies to:
- `**` (whole root)

## Context

- Distributed agent operations, model interactions, and data storage access routines require standardized runtime tracking across nested invocation chains.
- Telemetry data structures must decouple execution context collection from backend export processors to allow multiple ingestion pipelines and safe redaction.
- Tracing infrastructure must function deterministically across asynchronous execution contexts without degrading throughput or throwing runtime errors when tracing is globally disabled.

## Problem Statement

Without a unified data access and lifecycle abstraction for execution telemetry, operational monitoring logic becomes tightly coupled to specific exporter protocols or logging outputs. Direct coupling complicates nested execution tracking, prevents clean redaction of sensitive model and tool payloads, and causes runtime failures or overhead when telemetry capture is deactivated.

## Decision

- **R-78CC7087-001** MUST: When tracing is deactivated, the runtime MUST substitute a NoOpSpan instance that preserves context token management while suppressing data accumulation and export overhead.

## Policy Block

In scope:

- Operations executing within agent workflows, model invocations, and tool runs requiring structured telemetry.
- Data access layers and background task processors requiring operational execution timing and lineage tracking.

Out of scope:

- Low-level mathematical routines and pure in-memory data transformations where allocation overhead exceeds execution duration.
- Static configuration parsing and stateless utility helpers.

Exceptions:

- **EXC-30-001** A high-throughput internal loop cannot tolerate context manager token allocation.
  Approval: Architecture Review Board
  Documentation: Document benchmark results demonstrating measurable latency regression and maintain manual counter metrics.

## Rationale

- Abstracting telemetry through Span establishes a stable polymorphic interface that isolates domain operations from external observability systems.
- Integrating context management guarantees accurate duration measurement and hierarchical lineage even during unhandled exceptions.
- Implementing NoOpSpan using context tokens eliminates branching logic across application code while preventing memory allocation when tracing is disabled.
- Standardizing error recording via SpanError ensures uniform error taxonomy across all telemetry processors.

## Consequences

Positive:

- Uniform data access patterns for tracing data across all agent, model, and storage operations.
- Pluggable exporter architecture allowing console, batch, and external HTTP transmission without modifying call sites.
- Zero-overhead deactivation via polymorphic no-op spans without conditional guards at instrumentation sites.

Negative:

- Minor object allocation and context token tracking overhead for every instrumented operation.
- Requires strict developer adherence to context manager patterns to prevent dangling unclosed spans.

## Alternatives

- Direct ad-hoc logging and metric emission inside operational functions (rejected)
  Rejected because: Tightly couples business logic to logging sinks, scatters serialization concerns, and precludes hierarchical trace aggregation.
  When valid: Small command-line utility scripts without asynchronous workflows or nested dependencies.
- Direct dependency on external proprietary telemetry SDKs across all internal modules (rejected)
  Rejected because: Creates vendor lock-in across internal modules and introduces complex third-party dependencies into lightweight core components.
  When valid: Applications exclusively deployed to a single managed cloud platform with native platform-wide agents.

## Risks

- Dangling unclosed spans leading to inaccurate duration metrics if context managers are bypassed.
  Mitigation: Enforce context manager usage through static analysis rules and automated code review checks.
  Owner: Engineering Team
- Accidental transmission of sensitive operational parameters or credentials in span data dictionaries.
  Mitigation: Implement automated data scrubbing and redaction checks within exporter implementations prior to serialization.
  Owner: Security and Telemetry Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Span implementations should encapsulate operation-specific telemetry inside the generic data container property while keeping the outer span interface uniform.
- Exporter implementations should verify redaction configuration flags before writing span payloads to output sinks.

## Continuation Context

Verify commands:

- Discover and run the project test suite covering tracing modules and span context management.
- Discover and run the static type checker and linter across the telemetry codebase to verify adherence to the abstract span contract.

Accept when:

- All unit and integration tests for span lifecycle management, error recording, and export pipelines pass with zero failures.
- Static analysis validates that all concrete span implementations satisfy the abstract base class contract.

## Enforcement

- Verified by: Continuous integration test suites verifying span lifecycle and exporter compatibility.
- Verified by: Automated static type analysis ensuring conformance to the base span interface.
- Verified by: Peer review for all changes introducing new operational instrumentation.
- Violation handling: Pull requests containing uninstrumented core operations or malformed span data are blocked until resolved.
- Violation handling: Deprecation warnings and CI failure for direct instantiation of unmanaged span objects.
- Exception process: Submit an architectural exception request detailing throughput requirements and profiling evidence to the architecture review team.
