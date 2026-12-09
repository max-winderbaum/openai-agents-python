---
version: 2
name: cross-cutting-code-handling-sandbox-path-grants-35d3
description: "Adoption of posixpath for Deterministic Sandbox Path Normalization: Code Handling Sandbox Path Grants Workspace"
metadata:
  actual:
    adr_id: 35d3b663-e108-44be-a554-de9184e9e751
    status: accepted
    candidate_group_id: 1a5e434b-ef83-4dba-87b5-6e4775714715
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of posixpath for Deterministic Sandbox Path Normalization: Code Handling Sandbox Path Grants Workspace

Scope: applies to `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Sandbox execution subsystems managing workspace paths, path grants, and mount points.
- Entry definitions, artifact materialization pipelines, and container extension adapters handling guest filesystem paths.

### Rules

- **R-35D3B663-001** MUST: Code handling sandbox path grants and workspace boundaries MUST invoke posixpath.normpath to eliminate redundant separators and relative segments before evaluating isolation bounds.

### Verify

- Discover the repository test runner and execute the test suite covering sandbox path validation and entry materialization.
- Discover the repository static analysis suite and verify that sandbox modules exclusively invoke POSIX path manipulation routines for guest paths.

**Accept when:**

- All automated test suites for sandbox path grants, entry materialization, and workspace resolution pass without errors.
- Static analysis confirms that guest filesystem path operations within sandbox boundaries utilize POSIX path normalization routines exclusively.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites validating path grant constraints and entry materialization contracts.
- Verified by: Static code analysis checks monitoring import boundaries and disallowing non-POSIX path operations in sandbox contexts.
- Verified by: Mandatory architectural code reviews for modifications to sandbox filesystem path management.
- Violation handling: Continuous integration builds fail upon detection of non-POSIX path routines within sandbox boundary modules.
- Violation handling: Pull requests introducing unnormalized path handling into sandbox entry points are blocked from merging.
- Exception process: Exceptions require formal architectural review demonstrating that host-specific path representations do not leak into sandbox guest environments.
- Exception process: Any deviation must include documented mitigating isolation barriers and explicit automated regression tests.
</enforcement>
