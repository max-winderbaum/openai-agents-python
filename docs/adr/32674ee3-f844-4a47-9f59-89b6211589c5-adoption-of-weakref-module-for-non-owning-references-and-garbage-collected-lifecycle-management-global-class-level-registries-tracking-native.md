---
version: 2
name: 32674ee3-f844-4a47-9f59-89b6211589c5-adoption-of-weakref-module-for-non-owning-references-and-garbage-collected-lifecycle-management-global-class-level-registries-tracking-native
description: "Adoption of weakref Module for Non-Owning References and Garbage-Collected Lifecycle Management: Global Class Level Registries Tracking Native"
metadata:
  actual:
    adr_id: 32674ee3-f844-4a47-9f59-89b6211589c5
    status: accepted
    candidate_group_id: 857c6f9c-9dea-47cf-a777-95463c0f1618
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of weakref Module for Non-Owning References and Garbage-Collected Lifecycle Management: Global Class Level Registries Tracking Native

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Core library components including session stores, model providers, execution contexts, and handoff handlers maintain associative mappings to runtime instances such as event loops, database engines, and parent agent models.
- Direct strong references across hierarchical agent structures and asynchronous runtime loops introduce reference cycles that hinder automatic garbage collection.
- Class-level engine registries keyed by instance identity require automatic deregistration when underlying database clients are reclaimed to prevent stale identity reuse.

## Problem Statement

Direct reference retention between execution artifacts, parent agents, session providers, and event loops causes memory leaks and prevents garbage collection due to circular references. Furthermore, class-level registries keyed by object identity risk state corruption if reclaimed memory addresses are reassigned to newly allocated instances without prior registry cleanup.

## Decision

- **R-32674EE3-001** MUST: Global or class-level registries tracking native engine locks, connection configuration, or initialization state MUST register a weakref.finalize callback to prune registry entries when the underlying resource instance is garbage collected.

## Policy Block

In scope:

- Class-level registries caching runtime database connections, engines, or client state.
- Event-loop-scoped and provider-scoped caching layers.
- Hierarchical agent references within handoffs, approval keys, execution items, and session runners.

Out of scope:

- Value objects, pure data transfer records, and scalar data structures without external object references.
- Objects with stack-confined lifecycles that never escape function or coroutine invocation boundaries.

Exceptions:

- **EXC-20-001** Objects that require deterministic lifetime management and do not form cyclic reference graphs with parent structures.
  Approval: Core Architecture Review
  Documentation: Inline architectural justification detailing reference lifecycle guarantees and absence of cyclic dependencies.

## Rationale

- Adopting standard library weakref capabilities provides language-level garbage collection coordination without requiring external third-party dependency overhead.
- Automated finalization via weakref.finalize eliminates stale identity collisions in global and class-level connection registries when underlying resources are reclaimed.
- Weak dictionaries decouple cache entry lifecycles from long-lived provider singletons, automatically freeing entries when associated event loops or run scopes terminate.

## Consequences

Positive:

- Eliminates cyclic reference retention between parent agents, execution contexts, and child run items, enabling prompt garbage collection.
- Prevents stale identifier collisions in class-level engine registries when memory addresses are reallocated to new connection instances.
- Permits event-loop-scoped and client-scoped caching without requiring explicit cross-component lifecycle coordination or manual cache purging.

Negative:

- Accessing referenced targets requires explicit invocation of the weak reference callable and defensive handling of deallocated targets.
- Weak reference finalizer callbacks must not reference the monitored object directly to avoid resurrecting the object and preventing garbage collection.
- Debugging lifecycle-dependent behavior becomes more complex due to non-deterministic runtime garbage collection schedules across different execution environments.

## Alternatives

- Explicit manual cleanup lifecycle hooks without weak reference tracking (rejected)
  Rejected because: Manual cleanup creates strong reference cycles that leak memory whenever callers neglect to invoke explicit teardown routines or when exceptions bypass cleanup handlers.
  When valid: Valid in strictly synchronous short-lived runtimes where object lifecycles are guaranteed by stack scoping.
- Strongly referenced global cache registries with explicit TTL eviction (rejected)
  Rejected because: TTL caches retain heavy connection engines, event loops, and agent graphs long after they become obsolete, causing unbounded memory retention under high session turnover.
  When valid: Valid when cached objects represent expensive network connections with deterministic lifetime guarantees across threads.
- Unregistered raw object memory addresses as cache keys (rejected)
  Rejected because: Reusing raw memory addresses without finalize callbacks allows newly allocated objects to inherit stale configuration or lock state from garbage-collected predecessors.
  When valid: Valid only when objects possess globally unique immutable identifiers that outlive process memory cycles.

## Risks

- Transient instances referenced solely via weak references may be collected prematurely during execution.
  Mitigation: Require callers to store local strong references during active execution sequences before dereferencing weak references.
  Owner: Engineering Team
- Circular reference captures inside finalizer closures can inadvertently prevent target object deallocation.
  Mitigation: Enforce code review checks ensuring finalizer callback arguments contain only extracted keys and primitives rather than target instance closures.
  Owner: Engineering Team
- Repeated weak reference dereferencing and instantiation introduces minor runtime attribute overhead.
  Mitigation: Utilize cached weak reference lookups and avoid redundant weak reference construction in performance-critical inner loops.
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
- When implementing weak reference finalizers, ensure callbacks and their bound arguments only capture primitive keys or weak references, avoiding closure captures of the target instance itself.
- When reading from weak reference fields, callers must assign the dereferenced result to a local variable and verify it is not null before accessing attributes.
- Cache structures keyed by asynchronous event loops must prune closed or discarded loop instances through weak-key mapping semantics.

## Continuation Context

Verify commands:

- Discover and execute the project automated test suite targeting session memory, model providers, and runner lifecycle suites.
- Discover and run static type checking across the codebase to verify weak reference typing and None-guard safety.
- Discover and execute memory leak detection or reference cycle verification scripts in the project repository.

Accept when:

- All automated test suites verifying reference resolution, memory eviction, and engine lifecycle cleanup pass successfully.
- Static analysis confirms that all weak reference access points explicitly handle deallocated target references.

## Enforcement

- Verified by: Automated static analysis verifying weak reference dereferencing patterns and typing correctness.
- Verified by: Continuous integration test suites executing garbage collection stress tests and cycle verification.
- Verified by: Peer review verification of data structures retaining long-lived references to transient runtime objects.
- Violation handling: Pull requests introducing strong reference cycles between parent and child components will be blocked.
- Violation handling: Registries caching runtime instances without weak reference mapping or finalize callbacks will be rejected during automated checks.
- Exception process: Exceptions require review by library maintainers with evidence that strong reference retention is required for object lifetime guarantees and does not introduce memory leaks.
- Exception process: All approved exceptions must document alternative manual eviction mechanisms and be bounded by automated leak-detection tests.
