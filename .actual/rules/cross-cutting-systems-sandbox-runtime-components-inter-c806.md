---
version: 2
name: cross-cutting-systems-sandbox-runtime-components-inter-c806
description: "Standard Library errno Module for Sandbox System Call and Filesystem Error Handling: Systems Sandbox Runtime Components Interacting Operating"
metadata:
  actual:
    adr_id: c806d1f4-23d0-4e35-af50-1ffd6e5594f4
    status: accepted
    candidate_group_id: 27574296-0d86-489a-9855-80091ecae1f3
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/sandbox/**
---

# Standard Library errno Module for Sandbox System Call and Filesystem Error Handling: Systems Sandbox Runtime Components Interacting Operating

Scope: applies to `src/agents/sandbox/**`.

These rules are ALWAYS ACTIVE for:
- Subsystems managing low-level process isolation, container lifecycles, and sandbox execution environments.
- Filesystem manipulation, workspace entry provisioning, and artifact synchronization modules performing system calls.
- Error handling blocks catching operating system exceptions from file descriptor, stream, or process operations.

### Rules

- **R-C806D1F4-001** MUST: Systems and sandbox runtime components interacting with operating system primitives MUST use the standard library errno module symbolic error codes to identify and handle operating system errors.

### Verify

- Discover the project test runner configuration from the repository manifest and execute test suites targeting sandbox runtime and filesystem error conditions.
- Locate the repository static analysis configuration and run static type checking to verify error code symbol references.

**Accept when:**

- All unit and integration test suites validating system error conditions and sandbox error handling pass successfully.
- Static type checking across sandbox and filesystem modules reports zero unresolved error symbols.
- Static code analysis confirms no operating system exception handling relies on error message string parsing.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static analysis rules checking for prohibited string matching on operating system exceptions.
- Verified by: Peer review on pull requests touching sandbox backends, worker processes, and filesystem operations.
- Violation handling: Continuous integration pipeline failure when string matching on operating system error messages is detected.
- Violation handling: Rejection of pull requests that catch operating system exceptions without inspecting symbolic error codes or re-raising.
- Exception process: Submit an architecture review request justifying why symbolic error code discrimination cannot be applied for a specific runtime interface.
- Exception process: Document approved exceptions in the repository exception catalog with clear scope boundaries.
</enforcement>
