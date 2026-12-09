---
version: 2
name: cross-cutting-before-implementing-schemas-validation-l-8e5d
description: "Pydantic Schema Validation for Structured Agent and Tool Boundaries: Before Implementing Schemas Validation Library Developers"
metadata:
  actual:
    adr_id: 8e5d6c3a-b826-4141-af4b-73c643249ab2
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

# Pydantic Schema Validation for Structured Agent and Tool Boundaries: Before Implementing Schemas Validation Library Developers

Scope: applies to `.github/scripts/**`, `examples/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All agent tool input arguments, execution results, and output representations.
- All sandbox runtime resource definitions, timeout configurations, and filesystem entry manifests.
- All polymorphic serialization and deserialization boundaries handling external or model-generated payloads.

### Rules

- **R-8E5D6C3A-001** MUST: Before implementing schemas with the validation library, developers MUST discover the dependency manifest and authoritative lock artifact in the repository to resolve the exact locked version of Pydantic.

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
