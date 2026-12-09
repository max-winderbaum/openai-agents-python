---
version: 2
name: cross-cutting-large-files-binary-streams-archive-6d8a
description: "Standard Library hashlib for Deterministic Content Fingerprinting and Cryptographic Hashing: Large Files Binary Streams Archive Snapshots"
metadata:
  actual:
    adr_id: 6d8a6f83-fd50-41b2-96c6-880ae359022b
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

# Standard Library hashlib for Deterministic Content Fingerprinting and Cryptographic Hashing: Large Files Binary Streams Archive Snapshots

Scope: applies to `.agents/skills/**`, `.github/scripts/**`, `examples/sandbox/healthcare_support/**`, `examples/tools/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All subsystems performing content fingerprinting, snapshot caching, artifact checksum verification, session history compaction indexing, and prompt cache key resolution.

### Rules

- **R-6D8A6F83-001** MUST: Large files, binary streams, and archive snapshots MUST be ingested into digest instances incrementally using fixed-size chunked reads rather than reading entire payloads into memory.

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
