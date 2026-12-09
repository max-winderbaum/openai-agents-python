---
version: 2
name: cross-cutting-integration-test-suites-not-embed-d2fb
description: "Standard Library os.environ for Integration Testing Profile and Credential Isolation: Integration Test Suites Not Embed Hardcoded"
metadata:
  actual:
    adr_id: d2fbc329-aaf8-4f5a-9b50-709ace0bdfdf
    status: accepted
    candidate_group_id: d14ba9bb-2089-4671-af34-cb75d4c250eb
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .agents/skills/**
      - .github/scripts/**
      - docs/scripts/**
      - examples/**
      - integration_tests/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library os.environ for Integration Testing Profile and Credential Isolation: Integration Test Suites Not Embed Hardcoded

Scope: applies to `.agents/skills/**`, `.github/scripts/**`, `docs/scripts/**`, `examples/**`, `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All integration test execution harnesses and runner scripts.
- Integration test modules that interact with external provider APIs, container runtimes, or isolated sandbox environments.

### Rules

- **R-D2FBC329-001** MUST_NOT: Integration test suites MUST NOT embed hardcoded credentials, secret tokens, or static environment configuration payloads within test code.

### Verify

- Discover and execute the project integration test harness using the designated test runner configuration in the repository.
- Discover and run the project static analysis checks to verify compliance with environment credential access standards.

**Accept when:**

- All integration test suites execute within their designated profile boundaries without attempting to contact unauthorized external endpoints.
- Integration test execution fails immediately and explicitly when required profile credentials are missing from the environment under strict execution mode.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline execution gates.
- Verified by: Static analysis rules verifying absence of hardcoded credentials and adherence to environment inspection contracts.
- Verified by: Pull request peer review by test infrastructure maintainers.
- Violation handling: Automated test pipeline runs fail immediately upon detecting missing credentials under strict execution mode.
- Violation handling: Code submissions violating environment isolation or introducing hardcoded secrets are blocked at review gates.
- Exception process: Submit an architectural waiver detailing the rationale for non-standard environment ingestion.
- Exception process: Obtain sign-off from the testing infrastructure leads before bypassing profile validation gates.
</enforcement>
