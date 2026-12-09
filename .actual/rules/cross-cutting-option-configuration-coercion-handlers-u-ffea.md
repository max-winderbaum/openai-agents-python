---
version: 2
name: cross-cutting-option-configuration-coercion-handlers-u-ffea
description: "Adoption of dataclasses Module for Structured Domain and Runtime Models: Option Configuration Coercion Handlers Use Field"
metadata:
  actual:
    adr_id: ffea70bf-d285-4b4b-8303-18da1951524e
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

# Adoption of dataclasses Module for Structured Domain and Runtime Models: Option Configuration Coercion Handlers Use Field

Scope: applies to `.github/scripts/**`, `examples/**`, `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Domain entity modeling, execution state containers, configuration options, and internal event schemas across the agent framework modules.

### Rules

- **R-FFEA70BF-001** MUST: Option and configuration coercion handlers MUST use field introspection functions from the dataclasses module to discover expected attributes and reject unknown parameters.

### Verify

- Discover and execute the repository static type checker to verify that all dataclass definitions and field usages adhere to declared type annotations.
- Discover and execute the repository unit test runner across all test suites to confirm that dataclass instantiation, field coercion, and event handling function correctly.

**Accept when:**

- All domain records, runtime configuration containers, and event structures compile and instantiate successfully using the standard dataclasses module.
- Field introspection routines correctly validate configuration keys and reject unknown parameters against defined dataclass signatures.
- Automated static type checking and test suites pass across all affected modules without schema regressions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Static type analysis and linters configured in the project continuous integration pipeline.
- Verified by: Automated test suites validating configuration coercion, option parsing, and state preservation.
- Verified by: Peer architectural review during code integration.
- Violation handling: Continuous integration build failure on static type mismatches or unapproved data modeling structures.
- Violation handling: Pull request rejection requiring migration of ad-hoc data classes to the standard dataclass specification.
- Exception process: Submit an architectural review request detailing the specific technical limitations of standard dataclasses for the proposed domain model.
- Exception process: Demonstrate why standard introspection and typing primitives cannot satisfy the structural requirements.
- Exception process: Obtain approval from the framework architecture maintainers before introducing alternative data modeling primitives.
</enforcement>
