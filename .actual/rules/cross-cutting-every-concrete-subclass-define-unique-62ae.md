---
version: 2
name: cross-cutting-every-concrete-subclass-define-unique-62ae
description: "Pydantic Polymorphic Subclass Registration and Deserialization: Every Concrete Subclass Define Unique Non"
metadata:
  actual:
    adr_id: 62aefd26-1e62-4fbd-839e-67216ad73f19
    status: accepted
    candidate_group_id: 461fde91-798e-47d3-8d13-68efbc8b1963
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Pydantic Polymorphic Subclass Registration and Deserialization: Every Concrete Subclass Define Unique Non

Scope: applies to `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Extensible domain models and provider configurations requiring polymorphic serialization and deserialization.
- Subsystems where dynamic dispatch is driven by a discriminator field in input payloads.

### Rules

- **R-62AEFD26-001** MUST: Every concrete subclass MUST define a unique, non-empty discriminator string literal on the designated type discriminator field to enable registry tracking.

### Verify

- Discover the test runner from the project repository configuration and execute the unit and integration test suite covering polymorphic entry and mount definitions.
- Discover the type analysis tool defined in the repository configuration and run static type verification across all provider and schema modules.
- Discover the code formatting and linting script in the repository manifest and execute validation across model definitions to ensure rule adherence.

**Accept when:**

- All concrete provider subclasses automatically register their unique discriminator key in the subclass registry upon module import.
- Polymorphic payload deserialization parses structured data into the corresponding concrete model class without registry errors.
- Attempting to register a duplicate discriminator key without explicit override raises an immediate registration error during class definition.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated test suite running polymorphic deserialization tests.
- Verified by: Static code analysis and peer code review for new provider model additions.
- Violation handling: Pull requests introducing subclasses without valid discriminators will fail automated test suites.
- Violation handling: Duplicate discriminator registrations fail immediately during module import.
- Exception process: Proposals to bypass the registry pattern must be reviewed and approved by principal engineering through an architectural amendment.
</enforcement>
