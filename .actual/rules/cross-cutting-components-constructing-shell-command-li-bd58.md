---
version: 2
name: cross-cutting-components-constructing-shell-command-li-bd58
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

Scope: applies to `.agents/skills/release-candidate-prep/scripts/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All modules constructing shell command lines for sandbox execution.
- All file manipulation and mount strategy routines passing dynamic paths to shell utilities.
- Scripting and operational helpers invoking external process shells.

### Rules

- **R-BD58D46F-001** MUST: Components constructing shell command lines across execution wrappers and sandbox environments MUST use the standard library shlex module for lexical escaping and command argument joining.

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
