---
version: 2
name: cross-cutting-components-determining-filesystem-node-c-3ad0
description: "Adoption of Standard Library stat Module for POSIX Mode and File Type Operations: Components Determining Filesystem Node Classifications Use"
metadata:
  actual:
    adr_id: 3ad04a9d-3f31-4264-b78b-cc1798e0fa8a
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

# Adoption of Standard Library stat Module for POSIX Mode and File Type Operations: Components Determining Filesystem Node Classifications Use

Scope: applies to `.agents/skills/implementation-kickoff/scripts/**`, `src/agents/sandbox/**`.

These rules are ALWAYS ACTIVE for:
- Modules handling filesystem abstractions, sandbox entry materialization, and archive unpacking
- Components parsing, serializing, or validating POSIX permission triplets and integer modes
- Subsystems performing file type inspection and directory tree traversal

### Rules

- **R-3AD04A9D-001** MUST: Components determining filesystem node classifications MUST use stat predicate functions such as stat.S_ISDIR and stat.S_ISREG rather than inspecting file path naming conventions or relying on string parsing.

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
