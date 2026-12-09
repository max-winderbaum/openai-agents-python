---
version: 2
name: d9202332-5008-4aab-bac1-9786b3758661-adoption-of-dataclasses-module-for-structured-domain-and-runtime-models-internal-domain-entities-configuration-options-containers
description: "Adoption of dataclasses Module for Structured Domain and Runtime Models: Internal Domain Entities Configuration Options Containers"
metadata:
  actual:
    adr_id: d9202332-5008-4aab-bac1-9786b3758661
    status: accepted
    candidate_group_id: 9b5c7b31-df07-48b9-ac5e-804e9d0b1af4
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

# Adoption of dataclasses Module for Structured Domain and Runtime Models: Internal Domain Entities Configuration Options Containers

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

- The agent runtime and extension modules require structured, type-safe data representations for execution context, options, events, and coordination state.
- External data modeling libraries introduce third-party dependency weight, maintenance surface, and potential version conflicts across diverse deployment targets.
- Standardization on built-in data structuring primitives ensures predictable lifecycle semantics, uniform field introspection, and seamless integration with static type analyzers.

## Problem Statement

Heterogeneous internal data modeling strategies and inconsistent configuration containers across agent runtime modules lead to redundant boilerplate, fragmented validation conventions, and unnecessary third-party dependency coupling.

## Decision

- **R-D9202332-001** MUST: Internal domain entities, configuration options containers, and runtime event schemas MUST be modeled using the dataclass decorator from the standard dataclasses module.

## Policy Block

In scope:

- Domain entity modeling, execution state containers, configuration options, and internal event schemas across the agent framework modules.

Out of scope:

- Raw external wire protocol payloads requiring direct JSON dictionary compatibility and schema-free data transformations.

## Rationale

- The standard dataclasses module provides native, boilerplate-free data modeling primitives supported directly by language specifications and static type checkers.
- Built-in introspection functions allow robust validation and coercion of user-supplied option dictionaries without pulling in heavy third-party modeling frameworks.
- Declarative immutability through frozen instances guarantees safe state sharing across concurrent tasks and runtime boundaries.

## Consequences

Positive:

- Establishes a uniform, standardized modeling paradigm across all internal framework components without external dependencies.
- Enables declarative attribute introspection using built-in utilities to facilitate robust configuration coercion and unknown-key validation.
- Provides consistent structural equality, representation, and optional immutability across runtime execution state.
- Maintains minimal execution overhead and zero third-party package footprint.

Negative:

- Runtime type validation is not performed automatically upon instantiation unless custom post-initialization hooks or external validators are introduced.
- Immutability must be explicitly declared per class and does not enforce deep immutability for nested mutable collections.
- Serialization and deserialization between nested dataclasses and JSON payloads require explicit mapping logic or helper transforms.

## Alternatives

- Third-party schema validation and modeling libraries (rejected)
  Rejected because: Introduces substantial external dependency overhead, heavier initialization latency, and complex metaclass constraints where built-in typing and lightweight data structures suffice.
  When valid: When complex runtime string parsing, automated JSON schema serialization, or coercive data sanitization from untrusted boundaries is strictly necessary.
- Unstructured dictionary mappings for internal configuration and state (rejected)
  Rejected because: Fails to provide compile-time attribute guarantees, increases susceptibility to typos, and obscures data contract visibility across modular interfaces.
  When valid: When handling dynamic arbitrary key-value payloads originating directly from external wire protocols without predefined schemas.
- Plain custom classes with manual initializers and representation methods (rejected)
  Rejected because: Produces extensive boilerplate, inconsistent structural equality implementations, and brittle introspection mechanics across modules.
  When valid: When initialization logic requires intricate side effects, custom descriptors, or non-standard instance allocation mechanics.

## Risks

- Lack of automatic runtime type validation may allow malformed attribute types to pass unnoticed if static type checking is bypassed.
  Mitigation: Implement defensive coercion helpers and custom validation routines utilizing field introspection where user-supplied inputs must be verified.
  Owner: engineering team
- Shallow immutability on frozen dataclasses can permit unintended mutations of internal collection attributes across thread or task boundaries.
  Mitigation: Enforce explicit frozen settings on shared models and utilize immutable collection types for nested sequence attributes.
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
- Declare dataclass field attributes with comprehensive type annotations to maximize static analysis efficacy and editor support.
- Use field introspection utilities during configuration coercion to identify and reject invalid keys before instantiating target structures.
- Preserve loose coupling across execution boundaries by utilizing weak references when dataclass instances hold parent or cyclical references.

## Continuation Context

Verify commands:

- Discover and execute the repository static type checker to verify that all dataclass definitions and field usages adhere to declared type annotations.
- Discover and execute the repository unit test runner across all test suites to confirm that dataclass instantiation, field coercion, and event handling function correctly.

Accept when:

- All domain records, runtime configuration containers, and event structures compile and instantiate successfully using the standard dataclasses module.
- Field introspection routines correctly validate configuration keys and reject unknown parameters against defined dataclass signatures.
- Automated static type checking and test suites pass across all affected modules without schema regressions.

## Enforcement

- Verified by: Static type analysis and linters configured in the project continuous integration pipeline.
- Verified by: Automated test suites validating configuration coercion, option parsing, and state preservation.
- Verified by: Peer architectural review during code integration.
- Violation handling: Continuous integration build failure on static type mismatches or unapproved data modeling structures.
- Violation handling: Pull request rejection requiring migration of ad-hoc data classes to the standard dataclass specification.
- Exception process: Submit an architectural review request detailing the specific technical limitations of standard dataclasses for the proposed domain model.
- Exception process: Demonstrate why standard introspection and typing primitives cannot satisfy the structural requirements.
- Exception process: Obtain approval from the framework architecture maintainers before introducing alternative data modeling primitives.
