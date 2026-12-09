---
version: 2
name: bd58d46f-7ef3-4413-ac03-e003551c147d-adoption-of-standard-library-shlex-module-for-shell-command-sanitization-and-lexical-composition-components-constructing-shell-command-lines-across
description: "Adoption of Standard Library shlex Module for Shell Command Sanitization and Lexical Composition: Components Constructing Shell Command Lines Across"
metadata:
  actual:
    adr_id: bd58d46f-7ef3-4413-ac03-e003551c147d
    status: accepted
    candidate_group_id: 65c86577-ae98-45df-84c7-69c1c5351f23
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .agents/skills/release-candidate-prep/scripts/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of Standard Library shlex Module for Shell Command Sanitization and Lexical Composition: Components Constructing Shell Command Lines Across

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.agents/skills/release-candidate-prep/scripts/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Sandbox execution adapters and container runtime sessions must construct and execute commands across remote environments and local process boundaries.
- Direct string concatenation for command strings creates security risks and syntax errors when arguments contain spaces, quotes, or metacharacters.
- The standard library module provides POSIX-compliant lexical quoting, splitting, and command joining primitives across core execution paths.

## Problem Statement

Executing commands and file operations within isolated sandboxes requires assembling command strings from dynamic inputs such as file paths, excluded items, and user parameters. Unsanitized string concatenation introduces command injection risks, quoting syntax defects, and execution failures when processing arguments with whitespace or shell metacharacters.

## Decision

- **R-BD58D46F-001** MUST: Components constructing shell command lines across execution wrappers and sandbox environments MUST use the standard library shlex module for lexical escaping and command argument joining.

## Policy Block

In scope:

- All modules constructing shell command lines for sandbox execution.
- All file manipulation and mount strategy routines passing dynamic paths to shell utilities.
- Scripting and operational helpers invoking external process shells.

Out of scope:

- Process execution paths that invoke executables directly via parameter arrays without an intermediate shell.
- Parsing routines targeting non-POSIX command syntax.

## Rationale

- The shlex module provides standard-library POSIX-compliant quoting and joining without introducing third-party dependencies.
- Evidence across sandbox backends, mount strategies, and release scripts proves consistent adoption of shlex.quote and shlex.join for process command safety.
- Standardizing on shlex ensures deterministic shell argument parsing and uniform command representation across diverse sandbox environments.

## Consequences

Positive:

- Eliminates external dependency overhead by adopting a core standard library module.
- Prevents shell injection and argument misparsing vulnerabilities across process and sandbox execution boundaries.
- Standardizes lexical quoting and multi-token command reconstruction across all provider backends.

Negative:

- Restricted to POSIX shell escaping conventions, requiring separate handling for non-POSIX shells.
- Requires discipline across contributors to avoid accidental string concatenation before calling execution helpers.

## Alternatives

- Ad-hoc string formatting and manual quote escaping (rejected)
  Rejected because: Manual escaping is error-prone, fragile across edge cases with special characters, and introduces security vulnerabilities when composing shell command strings.
  When valid: Never valid for dynamic command string construction passed to shell interpreters.
- Third-party shell argument parsing and formatting libraries (rejected)
  Rejected because: Introduces unnecessary external runtime dependencies when standard library modules provide identical POSIX-compliant lexical quoting and joining.
  When valid: Valid only when advanced non-POSIX shell syntax parsing is required.

## Risks

- Non-POSIX shell environments may interpret quoted arguments differently than expected by POSIX shlex.
  Mitigation: Document that shlex follows POSIX standard rules, and isolate any non-POSIX target environments in dedicated adapters.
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
- When composing command arrays intended for shell execution, use shlex.join to preserve token boundaries without manual quote manipulation.
- When individual dynamic strings such as paths or options must be inserted into shell scripts, wrap each variable with shlex.quote.

## Continuation Context

Verify commands:

- Discover and execute the project test suite configured in the repository manifests to ensure shell execution tests pass.
- Run the repository static analysis and linting scripts to verify compliance with shell argument escaping standards.

Accept when:

- All automated test suites testing shell execution and command construction complete with zero exit codes.
- Static analysis passes without unescaped string formatting violations in shell execution paths.
- All remote sandbox execution command lines correctly quote user arguments and relative file paths.

## Enforcement

- Verified by: Automated static analysis and code linters checking for direct string formatting in shell execution wrappers.
- Verified by: Peer review on all pull requests introducing new sandbox execution or process spawning logic.
- Verified by: Automated test suites validating command escaping behavior against arguments containing spaces and control characters.
- Violation handling: Pull requests with unescaped shell command strings are blocked until compliant lexical escaping is adopted.
- Violation handling: Security findings flagging raw shell command concatenation require immediate remediation.
- Exception process: Submit an architectural review request detailing why POSIX lexical escaping is insufficient for the target runtime environment.
- Exception process: Require security review approval for any execution path executing unescaped command strings.
