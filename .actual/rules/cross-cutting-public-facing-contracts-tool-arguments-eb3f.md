---
version: 2
name: cross-cutting-public-facing-contracts-tool-arguments-eb3f
description: "Pydantic Schema Validation for Structured Agent and Tool Boundaries: Public Facing Contracts Tool Arguments Outputs"
metadata:
  actual:
    adr_id: eb3fc7cf-af1d-4bea-ac48-1fdd3b8a1987
    status: accepted
    candidate_group_id: 95560007-7152-4a7e-81f9-5cd53ca63370
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .github/scripts/**
      - examples/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Pydantic Schema Validation for Structured Agent and Tool Boundaries: Public Facing Contracts Tool Arguments Outputs

Scope: applies to `.github/scripts/**`, `examples/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All agent tool input arguments, execution results, and output representations.
- All sandbox runtime resource definitions, timeout configurations, and filesystem entry manifests.
- All polymorphic serialization and deserialization boundaries handling external or model-generated payloads.

### Rules

- **R-EB3FC7CF-001** MUST: All public-facing contracts, tool arguments, tool outputs, and configuration schemas MUST inherit from Pydantic BaseModel to enforce strict runtime type checking and boundary input validation.

### Verify

- Discover and execute the repository type-checking suite to verify schema definitions.
- Discover and run the test suite covering schema validation, serialization round-trips, and invalid payload rejection.
- Execute the repository code analysis tools to verify that external boundary entry points do not process unvalidated dictionary objects.

**Accept when:**

- All tool arguments, tool outputs, and sandbox configuration schemas successfully reject invalid inputs and accept valid payloads during automated testing.
- Static type analysis passes without errors across all schema definitions and polymorphic deserialization entry points.
- All polymorphic subtype registrations initialize without collisions or missing discriminator keys.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites verifying validation behavior and error rejection on invalid inputs.
- Verified by: Static type analysis verifying conformance with schema contracts during pull request review.
- Verified by: Peer code review checking that no external payload bypasses schema deserialization.
- Violation handling: Automated continuous integration checks block pull requests introducing unvalidated external payloads or manual dictionary parsing at public boundaries.
- Violation handling: Violations detected in main branch builds trigger immediate tracking as high-priority security defects requiring remediation.
- Exception process: Submit an architecture exception request detailing the specific throughput bottleneck and providing evidence of compensating sanitization mechanisms.
- Exception process: Obtain formal approval from the application security lead and core framework maintainers prior to merging unvalidated boundary handlers.
</enforcement>
