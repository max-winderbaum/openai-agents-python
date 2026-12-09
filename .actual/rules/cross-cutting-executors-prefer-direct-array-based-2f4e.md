---
version: 2
name: cross-cutting-executors-prefer-direct-array-based-2f4e
description: "Adoption of Standard Library shlex Module for Shell Command Sanitization and Lexical Composition: Executors Prefer Direct Array Based Process"
metadata:
  actual:
    adr_id: 2f4efbf8-216c-4e41-9b84-e6d2062216cf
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

# Adoption of Standard Library shlex Module for Shell Command Sanitization and Lexical Composition: Executors Prefer Direct Array Based Process

Scope: applies to `.agents/skills/release-candidate-prep/scripts/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All modules constructing shell command lines for sandbox execution.
- All file manipulation and mount strategy routines passing dynamic paths to shell utilities.
- Scripting and operational helpers invoking external process shells.

### Rules

- **R-2F4EFBF8-001** SHOULD: Executors SHOULD prefer direct array-based process execution without shell invocation whenever an intermediate shell interpreter is not strictly required.

### Verify

- Discover and execute the project test suite configured in the repository manifests to ensure shell execution tests pass.
- Run the repository static analysis and linting scripts to verify compliance with shell argument escaping standards.

**Accept when:**

- All automated test suites testing shell execution and command construction complete with zero exit codes.
- Static analysis passes without unescaped string formatting violations in shell execution paths.
- All remote sandbox execution command lines correctly quote user arguments and relative file paths.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and code linters checking for direct string formatting in shell execution wrappers.
- Verified by: Peer review on all pull requests introducing new sandbox execution or process spawning logic.
- Verified by: Automated test suites validating command escaping behavior against arguments containing spaces and control characters.
- Violation handling: Pull requests with unescaped shell command strings are blocked until compliant lexical escaping is adopted.
- Violation handling: Security findings flagging raw shell command concatenation require immediate remediation.
- Exception process: Submit an architectural review request detailing why POSIX lexical escaping is insufficient for the target runtime environment.
- Exception process: Require security review approval for any execution path executing unescaped command strings.
</enforcement>
