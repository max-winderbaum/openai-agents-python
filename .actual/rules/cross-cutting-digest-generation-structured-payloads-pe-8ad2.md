---
version: 2
name: cross-cutting-digest-generation-structured-payloads-pe-8ad2
description: "Standard Library hashlib for Deterministic Content Fingerprinting and Cryptographic Hashing: Digest Generation Structured Payloads Perform Deterministic"
metadata:
  actual:
    adr_id: 8ad24d1a-0f29-4992-94b9-1f4f93bc292f
    status: accepted
    candidate_group_id: cedf4120-3e18-417e-8875-7ef71a720947
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .agents/skills/**
      - .github/scripts/**
      - examples/sandbox/healthcare_support/**
      - examples/tools/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library hashlib for Deterministic Content Fingerprinting and Cryptographic Hashing: Digest Generation Structured Payloads Perform Deterministic

Scope: applies to `.agents/skills/**`, `.github/scripts/**`, `examples/sandbox/healthcare_support/**`, `examples/tools/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All subsystems performing content fingerprinting, snapshot caching, artifact checksum verification, session history compaction indexing, and prompt cache key resolution.

### Rules

- **R-8AD24D1A-001** MUST: Digest generation for structured payloads MUST perform deterministic byte serialization with sorted keys and uniform character encoding prior to passing byte buffers to hashing algorithms.

### Verify

- Discover and run the project static analysis and linting checks to confirm hashing implementations use the standard library hashlib module.
- Discover and execute test suites validating deterministic digest computation and snapshot fingerprinting across streaming inputs.

**Accept when:**

- All content fingerprinting and checksum operations calculate consistent hexadecimal digests via standard library hashlib algorithms.
- Automated test suites pass with zero non-deterministic digest mismatches across serialized structures and streaming inputs.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and code linters verifying imports and digest utility invocations.
- Verified by: Peer architectural reviews during change proposals affecting runtime caching, artifact handling, and session state.
- Verified by: Automated integration suites verifying byte-for-byte reproducibility of fingerprints.
- Violation handling: Static analysis violations blocking merge checks when unauthorized hashing approaches or non-standard hashing libraries are detected.
- Violation handling: Code review rejections for hashing logic that loads unbounded binary files directly into memory instead of streaming chunks.
- Exception process: Exceptions requiring non-standard hashing algorithms must be reviewed and approved by core system architects.
- Exception process: All approved exceptions must document cryptographic security assessments and cross-environment determinism requirements.
</enforcement>
