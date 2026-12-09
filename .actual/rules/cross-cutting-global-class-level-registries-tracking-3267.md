---
version: 2
name: cross-cutting-global-class-level-registries-tracking-3267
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

Scope: applies to `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Class-level registries caching runtime database connections, engines, or client state.
- Event-loop-scoped and provider-scoped caching layers.
- Hierarchical agent references within handoffs, approval keys, execution items, and session runners.

### Rules

- **R-32674EE3-001** MUST: Global or class-level registries tracking native engine locks, connection configuration, or initialization state MUST register a weakref.finalize callback to prune registry entries when the underlying resource instance is garbage collected.

### Verify

- Discover and execute the project automated test suite targeting session memory, model providers, and runner lifecycle suites.
- Discover and run static type checking across the codebase to verify weak reference typing and None-guard safety.
- Discover and execute memory leak detection or reference cycle verification scripts in the project repository.

**Accept when:**

- All automated test suites verifying reference resolution, memory eviction, and engine lifecycle cleanup pass successfully.
- Static analysis confirms that all weak reference access points explicitly handle deallocated target references.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis verifying weak reference dereferencing patterns and typing correctness.
- Verified by: Continuous integration test suites executing garbage collection stress tests and cycle verification.
- Verified by: Peer review verification of data structures retaining long-lived references to transient runtime objects.
- Violation handling: Pull requests introducing strong reference cycles between parent and child components will be blocked.
- Violation handling: Registries caching runtime instances without weak reference mapping or finalize callbacks will be rejected during automated checks.
- Exception process: Exceptions require review by library maintainers with evidence that strong reference retention is required for object lifetime guarantees and does not introduce memory leaks.
- Exception process: All approved exceptions must document alternative manual eviction mechanisms and be bounded by automated leak-detection tests.
</enforcement>
