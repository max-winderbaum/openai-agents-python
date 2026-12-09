---
version: 2
name: cross-cutting-demonstration-example-scripts-not-couple-c082
description: "pytest Testing Framework and Session-Scoped Environment Validation: Demonstration Example Scripts Not Coupled Primary"
metadata:
  actual:
    adr_id: c082b19d-2d55-4057-823c-ea602ad88752
    status: accepted
    candidate_group_id: 02bb7226-5e20-4dcb-83f1-6645bc3938de
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .github/scripts/**
      - examples/live/app/**
      - examples/sandbox/**
      - integration_tests/**
---

# pytest Testing Framework and Session-Scoped Environment Validation: Demonstration Example Scripts Not Coupled Primary

Scope: applies to `.github/scripts/**`, `examples/live/app/**`, `examples/sandbox/**`, `integration_tests/**`.

These rules are ALWAYS ACTIVE for:
- Test suite configuration and session setup for integration and unit test suites.

### Rules

- **R-C082B19D-001** MUST_NOT: Demonstration and example scripts MUST NOT be coupled to the primary test harness execution lifecycle.

### Verify

- Discover the test execution entry point from the repository configuration artifact and run test suite verification.
- Inspect repository automation workflows and run the test harness validation routine.

**Accept when:**

- The repository test suite executes and passes through the discovered test automation runner.
- Session-scoped environment verification asserts that imports resolve exclusively from installed distributions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test execution in continuous integration pipelines.
- Verified by: Peer code review for test suite additions and fixture modifications.
- Violation handling: Pull requests failing session-level environment checks are blocked from merging.
- Violation handling: Tests executing against unverified local source paths must be refactored to use standard session fixtures.
- Exception process: Exceptions must be requested via pull request review detailing why pre-installation verification cannot be applied.
- Exception process: Temporary bypasses require documented tracking issues and engineering team approval.
</enforcement>
