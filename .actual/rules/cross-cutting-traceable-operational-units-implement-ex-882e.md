---
version: 2
name: cross-cutting-traceable-operational-units-implement-ex-882e
description: "agents.tracing.Span Interface for Operation Lifecycle Telemetry and Data Access: Traceable Operational Units Implement Extend Span"
metadata:
  actual:
    adr_id: 882e5503-796f-4f5f-a20e-807d3bafce8c
    status: accepted
    candidate_group_id: 799a4e87-d91b-4213-8a57-35c555d4f5cc
    evidence:
      source: deep
  scope:
    root: src/agents/tracing
---

# agents.tracing.Span Interface for Operation Lifecycle Telemetry and Data Access: Traceable Operational Units Implement Extend Span

Scope: applies to `src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Operations executing within agent workflows, model invocations, and tool runs requiring structured telemetry.
- Data access layers and background task processors requiring operational execution timing and lineage tracking.

### Rules

- **R-882E5503-001** MUST: All traceable operational units MUST implement or extend the Span abstract base class to provide standardized access to timing, lineage, and operation data.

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
