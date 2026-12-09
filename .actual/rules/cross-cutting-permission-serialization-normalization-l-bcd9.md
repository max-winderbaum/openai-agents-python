---
version: 2
name: cross-cutting-permission-serialization-normalization-l-bcd9
description: "Adoption of Standard Library stat Module for POSIX Mode and File Type Operations: Permission Serialization Normalization Logic Use Stat"
metadata:
  actual:
    adr_id: bcd9345c-5e8a-4a2f-9b97-b2aa5f36b48b
    status: accepted
    candidate_group_id: d27d498f-683a-494d-8a1a-4191accb6029
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .agents/skills/implementation-kickoff/scripts/**
      - src/agents/sandbox/**
---

# Adoption of Standard Library stat Module for POSIX Mode and File Type Operations: Permission Serialization Normalization Logic Use Stat

Scope: applies to `.agents/skills/implementation-kickoff/scripts/**`, `src/agents/sandbox/**`.

These rules are ALWAYS ACTIVE for:
- Modules handling filesystem abstractions, sandbox entry materialization, and archive unpacking
- Components parsing, serializing, or validating POSIX permission triplets and integer modes
- Subsystems performing file type inspection and directory tree traversal

### Rules

- **R-BCD9345C-001** MUST: Permission serialization and normalization logic MUST use stat.S_IFDIR and stat.S_IMODE to compose directory indicators and extract standard file mode bits when converting permission structures to or from raw integer representations.

### Verify

- Discover the repository test runner from the project configuration and execute the unit test suite covering filesystem permission and sandbox entry modules.
- Discover the static analysis tool configured in the repository and run static verification to confirm compliance with standard library import conventions.

**Accept when:**

- All unit tests verifying POSIX mode parsing, stat predicate evaluations, and permission conversions execute and pass.
- Static verification and code quality checks succeed across all modules interacting with filesystem metadata without reported violations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test execution in continuous integration verifying permission and node type conversions
- Verified by: Peer code review for pull requests modifying filesystem abstractions and permission serialization
- Violation handling: Pull requests that introduce custom bitmask constants or bypass standard library stat predicates will be blocked until refactored.
- Exception process: Exceptions require architectural review approval and documented rationale demonstrating why standard library stat facilities cannot satisfy the requirement.
</enforcement>
