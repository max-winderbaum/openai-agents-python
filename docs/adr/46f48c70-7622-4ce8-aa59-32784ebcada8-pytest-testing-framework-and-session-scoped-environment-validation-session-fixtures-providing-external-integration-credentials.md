---
version: 2
name: 46f48c70-7622-4ce8-aa59-32784ebcada8-pytest-testing-framework-and-session-scoped-environment-validation-session-fixtures-providing-external-integration-credentials
description: "pytest Testing Framework and Session-Scoped Environment Validation: Session Fixtures Providing External Integration Credentials"
metadata:
  actual:
    adr_id: 46f48c70-7622-4ce8-aa59-32784ebcada8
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

# pytest Testing Framework and Session-Scoped Environment Validation: Session Fixtures Providing External Integration Credentials

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.github/scripts/**`
- `examples/live/app/**`
- `examples/sandbox/**`
- `integration_tests/**`

## Context

- The codebase contains integration test configuration that validates the runtime resolution path of core packages before executing test scenarios.
- Multiple demonstration and example scripts declare distinct test functions and sandbox harnesses independently.
- Maintaining reliable integration testing requires ensuring that test harnesses evaluate installed distribution artifacts rather than local working directory files.

## Problem Statement

Without automated session-level verification of module installation paths, tests can inadvertently execute against local source trees instead of packaged distributions, masking packaging defects and producing inconsistent test results across environments.

## Decision

- **R-46F48C70-001** MUST: Session fixtures providing external integration credentials or dynamic runtime model selections MUST derive configurations from environment variables and fail early with structured failure notifications when required variables are absent.

## Policy Block

In scope:

- Test suite configuration and session setup for integration and unit test suites.

Out of scope:

- Independent demonstration scripts and standalone sandbox execution examples.

## Rationale

- Session-scoped validation ensures that test runs immediately fail if packages are not resolved from the designated isolated environment.
- Centralizing environment and credential checks avoids redundant initialization overhead across individual test items.

## Consequences

Positive:

- Prevents false test successes caused by executing against stale or uninstalled source checkouts.
- Centralizes provider key discovery and external service configuration into shared session setup.

Negative:

- Integration test setup is dependent on environment isolation and fails if packages are not pre-installed.
- Testing approaches remain fragmented across different repository subcomponents and example scripts.

## Alternatives

- Ad-hoc per-test assertion of installed package resolution without session fixtures (rejected)
  Rejected because: Causes duplicated environment checking across individual test cases and increases test execution latency.
  When valid: Valid only in minimal single-file test scripts that do not run within a larger test suite.
- Global unvalidated imports relying on active interpreter search path order (rejected)
  Rejected because: Allows silent test execution against local working tree files rather than verified installed package builds.
  When valid: Valid in local prototyping when package installation workflows are absent.

## Risks

- Developers running tests in uninstalled local environments experience immediate test failure during session setup.
  Mitigation: Provide clear test failure diagnostic messages specifying the expected package resolution path.
  Owner: engineering team
- Missing environment variables for external providers cause test suite abortion during session initialization.
  Mitigation: Document environment variable requirements in test suite documentation and validate them in session fixtures.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Structure session-level test fixtures to validate package distribution paths before executing suite cases.
- Ensure provider credentials and external client settings are resolved once per test session rather than per test function.

## Continuation Context

Verify commands:

- Discover the test execution entry point from the repository configuration artifact and run test suite verification.
- Inspect repository automation workflows and run the test harness validation routine.

Accept when:

- The repository test suite executes and passes through the discovered test automation runner.
- Session-scoped environment verification asserts that imports resolve exclusively from installed distributions.

## Enforcement

- Verified by: Automated test execution in continuous integration pipelines.
- Verified by: Peer code review for test suite additions and fixture modifications.
- Violation handling: Pull requests failing session-level environment checks are blocked from merging.
- Violation handling: Tests executing against unverified local source paths must be refactored to use standard session fixtures.
- Exception process: Exceptions must be requested via pull request review detailing why pre-installation verification cannot be applied.
- Exception process: Temporary bypasses require documented tracking issues and engineering team approval.
