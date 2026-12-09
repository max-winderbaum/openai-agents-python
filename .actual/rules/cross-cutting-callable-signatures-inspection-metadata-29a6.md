---
version: 2
name: cross-cutting-callable-signatures-inspection-metadata-29a6
description: "Standard Library Inspect Module for Dynamic Introspection and Dual-Mode Async Dispatch: Callable Signatures Inspection Metadata Cached Registration"
metadata:
  actual:
    adr_id: 29a678df-b407-459c-84ed-f9a554375d72
    status: accepted
    candidate_group_id: f716986e-c003-4cc6-b568-a435431fea00
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/basic/**
      - integration_tests/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library Inspect Module for Dynamic Introspection and Dual-Mode Async Dispatch: Callable Signatures Inspection Metadata Cached Registration

Scope: applies to `examples/basic/**`, `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Runtime engines, tool execution modules, handoff pipelines, dynamic prompt generators, and approval evaluators accepting external callables
- Extensible class hierarchies and artifact registries requiring runtime validation of abstract class status

### Rules

- **R-29A678DF-001** SHOULD: Callable signatures and inspection metadata SHOULD be cached at registration time to minimize repetitive runtime reflection overhead during execution.

### Verify

- Discover the repository test runner script and execute the test suite covering dynamic tool execution, handoff dispatch, and subclass registries.
- Discover the static analysis configuration and run project type checks and linters to verify standard library inspect usage compliance.

**Accept when:**

- All dual-mode callback execution test cases pass across both synchronous and asynchronous callable inputs.
- Dynamic subclass registration correctly ignores abstract classes and registers concrete entry types without schema conflict.
- Static analysis and verification suites complete with zero errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated unit and integration test suites validating both synchronous and asynchronous execution paths
- Verified by: Continuous integration linting and static analysis checks
- Verified by: Peer code review enforcing standardized introspection patterns and prohibiting third-party reflection dependencies
- Violation handling: Pull requests introducing third-party reflection packages for standard callable checks are rejected.
- Violation handling: Pull requests that fail to inspect awaitable results on polymorphic hooks must be revised before merge.
- Exception process: Submit an architectural exception request detailing performance benchmarks or typing constraints that justify bypassing inspect module patterns.
</enforcement>
