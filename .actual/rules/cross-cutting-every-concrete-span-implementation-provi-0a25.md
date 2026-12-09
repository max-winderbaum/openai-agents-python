---
version: 2
name: cross-cutting-every-concrete-span-implementation-provi-0a25
description: "agents.tracing.Span Interface for Operation Lifecycle Telemetry and Data Access: Every Concrete Span Implementation Provide Context"
metadata:
  actual:
    adr_id: 0a25bdfb-e18d-4600-89cd-d24e4f1df304
    status: accepted
    candidate_group_id: 799a4e87-d91b-4213-8a57-35c555d4f5cc
    evidence:
      source: deep
  scope:
    root: src/agents/tracing
---

# agents.tracing.Span Interface for Operation Lifecycle Telemetry and Data Access: Every Concrete Span Implementation Provide Context

Scope: applies to `src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Operations executing within agent workflows, model invocations, and tool runs requiring structured telemetry.
- Data access layers and background task processors requiring operational execution timing and lineage tracking.

### Rules

- **R-0A25BDFB-001** MUST: Every concrete Span implementation MUST provide context manager lifecycle support using enter and exit protocols to guarantee deterministic start and finish invocations.

### Verify

- Discover and run the project test suite covering tracing modules and span context management.
- Discover and run the static type checker and linter across the telemetry codebase to verify adherence to the abstract span contract.

**Accept when:**

- All unit and integration tests for span lifecycle management, error recording, and export pipelines pass with zero failures.
- Static analysis validates that all concrete span implementations satisfy the abstract base class contract.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites verifying span lifecycle and exporter compatibility.
- Verified by: Automated static type analysis ensuring conformance to the base span interface.
- Verified by: Peer review for all changes introducing new operational instrumentation.
- Violation handling: Pull requests containing uninstrumented core operations or malformed span data are blocked until resolved.
- Violation handling: Deprecation warnings and CI failure for direct instantiation of unmanaged span objects.
- Exception process: Submit an architectural exception request detailing throughput requirements and profiling evidence to the architecture review team.
</enforcement>
