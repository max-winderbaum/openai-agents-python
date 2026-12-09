---
version: 2
name: e2d7d819-1ad9-4ec4-b0c2-3dacb7b5020e-python-built-in-set-mutation-for-in-memory-membership-tracking-components-requiring-transient-deduplication-ephemeral-identity
description: "Python Built-in Set Mutation for In-Memory Membership Tracking: Components Requiring Transient Deduplication Ephemeral Identity"
metadata:
  actual:
    adr_id: e2d7d819-1ad9-4ec4-b0c2-3dacb7b5020e
    status: accepted
    candidate_group_id: 0e766fb4-18e2-48d1-a6aa-ba2968a5a4c8
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .agents/skills/**
      - .github/scripts/**
      - examples/**
      - integration_tests/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Python Built-in Set Mutation for In-Memory Membership Tracking: Components Requiring Transient Deduplication Ephemeral Identity

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.agents/skills/**`
- `.github/scripts/**`
- `examples/**`
- `integration_tests/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Runtime orchestrators, session handlers, and tool dispatchers frequently require tracking visited references, cancelled tasks, and transient state identifiers during execution.
- Static inspection across 92 modules identifies repeated invocation of the built-in set collection add method to accumulate ephemeral tracking keys in memory.
- The detected pattern reflects standard language-level data structure manipulation rather than an external database abstraction or persistent storage engine integration.

## Problem Statement

Components require localized, low-latency deduplication and membership verification for transient identifiers during runtime execution without incurring the latency and schema overhead of remote data storage.

## Decision

- **R-E2D7D819-001** MUST: Components requiring transient deduplication or ephemeral identity tracking within single-process lifecycles MUST utilize the built-in set data structure through explicit item addition.

## Policy Block

In scope:

- Ephemeral state tracking, deduplication, and active task registry within single-process execution scopes.
- Runtime lifecycle management where data durability across process restarts is not required.

Out of scope:

- Persistent data storage requiring relational integrity, durable transactions, or cross-node synchronization.
- Shared state across distributed processes or external services.

## Rationale

- Built-in set operations provide constant-time average complexity for insertions and membership lookups without adding external dependencies.
- Confining transient identifiers to local memory eliminates unnecessary network and disk I/O latency during high-frequency orchestration loops.
- The pattern relies strictly on language built-ins, ensuring broad compatibility across execution environments.

## Consequences

Positive:

- Minimal execution latency for membership verification and identifier deduplication within hot loops.
- Zero external dependency overhead or schema maintenance requirements for temporary runtime state.
- Direct compatibility with language-level collections and serialization utilities.

Negative:

- State is non-durable and lost immediately upon process termination or unhandled worker failure.
- Unbounded growth of tracking sets in long-lived sessions can lead to memory exhaustion if eviction policies are absent.
- Built-in set collections lack intrinsic thread safety under concurrent writes from multiple operating system threads.

## Alternatives

- External Key-Value Cache Storage (rejected)
  Rejected because: Introduces network serialization overhead and infrastructure dependencies for purely transient, process-local identifiers.
  When valid: When state must be shared across multiple distributed worker nodes or survive container restarts.
- Relational Database Session Tables (rejected)
  Rejected because: Disk-backed transactional writes add significant latency and connection pooling contention for high-throughput in-memory book-keeping.
  When valid: When audit logs, relational joins, or durable persistence of historical records are required.

## Risks

- Unbounded memory growth from accumulated identifiers in long-running processes.
  Mitigation: Establish clear lifecycle boundaries where tracking collections are cleared or discarded upon task completion.
  Owner: engineering team
- Race conditions when mutating shared set collections across concurrent execution threads.
  Mitigation: Enforce explicit lock acquisition or confine set instances to single-threaded asynchronous task loops.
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
- Instantiate collections close to the execution scope they track to ensure automatic garbage collection upon scope exit.
- When tracking custom object references, ensure underlying hash and equality methods are immutable to avoid lookup failures.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the automated test suite covering state management and concurrency to verify collection integrity.
- Discover the static analysis tool configured in the repository and run type and lint checks across state tracking modules.

Accept when:

- Automated unit and integration test suites pass without race conditions or memory leaks during state tracking operations.
- Static analysis reports zero type errors or invalid collection mutations across runtime modules.

## Enforcement

- Verified by: Automated test suites executed during continuous integration workflows.
- Verified by: Peer review focusing on state lifecycle boundaries and concurrency safety.
- Violation handling: Continuous integration check failures block pull request merging.
- Violation handling: Code review flags requiring remediation before deployment.
- Exception process: Architectural review and written approval documenting the need for alternate state tracking mechanisms.
