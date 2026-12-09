---
version: 2
name: fd498922-ad0a-45ef-a6d2-48297b545d65-agents-sandbox-fixture-lifecycle-architecture-workspaces-requiring-pre-configured-files-reusable
description: "agents.sandbox Fixture Lifecycle Architecture: Workspaces Requiring Pre Configured Files Reusable"
metadata:
  actual:
    adr_id: fd498922-ad0a-45ef-a6d2-48297b545d65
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

# agents.sandbox Fixture Lifecycle Architecture: Workspaces Requiring Pre Configured Files Reusable

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `docs/scripts/**`
- `examples/decisions/**`
- `examples/live/app/**`
- `examples/sandbox/**`
- `examples/tools/**`
- `integration_tests/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Agent evaluation and integration testing require running untrusted or dynamic code workflows that manipulate filesystem assets and execute shell processes.
- Unconstrained test execution directly on local or host runtime environments creates mutual state contamination between concurrent tests and poses security and cleanup liabilities.
- The internal agents.sandbox framework provides unified client interfaces to create, snapshot, restore, and delete isolated execution sandboxes across container and cloud virtualization providers.

## Problem Statement

Integration and smoke testing for agent capabilities require isolated runtime environments to execute commands and filesystem operations safely. Without a standardized fixture lifecycle, test cases risk leaking execution artifacts, experiencing inter-test contamination, or causing accidental host system modifications.

## Decision

- **R-FD498922-001** SHOULD: Workspaces requiring pre-configured files or reusable initial states SHOULD establish baseline filesystems through SnapshotSpec snapshot builders rather than ad-hoc runtime scripts.

## Policy Block

In scope:

- Integration tests, smoke suites, and execution examples that validate agent code execution, workspace persistence, or terminal interactions.

Out of scope:

- Pure unit tests validating in-memory schemas, prompt formatting, or deterministic business logic that do not touch filesystem or process boundaries.

Exceptions:

- **EXC-39-001** Mocked sandbox sessions are used in fast offline unit tests where network or container virtualization is unavailable.
  Approval: Testing strategy maintainers
  Documentation: Document the mock fixture assumptions and ensure full integration tests run in continuous integration environments.

## Rationale

- Evidence across forty-two files confirms widespread reliance on agents.sandbox client provisioning and snapshot specifications for coordinating execution test harnesses.
- Standardizing on the agents.sandbox lifecycle interface ensures uniform resource cleanup, predictable timeout management, and seamless portability across supported backend providers.
- Employing declarative manifests and snapshot abstractions decouples test logic from underlying provider mechanisms, enabling repeatable workspace setup.

## Consequences

Positive:

- Eliminates inter-test interference and test pollution by enforcing isolated workspace boundaries.
- Prevents dangling background containers and lingering processes through standardized teardown calls.
- Provides provider-agnostic test authoring across varied virtualization backends.

Negative:

- Introduces startup and deprovisioning latency compared to running tests directly in process.
- Requires virtualization or backend provider infrastructure availability during test execution.

## Alternatives

- Host Process Execution with Temporary Directories (rejected)
  Rejected because: Fails to provide process isolation, risking host modification, port collisions, and incomplete cleanup of background subprocesses.
  When valid: Simple local utility unit tests that only require transient temporary file paths.
- Direct Provider-Specific SDK Instantiation (rejected)
  Rejected because: Couples test suites tightly to specific third-party client implementations and fragments timeout and cleanup semantics across test cases.
  When valid: Dedicated integration tests targeting proprietary vendor features not abstracted by the sandbox framework.

## Risks

- Premature test termination or uncaught fixture exceptions may bypass explicit deletion calls and leak provisioned sandbox resources.
  Mitigation: Wrap sandbox fixture allocation and deallocation in automated cleanup hooks and enforce strict timeout policies.
  Owner: engineering team
- Provider service timeouts or network unavailability can cause intermittent test failures.
  Mitigation: Configure explicit retryable status error handling and bounded operational timeouts on sandbox clients.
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
- Construct sandbox fixtures with minimal required manifest definitions and snapshot specifications to optimize provisioning speed.
- Ensure exception handling mechanisms enclose test execution to guarantee invocation of delete methods on allocated sandbox instances.

## Continuation Context

Verify commands:

- Discover and execute the project test runner suite targeting sandbox integration fixtures.
- Inspect the repository configuration to locate and execute static type checkers and linters against the sandbox test modules.

Accept when:

- All discovered sandbox lifecycle integration tests complete with exit code zero.
- No dangling sandbox instances or orphan containers remain active following test suite completion.

## Enforcement

- Verified by: Continuous integration test automation exercising sandbox lifecycle fixtures.
- Verified by: Pull request code review verifying adherence to sandbox creation, snapshot, and deletion protocols.
- Violation handling: Pull request blocking on test failure, unhandled sandbox resource leakage, or unencapsulated host command execution.
- Violation handling: Notification to test author to encapsulate execution within the approved sandbox fixture lifecycle.
- Exception process: Submit an exception request detailing why the test cannot execute within a sandbox environment, requiring approval from testing maintainers and documented mitigation.
