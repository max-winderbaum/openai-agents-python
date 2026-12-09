---
version: 2
name: bdf6826e-01ba-46b5-943a-9f6e5596ef75-adoption-of-collections-and-collections-abc-modules-for-container-structures-and-interfaces-subsystem-interfaces-public-contracts-accepting-returning
description: "Adoption of collections and collections.abc Modules for Container Structures and Interfaces: Subsystem Interfaces Public Contracts Accepting Returning"
metadata:
  actual:
    adr_id: bdf6826e-01ba-46b5-943a-9f6e5596ef75
    status: accepted
    candidate_group_id: a8724153-c1ca-4ff8-8572-4cbd7832205d
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/live/app/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of collections and collections.abc Modules for Container Structures and Interfaces: Subsystem Interfaces Public Contracts Accepting Returning

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `examples/live/app/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Agent execution pipelines require efficient data structures for event queuing, history state normalization, occurrence counting, and protocol validation across multi-agent workflows.
- Internal components require double-ended FIFO buffering with bounded capacities for process output streaming and agent traversal graphs.
- Public and internal API boundaries require structural type contracts rather than tightly coupled concrete collection types to maintain modular flexibility.
- Standard library modules collections and collections.abc provide specialized containers and abstract protocols without introducing third-party runtime dependencies.

## Problem Statement

Managing agent history, streaming output buffers, and identity mappings using standard lists or dicts leads to suboptimal algorithmic performance for double-ended operations, repetitive frequency tracking logic, and tight coupling to concrete container implementations across module boundaries.

## Decision

- **R-BDF6826E-001** SHOULD: Subsystem interfaces and public contracts accepting or returning aggregate data types SHOULD type-annotate against abstract base classes defined in collections.abc rather than concrete collection classes.

## Policy Block

In scope:

- Core runtime modules managing agent state, message ordering, and handoff execution.
- Process and terminal streaming buffers requiring output capture.
- Realtime event pipelines and validation routines tracking tool occurrences and identity maps.

Out of scope:

- High-performance numerical vector transformations that require specialized multi-dimensional array libraries.
- Persistent disk-backed storage structures requiring serialized database backends.
- Simple linear sequences where standard built-in tuples or lists satisfy all performance and interface requirements.

Exceptions:

- **EX-20-001** A third-party collection structure offers proven algorithmic speedup under measured benchmarks that collections cannot satisfy.
  Approval: Architecture review sign-off with benchmark documentation.
  Documentation: Document benchmark methodology, profile results, and performance requirements in the pull request.

## Rationale

- Adopting collections guarantees constant time complexity for FIFO push and pop operations through deque, preventing the linear performance degradation inherent in list front mutations.
- Utilizing Counter eliminates boilerplate dictionary tally loops across diagnostic, tool validation, and graph visualization routines.
- Specifying interfaces with collections.abc separates data consumers from specific concrete implementations, ensuring extensibility and clean module boundaries.
- Standard library reliance minimizes external package surface area, reduces dependency management overhead, and avoids supply-chain vulnerabilities.

## Consequences

Positive:

- Guaranteed linear and constant-time computational complexity for core streaming and queue operations.
- Consistent and idiomatic container manipulation across multi-agent execution paths.
- Decoupled interface contracts through abstract container specifications.
- Zero external dependency overhead and guaranteed language runtime availability.

Negative:

- Standard library deque lacks index-based slicing capabilities available in standard sequence types.
- Counter instances incur intermediate dictionary memory overhead when tracking very large key spaces.
- Engineering discipline is required to consistently differentiate concrete implementations from abstract collection interfaces.

## Alternatives

- Standard built-in list and dict types exclusively (rejected)
  Rejected because: List removal from the front incurs linear time complexity shifts, and manual frequency counting introduces repetitive tallying logic prone to edge-case bugs.
  When valid: When collections are static, small, or do not require double-ended FIFO buffering or occurrence counting.
- Third-party specialized container packages (rejected)
  Rejected because: Introduces external dependency overhead and maintenance risk when standard library modules satisfy all performance and structural requirements.
  When valid: When persistent immutable data structures or concurrent lock-free collections are strictly necessary.

## Risks

- Unbounded deque growth in long-running streaming sessions leading to memory exhaustion.
  Mitigation: Enforce maxlen parameters on deque instantiations within streaming and buffer components.
  Owner: Engineering team
- Over-constraining interface signatures to concrete collection classes rather than collections.abc protocols.
  Mitigation: Automate static analysis checks verifying that exported signatures use abstract container interfaces.
  Owner: Engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When constructing queue buffers for process output or agent turn steps, configure deque with an explicit maxlen unless the buffer lifetime is guaranteed to be bounded by turn boundaries.
- Define public function signatures using Mapping, Sequence, Iterable, or MutableMapping from collections.abc instead of concrete list or dict types to allow caller flexibility.

## Continuation Context

Verify commands:

- find . -type f -exec grep -Hn 'from collections import' {} +
- find . -type f -exec grep -Hn 'from collections.abc import' {} +

Accept when:

- Static analysis confirms all FIFO queues and double-ended buffers instantiate deque rather than relying on list front mutations.
- All frequency tallies and occurrence trackers across runtime components instantiate Counter.
- Module boundary type annotations reference collections.abc interfaces rather than concrete collection types where polymorphism is required.

## Enforcement

- Verified by: Automated linting and static type checking in continuous integration.
- Verified by: Peer code review for all modifications touching agent state, buffering, and handoff history.
- Violation handling: Pull requests introducing non-standard collection implementations or unabstracted signatures fail continuous integration checks and require refactoring.
- Exception process: Exceptions require written rationale detailing performance profiling data and formal approval from module owners.
