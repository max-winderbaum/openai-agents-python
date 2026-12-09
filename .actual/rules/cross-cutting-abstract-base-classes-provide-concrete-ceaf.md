---
version: 2
name: cross-cutting-abstract-base-classes-provide-concrete-ceaf
description: "Standard Library abc Module for Abstract Interface Contracts and Subsystem Polymorphism: Abstract Base Classes Provide Concrete Default"
metadata:
  actual:
    adr_id: ceafcfa7-ef31-48e2-ac8c-8f314cacb303
    status: accepted
    candidate_group_id: 7fada625-f2cb-4807-bac6-e0039d941ef3
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library abc Module for Abstract Interface Contracts and Subsystem Polymorphism: Abstract Base Classes Provide Concrete Default

Scope: applies to `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All core interface definitions, provider abstraction layers, and extensible system boundaries across runtime, model, and sandbox subsystems

### Rules

- **R-CEAFCFA7-001** MAY: Abstract base classes MAY provide concrete default implementations or template method orchestrations for lifecycle hooks that are shared across all concrete providers.

### Verify

- Discover and execute the repository type-checking suite to confirm all concrete implementations satisfy their inherited abstract method contracts
- Discover and run the project automated test suite to ensure abstract base classes reject direct instantiation and validate polymorphic subclass behaviors

**Accept when:**

- Static analysis and test suite execution pass with all abstract base class definitions verified to enforce required abstract methods across concrete implementations
- No concrete subsystem instantiates an abstract interface directly without providing full implementations of all abstract methods

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static type analysis and test suite execution in continuous integration verifying abstract class instantiation rules
- Verified by: Code review checks verifying that all newly introduced provider interfaces inherit from the designated abstract base class
- Violation handling: Pull requests that instantiate classes with unimplemented abstract methods fail static verification and test execution
- Violation handling: Subclasses bypassing abstract interface hierarchies are flagged during automated review and blocked from integration
- Exception process: Submit an architectural deviation request demonstrating why static protocol typing or structural polymorphism is required over inheritance from the abstract interface
- Exception process: Obtain sign-off from the subsystem maintainer before introducing unconstrained provider classes
</enforcement>
