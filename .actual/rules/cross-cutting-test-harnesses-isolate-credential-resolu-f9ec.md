---
version: 2
name: cross-cutting-test-harnesses-isolate-credential-resolu-f9ec
description: "Standard Library os.environ for Integration Testing Profile and Credential Isolation: Test Harnesses Isolate Credential Resolution Designated"
metadata:
  actual:
    adr_id: f9ec2e55-ea6f-4c60-8be1-d9a0d87a8758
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

# Standard Library os.environ for Integration Testing Profile and Credential Isolation: Test Harnesses Isolate Credential Resolution Designated

Scope: applies to `.agents/skills/**`, `.github/scripts/**`, `docs/scripts/**`, `examples/**`, `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All integration test execution harnesses and runner scripts.
- Integration test modules that interact with external provider APIs, container runtimes, or isolated sandbox environments.

### Rules

- **R-F9EC2E55-001** MUST: Test harnesses MUST isolate credential resolution into designated execution profile groups to prevent leaking unused credentials across test boundaries.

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
