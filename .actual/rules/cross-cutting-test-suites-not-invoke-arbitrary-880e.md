---
version: 2
name: cross-cutting-test-suites-not-invoke-arbitrary-880e
description: "agents.sandbox Fixture Lifecycle Architecture: Test Suites Not Invoke Arbitrary Agent"
metadata:
  actual:
    adr_id: 880e43f7-e31d-4bf0-a78b-38d6df5d5dad
    status: accepted
    candidate_group_id: aaac5eee-a6d7-4f8f-947f-50fec6081ab9
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - docs/scripts/**
      - examples/decisions/**
      - examples/live/app/**
      - examples/sandbox/**
      - examples/tools/**
      - integration_tests/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# agents.sandbox Fixture Lifecycle Architecture: Test Suites Not Invoke Arbitrary Agent

Scope: applies to `docs/scripts/**`, `examples/decisions/**`, `examples/live/app/**`, `examples/sandbox/**`, `examples/tools/**`, `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Integration tests, smoke suites, and execution examples that validate agent code execution, workspace persistence, or terminal interactions.

### Rules

- **R-880E43F7-001** MUST_NOT: Test suites MUST_NOT invoke arbitrary agent execution commands against the host environment without encapsulating execution inside a provisioned sandbox.

### Verify

- Discover and execute the project test runner suite targeting sandbox integration fixtures.
- Inspect the repository configuration to locate and execute static type checkers and linters against the sandbox test modules.

**Accept when:**

- All discovered sandbox lifecycle integration tests complete with exit code zero.
- No dangling sandbox instances or orphan containers remain active following test suite completion.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test automation exercising sandbox lifecycle fixtures.
- Verified by: Pull request code review verifying adherence to sandbox creation, snapshot, and deletion protocols.
- Violation handling: Pull request blocking on test failure, unhandled sandbox resource leakage, or unencapsulated host command execution.
- Violation handling: Notification to test author to encapsulate execution within the approved sandbox fixture lifecycle.
- Exception process: Submit an exception request detailing why the test cannot execute within a sandbox environment, requiring approval from testing maintainers and documented mitigation.
</enforcement>
