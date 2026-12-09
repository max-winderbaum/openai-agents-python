---
version: 2
name: cross-cutting-before-introducing-updating-code-dependi-94ac
description: "Adoption of httpx2 Core Library for Shared HTTP Client Transport: Before Introducing Updating Code Depending Third"
metadata:
  actual:
    adr_id: 94ac95b7-52f5-44e2-b764-ef79c554c07d
    status: accepted
    candidate_group_id: 5b03b9a4-7b17-4618-8f46-52a93d8443e8
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of httpx2 Core Library for Shared HTTP Client Transport: Before Introducing Updating Code Depending Third

Scope: applies to `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Asynchronous model providers and voice model adapters communicating over HTTP.
- Internal retry policies, streaming attempt runners, and HTTP error response inspection utilities.

### Rules

- **R-94AC95B7-001** MUST: Before introducing or updating code depending on the third-party HTTP transport dependency, consumers MUST inspect the repository lock artifact to verify the exact resolved version.

### Verify

- Discover and run the project repository static analysis and linting suite to ensure all provider classes adhere to shared transport conventions.
- Discover and execute the repository unit and integration test suite to verify HTTP client sharing and retry backoff behavior.
- Discover and execute dependency validation scripts to confirm the resolved dependency version matches the repository lock artifact.

**Accept when:**

- Static verification confirms all model providers pass shared_http_client to asynchronous client constructors.
- Test suites pass with zero unclosed client warnings and zero mutual-exclusion validation failures.
- Resolved lock artifact versions match declared dependency requirements.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static analysis checking for unauthorized HTTP client instantiation.
- Verified by: Automated test suite validating shared transport persistence across provider disposal cycles.
- Verified by: Peer code review for model provider and retry runtime modifications.
- Violation handling: Pull requests introducing unshared HTTP client instances or closing shared transport will be blocked by automated checks.
- Violation handling: Direct instantiation of unmanaged HTTP sessions will fail review and require remediation to use shared_http_client.
- Exception process: Submit an architectural review request with justification detailing why shared connection pooling cannot satisfy custom networking requirements.
</enforcement>
