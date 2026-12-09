---
version: 2
name: cross-cutting-components-not-emit-diagnostic-messages-6a70
description: "Standard Library Logging with Hierarchical Module-Scoped Loggers: Components Not Emit Diagnostic Messages Warnings"
metadata:
  actual:
    adr_id: 6a707908-97bc-4774-95b4-583889477ffc
    status: accepted
    candidate_group_id: 060e8af7-6420-4128-83a2-109f8c8bf5ca
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/basic/**
      - examples/live/app/**
      - examples/realtime/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library Logging with Hierarchical Module-Scoped Loggers: Components Not Emit Diagnostic Messages Warnings

Scope: applies to `examples/basic/**`, `examples/live/app/**`, `examples/realtime/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All core runtime modules, extension backends, session providers, and application entry points emitting diagnostic information.

### Rules

- **R-6A707908-001** MUST_NOT: Components MUST NOT emit diagnostic messages, warnings, or errors directly to standard output or standard error streams.

### Verify

- Discover the repository static analysis linting commands from configuration manifests and execute them to verify that all module loggers instantiate via getLogger.
- Discover the project test suite runner from the repository configuration and run the observability test suites to verify logger injection and event capture.

**Accept when:**

- Static analysis verifies that all module-level logger declarations invoke logging.getLogger with the module namespace or hierarchical parent identifier.
- Unit and integration test suites pass with custom logger injection verified on stateful components without unhandled log propagation errors.
- Application entry points successfully capture and format diagnostic events emitted across subsystem boundaries without root handler conflicts.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated linting and static analysis rules verifying logger instantiation patterns.
- Verified by: Peer code review during pull request evaluations.
- Verified by: Automated unit test suites validating logger injection and error handling paths.
- Violation handling: Pull request rejection until direct print calls or un-scoped root logger references are removed.
- Violation handling: Static analysis check failure blocking deployment pipelines.
- Exception process: Submit an architectural review request detailing why standard library logging cannot meet component requirements.
- Exception process: Document compensation controls for log capture, format compatibility, and exception handling in the affected module.
</enforcement>
