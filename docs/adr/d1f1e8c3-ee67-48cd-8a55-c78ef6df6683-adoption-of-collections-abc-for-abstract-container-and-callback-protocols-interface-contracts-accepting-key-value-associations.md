---
version: 2
name: d1f1e8c3-ee67-48cd-8a55-c78ef6df6683-adoption-of-collections-abc-for-abstract-container-and-callback-protocols-interface-contracts-accepting-key-value-associations
description: "Adoption of collections.abc for Abstract Container and Callback Protocols: Interface Contracts Accepting Key Value Associations"
metadata:
  actual:
    adr_id: d1f1e8c3-ee67-48cd-8a55-c78ef6df6683
    status: accepted
    candidate_group_id: 1e861531-9c70-40d3-88eb-13be7b887a03
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .github/scripts/**
      - examples/**
      - integration_tests/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of collections.abc for Abstract Container and Callback Protocols: Interface Contracts Accepting Key Value Associations

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.github/scripts/**`
- `examples/**`
- `integration_tests/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- The codebase coordinates asynchronous agent execution, multi-turn dialogues, tool execution, and stream processing across numerous interconnected subsystems.
- Components interact via diverse data containers including streams, mappings, sequences, and asynchronous event callbacks.
- Tight coupling to concrete container implementations previously impeded polymorphic extensions, prevented pluggable storage adapters, and restricted iterator streaming.

## Problem Statement

Coupling public interfaces and internal contracts to concrete collection implementations limits architectural flexibility, prevents zero-copy stream processing, and restricts interoperability between runtime components. Standardizing on abstract collection protocols enables structural subtyping and decoupled interfaces across asynchronous agent pipelines and storage extensions.

## Decision

- **R-D1F1E8C3-001** MUST: Interface contracts accepting key-value associations MUST declare parameter types using collections.abc.Mapping rather than concrete dictionary implementations unless in-place mutation is explicitly required.

## Policy Block

In scope:

- Public and internal function signatures defining collection, mapping, or sequence arguments and returns
- Asynchronous stream processors, iterators, and event pipeline consumers
- Callback hooks, error handlers, and lifecycle extension registrations

Out of scope:

- Low-level binary protocol serialization routines where concrete primitives are strictly required for performance
- Data transfer models defined strictly as concrete serialization schemas

## Rationale

- Abstract collection protocols enable loose coupling by allowing consumers to supply any conforming container or generator without intermediate conversions.
- Standardizing on collections.abc eliminates fragmentation between legacy typing aliases and standard library collection protocols.
- Asynchronous streaming interfaces benefit from explicit iterator and callable abstractions, facilitating predictable flow control and event delivery.

## Consequences

Positive:

- Interfaces support duck typing and accept custom iterable or mapping implementations without modification.
- Memory efficiency improves by enabling generator-based streaming and eliminating intermediate container allocations.
- Enforces clear separation between contract requirements and concrete data storage structures across subsystem boundaries.

Negative:

- Developers must navigate abstract protocol hierarchies rather than relying directly on concrete collection utilities.
- Runtime type verification requires protocol-aware checks rather than fast concrete type checks.

## Alternatives

- Concrete container types in interface contracts (rejected)
  Rejected because: Couples callers to specific runtime memory layouts and prevents streaming generators and custom storage adapters.
  When valid: When low-level in-place mutation or specific memory layout optimization is strictly necessary.
- Legacy typing module collection aliases (rejected)
  Rejected because: Creates syntax fragmentation, relies on deprecated typing constructs, and reduces consistency with standard library abstractions.
  When valid: When targeting legacy runtime environments where standard collection classes lack subscript support.

## Risks

- Callers may attempt in-place mutations on containers passed to interfaces typed with read-only protocols.
  Mitigation: Enforce static analysis checks on interface bounds and document mutation semantics clearly in contract specifications.
  Owner: Core Architecture Team
- Performance overhead if extensive runtime duck-typing validation is performed repeatedly in hot execution loops.
  Mitigation: Confine runtime validation to component boundary edges and rely on static type checking for internal calls.
  Owner: Runtime Platform Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When declaring callable contracts with variable asynchronous execution characteristics, combine collections.abc.Callable with collections.abc.Awaitable to support both synchronous and coroutine handlers.
- For stream processing components, accept collections.abc.Iterator or collections.abc.AsyncIterator to decouple consumption logic from underlying batching or network buffer mechanics.

## Continuation Context

Verify commands:

- Discover the repository type validation task and execute it to verify that all interface signatures adhere to collections.abc protocol definitions.
- Discover and execute the repository static analysis linting suites to ensure no deprecated collection typing imports are present.

Accept when:

- Static analysis and type checking pass across all modules without typing errors related to collection protocol mismatches.
- No deprecated collection typing symbols are imported across active library packages.
- All streaming and callback boundaries correctly accept valid abstract base class implementations.

## Enforcement

- Verified by: Continuous integration static type checking and lint suites
- Verified by: Mandatory peer code review for public API interface changes
- Violation handling: Automated pull request checks fail when concrete collections or legacy typing aliases are introduced into public interfaces.
- Violation handling: Reviewers block merges until signatures conform to abstract collection protocols.
- Exception process: Submit an architectural exception request detailing performance benchmarks requiring concrete container primitives.
- Exception process: Obtain documented sign-off from the technical lead prior to introducing concrete collection constraints.
