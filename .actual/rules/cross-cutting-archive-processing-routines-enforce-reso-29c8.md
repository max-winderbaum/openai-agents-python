---
version: 2
name: cross-cutting-archive-processing-routines-enforce-reso-29c8
description: "tarfile Standard Library Module Adoption for Sandbox Workspace Archival: Archive Processing Routines Enforce Resource Limits"
metadata:
  actual:
    adr_id: 29c82626-564c-40d6-a9d5-6b90fc97a508
    status: accepted
    candidate_group_id: bc266b9a-5e3e-4660-99a5-d93810b6dabc
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/**
      - "!src/agents/tracing/**"
---

# tarfile Standard Library Module Adoption for Sandbox Workspace Archival: Archive Processing Routines Enforce Resource Limits

Scope: applies to `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Filesystem packaging, workspace transfer, and archive extraction within sandbox sessions.
- Sandbox provider extension integrations handling workspace snapshots, mounts, and state transfers.

### Rules

- **R-29C82626-001** MUST: Archive processing routines MUST enforce resource limits on archive extraction, raising an archive resource limit error when cumulative uncompressed byte sizes or member counts exceed configured thresholds.

### Verify

- Discover and execute the project automated test suite targeting archive extraction and sandbox provider extensions to verify archive member handling.
- Run the repository static analysis and security scanning pipeline to ensure archive member validation and resource limitation checks are enforced.
- Execute repository integration test suites validating sandbox workspace packaging and extraction across provider boundary implementations.

**Accept when:**

- All sandbox archive creation and extraction flows utilize the standard library tarfile module without external archival dependencies.
- Archive validation routines successfully reject path traversal attempts, symlink escapes, and archives exceeding resource thresholds in automated test suites.
- Sandbox workspace state synchronization and mount workflows function reliably across all supported sandbox extension providers.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Static code analysis rules prohibiting unvalidated extraction calls across sandbox packages.
- Verified by: Automated test suites verifying security rejection of malicious archive fixtures and traversal paths.
- Verified by: Peer code reviews for all sandbox session and provider extension modifications.
- Violation handling: Build pipelines fail if unvalidated archive extraction patterns or unapproved archival libraries are introduced.
- Violation handling: Code reviews block changes that bypass symlink component inspection or resource limit checks.
- Exception process: Exceptions require formal submission detailing the specialized format requirements and a comprehensive security review of traversal and resource limits.
- Exception process: Architecture Review Board and Security Team approvals are mandatory prior to introducing any alternative archive handling implementation.
</enforcement>
