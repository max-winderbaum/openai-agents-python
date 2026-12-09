---
version: 2
name: cross-cutting-host-path-translation-utilities-inspect-e16f
description: "Adoption of posixpath for Deterministic Sandbox Path Normalization: Host Path Translation Utilities Inspect Platform"
metadata:
  actual:
    adr_id: e16fe5dd-1fee-4973-a66d-a1355de4edcf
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

# Adoption of posixpath for Deterministic Sandbox Path Normalization: Host Path Translation Utilities Inspect Platform

Scope: applies to `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Sandbox execution subsystems managing workspace paths, path grants, and mount points.
- Entry definitions, artifact materialization pipelines, and container extension adapters handling guest filesystem paths.

### Rules

- **R-E16FE5DD-001** MAY: Host path translation utilities MAY inspect host platform indicators solely to convert incoming host source paths prior to normalizing guest destination paths with posixpath.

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
