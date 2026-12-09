---
version: 2
name: cross-cutting-modules-defining-collection-parameters-r-f977
description: "Adoption of collections.abc for Abstract Container and Callback Protocols: Modules Defining Collection Parameters Return Values"
metadata:
  actual:
    adr_id: f977ddd8-7e8e-4440-91e5-fa8c2f0a328d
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

# Adoption of collections.abc for Abstract Container and Callback Protocols: Modules Defining Collection Parameters Return Values

Scope: applies to `.github/scripts/**`, `examples/**`, `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Public and internal function signatures defining collection, mapping, or sequence arguments and returns
- Asynchronous stream processors, iterators, and event pipeline consumers
- Callback hooks, error handlers, and lifecycle extension registrations

### Rules

- **R-F977DDD8-001** MUST: Modules defining collection parameters, return values, or callable interfaces MUST type and constrain them using abstract protocols and base classes from collections.abc rather than concrete data structures.

### Verify

- Discover the repository type validation task and execute it to verify that all interface signatures adhere to collections.abc protocol definitions.
- Discover and execute the repository static analysis linting suites to ensure no deprecated collection typing imports are present.

**Accept when:**

- Static analysis and type checking pass across all modules without typing errors related to collection protocol mismatches.
- No deprecated collection typing symbols are imported across active library packages.
- All streaming and callback boundaries correctly accept valid abstract base class implementations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static type checking and lint suites
- Verified by: Mandatory peer code review for public API interface changes
- Violation handling: Automated pull request checks fail when concrete collections or legacy typing aliases are introduced into public interfaces.
- Violation handling: Reviewers block merges until signatures conform to abstract collection protocols.
- Exception process: Submit an architectural exception request detailing performance benchmarks requiring concrete container primitives.
- Exception process: Obtain documented sign-off from the technical lead prior to introducing concrete collection constraints.
</enforcement>
