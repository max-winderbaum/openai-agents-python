---
version: 2
name: 07adcafb-7c4d-4a59-b4c8-7fadc988f89c-adoption-of-httpx2-core-library-for-shared-http-client-transport-model-provider-factories-instantiate-asynchronous-external
description: "Adoption of httpx2 Core Library for Shared HTTP Client Transport: Model Provider Factories Instantiate Asynchronous External"
metadata:
  actual:
    adr_id: 07adcafb-7c4d-4a59-b4c8-7fadc988f89c
    status: accepted
    candidate_group_id: 5b03b9a4-7b17-4618-8f46-52a93d8443e8
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of httpx2 Core Library for Shared HTTP Client Transport: Model Provider Factories Instantiate Asynchronous External

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Asynchronous model providers and streaming runners require low-latency, non-blocking HTTP transport to interact with remote service endpoints.
- Creating unmanaged HTTP client sessions per provider instance risks connection leaks, socket starvation, and uncoordinated connection pooling under concurrent workloads.
- Network error recovery and retry policies depend on reliable parsing of HTTP headers such as retry-after values and consistent propagation of underlying socket exceptions.
- The codebase establishes a shared client pattern through shared_http_client to reuse transport resources across independent provider implementations without prematurely terminating shared sessions.

## Problem Statement

Without a standardized core HTTP client library and shared transport lifecycle, disparate model provider integrations and streaming runtimes instantiate independent connection pools, resulting in resource exhaustion, disparate retry header parsing, and fragmented connection teardown.

## Decision

- **R-07ADCAFB-001** MUST: Model provider factories MUST instantiate asynchronous external clients by passing shared_http_client as the underlying HTTP transport client unless an external client instance is explicitly supplied by the caller.

## Policy Block

In scope:

- Asynchronous model providers and voice model adapters communicating over HTTP.
- Internal retry policies, streaming attempt runners, and HTTP error response inspection utilities.

Out of scope:

- Pure WebSocket transports that do not negotiate or tunnel over the shared HTTP client session.
- In-memory or local mock providers that do not issue network requests.

Exceptions:

- **EXC-20-001** A caller injects a fully configured external client instance for testing or specialized proxy routing.
  Approval: Architecture review team
  Documentation: Document the explicit client injection in the provider construction call site.

## Rationale

- Consolidating HTTP transport on httpx2 ensures unified connection reuse, TCP socket pooling, and keep-alive handling across distinct provider services.
- Decoupling provider lifecycle from shared transport lifecycle prevents premature socket termination when individual model providers or loop caches are disposed.
- Standardizing header parsing against httpx2 response models enables robust retry-after backoff calculation across model streaming and batch operations.

## Consequences

Positive:

- Dramatically reduces socket overhead and connection negotiation latency through cross-provider client reuse.
- Prevents connection lifecycle hazards where closing a single model provider could sever active connections of sibling providers.
- Centralizes HTTP exception handling, retry header extraction, and connection error propagation.

Negative:

- Requires strict separation between provider disposal routines and global transport lifecycle management.
- Imposes architectural constraints preventing direct per-instance HTTP client construction with disparate configuration parameters.

## Alternatives

- Per-instance HTTP client instantiation without shared transport pooling (rejected)
  Rejected because: Leads to file descriptor exhaustion, excessive TLS handshakes, and inconsistent connection timeout behaviors under high concurrency.
  When valid: Isolated command-line scripts with short lifespans executing exactly one request.
- Standard library HTTP client wrappers (rejected)
  Rejected because: Lacks native asynchronous streaming primitives and structured retry header parsing required by model providers.
  When valid: Zero-dependency environments where third-party packages are prohibited.

## Risks

- Premature shutdown of the shared HTTP client could fail ongoing operations across unrelated providers.
  Mitigation: Enforce architectural rule that provider cleanup routines only dispose of loop-local caches and never close the shared client.
  Owner: Core Architecture Team
- Conflicting connection options when callers inject customized clients alongside explicit connection arguments.
  Mitigation: Enforce mutual exclusion validation at provider initialization to reject ambiguous configuration.
  Owner: Model Provider Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Lazy initialization should be maintained for underlying client instances to prevent authentication failures when provider instances are constructed without immediate network invocation.
- When managing event loop transitions or multi-loop environments, isolate cached model references using weak references and prune closed event loop caches without terminating shared transport sessions.

## Continuation Context

Verify commands:

- Discover and run the project repository static analysis and linting suite to ensure all provider classes adhere to shared transport conventions.
- Discover and execute the repository unit and integration test suite to verify HTTP client sharing and retry backoff behavior.
- Discover and execute dependency validation scripts to confirm the resolved dependency version matches the repository lock artifact.

Accept when:

- Static verification confirms all model providers pass shared_http_client to asynchronous client constructors.
- Test suites pass with zero unclosed client warnings and zero mutual-exclusion validation failures.
- Resolved lock artifact versions match declared dependency requirements.

## Enforcement

- Verified by: Continuous integration static analysis checking for unauthorized HTTP client instantiation.
- Verified by: Automated test suite validating shared transport persistence across provider disposal cycles.
- Verified by: Peer code review for model provider and retry runtime modifications.
- Violation handling: Pull requests introducing unshared HTTP client instances or closing shared transport will be blocked by automated checks.
- Violation handling: Direct instantiation of unmanaged HTTP sessions will fail review and require remediation to use shared_http_client.
- Exception process: Submit an architectural review request with justification detailing why shared connection pooling cannot satisfy custom networking requirements.
