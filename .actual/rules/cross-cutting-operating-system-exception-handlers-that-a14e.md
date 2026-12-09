---
version: 2
name: cross-cutting-operating-system-exception-handlers-that-a14e
description: "Standard Library errno Module for Sandbox System Call and Filesystem Error Handling: Operating System Exception Handlers That Catch"
metadata:
  actual:
    adr_id: a14eb488-5848-4572-bf9a-27ed0d4b4e63
    status: accepted
    candidate_group_id: 27574296-0d86-489a-9855-80091ecae1f3
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/sandbox/**
---

# Standard Library errno Module for Sandbox System Call and Filesystem Error Handling: Operating System Exception Handlers That Catch

Scope: applies to `src/agents/sandbox/**`.

These rules are ALWAYS ACTIVE for:
- Subsystems managing low-level process isolation, container lifecycles, and sandbox execution environments.
- Filesystem manipulation, workspace entry provisioning, and artifact synchronization modules performing system calls.
- Error handling blocks catching operating system exceptions from file descriptor, stream, or process operations.

### Rules

- **R-A14EB488-001** SHOULD: Operating system exception handlers that catch low-level system errors SHOULD inspect the error number attribute against standard symbolic error constants from the errno module.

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
