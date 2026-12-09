---
version: 2
name: 696dc850-ed20-4e8a-995d-37f9670c7aff-standard-library-os-environ-for-integration-testing-profile-and-credential-isolation-integration-test-orchestrators-validate-presence-required
description: "Standard Library os.environ for Integration Testing Profile and Credential Isolation: Integration Test Orchestrators Validate Presence Required"
metadata:
  actual:
    adr_id: 696dc850-ed20-4e8a-995d-37f9670c7aff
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

# Standard Library os.environ for Integration Testing Profile and Credential Isolation: Integration Test Orchestrators Validate Presence Required

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.agents/skills/**`
- `.github/scripts/**`
- `docs/scripts/**`
- `examples/**`
- `integration_tests/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Integration test suites interact with diverse external service providers, container runtimes, and sandbox environments that require distinct credentials and execution controls.
- Running unpartitioned integration suites risks accidental invocations of expensive external endpoints and creates failures when optional credentials are unavailable.
- Standardizing environment inspection via the standard library enables clean separation of test profiles without introducing third-party configuration dependencies into the test harness.

## Problem Statement

Integration testing against heterogeneous external providers and sandbox environments requires discrete execution profiles and dynamic credential isolation to avoid accidental invocations, test pollution, and hardcoded credential exposure.

## Decision

- **R-696DC850-001** SHOULD: Integration test orchestrators SHOULD validate the presence of required profile credentials and enforce strict failure modes when mandated credentials are unset.

## Policy Block

In scope:

- All integration test execution harnesses and runner scripts.
- Integration test modules that interact with external provider APIs, container runtimes, or isolated sandbox environments.

Out of scope:

- Pure unit tests that execute in memory without external process or network dependencies.
- Runtime service code outside of test orchestration and integration harnesses.

## Rationale

- Using standard library environment inspection avoids introducing external configuration dependencies into the integration test harness.
- Profile-driven isolation ensures that test suites only receive the credentials and configuration variables required for their specific profile.
- Strict execution mode validation provides early, deterministic failure notifications when integration prerequisites are absent.

## Consequences

Positive:

- Prevents credential leakage across test profile boundaries by scoping environment access to designated execution profiles.
- Enables fine-grained execution of targeted integration test subsets without allocating credentials for unused providers.
- Ensures predictable integration test behavior through standardized environment configuration inspection.

Negative:

- Integration test harness logic requires boilerplate profile resolution and environment mapping code.
- Misconfigured test environments cause test failures at harness execution time rather than being silently ignored.

## Alternatives

- Monolithic integration test execution with static credential files (rejected)
  Rejected because: Couples test suites to static secret files on disk, increasing leakage risk and preventing dynamic profile isolation in automated test environments.
  When valid: Single-developer local environments executing an isolated test target against a local stub.
- Third-party runtime configuration and secret vault client libraries (rejected)
  Rejected because: Introduces external dependencies and network bootstrapping requirements for test harness execution that can be managed via standard library environment facilities.
  When valid: Distributed production systems requiring continuous credential rotation during long-running tasks.

## Risks

- Incomplete environment setup in local development environments may cause integration test execution to abort abruptly.
  Mitigation: Provide clear diagnostic output listing missing environment variables when strict execution mode is active.
  Owner: Engineering Team
- Profile scope creep where individual integration profiles accumulate unnecessary environment permissions.
  Mitigation: Use static verification to ensure test profiles do not share credential definitions across distinct provider domains.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Map discrete integration profiles to immutable credential class definitions to enforce runtime scope boundaries.
- Structure profile preparation logic to return isolated environment dictionaries rather than mutating global runtime state.

## Continuation Context

Verify commands:

- Discover and execute the project integration test harness using the designated test runner configuration in the repository.
- Discover and run the project static analysis checks to verify compliance with environment credential access standards.

Accept when:

- All integration test suites execute within their designated profile boundaries without attempting to contact unauthorized external endpoints.
- Integration test execution fails immediately and explicitly when required profile credentials are missing from the environment under strict execution mode.

## Enforcement

- Verified by: Automated continuous integration pipeline execution gates.
- Verified by: Static analysis rules verifying absence of hardcoded credentials and adherence to environment inspection contracts.
- Verified by: Pull request peer review by test infrastructure maintainers.
- Violation handling: Automated test pipeline runs fail immediately upon detecting missing credentials under strict execution mode.
- Violation handling: Code submissions violating environment isolation or introducing hardcoded secrets are blocked at review gates.
- Exception process: Submit an architectural waiver detailing the rationale for non-standard environment ingestion.
- Exception process: Obtain sign-off from the testing infrastructure leads before bypassing profile validation gates.
