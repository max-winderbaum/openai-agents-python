---
version: 2
name: bcd9345c-5e8a-4a2f-9b97-b2aa5f36b48b-adoption-of-standard-library-stat-module-for-posix-mode-and-file-type-operations-permission-serialization-normalization-logic-use-stat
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.agents/skills/implementation-kickoff/scripts/**`
- `src/agents/sandbox/**`

## Context

- Sandbox execution environments and filesystem virtualization require consistent modeling, parsing, and application of POSIX permissions and node types.
- Filesystem inspection across multiple subsystem layers requires discriminating between regular files, directories, and special entries using reliable operating system metadata.
- Manipulating raw integer file modes without standardized bitmasks risks bit-shift errors, platform discrepancies, and improper permission assignment during artifact materialization.

## Problem Statement

Managing filesystem entities, tar archives, permission bits, and directory structures across sandbox environments requires accurate and standardized POSIX mode bitmask operations. Without a unified adoption of standard library constants and predicate functions, modules risk re-implementing bitmask arithmetic, introducing fragile string-based file type checks, and generating inconsistent permission modes across filesystem materialization boundaries.

## Decision

- **R-BCD9345C-001** MUST: Permission serialization and normalization logic MUST use stat.S_IFDIR and stat.S_IMODE to compose directory indicators and extract standard file mode bits when converting permission structures to or from raw integer representations.

## Policy Block

In scope:

- Modules handling filesystem abstractions, sandbox entry materialization, and archive unpacking
- Components parsing, serializing, or validating POSIX permission triplets and integer modes
- Subsystems performing file type inspection and directory tree traversal

Out of scope:

- Components operating strictly on abstract virtual resources with no filesystem metadata mapping
- Pure data serialization layers that do not interact with POSIX modes or operating system file descriptors

## Rationale

- The standard library stat module provides battle-tested, standard POSIX constants and predicates that eliminate the need for third-party dependencies or proprietary bitmask implementations.
- Using stat.S_ISDIR and stat.S_ISREG ensures reliable file classification directly from inode metadata without following unsafe links or assuming path conventions.
- Isolating mode masking with stat.S_IMODE and stat.S_IFDIR guarantees deterministic permission serialization when applying ownership and access rights across sandbox boundaries.

## Consequences

Positive:

- Guarantees consistent and standard-compliant POSIX permission and node type interpretation across sandbox subsystems.
- Eliminates external third-party dependency overhead for low-level filesystem type inspection and mode manipulations.
- Prevents security defects and privilege escalations by eliminating custom bitmask calculations and unreliable string-based node type heuristics.

Negative:

- Requires developers to understand POSIX bitwise permission masks and file mode integer semantics.
- Couples internal metadata structures to POSIX mode representations, requiring explicit mapping layers for non-POSIX target environments.

## Alternatives

- Adopting an external third-party library for filesystem permission modeling and node typing (rejected)
  Rejected because: Introduces unnecessary external dependencies and maintenance overhead for capabilities natively provided by the runtime standard library.
  When valid: When advanced cross-platform security access control lists beyond standard POSIX permissions are strictly required.
- Custom bit-shift arithmetic and ad-hoc integer constants for permission and node type evaluation (rejected)
  Rejected because: Prone to bit-manipulation defects, difficult to maintain, and inconsistent with standard operating system conventions.
  When valid: When executing in constrained environments lacking standard library runtime modules.

## Risks

- Platform discrepancies between host environments when evaluating extended file attributes or special permission flags.
  Mitigation: Rely on standardized stat mode predicates and sanitize extended mode bits prior to applying permissions.
  Owner: engineering team
- Improper masking causing unintended executable or write permissions on sandbox artifacts.
  Mitigation: Enforce strict mode bit validation using stat.S_IMODE and automated unit testing of permission conversions.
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
- Inspect filesystem nodes by passing raw mode integers from filesystem status queries directly into stat predicate functions.
- When constructing mode masks for filesystem creation or modification, apply bitwise operations combining permission flags with appropriate file type masks.

## Continuation Context

Verify commands:

- Discover the repository test runner from the project configuration and execute the unit test suite covering filesystem permission and sandbox entry modules.
- Discover the static analysis tool configured in the repository and run static verification to confirm compliance with standard library import conventions.

Accept when:

- All unit tests verifying POSIX mode parsing, stat predicate evaluations, and permission conversions execute and pass.
- Static verification and code quality checks succeed across all modules interacting with filesystem metadata without reported violations.

## Enforcement

- Verified by: Automated test execution in continuous integration verifying permission and node type conversions
- Verified by: Peer code review for pull requests modifying filesystem abstractions and permission serialization
- Violation handling: Pull requests that introduce custom bitmask constants or bypass standard library stat predicates will be blocked until refactored.
- Exception process: Exceptions require architectural review approval and documented rationale demonstrating why standard library stat facilities cannot satisfy the requirement.
